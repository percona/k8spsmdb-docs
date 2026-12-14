# Install Percona Server for MongoDB from Rancher Apps

If you manage your Kubernetes cluster with [Rancher Manager :octicons-link-external-16:](https://ranchermanager.docs.rancher.com/), you can install the Operator and a Percona Server for MongoDB cluster from the Rancher UI. Rancher lists the Percona Helm charts in its **Apps** catalog under the **Partners** repository, so you don't need the Helm CLI.

You install three charts in the same namespace, in this order:

| Chart in Rancher | Helm chart | What it installs |
|---|---|---|
| Percona Operator for MongoDB CRDs | `psmdb-operator-crds` | The Custom Resource Definitions (CRDs) |
| Percona Operator for MongoDB | `psmdb-operator` | The Operator Deployment |
| Percona Server for MongoDB | `psmdb-db` | A Percona Server for MongoDB cluster that the Operator manages |

With the CRDs in their own app, you can upgrade them later from the Rancher UI, the same way as the Operator.

This page installs the Operator in [single-namespace mode](namespace-mode.md#single-namespace-deployment).

## Before you start

* A Kubernetes cluster that Rancher Manager manages, such as an [RKE2 cluster](rke2.md). Check the Kubernetes versions in the [system requirements](System-Requirements.md).
* A Rancher user with permission to install apps in the cluster and to create namespaces.
* A default StorageClass in the cluster, such as Longhorn. Without it, the database Pods stay `Pending`. To check, open **Storage > Storage Classes** in the cluster or run `kubectl get storageclass`.
* `kubectl` access for the verification steps. You can use the **Kubectl Shell** in the Rancher top bar, the `>_` icon, instead of a local `kubectl`.

### Pick the chart version

Each chart has a chart version and an application version. The application version is the Operator version. The two versions can differ in the patch number. For example, Operator 1.23.1 is installed by the Percona Operator for MongoDB CRDs chart 1.23.1, the Percona Operator for MongoDB chart 1.23.2 and the Percona Server for MongoDB chart 1.23.4. See [Chart and Operator versions](helm.md#chart-and-operator-versions) for details.

On the chart page, Rancher shows the chart versions in the **Chart Versions** list and the Operator version under **Application Version**. Install the same application version from all three charts. 

## Install the CRDs

The CRDs are cluster-wide resources, but you install the CRDs app in the namespace of the Operator.

1. In the Rancher UI, select your cluster and go to **Apps > Charts**.
2. Type `Percona Operator for MongoDB` in the search field. Rancher shows the three charts.

    ![Percona charts in the Rancher Apps catalog](assets/images/rancher-local-charts.svg)

3. Select **Percona Operator for MongoDB CRDs**. In **Chart Versions**, select the version whose **Application Version** is the Operator version you want, then select **Install this version**.

    ![The Percona Operator for MongoDB CRDs chart page](assets/images/rancher-crds-chart.svg)

4. On the **Metadata** step, type the name of the namespace for the Operator in the **Namespace** field and select it. Rancher creates the namespace. The chart sets the app name to `psmdb-operator-crds`. Select **Next**.

    ![The Metadata step of the CRDs chart with a new namespace](assets/images/rancher-crds-metadata.svg)

5. On the **Values** step, keep the default `preserveCrds: true`. This value adds the `helm.sh/resource-policy: keep` annotation to the CRDs, so the CRDs stay in the cluster if the app is deleted.

    ![The Values step of the CRDs chart](assets/images/rancher-crds-values.svg)

6. Select **Install**. Rancher opens a tab with the Helm log. The installation is done when the log ends with `SUCCESS` and the app shows `Deployed` in **Apps > Installed Apps**.

    ![The installed CRDs app in Installed Apps](assets/images/rancher-crds-verify-install.svg)

Check the CRDs:

```bash
kubectl get crd | grep psmdb.percona.com
```

??? example "Expected output"

    ```{.text .no-copy}
    perconaservermongodbbackups.psmdb.percona.com
    perconaservermongodbclustersyncs.psmdb.percona.com
    perconaservermongodbrestores.psmdb.percona.com
    perconaservermongodbs.psmdb.percona.com
    ```

!!! warning

    Don't delete the CRDs while any Percona Server for MongoDB cluster runs in the Kubernetes cluster. Deleting the CRDs deletes all Percona Server for MongoDB clusters in all namespaces. With `preserveCrds: true`, deleting the **Percona Operator for MongoDB CRDs** app keeps the CRDs.

## Install the Operator

1. Go to **Apps > Charts** and search for `Percona Operator for MongoDB`.
2. Select **Percona Operator for MongoDB**. In **Chart Versions**, select the version whose **Application Version** is the Operator version you want, then select **Install this version**.

    ![The Percona Operator for MongoDB chart page](assets/images/rancher-install-operator.svg)

3. On the **Metadata** step, select the namespace where you installed the CRDs app. The chart sets the app name to `psmdb-operator`. Select **Next**.

    ![The Metadata step of the Operator chart with the namespace selected](assets/images/rancher-operator-new-ns.svg)

4. On the **Values** step, review the chart values in **Edit YAML**. The defaults suit most installations. For example, set `disableTelemetry: true` to turn off [telemetry](telemetry.md). See the [Operator chart parameters :octicons-link-external-16:](https://github.com/percona/percona-helm-charts/tree/main/charts/psmdb-operator#installing-the-chart) for all options.

    ![The Values step of the Operator chart](assets/images/rancher-install-operator-final.svg)

5. Select **Install**. Rancher opens a tab with the Helm log. The installation is done when the log ends with `SUCCESS` and the app shows `Deployed` in **Apps > Installed Apps**.

    ![The installed Operator in Installed Apps](assets/images/rancher-operator-verify-install.svg)

The Operator chart also contains the CRDs in its `crds` folder. Helm installs CRDs from this folder only if they don't exist, so the Operator app keeps the CRDs from the **Percona Operator for MongoDB CRDs** app.

## Install the database cluster

1. Go to **Apps > Charts**, search for `Percona Operator for MongoDB` and select **Percona Server for MongoDB**.
2. In **Chart Versions**, select the version with the same **Application Version** as the Operator, then select **Install this version**.

    ![The Percona Server for MongoDB chart page](assets/images/rancher-install-psmdb-start.svg)

3. On the **Metadata** step, select the namespace where the Operator runs. The chart sets the app name to `psmdb-db`. Select **Next**.

    ![The Metadata step with the Operator namespace](assets/images/rancher-install-psmdb-select-ns.svg)

4. On the **Values** step, review the cluster configuration in **Edit YAML**. The defaults deploy a sharded cluster with three config server Pods, three `mongos` Pods and a three-member replica set `rs0`. Change them before you install if you need to:

    * To deploy a replica set without sharding, set `sharding.enabled: false`.
    * To set the volume size or the StorageClass, edit `replsets.rs0.volumeSpec.pvc`.
    * Backups are enabled, but no backup storage is defined, so no backups run. To configure the storage, see [Configure backups](backups-configure.md).

    See the [database chart parameters :octicons-link-external-16:](https://github.com/percona/percona-helm-charts/tree/main/charts/psmdb-db#installing-the-chart) and the [Custom Resource options](operator.md) for all options.

    ![The Values step of the database chart](assets/images/rancher-install-psmdb-final.svg)

5. Select **Install**. The Helm log ends with `SUCCESS` and with commands that read the credentials of the user administrator from the `<cluster-name>-secrets` Secret.

    ![The installed database cluster in Installed Apps](assets/images/rancher-psmdb-final.svg)

The cluster name is the app name, `psmdb-db`.

## Verify

1. Check that the three releases are deployed. Replace `<namespace>` with your namespace:

    ```bash
    helm list -n <namespace>
    ```

    You can also check that the three apps show `Deployed` in **Apps > Installed Apps**.

2. Check the cluster status:

    ```bash
    kubectl get psmdb -n <namespace>
    ```

    The cluster is ready when `STATUS` is `ready`. This can take several minutes.

    ??? example "Expected output"

        ```{.text .no-copy}
        NAME       ENDPOINT                                         STATUS   AGE
        psmdb-db   psmdb-db-mongos.<namespace>.svc.cluster.local:27017   ready    6m
        ```

## Troubleshooting

### The Percona charts aren't in the catalog

**Symptom:** a search for `Percona Operator for MongoDB` in **Apps > Charts** finds nothing.

**Cause:** the **Partners** repository is missing, disabled or not refreshed.

**Fix:**

1. Go to **Apps > Repositories** and check that the **Partners** repository is listed and `Active`.
2. On the **Charts** page, select **Refresh all repositories**.

### The database Pods stay Pending

**Symptom:** after you install the `psmdb-db` app, the cluster stays in the `initializing` status and its Pods are `Pending`.

**Cause:** the PersistentVolumeClaims aren't bound because the cluster has no default StorageClass or the StorageClass in the values doesn't exist.

**Fix:**

1. Check the claims: `kubectl get pvc -n <namespace>`.
2. If `spec.storageClassName` is unset on the claims, configure a default StorageClass; this does not apply to claims that explicitly set it to `""`. If the claims reference a StorageClass that doesn't exist, create a StorageClass with that name and a suitable provisioner. Changing `storageClassName` in the app values and upgrading the app does not change the StorageClass of existing PVCs. Set the correct storage settings before installing a new cluster.

For other problems, see [Troubleshooting](debug.md).

## Next steps

[Connect to Percona Server for MongoDB :material-arrow-right:](connect.md){.md-button}

## See also

* [Install with Helm](helm.md) to install the same charts with the Helm CLI
* [Install with customized parameters](custom-install.md) to change the cluster configuration at install time
* [Create a Rancher Kubernetes Engine (RKE2) cluster](rke2.md) to prepare a cluster for this installation
* [Upgrade with Rancher Apps](update-rancher.md) to upgrade the CRDs and the Operator later
* [Delete the Operator](delete.md#use-rancher-apps) to uninstall the apps and clean up what they leave behind
