# Known limitations

This page describes known limitations of Percona Operator for MongoDB. Understanding these constraints helps you plan deployments and avoid unexpected behavior.

## Hardware and CPU requirements

### x86-64-v3 CPU microarchitecture (Operator 1.22.0 and later)

Starting with Operator version [1.22.0](RN/Kubernetes-Operator-for-PSMONGODB-RN1.22.0.md), the Operator image is based on [Red Hat Universal Base Image (UBI) 10 :octicons-link-external-16:](https://catalog.redhat.com/software/base-images). RHEL 10 / UBI 10 requires the **x86-64-v3** CPU microarchitecture on `amd64` hosts. That level includes AVX2, BMI1, BMI2, and FMA (roughly Intel Haswell 2013 or newer, or AMD Excavator 2015 or newer).

This requirement is stricter than the [AVX requirement for MongoDB 5.0 and later :octicons-link-external-16:](https://docs.percona.com/percona-server-for-mongodb/8.0/system-requirements.html). Older hosts such as Sandy Bridge-class CPUs may meet the MongoDB AVX requirement but still fail with UBI 10.

## Backups and restores

Each backup type has its own limits. To compare what the types support, see [Compare the backup types](backups-types.md#compare-the-backup-types).

### All backups

* Only one backup runs at a time. A backup waits while another backup or a restore runs, or while a ClusterSync replicates into the cluster. See [On-demand backup](architecture-workflows.md#on-demand-backup) for how the Operator schedules backups.
* Point-in-time recovery and server-side encryption apply only to backups taken after you enable them. See [Configure backups](backups-configure.md).

### Logical backups

--8<-- "backups-types.md:logicalbackupnotes"

### Physical backups

--8<-- "backups-types.md:physicalbackupnotes"

### Physical incremental backups

Physical incremental backups are in tech preview.

--8<-- "backups-types.md:incrementalbackupnotes"

### PVC snapshot backups

PVC snapshot backups are in tech preview.

--8<-- "backups-types.md:snapshotbackupnotes"

### Restores

* Every restore causes downtime. Physical, physical incremental and PVC snapshot restores delete and recreate all database Pods. See [Downtime to expect](backups-restore.md#downtime-to-expect).
* Restoring a collection under a different name is supported only on replica set clusters for unsharded collections from a full logical backup. It is not supported on sharded clusters. See [Restore a collection under a different name](backups-restore-new-name.md#limitations).
* Selective restores have additional constraints in Percona Backup for MongoDB. See the [selective restore limitations :octicons-link-external-16:](https://docs.percona.com/percona-backup-mongodb/features/known-limitations.html#selective-backups-and-restores).
* After a failed restore, the Operator cannot guarantee data consistency because it does not know at which stage the failure happened. See [Restore from a backup](backups-restore.md).
* In cross-site deployments, you can't run restores on unmanaged clusters. See [Backups with cross-site replication](replication-backups.md).

## Multi-cluster and multi-region deployments

* The Operator cannot place MongoDB Pods in other data centers by itself. Cross-site topologies need an Operator deployment on each site, with unmanaged clusters registered as `externalNodes` on the Main site. Setup and scaling require manual operations. See [Splitting a replica set across multiple data centers](replication-multi-dc.md).
* Backups are supported on the Main site only, not on Replica sites in a multi-datacenter replica set split.
* Multi-cluster Services (MCS) can add cloud-provider limits. For example, on GKE all participating Pods must be in the same project. Avoid exporting Services from the `default` and `kube-system` namespaces. See [Multi-cluster Services](replication-mcs.md).
* Setting `clusterServiceDNSMode` to `ServiceMesh` supersedes multi-cluster settings. You cannot combine `ServiceMesh` DNS mode with multi-cluster Services. See the [Custom Resource options](operator.md#clusterservicednsmode).

## Networking and exposure

Split horizon DNS has these MongoDB constraints:

* You cannot duplicate domain names in horizons
* You cannot use IP addresses in horizons
* You must set horizons for all Pods of a replica set, or for none of them

See [Exposing the cluster](expose.md).

## Storage

* Volume expansion depends on the storage class. A `StorageClass` without `allowVolumeExpansion: true` can't grow its volumes. See [Resize storage](scaling-storage-resize.md#before-you-start).
* Kubernetes can't shrink a PVC. Starting with version 1.24.0, the Operator can do it for you. It can shrink storage by replacing the volumes one member at a time, with a full initial sync for each member. Shrinking is turned off by default. 
* You can't shrink search volumes.
* Automatic resizing uses the same threshold, `growthStep` and `maxSize` for all volume types. See [Resize storage automatically](scaling-storage-resize.md#resize-storage-automatically).
* Don't use the Operator's automatic resizing together with an external autoscaler. See [Use an external autoscaler](scaling-storage-resize.md#use-an-external-autoscaler).
* With Argo CD or a similar GitOps tool, automatic resizing conflicts with the size in Git unless you configure the tool to ignore it. See [Use automatic resizing with Argo CD](scaling-storage-resize.md#use-automatic-resizing-with-argo-cd).

### Separate journal and log volumes

Starting with version 1.24.0, you can store the WiredTiger journal and the `mongod` logs on volumes of their own. These volumes have the following limitations:

--8<-- "storage-journal-logs.md:journallogslimitations"

See [Use separate volumes for the journal and logs](storage-journal-logs.md) for how to add and remove these volumes.

## Search and vector search

Percona Search for MongoDB is in the tech preview stage. Notable limits include:

* a single search Pod per replica set or shard, 
* no automated embedding, 
* no migration from externally managed `mongot`, and
* search index data is not included in backups. 
  
See [Limitations](search-overview.md#limitations) in the search overview.

## Real-time replication with Percona ClusterSync for MongoDB

--8<-- "clustersync.md:pcsmlimitations"

## Transport encryption

Before you uninstall cert-manager, set `tls.certManagementPolicy` to `userProvidedOnly` on every cluster whose TLS certificates cert-manager issued. cert-manager is cluster-wide, so removing it first puts each of these clusters into the `error` state in every namespace. The Operator stops applying changes to them, though the database Pods keep running. Clusters that use your own certificates, or certificates that the Operator generated without cert-manager, aren't affected. See [Migrate from cert-manager to custom TLS certificates](tls-migrate-from-cert-manager.md) for the safe order, and [The cluster is in `error` after cert-manager was uninstalled](troubleshoot-operator.md#the-cluster-is-in-error-after-cert-manager-was-uninstalled) to recover.

## Next steps

[Get started](quickstart.md){.md-button}
