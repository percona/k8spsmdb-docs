> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/llms.txt).

# Known limitations

This page describes known limitations of Percona Operator for MongoDB. Understanding these constraints helps you plan deployments and avoid unexpected behavior.

## Hardware and CPU requirements

### x86-64-v3 CPU microarchitecture (Operator 1.22.0 and later)

Starting with Operator version [1.22.0](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/RN/Kubernetes-Operator-for-PSMONGODB-RN1.22.0.md), the Operator image is based on [Red Hat Universal Base Image (UBI) 10](https://catalog.redhat.com/software/base-images) . RHEL 10 / UBI 10 requires the **x86-64-v3** CPU microarchitecture on `amd64` hosts. That level includes AVX2, BMI1, BMI2, and FMA (roughly Intel Haswell 2013 or newer, or AMD Excavator 2015 or newer).

This requirement is stricter than the [AVX requirement for MongoDB 5.0 and later](https://docs.percona.com/percona-server-for-mongodb/8.0/system-requirements.html) . Older hosts such as Sandy Bridge-class CPUs may meet the MongoDB AVX requirement but still fail with UBI 10.

## Backups and restores

Each backup type has its own limits. To compare what the types support, see [Compare the backup types](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-types.md#compare-the-backup-types).

### All backups

- Only one backup runs at a time. A backup waits while another backup or a restore runs, or while a ClusterSync replicates into the cluster. See [On-demand backup](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/architecture-workflows.md#on-demand-backup) for how the Operator schedules backups.
- Point-in-time recovery and server-side encryption apply only to backups taken after you enable them. See [Configure backups](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-configure.md).

### Logical backups

- Logical backups support [point-in-time recovery](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-pitr.md), [selective restore](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-restore.md#selective-restore) and [restoring a collection under a different name](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-restore-new-name.md).
- Logical backups made with Operator versions earlier than 1.9.0 are incompatible with later versions. Take a new backup after you upgrade from such a version.

### Physical backups

- Physical backups support [point-in-time recovery](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-pitr.md) starting with version [1.15.0](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/RN/Kubernetes-Operator-for-PSMONGODB-RN1.15.0.md).
- A physical restore restarts all database Pods, and the cluster is unavailable until it finishes. See [How backup and restore work](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups.md#how-backup-and-restore-work) and [Downtime to expect](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-restore.md#downtime-to-expect).

### Physical incremental backups

Physical incremental backups are in tech preview.

- Start every chain with an `incremental-base` backup, and keep the base and the increments on the same storage.
- Incremental backups support [point-in-time recovery](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-pitr.md): PBM uses the latest base or increment before the target time.
- PBM makes all backups of a chain on the member that made the base backup. If that member is gone, start a new chain with a new `incremental-base` backup. Do the same after a restore.
- Don’t set [`backup.configuration.backupOptions.priority`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/operator.md#backupconfigurationbackupoptionspriority). If you set priorities, the Operator applies them, and the next increment can run on another member than the base backup and fail. Starting with version 1.24.0, the Operator sets no priorities of its own, so increments stay on the member of the base backup.
- Deleting the base backup deletes all its increments from storage. The Backup resources of the increments stay in the cluster until you delete them. See [Retention and incremental backups](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-delete.md#retention-and-incremental-backups).

### PVC snapshot backups

PVC snapshot backups are in tech preview.

- You need a CSI driver with the Volume Snapshot API and a `VolumeSnapshotClass`. See [PVC snapshots](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-pvc-snapshots.md#requirements).
- You still need backup storage: PBM saves the backup metadata there.
- PVC snapshot backups don’t support point-in-time recovery or selective restore.
- If the cluster has a [separate journal volume](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/storage-journal-logs.md), the backup also takes a snapshot of it, and the cluster you restore to needs `journalStorage` for the same member types. Separate log volumes aren’t included in the backup.

### Restores

- Every restore causes downtime. Physical, physical incremental and PVC snapshot restores delete and recreate all database Pods. See [Downtime to expect](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-restore.md#downtime-to-expect).
- Restoring a collection under a different name is supported only on replica set clusters for unsharded collections from a full logical backup. It is not supported on sharded clusters. See [Restore a collection under a different name](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-restore-new-name.md#limitations).
- Selective restores have additional constraints in Percona Backup for MongoDB. See the [selective restore limitations](https://docs.percona.com/percona-backup-mongodb/features/known-limitations.html#selective-backups-and-restores) .
- After a failed restore, the Operator cannot guarantee data consistency because it does not know at which stage the failure happened. See [Restore from a backup](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-restore.md).
- In cross-site deployments, you can’t run restores on unmanaged clusters. See [Backups with cross-site replication](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/replication-backups.md).

## Multi-cluster and multi-region deployments

- The Operator cannot place MongoDB Pods in other data centers by itself. Cross-site topologies need an Operator deployment on each site, with unmanaged clusters registered as `externalNodes` on the Main site. Setup and scaling require manual operations. See [Splitting a replica set across multiple data centers](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/replication-multi-dc.md).
- Backups are supported on the Main site only, not on Replica sites in a multi-datacenter replica set split.
- Multi-cluster Services (MCS) can add cloud-provider limits. For example, on GKE all participating Pods must be in the same project. Avoid exporting Services from the `default` and `kube-system` namespaces. See [Multi-cluster Services](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/replication-mcs.md).
- Setting `clusterServiceDNSMode` to `ServiceMesh` supersedes multi-cluster settings. You cannot combine `ServiceMesh` DNS mode with multi-cluster Services. See the [Custom Resource options](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/operator.md#clusterservicednsmode).

## Networking and exposure

Split horizon DNS has these MongoDB constraints:

- You cannot duplicate domain names in horizons
- You cannot use IP addresses in horizons
- You must set horizons for all Pods of a replica set, or for none of them

See [Exposing the cluster](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/expose.md).

## Storage

- Volume expansion depends on the storage class. A `StorageClass` without `allowVolumeExpansion: true` can’t grow its volumes. See [Resize storage](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/scaling-storage-resize.md#before-you-start).
- Kubernetes can’t shrink a PVC. Starting with version 1.24.0, the Operator can do it for you. It can shrink storage by replacing the volumes one member at a time, with a full initial sync for each member. Shrinking is turned off by default.
- You can’t shrink search volumes.
- Automatic resizing uses the same threshold, `growthStep` and `maxSize` for all volume types. See [Resize storage automatically](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/scaling-storage-resize.md#resize-storage-automatically).
- Don’t use the Operator’s automatic resizing together with an external autoscaler. See [Use an external autoscaler](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/scaling-storage-resize.md#use-an-external-autoscaler).
- With Argo CD or a similar GitOps tool, automatic resizing conflicts with the size in Git unless you configure the tool to ignore it. See [Use automatic resizing with Argo CD](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/scaling-storage-resize.md#use-automatic-resizing-with-argo-cd).

### Separate journal and log volumes

Starting with version 1.24.0, you can store the WiredTiger journal and the `mongod` logs on volumes of their own. These volumes have the following limitations:

- You can’t remove a journal volume once you added it.
- You can’t shrink the journal and log volumes.
- The Operator doesn’t rotate or delete audit log files on the log volume.
- The Operator doesn’t delete old log files or log PVCs when you add or remove the log volume.

See [Use separate volumes for the journal and logs](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/storage-journal-logs.md) for how to add and remove these volumes.

## Search and vector search

Percona Search for MongoDB is in the tech preview stage. Notable limits include:

- a single search Pod per replica set or shard,
- no automated embedding,
- no migration from externally managed `mongot`, and
- search index data is not included in backups.

See [Limitations](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/search-overview.md#limitations) in the search overview.

## Real-time replication with Percona ClusterSync for MongoDB

PCSM follows upstream [known issues and limitations](https://docs.percona.com/percona-clustersync-for-mongodb/limitations.html) .

Notable constraints:

- Source and target run the same major MongoDB version, or one of the supported upgrade paths. See [Supported MongoDB deployments](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/clustersync.md#supported-mongodb-deployments).
- Single source / single target pair only.
- Reverse synchronization is not supported.
- The initial clone is **not resumable**, even with high availability. If it’s interrupted, start a new sync. A failover during the clone stops the sync with the error `initial clone interrupted by failover and is not resumable`. See [Status shows `failed`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/clustersync-setup.md#status-shows-failed).
- With high availability, the Operator replaces the PCSM Pods in no fixed order during an update, so the active role can move more than once.
- PCSM connects to the **primary** only; `directConnection` to secondaries is ignored.
- Users, roles, and `system.*` collections are not synchronized.
- Unsupported types include timeseries, queryable encryption, Percona Memory Engine, and several sharding admin commands during replication.
- External authentication (LDAP, Kerberos, AWS IAM) is not supported for PCSM connections.

## Transport encryption

Before you uninstall cert-manager, set `tls.certManagementPolicy` to `userProvidedOnly` on every cluster whose TLS certificates cert-manager issued. cert-manager is cluster-wide, so removing it first puts each of these clusters into the `error` state in every namespace. The Operator stops applying changes to them, though the database Pods keep running. Clusters that use your own certificates, or certificates that the Operator generated without cert-manager, aren’t affected. See [Migrate from cert-manager to custom TLS certificates](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/tls-migrate-from-cert-manager.md) for the safe order, and [The cluster is in `error` after cert-manager was uninstalled](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/troubleshoot-operator.md#the-cluster-is-in-error-after-cert-manager-was-uninstalled) to recover.

## Next steps

[Get started](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/quickstart.md)
