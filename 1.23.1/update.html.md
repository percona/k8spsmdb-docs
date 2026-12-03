> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/llms.txt).

# Update Percona Operator for MongoDB

Use this page to understand how upgrades work, check compatibility before you start, and pick the right procedure.

An upgrade has two independent stages:

- Upgrade the Operator and Custom Resource Definition (CRD)
- Upgrade the database (Percona Server for MongoDB)

You can run both stages, or only the database stage, depending on what you need to change. See [Choose your upgrade path](#choose-your-upgrade-path) for use cases. See [How an upgrade works](#how-an-upgrade-works) to understand the upgrade workflow. See [crVersion behavior](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-crversion.md) to understand how the Custom Resource version affects the cluster behavior.

Something already went wrong?

If Pods are stuck in `Init:ErrImagePull`, a cluster is stuck in `initializing`, or Pods restarted after you re-applied a manifest, see [Troubleshoot upgrades and `crVersion` problems](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/debug-upgrade.md).

## Choose your upgrade path

### Upgrade the Operator and CRD

Upgrade the Operator and CRD when new database features need changes in this Operator version, when you want automation or fixes from the new Operator, or when compatibility between the Operator and the database requires a synchronized update.

| You installed the Operator via | Use                                                                                                   |
| ------------------------------ | ----------------------------------------------------------------------------------------------------- |
| `kubectl`                      | [Upgrade manually](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-crd-manual.md) |
| Helm                           | [Upgrade via Helm](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-crd-helm.md)   |
| OLM on OpenShift               | [Upgrade via OLM](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-crd-olm.md)     |

### Upgrade the database

Upgrade the database after you have already upgraded the Operator and now want to move the database forward, or when the new database version has features or fixes unrelated to the Operator. Check the [version compatibility matrix](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/versions.md) first to confirm that your current Operator version supports the new database version.

| You want to                                                     | Use                                                                                                                       |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Let the Operator upgrade the database automatically             | [Automatic minor upgrades](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-minor-automatic.md)        |
| Pin the database to a specific version                          | [Upgrade to a specific version](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-minor-set-version.md) |
| Control each Pod restart yourself (Rolling Update or On Delete) | [Upgrade manually](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-manually.md)                       |
| Move to the next major MongoDB version                          | [Major upgrades](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-major.md)                            |

On OpenShift, database upgrades follow a different procedure. See [Upgrade Percona Server for MongoDB on OpenShift](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-openshift.md).

## Before you upgrade

Do these for every upgrade:

- **Take a backup first.** Do this before any upgrade. See [Backup and restore](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups.md) or [On-demand backup](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backup-tutorial.md).
- **Test in staging first.** Do this for any upgrade, especially Operator upgrades and major database version upgrades, before you run it against production. Operator upgrades can cause performance degradation.
- **Move one version at a time.** You can upgrade the Operator only to the nearest `major.minor` version. Bigger gaps need several sequential upgrades. Database major versions also move one version at a time. See [Considerations](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-operator.md#for-the-operator-upgrades) and [Major version upgrades](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-major.md).
- **Stay within the CRD compatibility window.** The CRD supports the last three minor Operator versions. Plan stage 2 before your Operator moves more than two minor versions ahead of a cluster’s `crVersion`. See [Why the stages can be separated](#why-the-stages-can-be-separated) and [Considerations](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-operator.md#considerations).
- **FCV changes are not easily reversible.** Setting [`upgradeOptions.setFCV`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/operator.md#upgradeoptionssetfcv) is not undone by downgrading the image afterward. See [Feature Compatibility Version](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-major.md#feature-compatibility-version).
- **MongoDB end-of-life notices.** MongoDB 4.4 reached end of life in Operator 1.16.0, MongoDB 5.0 in Operator 1.19.0, and Percona Server for MongoDB 6.0 in Operator 1.24.0. Upgrade the database to a supported major version before you upgrade the Operator past those releases. See [End of Life versions of MongoDB](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-minor-automatic.md#procedure).
- **Known problematic version combination.** Operator 1.19.0 or 1.19.1 with a sharded cluster and MongoDB 8.0 can fail point-in-time recovery. See [Considerations](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-operator.md#considerations).

Check whether any of these apply to you:

| If                                                                                                                                                                 | Then                                                                                                                                                                                                                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Your Operator is more than two minor versions ahead of a cluster’s [`crVersion`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-crversion.md) | The combination is outside the supported window. Plan stage 2 first. See [Why the stages can be separated](#why-the-stages-can-be-separated).                                                                                                                                                                                   |
| You set [`upgradeOptions.setFCV`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/operator.md#upgradeoptionssetfcv)                                   | Downgrading the image afterward does not undo it. See [Feature Compatibility Version](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-major.md#feature-compatibility-version).                                                                                                                              |
| You run MongoDB 4.4 or 5.0                                                                                                                                         | MongoDB 4.4 reached end of life in Operator 1.16.0, and 5.0 in Operator 1.19.0. Upgrade the database to a supported major version before you upgrade the Operator past those releases. See [End of Life versions of MongoDB](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-minor-automatic.md#procedure). |
| You run Operator 1.19.0 or 1.19.1 with a sharded cluster and MongoDB 8.0                                                                                           | Point-in-time recovery can fail. See [Considerations](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-operator.md#considerations).                                                                                                                                                                          |
| You re-apply a manifest that omits `crVersion`, or you deploy with Argo CD                                                                                         | A re-applied manifest can roll the Pods unexpectedly, and Argo CD can report drift. See [Why to set `crVersion` explicitly](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-crversion.md#why-to-set-crversion-explicitly).                                                                                  |

To apply a security build for the Operator version you already run, see [Operator security builds](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/security-builds.md).

## How an upgrade works

You decide when to run each stage. Stage 2 does not have to follow stage 1 immediately.

```
%%{init: {"flowchart": {"nodeSpacing": 14, "rankSpacing": 22, "useMaxWidth": false}, "themeVariables": {"fontSize": "12px"}} }%%
flowchart TB
  A["Operator 1.22.0"]
  B["<b>Stage 1</b> <br> upgrade Operator"]
  C["crVersion still 1.22.0 <br> no restart"]
  D["<b>Stage 2</b> <br> raise crVersion <br> and image versions"]
  E["crVersion 1.23.0 <br> Pods roll"]
  A --> B --> C --> D --> E
```

**Stage 1: upgrade the Operator.** You install the new version of the CRD and the Operator Deployment. The Operator runs in its own Pod and is not in the data path, so updating it does not interrupt client connections. Your database Pods are not restarted, because the cluster Custom Resource still declares the old `crVersion` and the old images. The new Operator recognizes that version and keeps managing the cluster with the behavior it already had.

**Stage 2: upgrade the database.** Raise [`crVersion`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-crversion.md) and the image versions in the Custom Resource. You can do this during a maintenance window, in a quieter period, or for one cluster at a time. The change rolls the database Pods. With the default [Smart Update](#update-strategies) strategy, the Operator restarts Pods one at a time and updates the primary last, which reduces connection disruption. Clients can still see a short interruption when the primary restarts.

If you deploy with Argo CD and set `crVersion` explicitly, you run stage 2 by changing `crVersion` and the image versions in Git. See [Keep Argo CD in sync with `crVersion`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-crversion.md#keep-argo-cd-in-sync-with-crversion).

Note

The procedures on the individual upgrade pages patch `crVersion` and the images in one command, which runs both stages back to back. To keep the stages apart, upgrade the CRD and Operator first, then patch `crVersion` and the images later.

### Why the stages can be separated

The CRD supports clusters whose `crVersion` is within the last three minor Operator versions: the current one and the two before it. For example, with Operator 1.23.0 installed, clusters that still declare `crVersion: 1.22.0` or `crVersion: 1.21.0` are supported and keep running normally. A cluster does not have to move the moment you upgrade the Operator.

That window is also the limit. Once your Operator is more than two minor versions ahead of a cluster’s `crVersion`, the cluster has to catch up. Plan stage 2 before your Operator gets more than two minor versions ahead of a cluster’s `crVersion`. See [Considerations](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-operator.md#considerations).

For what `crVersion` does and how the Operator handles different values, see [`crVersion` behavior](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-crversion.md).

### Apply a security build

Apply a security build to patch the Operator version you already run with the fixes for High and Critical Common Vulnerabilities and Exposures (CVE). See [Apply security builds](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/security-builds.md).

## Update strategies

Set `updateStrategy` in the [Custom Resource](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/operator.md) to choose how the Operator or Kubernetes updates your cluster:

| Strategy                             | Who controls the restarts                                                                              | Notes                                                                                                                                                                                                                |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SmartUpdate` (default, recommended) | The Operator                                                                                           | Restarts Pods so the primary is updated last, which reduces connection disruption. Also applies when you change a ConfigMap, rotate passwords, or change resource values, not only during database version upgrades. |
| `RollingUpdate`                      | [Kubernetes](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#update-strategies) | The StatefulSet controller deletes a Pod, updates it, waits until it reports Ready, then moves to the next Pod. The order matches Pod termination order, which may not be optimal for Percona Server for MongoDB.    |
| `OnDelete`                           | You                                                                                                    | You delete each Pod, and the StatefulSet controller recreates it with the updated configuration.                                                                                                                     |

Smart Update restarts secondaries first, then the primary after it steps down. In a sharded cluster it restarts the config server replica set, then the shards, then `mongos`. It waits for running backups and restores to finish before it starts. For what it waits for and its timeouts, see [How Smart Update works](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/architecture-reconciliation.md#how-smart-update-works).

For upgrades that use `RollingUpdate` or `OnDelete`, see [Upgrade manually](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-manually.md).

Each time the Operator updates a StatefulSet Pod template, Kubernetes stores a revision in the StatefulSet history. Set [`spec.revisionHistoryLimit`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/operator.md#revisionhistorylimit) to control how many revisions are kept: lower to reduce stale revisions in the namespace, higher to keep more rollback points. When you omit it, Kubernetes keeps 10.

```yaml
spec:
  updateStrategy: SmartUpdate
  revisionHistoryLimit: 10
```

## See also

- [Upgrade the Operator and CRD](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-operator.md)
- [Apply security builds](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/security-builds.md)
- [Upgrade Percona Server for MongoDB](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-db.md)
- [`crVersion` behavior](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-crversion.md)
- [Known limitations](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/limitations.md)
- [`crVersion` option reference](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/operator.md#crversion)
- [Use Docker images from a custom registry](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/custom-registry.md)
- [Custom resource statuses](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/cr-statuses.md#perconaservermongodb-status)
