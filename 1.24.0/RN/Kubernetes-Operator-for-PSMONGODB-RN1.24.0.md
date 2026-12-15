> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/llms.txt).

# Percona Operator for MongoDB 1.24.0 (2026-12-15)

[Get started with the Operator](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/quickstart.md) [Upgrade considerations](#upgrade-considerations)

This release adds Percona Server for MongoDB 8.3, storage resizing and shrinking, faster restores, and high availability for Percona ClusterSync for MongoDB.

## What’s new at a glance

**Database**

- [Percona Server for MongoDB 8.3 is now generally available](#percona-server-for-mongodb-83-is-now-generally-available) - benefit from features of this latest major version

**Scaling**

- [Size database Pods from VPA recommendations](#size-database-pods-from-vpa-recommendations) - CPU and memory follow Vertical Pod Autoscaler recommendations

**Storage**

- [Shrink storage to cut costs after your data shrinks](#shrink-storage-to-cut-costs-after-your-data-shrinks) - replace oversized volumes with smaller ones
- [Automatic resizing for `mongos` log and search volumes](#automatic-resizing-for-mongos-log-and-search-volumes) - the same autoscaling settings now cover these volumes

**Backup and restore**

- [Cancel a running backup](#cancel-a-running-backup) - stop a backup from the Backup object
- [Faster physical and PVC snapshot restores](#faster-physical-and-pvc-snapshot-restores) - database Pods stop together so the restore starts sooner
- [Shorter downtime for snapshot restores on sharded clusters (tech preview)](#shorter-downtime-for-snapshot-restores-on-sharded-clusters-tech-preview) - shards and the config server restore at the same time
- [Use temporary AWS credentials for backups](#use-temporary-aws-credentials-for-backups) - pass an AWS session token to Percona Backup for MongoDB
- [Use an Azure Storage connection string for backup credentials](#use-an-azure-storage-connection-string-for-backup-credentials)

**Replication**

- [High availability support for Percona ClusterSync for MongoDB](#high-availability-support-for-percona-clustersync-for-mongodb) - a standby continues replication if the active Pod fails

**Security**

- [A dedicated TLS certificate for backup connections](#a-dedicated-tls-certificate-for-backup-connections) - backup agents present their own client certificate
- [Security builds for the Operator you already run](#security-builds-for-the-operator-you-already-run) - apply High and Critical image fixes without an Operator version upgrade
- [Respect TLS verification for PBM](#respect-tls-verification-for-pbm) - backup connections follow your certificate check setting

**Operations**

- [Less load on the Kubernetes API from cert-manager checks](#less-load-on-the-kubernetes-api-from-cert-manager-checks) - cert-manager is checked only when certificates are created
- [Tune how often the Operator checks backups and restores](#tune-how-often-the-operator-checks-backups-and-restores) - separate intervals for in-progress backups and restores
- [See which containers are still changing during an image upgrade](#see-which-containers-are-still-changing-during-an-image-upgrade) - cluster status names the containers that still differ from the new image
- [Telemetry now reports the features and platforms you use](#telemetry-now-reports-the-features-and-platforms-you-use) - anonymous reports include the Kubernetes provider and enabled features

**Platforms**

- [Install and upgrade from Rancher Apps](#install-and-upgrade-from-rancher-apps) - install the Operator from the Rancher UI

## Upgrade considerations

Read this section before you set `crVersion` to 1.24.0.

### Create the Percona Backup for MongoDB client certificate

Starting with version 1.24.0, the Operator and the backup agents connect to the database with their own client certificate. If you put your own TLS certificates in `secrets.ssl` and backups are enabled, create that Secret before you set `crVersion` to 1.24.0. Otherwise the cluster goes to the `error` state. The Pods keep running, but the Operator does not apply other changes until the Secret exists.

If the Operator or cert-manager manages your certificates, you do not create this Secret yourself. In both cases, the database Pods restart once after you set `crVersion` to 1.24.0.

See [Generate TLS certificates manually](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/tls-manual.md#the-cluster-stops-reconciling-after-you-provide-your-own-certificates) for the steps, and [A dedicated TLS certificate for backup connections](#a-dedicated-tls-certificate-for-backup-connections) for what changed.

### Reset a Percona ClusterSync for MongoDB 0.9.0 sync

Operator 1.24.0 uses Percona ClusterSync for MongoDB 1.1.1. Version 1.x cannot continue a sync that 0.9.0 started, so changing the image is not enough.

Stop ClusterSync, delete its stored state on the target cluster with `pcsm reset`, set the new image, and start a new sync. The new sync runs a full initial clone and replaces the replicated collections on the target. Follow the instruction in the [Upgrade PCSM from 0.9.0 to 1.1.1](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/clustersync-upgrade.md) guide.

### Use of default PBM priorities for backups

The Operator stops setting backup priorities, and Percona Backup for MongoDB uses its default order. In a cross-site deployment, check where backups run afterwards. See [Backups with cross-site replication](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/replication-backups.md).

### Return liveness probe timing to the defaults

The database Pods get a startup probe. If you raised `livenessProbe.failureThreshold` or `livenessProbe.initialDelaySeconds` so that slow-starting members are not restarted, return those values to the defaults.

### Vault authentication with a dedicated service account for system user management

Starting with version 1.24.0, the Operator logs in to Vault with a service account that you create in the cluster namespace. This applies if you manage system users with Vault and use [Kubernetes service account authentication](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/system-users-vault-setup.md#kubernetes-service-account-authentication), which means `spec.vault.syncUsers.tokenSecret` isn’t set. Clusters that use `tokenSecret` aren’t affected.

To keep password sync working during the upgrade, prepare Vault and your clusters before you upgrade the Operator:

1. Apply the CRDs and RBAC of version `1.24.0`. The new RBAC allows the Operator to request tokens for service accounts. If you manage the Operator RBAC yourself, allow `create` on the `serviceaccounts/token` resource.

1. Create a service account in each cluster namespace:

   ```bash
   kubectl create serviceaccount vault-sync -n <cluster-namespace>
   ```

1. Update the Vault role so that both the current and the new Operator can log in. Add the new service account to the role, keep the Operator service account, and clear the audience. `vault write` replaces the whole role, so check its current settings with `vault read auth/kubernetes/role/operator` and keep them. For example:

```bash
 vault write auth/kubernetes/role/operator \
   bound_service_account_names=percona-server-mongodb-operator,vault-sync \
   bound_service_account_namespaces=<cluster-namespace> \
   policies=operator \
   audience="" \
   ttl=1h
```

1. Set `spec.vault.syncUsers.serviceAccountName` to the service account from step 2 in the Custom Resource of each cluster. The current Operator ignores this option and keeps syncing passwords.
1. Upgrade the Operator. It now logs in to Vault with the new service account.
1. Check that the Operator log shows no Vault login errors and that a password you change in Vault reaches the cluster.
1. When all clusters that use this Vault role run with the new Operator, remove the Operator service account from the role and set `audience` to `vault`. See step 4 of [Kubernetes Service Account authentication](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/system-users-vault-setup.md#kubernetes-service-account-authentication).
1. Set `crVersion` to 1.24.0 last. This restarts the database Pods. Starting with this `crVersion`, the Operator stops reconciling the cluster if `serviceAccountName` isn’t set or the service account doesn’t exist.

## Release Highlights

### Percona Server for MongoDB 8.3 is now generally available

Percona Server for MongoDB 8.3 is generally available in the Operator, alongside 7.0 and 8.0. Certified images for 8.3 are included in [Percona certified images](#percona-certified-images).

New clusters are deployed with 8.3 by default.

### Size database Pods from VPA recommendations

CPU and memory set at deploy time drift away from real usage. Too much wastes capacity, and too little gets the container killed for memory.

The Operator can now size CPU and memory for database Pods from recommendations made by the [Kubernetes Vertical Pod Autoscaler (VPA)](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler) . Review the recommendations in the cluster status first, then let the Operator apply them. Changes stay within the minimum and maximum you set, and they wait out a stabilization window.

Pods restart one at a time, with the primary last. A resources change can also be applied in place, without a restart, when in-place resize is on. See [What happens when you change a field](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/architecture-reconciliation.md#what-happens-when-i-change-a-field). The Custom Resource spec does not change, so a GitOps tool does not see a spec edit.

The feature is off by default. Learn how it works in [Vertical scaling](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/scaling-vertical.md), then [Configure vertical autoscaling](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/scaling-vpa.md).

### Shrink storage to cut costs after your data shrinks

Storage could only grow: after a temporary spike, a large data cleanup or an over-generous initial size, your cluster kept paying for volumes it no longer needed. Kubernetes can’t reduce a PersistentVolumeClaim in place, so the only way down was to rebuild the cluster or replace each volume by hand.

Now the Operator shrinks storage for you. Set `storageScaling.enableVolumeShrink: true` and lower the storage size in the Custom Resource. The Operator replaces the volume of one member at a time, secondaries first and the primary last. It lets MongoDB copy the data through an initial sync, so the replica set stays available. Before it starts, the Operator checks that the cluster is healthy, that no backup or restore is running, and that the data fits into the new size with headroom. Monitor the shrinking progress in the Custom Resource status.

Shrinking is turned off by default and works for replica sets, config servers, non-voting and hidden members, and mongos log volumes. See [Shrink storage](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/scaling-storage-resize.md#shrink-storage).

### Automatic resizing for `mongos` log and search volumes

Automatic storage resizing now covers `mongos` log volumes and search volumes, in addition to database volumes. The Operator uses the same `storageScaling.autoscaling` settings for all of them: `triggerThresholdPercent`, `growthStep`, and `maxSize`.

You can also set a search volume size yourself. `search.storage` sets the default for every replica set. `replsets.search.storage` sets the size for one replica set or shard. When the Operator grows a search volume, it saves the new size for that replica set only.

For a cluster that already has automatic resizing on, the new volumes start at different times:

- Search volumes start right after you upgrade the Operator to 1.24.0.
- `mongos` log volumes start when you set `crVersion` to 1.24.0.

A volume that is already above the threshold grows as soon as resizing starts for it. Review the autoscaling settings before you upgrade if you want to keep the current sizes. If you use search, keep `triggerThresholdPercent` below 90. Search becomes read-only at about 90% disk usage.

See [Volumes and their size](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/scaling-storage-resize.md#volumes-and-their-size).

### Cancel a running backup

A large backup can run for hours. You can now stop it from the Backup object instead of waiting for it to finish or running Percona Backup for MongoDB commands inside a Pod.

Add this annotation to an on-demand or scheduled backup:

```yaml
metadata:
  annotations:
    percona.com/cancel-backup: "true"
```

The Operator stops the backup and moves the status from `canceling` to `canceled`. It releases the backup lock, so the next scheduled backup can run. For a PVC snapshot backup, it deletes the volume snapshots it created. A canceled backup cannot be restored.

See [Cancel a running backup](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/backups-cancel.md).

### Faster physical and PVC snapshot restores

The Operator no longer shuts down database Pods one at a time before a physical or PVC snapshot restore. It stops `mongos` and arbiter Pods first, then deletes the replica set and config server Pods together, so the restore starts sooner.

See [Downtime to expect](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/backups-restore.md#downtime-to-expect) to plan your restore window.

### Shorter downtime for snapshot restores on sharded clusters (tech preview)

Starting with version 1.24.0, a PVC snapshot restore recreates volumes for every shard and the config server replica set at the same time. The restore lasts as long as the slowest replica set.

Inside one replica set, volumes are still recreated one at a time, because those members share one snapshot. Data-bearing members go first, then non-voting and hidden members if you use them. The `ReplsetPVCsRestoredFromSnapshot` condition becomes `True` when every replica set is finished.

PVC snapshot backups remain a tech preview.

Read the restore sequence in [How backup and restore work](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/backups.md#from-pvc-snapshot-external-backup). Track progress in [PVC snapshot restore conditions](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/cr-statuses.md#pvc-snapshot-restore-conditions).

### Use temporary AWS credentials for backups

Backups and restores on Amazon S3 and S3-compatible storage can use temporary credentials from AWS Security Token Service (STS). Add the session token to the storage Secret as `AWS_SESSION_TOKEN`, next to `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. The Operator passes all three to Percona Backup for MongoDB and picks up a new token when the Secret changes.

On Amazon EKS, IAM roles for service accounts (IRSA) remain the option where AWS refreshes the credentials for you.

See [Use temporary credentials](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/backups-storage-s3.md#use-temporary-credentials).

### Use an Azure Storage connection string for backup credentials

You can give Azure Blob storage credentials as one connection string. Add `AZURE_STORAGE_CONNECTION_STRING` to the Secret that your Azure storage already uses. The Operator takes the account name and key from that string. Secrets that already use `AZURE_STORAGE_ACCOUNT_NAME` and `AZURE_STORAGE_ACCOUNT_KEY` keep working, and the Custom Resource stays the same.

See [How the Operator reads the credentials](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/backups-storage-azure.md#how-the-operator-reads-the-credentials).

### High availability support for Percona ClusterSync for MongoDB

A long migration or a continuous replica no longer depends on a single Percona ClusterSync for MongoDB (PCSM) Pod. Set `spec.size` to two or more in the `PerconaServerMongoDBClusterSync` Custom Resource. One instance replicates, and the others wait as standbys. If the active instance fails, a standby takes over and continues from the last checkpoint.

The Operator sends replication commands to the active instance, records a `PCSMFailover` event when another instance takes over, and creates a PodDisruptionBudget so a node drain cannot stop every PCSM Pod at once. High availability applies **after** the initial data clone. If failover interrupts the clone, follow step 3 of [the initial copy recovery procedure](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/migration-pcsm.md#the-initial-copy-stops-progressing) to start a new full copy.

See [High availability](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/clustersync.md#high-availability).

### A dedicated TLS certificate for backup connections

The Operator and the backup agents now connect with their own TLS client certificate instead of the server certificate. MongoDB no longer logs a warning that a client connected with the server certificate.

The certificate is client-only and is signed by the same certificate authority as the other cluster certificates. The Operator stores it in the `<cluster-name>-pbm` Secret. Set `secrets.sslPBM` when you generate TLS material yourself. If the Operator or cert-manager manages your certificates, the Operator creates and mounts this certificate. Cert-manager renews it automatically; Operator-generated certificates require manual renewal. If you bring your own certificates, create it before you upgrade. See [Upgrade considerations](#upgrade-considerations).

See [Transport Layer Security (TLS)](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/TLS.md).

### Security builds for the Operator you already run

A security build is a new Operator image that fixes a High or Critical vulnerability in a release you already run. You apply it without moving to the next Operator version. Only the Operator image changes. Database components stay on the versions from the original release.

Each release has these tags:

- `1.24.0` is the original release. Use it for a standard deployment.
- `1.24.0-1` is the same image with a numbered tag. Use it when you need a fixed digest.
- `1.24.0-2`, `1.24.0-3`, and later numbers are security builds. Each numbered tag stays on its own image. The first security build is `1.24.0-2`.
- `1.24.0-latest` is the newest image for this release. The tag moves.

Patch the Operator Deployment to the tag you chose. The change does not restart your database Pods. An install from the OpenShift Certified Operator or Operator Lifecycle Manager (OLM) keeps the catalog image. Those bundles do not include security builds yet.

See [Operator security builds](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/security-builds.md).

### Respect TLS verification for PBM

Previously, the Operator always skipped certificate checks for backup-agent connection even when `tls.allowInvalidCertificates` was `false`. Now the behavior is improved and with the current setting, the Operator verifies the MongoDB certificate on its own connections.

See [Transport Layer Security (TLS)](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/TLS.md) and [`tls.allowInvalidCertificates`](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/operator.md#tlsallowinvalidcertificates).

### Less load on the Kubernetes API from cert-manager checks

The Operator now checks whether cert-manager is installed only when it needs to create certificates. That is, when a cluster’s TLS Secrets do not exist yet. When the Secrets exist, it reads their labels to learn whether cert-manager manages them. Installing cert-manager in the Kubernetes cluster no longer moves existing clusters that already have Operator-generated certificates over to cert-manager.

If a TLS Secret goes missing, the Operator checks for cert-manager again and gets the certificate reissued, as before.

### Tune how often the Operator checks backups and restores

The Operator rechecks every backup and restore that is in progress every five seconds. Set `BACKUP_RECONCILE_INTERVAL` and `RESTORE_RECONCILE_INTERVAL` on the Operator Deployment to use a different interval for each. `RECONCILE_INTERVAL` still controls how often the Operator checks the cluster.

A longer backup interval sends fewer API requests, and the backup status updates later. A restore also moves to its next step only on a recheck, so a long interval makes the restore take longer. Both values default to `5s`, which is the minimum.

See [`BACKUP_RECONCILE_INTERVAL`](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/env-vars-operator.md#backup_reconcile_interval) and [`RESTORE_RECONCILE_INTERVAL`](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/env-vars-operator.md#restore_reconcile_interval).

### See which containers are still changing during an image upgrade

While Pods move to a new image, the cluster status sets `ImageUpgradeInProgress` and names the containers that are still changing, including init containers. The condition stays until every container matches the new image and the cluster is `ready`. The Operator then removes it.

See [Conditions](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/cr-statuses.md#conditions).

### Telemetry now reports the features and platforms you use

Starting with version 1.24.0, telemetry includes the Kubernetes provider and the features a cluster uses. That covers vector search, Percona ClusterSync for MongoDB, data-at-rest encryption, replica set members such as an arbiter or non-voting members, the Transport Layer Security (TLS) mode, the `mongos` count, the backup storage, and the scheduled backup type.

The Operator does not collect anything that identifies your system. Telemetry stays on by default. You can turn it off when you install the Operator.

See [Platform and provider](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/telemetry.md#platform-and-provider) and [Features in use](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/telemetry.md#features-in-use).

### Install and upgrade from Rancher Apps

If you manage Kubernetes clusters with Rancher Manager, you can install Percona Operator for MongoDB from the Rancher UI. The Operator and the database cluster charts are certified Rancher partner charts. Find them in **Apps > Charts** under the **Partners** repository, and install them without the Helm CLI.

See our [documentation](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/rancher.md) for step-by-step instructions.

## Deprecation, rename and removal

- Percona Monitoring and Management (PMM) 2 is no longer supported. Move monitoring to [PMM 3](https://docs.percona.com/percona-monitoring-and-management/3/) .
- Percona Server for MongoDB 6.0 is no longer supported. Move those clusters to 7.0, 8.0, or 8.3 before you upgrade the Operator.
- Accepting invalid TLS certificates in MongoDB remains the default and is deprecated. Starting with version 1.27.0, the Operator will no longer accept invalid certificates unless you allow them explicitly by setting the `spec.tls.allowInvalidCertificates: true` in your Custom Resource.

To prepare for the new default instead, make sure your certificates are signed by a trusted certificate authority and include the hostnames that clients and cluster members use. Then set `spec.tls.allowInvalidCertificates: false`.

## CRD changes

These are the Custom Resource changes since Operator 1.23.1.

### PerconaServerMongoDB

New fields:

- `spec.vpa` reads recommendations from a VerticalPodAutoscaler object that you create. `enabled` defaults to `false`. `updateMode` is `Off` or `Auto` and defaults to `Off`. `controlledValues` is `RequestsOnly` or `RequestsAndLimits` and defaults to `RequestsOnly`. `stabilizationWindow` defaults to `5m`. See [Size database Pods from VPA recommendations](#size-database-pods-from-vpa-recommendations).
- `spec.replsets.vpa`, `spec.replsets.nonvoting.vpa`, `spec.replsets.hidden.vpa`, `spec.sharding.mongos.vpa`, and `spec.sharding.configsvrReplSet.vpa` override the cluster bounds for one component.
- `status.vpaStatus` records the recommendation the Operator is using. The `VPAReady` condition is `False` when `spec.vpa.enabled` is `true` and the VerticalPodAutoscaler CRD is not installed.
- `startupProbe` is added to `replsets`, `replsets.nonvoting`, `replsets.hidden`, and `sharding.configsvrReplSet`. When `crVersion` is 1.24.0 or newer and you omit the probe, the Operator uses a failure threshold of 8640 and a period of 10 seconds, which is 24 hours.
- `journalStorage` and `logStorage` are added to `replsets`, `replsets.nonvoting`, `replsets.hidden`, and `sharding.configsvrReplSet`.
- `storageScaling.enableVolumeShrink` turns on volume shrinking. When you omit `storageScaling.shrinkOpts.maxDiskUsagePercent`, the Operator rejects a shrink that would fill more than 80% of the target size. `status.pvcShrink` reports the progress. See [Shrink storage](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/scaling-storage-resize.md#shrink-storage).
- `secrets.sslPBM` names the backup client certificate Secret. When you omit it, the Operator uses `<cluster-name>-pbm`. See [`secrets.sslPBM`](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/operator.md#secretssslpbm).
- `ImageUpgradeInProgress` is a new cluster condition. It stays until every container matches the new image and the cluster is `ready`. See [Conditions](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/cr-statuses.md#conditions).

Validation changes:

- `spec.vpa.minAllowed` must not be greater than `spec.vpa.maxAllowed` for CPU or memory. The same check applies to each component `vpa`.
- `journalStorage` and `logStorage` require `crVersion` 1.24.0 or newer, and each claim must set `persistentVolumeClaim.resources.requests.storage`. `journalStorage` requires a PersistentVolumeClaim for the data volume and is rejected with the inMemory engine. `logStorage` requires the log collector.
- `storageScaling.shrinkOpts.maxDiskUsagePercent` must be from 1 to 99.
- `backup.storages` accepts at most 64 storages. `backup.storages.<name>.s3.endpointUrl` accepts at most 2048 characters. An S3 endpoint that contains `storage.googleapis.com` is rejected. Use `type: gcs` instead.

### PerconaServerMongoDBBackup

- `status.state` adds `canceling` and `canceled`. See [Cancel a backup](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/backups-cancel.md).
- `status.waitingReason` is `ConcurrentJob`, `ClusterSync`, or `BackupLease` while the backup is waiting.
- `status.snapshots.journalSnapshotName` names the journal volume snapshot when the member has `journalStorage`.

### PerconaServerMongoDBRestore

- `status.waitingReason` reports why a restore is waiting: `BackupLease`, `ClusterSync`, `PBMAgent`, `PBMResync`, `PITR`, `Preparation`, `RestoreLock`, `StatefulSets`, or `MongosPods`.
- `status.conditions` adds `ClusterSyncActive`.

Validation changes:

- A restore whose `backupSource.s3.endpointUrl` contains `storage.googleapis.com` is rejected. Use `backupSource.gcs` instead.

### PerconaServerMongoDBClusterSync

- `spec.size` is the number of ClusterSync instances and defaults to one. A value of two or more runs an active and standby group. See [High availability](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/clustersync.md#high-availability).
- `spec.podDisruptionBudget` applies only when `spec.size` is greater than one. The Operator then uses `maxUnavailable: 1` unless you set the budget.
- `status.size`, `status.readyReplicas`, `status.activeInstance`, and `status.initialSync` report the group. `kubectl get psmdb-clustersync` adds Ready and Active columns. See [PerconaServerMongoDBClusterSync status](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/cr-statuses.md#perconaservermongodbclustersync-status).

Validation changes:

- `spec.size` has a minimum of one.

## Changelog

### New Features

- [K8SPSMDB-1675](https://perconadev.atlassian.net/browse/K8SPSMDB-1675) - Added vertical scaling from Kubernetes Vertical Pod Autoscaler recommendations so database Pods can track real CPU and memory use. You can review the recommendations in the cluster status first or let the Operator apply them within your limits and a stabilization window.
- [K8SPSMDB-1696](https://perconadev.atlassian.net/browse/K8SPSMDB-1696) - Added automatic storage resizing for the `mongot` search volume so vector search data can grow without a manual volume change. The Operator extends storage autoscaling to that volume.
- [K8SPSMDB-1699](https://perconadev.atlassian.net/browse/K8SPSMDB-1699) - The PMM Client sidecar now starts when the Pod root filesystem is read-only. The agent writes its config on a writable temporary volume instead of a path on the root filesystem. (Thank you Rupak Veerla for contributing this feature)
- [K8SPSMDB-1771](https://perconadev.atlassian.net/browse/K8SPSMDB-1771) - Added Percona Server for MongoDB 8.3 as a supported database version, and new clusters use it by default.
- [K8SPSMDB-1808](https://perconadev.atlassian.net/browse/K8SPSMDB-1808) - Added separate reconciliation intervals for backups and restores so clusters with many backup objects generate fewer Kubernetes API requests. (Thank you Daniel Wright for reporting this issue)
- [K8SPSMDB-1823](https://perconadev.atlassian.net/browse/K8SPSMDB-1823) - Added volume shrinking so you can reduce storage after data is deleted or an initial size turns out larger than you need.
- [K8SPSMDB-1841](https://perconadev.atlassian.net/browse/K8SPSMDB-1841) - Added security builds so you can pick up High and Critical fixes for the Operator image without moving to the next Operator version. Numbered tags such as `1.24.0-2` stay on one image, and `1.24.0-latest` points at the newest image for this release.

### Improvements

- [K8SPSMDB-1321](https://perconadev.atlassian.net/browse/K8SPSMDB-1321) - Added a condition that shows when a cluster upgrade is in progress, in the same way resizing and restore already signal their work. You can use it to tell an image rollout from a cluster that is already on the new version.
- [K8SPSMDB-1392](https://perconadev.atlassian.net/browse/K8SPSMDB-1392) - Added dedicated volumes for MongoDB logs and the journal so that data no longer shares one volume with those files. Logs and the journal can grow and be sized separately from the database volume. (Thank you @cccfs for reporting this issue)
- [K8SPSMDB-1495](https://perconadev.atlassian.net/browse/K8SPSMDB-1495) - The Operator now checks for cert-manager only when it needs to create certificates, instead of on every reconcile. Existing TLS Secrets are left as they are, so installing cert-manager no longer moves clusters that already have Operator-generated certificates. (Thank you @george2asenov for reporting this issue)
- [K8SPSMDB-1589](https://perconadev.atlassian.net/browse/K8SPSMDB-1589) - Removed support for PMM 2 as it reached end of life. Move monitoring to PMM 3 before you use this Operator release.
- [K8SPSMDB-1629](https://perconadev.atlassian.net/browse/K8SPSMDB-1629) - Physical restore logs no longer fill with expected exceptions that look like a failed restore. The Operator keeps the restore state in the log and leaves out those traces.
- [K8SPSMDB-1642](https://perconadev.atlassian.net/browse/K8SPSMDB-1642) - Added an ability to cancel a running backup from the Backup object. The Operator stops the backup, sets the status to canceled, and releases the backup lock.
- [K8SPSMDB-1657](https://perconadev.atlassian.net/browse/K8SPSMDB-1657) - Snapshot restores of a sharded cluster now recreate volumes for every shard and the config server replica set at the same time. Restore time follows the slowest replica set instead of the sum of every shard.
- [K8SPSMDB-1658](https://perconadev.atlassian.net/browse/K8SPSMDB-1658) - Improved the flow for physical and PVC snapshot restores to start sooner. The Operator stops mongos and arbiter Pods first, then deletes the replica set and config server Pods together instead of shutting members down one at a time.
- [K8SPSMDB-1677](https://perconadev.atlassian.net/browse/K8SPSMDB-1677) - The Operator now retries short-lived MongoDB connection failures instead of aborting the reconcile on the first timeout or dropped connection. Authentication and other definitive errors still fail immediately. (Thank you @mve720 for reporting this issue)
- [K8SPSMDB-1769](https://perconadev.atlassian.net/browse/K8SPSMDB-1769) - Removed support for Percona Server for MongoDB 6.0 because that version has reached end of life.
- [K8SPSMDB-1772](https://perconadev.atlassian.net/browse/K8SPSMDB-1772) - The Operator now waits until a multi-cluster ServiceImport hostname resolves before it continues. DNS for an imported service can lag behind registration, and proceeding early left the member unreachable. (Thank you Ravi Singal for contributing the fix)
- [K8SPSMDB-1780](https://perconadev.atlassian.net/browse/K8SPSMDB-1780) - Telemetry now includes the Kubernetes platform a cluster runs on. The report stays anonymous and is there so Percona can see which platforms are in use.
- [K8SPSMDB-1793](https://perconadev.atlassian.net/browse/K8SPSMDB-1793) - Telemetry now includes features a cluster actually uses. The Operator does not send anything that identifies the system.
- [K8SPSMDB-1798](https://perconadev.atlassian.net/browse/K8SPSMDB-1798) - Cleanup no longer fails when an object disappears between a cached read and the delete call. The Operator treats that not-found result as already deleted and continues the reconcile. (Thank you Chao Huang for reporting this issue)
- [K8SPSMDB-1810](https://perconadev.atlassian.net/browse/K8SPSMDB-1810) - Backups can now use temporary AWS credentials, including a session token from AWS Security Token Service. The Operator passes `AWS_SESSION_TOKEN` to Percona Backup for MongoDB with the access key and secret, for Amazon S3 and S3-compatible storage. (Thank you @AidieW for contributing the fix)
- [K8SPSMDB-1811](https://perconadev.atlassian.net/browse/K8SPSMDB-1811) - The Operator Helm chart now accepts `hostAliases` on the Operator Deployment. Use them when cluster DNS does not resolve a private S3-compatible endpoint, so backup deletion is not stuck on that name. (Thank you @jmbravo for reporting this issue)
- [K8SPSMDB-1814](https://perconadev.atlassian.net/browse/K8SPSMDB-1814) - Added high-availability for Percona ClusterSync for MongoDB so a Pod failure does not stop a long migration or a continuous replica. Set `spec.size` to 2 or more, and a standby continues from the last checkpoint when the active instance fails.
- [K8SPSMDB-1816](https://perconadev.atlassian.net/browse/K8SPSMDB-1816) - Labels and annotations from `volumeSpec.persistentVolumeClaim` are now copied onto the mongod PersistentVolumeClaims. Platform policies that select volumes by label or annotation can match those claims. (Thank you @AidieW for contributing the fix)
- [K8SPSMDB-1830](https://perconadev.atlassian.net/browse/K8SPSMDB-1830) - Azure Blob backup credentials can now be a single `AZURE_STORAGE_CONNECTION_STRING` in the storage Secret. Secrets that already split the account name and key keep working, and the Custom Resource stays the same. (Thank you Ben Wells for reporting this issue and contributing the fix)
- [K8SPSMDB-1833](https://perconadev.atlassian.net/browse/K8SPSMDB-1833) - Automatic storage resizing now covers `mongos` log volumes, not only a manual size change in the Custom Resource. The Operator grows those volumes with the same autoscaling settings as the database volumes.
- [K8SPSMDB-1866](https://perconadev.atlassian.net/browse/K8SPSMDB-1866) - The Operator no longer raises repeated ClusterSync-active events while a backup or restore is waiting. One waiting operation no longer looks like a stream of failovers. (Thank you @AidieW for contributing the fix)
- [K8SPSMDB-1873](https://perconadev.atlassian.net/browse/K8SPSMDB-1873) - Upgraded Percona Backup for MongoDB to version 2.17.1 so Operator-managed backups include the fixes in that release. No Custom Resource change is required to pick up the new backup tool version.
- [K8SPSMDB-1882](https://perconadev.atlassian.net/browse/K8SPSMDB-1882) - Added TLS support for Percona ClusterSync for MongoDB so replication connections can use certificates. PCSM traffic can now be encrypted the same way as other client connections to the database.
- [K8SPSMDB-1945](https://perconadev.atlassian.net/browse/K8SPSMDB-1945) - When `mongod` fails its version check at container start, the Pod log now includes the `mongod` output instead of exiting with an empty log. That output shows why the process refused to start, including a kernel check failure. (Thank you KaivalyaMDabhadkar for reporting this issue and contributing the fix)

### Bug Fixes

- [K8SPSMDB-1232](https://perconadev.atlassian.net/browse/K8SPSMDB-1232) - Fixed backups that stayed in the deleting state after they had already failed. Finalizer cleanup now runs even when an earlier step returned an error, so you can delete the Backup object.
- [K8SPSMDB-1450](https://perconadev.atlassian.net/browse/K8SPSMDB-1450) - Fixed expose annotations that were also applied to the headless ClusterIP Service. Those annotations now stay on the exposed member Services.
- [K8SPSMDB-1475](https://perconadev.atlassian.net/browse/K8SPSMDB-1475) - Fixed database setup that failed when the admin user contained a literal double quote. Cluster bootstrap now completes instead of stopping while that user is created. (Thank you Richard Thrippleton for reporting this issue)
- [K8SPSMDB-1619](https://perconadev.atlassian.net/browse/K8SPSMDB-1619) - Fixed a backup lock leak where a failed lease left the Kubernetes Lease and the backup lock in place. Later scheduled backups no longer stay in Waiting until you delete those objects by hand.
- [K8SPSMDB-1655](https://perconadev.atlassian.net/browse/K8SPSMDB-1655) - Fixed TLS certificates that were not updated when you enabled split horizon on a cluster that was already running. The Operator now adds the split horizon DNS names to certificates it generates and to certificates issued by cert-manager. (Thank you Sergey Pronin for reporting this issue)
- [K8SPSMDB-1673](https://perconadev.atlassian.net/browse/K8SPSMDB-1673) - Aligned Operator health probes in the Helm chart with the probes in `deploy/operator.yaml`. Both installs now use the same health endpoints, so a Helm install no longer checks a different port and path than the manifest install. (Thank you @yeruchomWhale for reporting this issue)
- [K8SPSMDB-1691](https://perconadev.atlassian.net/browse/K8SPSMDB-1691) - The Operator and the backup agents now connect with their own TLS client certificate instead of the server certificate. MongoDB no longer logs a warning that a client connected with the server certificate, which cuts log volume.
- [K8SPSMDB-1702](https://perconadev.atlassian.net/browse/K8SPSMDB-1702) - Backup connections now follow `tls.allowInvalidCertificates` instead of always skipping certificate checks. When that option is false, the Operator verifies the MongoDB certificate on the backup connection. (Thank you Neoruqi for reporting this issue)
- [K8SPSMDB-1764](https://perconadev.atlassian.net/browse/K8SPSMDB-1764) - Fixed repeated ProtocolError lines in the `mongod` log from the readiness probe. The probe still succeeds, and it no longer writes that message every few seconds. (Thank you @jmbravo for reporting this issue)
- [K8SPSMDB-1784](https://perconadev.atlassian.net/browse/K8SPSMDB-1784) - Fixed log rotation that never ran when `mongod` required TLS. The logrotate `prerotate` hook now connects with TLS, so `mongod` rotates its own log instead of leaving one file to grow for the life of the Pod. (Thank you Roger Reed for reporting this issue)
- [K8SPSMDB-1789](https://perconadev.atlassian.net/browse/K8SPSMDB-1789) - Fixed constant Pod restarts caused by a cert-manager change that dropped a trailing newline in the CA certificate. The Operator now treats those certificates as the same CA and does not roll the cluster for the formatting change. (Thank you @kalle (jag) for reporting this issue)
- [K8SPSMDB-1791](https://perconadev.atlassian.net/browse/K8SPSMDB-1791) - Fixed TLS certificates that omitted per-Pod `mongos` hostnames when `sharding.mongos.expose.servicePerPod` is true. Clients that connect to those Service hostnames with `requireTLS` no longer fail the hostname check.
- [K8SPSMDB-1792](https://perconadev.atlassian.net/browse/K8SPSMDB-1792) - Fixed a CA renewal that stalled with part of the cluster on the old CA and part on the new one. The first restarted `mongos` can reach members that have not restarted yet, so the rollout finishes. (Thank you Furkan Pehlivan for reporting this issue)
- [K8SPSMDB-1794](https://perconadev.atlassian.net/browse/K8SPSMDB-1794) - Fixed Percona ClusterSync target connection failures caused by a missing slash in the generated MongoDB URI. The Operator now writes a valid `target-uri` so Percona ClusterSync for MongoDB can connect to the target cluster. (Thank you Johannes Reppin for reporting this issue)
- [K8SPSMDB-1797](https://perconadev.atlassian.net/browse/K8SPSMDB-1797) - Fixed scheduled backups that were skipped when the Operator restarted at the scheduled time. When the leader starts again, the Operator creates one catch-up backup if that task already has an older backup, and it skips the catch-up on a new cluster or while a backup is running. (Thank you Andrey Maltsev for reporting this issue and contributing the fix)
- [K8SPSMDB-1812](https://perconadev.atlassian.net/browse/K8SPSMDB-1812) - Fixed storage autoscaling that skipped hidden replica set members. The usage check looked only for a container named `mongod`, so `mongod-hidden` volumes were never measured or resized.
- [K8SPSMDB-1817](https://perconadev.atlassian.net/browse/K8SPSMDB-1817) - Fixed a deadlock where Smart Update stayed blocked while Percona ClusterSync for MongoDB (PCSM) held the cluster lease and scheduled backups sat in Waiting. Smart Update no longer waits forever on backups that are parked because PCSM is replicating. (Thank you Esat Akyol for reporting this issue and contributing the fix)
- [K8SPSMDB-1851](https://perconadev.atlassian.net/browse/K8SPSMDB-1851) - Fixed the liveness probe restarting `mongod` while a member was still applying the oplog. A restart does not help that recovery, so the probe no longer treats a long oplog apply as a failed health check.
- [K8SPSMDB-1860](https://perconadev.atlassian.net/browse/K8SPSMDB-1860) - Fixed sharded upgrades that failed when a status update hit a conflict because the Custom Resource changed mid-write. The Operator retries that update, so the version status is saved instead of aborting the upgrade.
- [K8SPSMDB-1864](https://perconadev.atlassian.net/browse/K8SPSMDB-1864) - Fixed incremental backups that failed when they ran on a different member than their base backup. The Operator no longer sets backup priorities, so Percona Backup for MongoDB keeps each increment on the member that made the base backup.
- [K8SPSMDB-1867](https://perconadev.atlassian.net/browse/K8SPSMDB-1867) - Fixed a replica set size check that rejected the member which brought the set to the MongoDB maximum. A replica set can now reach that maximum instead of stopping one member short. (Thank you @Autokctrl for contributing the fix)
- [K8SPSMDB-1868](https://perconadev.atlassian.net/browse/K8SPSMDB-1868) - Fixed the liveness probe failing on a replica set that has not received its configuration yet. Wrapped initialization errors now follow the same path as a member that is still starting, so Kubernetes does not restart the container for that state. (Thank you @Autokctrl for reporting this issue)
- [K8SPSMDB-1872](https://perconadev.atlassian.net/browse/K8SPSMDB-1872) - Fixed a replica set voting change that got stuck after a reconfiguration failed. The Operator no longer combines adding and removing voters in the next attempt, which MongoDB rejects and which left the member configuration unchanged.
- [K8SPSMDB-1878](https://perconadev.atlassian.net/browse/K8SPSMDB-1878) - Fixed a backup that was sent to Percona Backup for MongoDB twice when the Operator read a stale backup lock. The backup keeps its lock and is not started again while the first command is already running.
- [K8SPSMDB-1884](https://perconadev.atlassian.net/browse/K8SPSMDB-1884) - Fixed volume snapshot restores of a sharded cluster whose config server uses a custom replica set name. The restore finds the config server snapshots and finishes that recovery instead of failing or leaving the config server Pods crashed.
- [K8SPSMDB-1887](https://perconadev.atlassian.net/browse/K8SPSMDB-1887) - Fixed conversion from a replica set to a sharded cluster when the replica set has a hidden member. The conversion no longer leaves the cluster in the stopping state with the other members scaled away.
- [K8SPSMDB-1891](https://perconadev.atlassian.net/browse/K8SPSMDB-1891) - Fixed logrotate so the `prerotate` hook follows the cluster TLS settings and the host name on the member certificate. Rotation also no longer leaves a second uncompressed copy of each rotated log.
- [K8SPSMDB-1898](https://perconadev.atlassian.net/browse/K8SPSMDB-1898) - Fixed init container image names that dropped the registry port and repository when `crVersion` differed from the Operator version and `initImage` was unset. Private registries that include a port in the image reference can pull the init image for the requested Custom Resource version.
- [K8SPSMDB-1913](https://perconadev.atlassian.net/browse/K8SPSMDB-1913) - Fixed physical restores on Azure Kubernetes Service that left the cluster in the initializing state after Percona Backup for MongoDB reported success. The cluster returns to ready after the restore, as it does on the other tested platforms.
- [K8SPSMDB-1919](https://perconadev.atlassian.net/browse/K8SPSMDB-1919) - Stopped logging a missing backup agent as an error while the cluster is still starting. No agent is ready yet at that point, and the Operator retries on the next reconcile.
- [K8SPSMDB-1938](https://perconadev.atlassian.net/browse/K8SPSMDB-1938) - Fixed a deadlock where a restore started during a running backup left both operations stuck. The backup can finish and release its lock, and the restore starts after that backup completes.
- [K8SPSMDB-1942](https://perconadev.atlassian.net/browse/K8SPSMDB-1942) - The Operator image no longer trusts the compromised emSign ECC Root CA and includes the Go fix for CVE-2026-111943.
- [K8SPSMDB-1957](https://perconadev.atlassian.net/browse/K8SPSMDB-1957) - Fixed Percona ClusterSync for MongoDB retrying resume, pause, and finalize forever after the initial data clone failed. The Operator stops those commands and reports that the sync has to be recreated.

### Documentation improvements

- [K8SPSMDB-1467](https://perconadev.atlassian.net/browse/K8SPSMDB-1467) - Documented the status of the cluster, Backup, and Restore objects so you can read what the Operator reports. [Custom resource statuses](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/cr-statuses.md) lists the state values, errors, and conditions for each object.
- [K8SPSMDB-1647](https://perconadev.atlassian.net/browse/K8SPSMDB-1647) - Documented the Operator’s behavior in respect to the `crVersion` value from the Custom Resource. Read [`crVersion` behavior](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/update-crversion.md) to learn more.
- [K8SPSMDB-1804](https://perconadev.atlassian.net/browse/K8SPSMDB-1804) - Added a troubleshooting guide for Pods that stay Pending because they cannot be scheduled. [Troubleshoot Pod scheduling](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/debug-scheduling.md) walks from the symptom to the cause and the change to make, including resource requests, affinity, and taints.
- [K8SPSMDB-1805](https://perconadev.atlassian.net/browse/K8SPSMDB-1805) - Added a troubleshooting guide for out-of-memory restarts so you can tell what an `OOMKilled` container means and what to change. [Troubleshoot out-of-memory errors](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/debug-oom.md) shows how to confirm memory pressure and how to resize requests and limits.
- [K8SPSMDB-1824](https://perconadev.atlassian.net/browse/K8SPSMDB-1824) - Added migration guides so you can move a MongoDB deployment from MongoDB Atlas or an on-premises server to a cluster the Operator runs. [Migrate to the Operator](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/migration.md) compares Percona ClusterSync for MongoDB, cross-site replication, and backup and restore, then links the procedure for the method you choose.
- [K8SPSMDB-1885](https://perconadev.atlassian.net/browse/K8SPSMDB-1885) - Rewrote the architecture documentation so you can see which layer owns a failure or a change. [Design and architecture](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/architecture.md) and [Who owns what](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/architecture-responsibilities.md) separate the Operator, the database, Kubernetes, and the steps you still take.

## Supported software

The Operator was developed and tested with the following software:

- Percona Server for MongoDB 7.0.48-25, 8.0.38-16, and 8.3.17-5
- Percona Backup for MongoDB 2.17.1
- Percona ClusterSync for MongoDB 1.1.1
- Percona Search for MongoDB 1.79.1-4
- PMM3 Client: 3.11.0
- PMM Server: 3.11.0
- cert-manager: 1.21.0
- LogCollector based on fluent-bit: 5.2.1-1

Other options may also work but have not been tested.

## Supported platforms

Percona Operators are designed for compatibility with all [CNCF-certified](https://www.cncf.io/training/certification/software-conformance/) Kubernetes distributions. Our release process includes targeted testing and validation on major cloud provider platforms and OpenShift, as detailed below:

- [Google Kubernetes Engine (GKE)](https://cloud.google.com/kubernetes-engine) 1.34 - 1.36
- [Amazon Elastic Kubernetes Service (EKS)](https://aws.amazon.com) 1.35 - 1.37
- [Azure Kubernetes Service (AKS)](https://azure.microsoft.com/en-us/services/kubernetes-service/) 1.35 - 1.37
- [OpenShift Container Platform](https://www.redhat.com/en/technologies/cloud-computing/openshift) 4.19 - 5.0
- [Rancher](https://www.rancher.com/) with Rancher Kubernetes Engine (RKE2) 1.34 - 1.36
- [Minikube](https://github.com/kubernetes/minikube) 1.39.0 with Kubernetes v1.37.0

For details on how these versions were tested, see [release testing for Operator 1.24.0](https://github.com/percona/percona-server-mongodb-operator/issues/2828).

This list only includes the platforms that the Percona Operators are specifically tested on as part of the release process. Other Kubernetes flavors and versions depend on the backward compatibility offered by Kubernetes itself.

## Percona certified images

Find Percona’s certified Docker images that you can use with the Percona Operator for MongoDB in the following table:

| Image                                                  | Digest                                                           |
| ------------------------------------------------------ | ---------------------------------------------------------------- |
| percona/percona-server-mongodb:8.3.17-5                | 132eddf1ba88bd0c7cbde8b63c4e4ec708812cd98ff0076eb03e5eb0e9ebfdd6 |
| percona/percona-server-mongodb:8.3.17-5 (ARM64)        | c16001b37459e089d8624f7a3f56e3eaf8cf71568c97cc9120b27023f55b8251 |
| percona/percona-server-mongodb:8.0.38-16               | 391fac43ffc332fdea8e08db4f52ba0139b2eee5eaea3e4b3c7ecd902f0b057d |
| percona/percona-server-mongodb:8.0.38-16 (ARM64)       | 7b3c05b83097faf906d979809d42129b0a39f87d035ecda2bee95179b40a005e |
| percona/percona-server-mongodb:7.0.48-25               | 28253f4ddd980ce60985163a69294e9d60f3e6111832baf97ca9ab293d6476a0 |
| percona/percona-server-mongodb:7.0.48-25 (ARM64)       | 5151c2364c97b81c0a1c3907ce1b557f7471aa748878fb0ab3dea03e61f111fe |
| percona/fluentbit:5.2.1-1                              | 9316f709aaf62a6cd41684e707a6b72f206b6b8264aace0c09a153866279810f |
| percona/fluentbit:5.2.1-1 (ARM64)                      | 23a54f92eb1b489bde2b7fd89c0c942f939ebd4c5018316685b765780479964c |
| percona/pmm-client:3.11.0                              | 39c7a93467cfbbd85603c788011acc09efdf18c2208824486f2aff0c00d63fd4 |
| percona/pmm-client:3.11.0 (ARM64)                      | fe1097d4ad6966b31a3bf4c907cb583ca64fb24e25a7a5f32ae22b5382662c8c |
| percona/pmm-server:3.11.0                              | 7acf355d224bd41531e4b2bd5769caf64db9e24ee403d53d8a97f3ccfd5fcef6 |
| percona/pmm-server:3.11.0 (ARM64)                      | 855278c3fc43118628926ad266de69cecaa36cce7a87afff857eb03278ff061b |
| percona/percona-backup-mongodb:2.17.1                  | 3ecfb2b3fc82cd9fb760cc41e245dfe04587a7a31927afe4ee57e1eda3243eec |
| percona/percona-backup-mongodb:2.17.1 (ARM64)          | 9c7ae8407205944535efd275ca52c5c4c2393bbb205f79d7c96bec144eec6176 |
| percona/percona-clustersync-mongodb:1.1.1              | 26e61d850349fd627f9729bf1c45a321dd3cbfe78d718400a1e1fe375c82ca15 |
| percona/percona-clustersync-mongodb:1.1.1 (ARM64)      | f4770df9120752dcc949a1d94822b56b8923e047461d8702a9f38dd4062e8a0c |
| percona/percona-search-mongodb:1.79.1-4                | 48c5759ddd28f1b1dbad1f639985e275cd5df7a71222700606bf20bb9d872a1d |
| percona/percona-search-mongodb:1.79.1-4 (ARM64)        | c44bb449b0ec53222509d3df61cab7c0c24dabe85639388331427e8c7ec8c472 |
| percona/percona-server-mongodb-operator:1.24.0         | 7485faead4f1df2817724c9835a9ab880b01f00176ca0ad6fb8ae7e45bf324e9 |
| percona/percona-server-mongodb-operator:1.24.0 (ARM64) | d055e83bcbc55a2baf0d91dd31699378c8cf78e83eb5d2dda7b7a6dd7ef12b8a |

Find previous version images in the [documentation archive](https://docs.percona.com/legacy-documentation/)
