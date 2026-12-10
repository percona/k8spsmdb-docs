> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/llms.txt).

# Upgrade the Operator and CRD with Rancher Apps

If you [installed the Operator from Rancher Apps](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/rancher.md), upgrade it from the Rancher UI too. You upgrade the `psmdb-operator-crds` app with the Custom Resource Definitions (CRDs) first, then the `psmdb-operator` app, in **Apps > Installed Apps**.

Upgrade the CRDs app first. The Operator chart also contains the CRDs, but Helm never upgrades CRDs from a chart’s `crds` folder, so an upgrade of the Operator app alone leaves the CRDs at the old version.

## Before you begin

- Read [Before you upgrade: limits you should know](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update.md#before-you-upgrade-limits-you-should-know) before you proceed. It is important that you get familiar with the backup requirement, version-jump rules, and known problematic version combinations.
- Check [Considerations](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-operator.md#considerations) for Kubernetes cluster versions and upgrades if you plan to update the Kubernetes cluster.

## Before you start

- Read the [upgrade considerations](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-operator.md#considerations) for your target version.
- Have `kubectl` access to the cluster. You can use the **Kubectl Shell** in the Rancher top bar, the `>_` icon.
- Find the chart versions for the target Operator version. Open **Apps > Charts**, select **Percona Operator for MongoDB CRDs** and **Percona Operator for MongoDB**, and check which entry in **Chart Versions** has the target Operator version as its **Application Version**. The chart version and the Operator version can differ in the patch number. See [Chart and Operator versions](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/helm.md#chart-and-operator-versions).

## Upgrade steps

1. Check the current CRD version. The `version` label shows it:

   ```bash
   kubectl get crd perconaservermongodbs.psmdb.percona.com --show-labels
   ```

1. Upgrade the CRDs:

   1. Go to **Apps > Installed Apps**. When a newer chart version is available, the **Upgradable** column of the `psmdb-operator-crds` app shows it.
   1. Select the version in the **Upgradable** column.
   1. On the **Metadata** step, ensure the selected chart version has the target Operator version as its **Application Version**. Select **Next**.
   1. On the **Values** step, select **Upgrade**. The upgrade is done when the log ends with `SUCCESS`.

   CRDs are cluster-wide. If other Operators in the cluster use them, upgrade those Operators to the same version too.

1. Upgrade the Operator:

   1. Go to **Apps > Installed Apps**. When a newer chart version is available, the **Upgradable** column of the `psmdb-operator` app shows it.
   1. Select the version in the **Upgradable** column.
   1. On the **Metadata** step, ensure the selected chart version is the target identified under **Before you start**, whose **Application Version** matches the CRDs applied earlier. Change the selected chart version if necessary, then select **Next**.
   1. On the **Values** step, review the values and select **Upgrade**. Rancher runs `helm upgrade` with the values from this step. The upgrade is done when the log ends with `SUCCESS`.

## Verify

1. Check that the CRD has the new version. The `psmdb-operator-crds` app also shows the new chart version in **Apps > Installed Apps**:

   ```bash
   kubectl get crd perconaservermongodbs.psmdb.percona.com --show-labels
   ```

1. Check that the Operator runs the new image. Replace `<namespace>` with your namespace:

   ```bash
   kubectl get deploy -n <namespace> -l app.kubernetes.io/name=psmdb-operator \
     -o jsonpath='{.items[0].spec.template.spec.containers[0].image}{"\n"}'
   ```

   You can also check the `psmdb-operator` app in **Apps > Installed Apps**: it shows the new chart version.

## Upgrade the database cluster app

After the Operator, upgrade the `psmdb-db` app to the chart version with the same **Application Version** as the Operator. Before upgrading, read [Upgrade Percona Server for MongoDB](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-db.md) and choose your target database version. On the **Values** step, review retained values and update `crVersion` and database and component image versions as needed while preserving your other custom settings; changing the chart version does not override explicitly configured values. After upgrading the app, check the `crVersion` and image versions in the live Custom Resource and verify that the database upgrade completes.

## Next steps

[Upgrade the database](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-db.md)

## See also

- [Upgrade the Operator and CRD](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-operator.md) for the considerations for each Operator version
- [Install from Rancher Apps](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/rancher.md) for the installation steps and chart details
- [Delete the Operator](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/delete.md#use-rancher-apps) to uninstall the apps from Rancher
