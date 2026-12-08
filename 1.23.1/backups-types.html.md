> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/llms.txt).

# Backup types

The Operator makes four types of backups with [Percona Backup for MongoDB (PBM)](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/glossary.md#pbm). They differ in what they copy, where the copy is stored and which restores they support. You choose the type with the `type` option of a [Backup resource](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backup-resource-options.md#type) or a [scheduled backup](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-scheduled.md).

This page gives an overview of each type to help you choose. For how the Operator and PBM run backups and restores, and for storage and restore options, see [Backup and restore](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups.md). For how PBM makes each type, follow the links to the PBM documentation.

## Compare the backup types

| Type                                                  | `type` value                           | Status       | What it copies                                   | Where the copy is stored                              | Point-in-time recovery | Selective restore |
| ----------------------------------------------------- | -------------------------------------- | ------------ | ------------------------------------------------ | ----------------------------------------------------- | ---------------------- | ----------------- |
| [Logical](#logical-backups)                           | `logical`, the default                 | GA           | Documents, read through MongoDB                  | Backup storage                                        | Yes                    | Yes               |
| [Physical](#physical-backups)                         | `physical`                             | GA           | Data files                                       | Backup storage                                        | Yes, since 1.15.0      | No                |
| [Physical incremental](#physical-incremental-backups) | `incremental-base`, then `incremental` | Tech preview | Data files, then only the changed parts          | Backup storage                                        | Yes, since 1.20.0      | No                |
| [PVC snapshot](#pvc-snapshot-backups)                 | `external`                             | Tech preview | The data volumes, as Kubernetes volume snapshots | Your storage backend, with metadata in backup storage | No                     | No                |

## Selective backups and restores

The Operator always backs up all databases of the cluster. It doesn’t make selective backups of chosen databases or collections.

To get back only some data, make a [logical backup](#logical-backups) and restore part of it:

- [Selective restore](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-restore.md#selective-restore) restores the databases or collections you list.
- [Restore a collection under a different name](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-restore-new-name.md) restores one collection next to the existing one.

Selective restore works only with logical backups. See [Selective backups and restores in the PBM documentation](https://docs.percona.com/percona-backup-mongodb/features/selective-backup.html) for how PBM handles them.

## Logical backups

A logical backup reads the documents of every collection through MongoDB and uploads them to the [backup storage](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-storage.md). It’s the default type: the Operator makes a logical backup if you leave the `type` empty.

**Use it when** you want to restore only some databases or collections, restore a collection under a different name, or keep backups small. It’s slower than a physical backup for large datasets.

**Keep in mind:**

- Logical backups support [point-in-time recovery](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-pitr.md), [selective restore](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-restore.md#selective-restore) and [restoring a collection under a different name](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-restore-new-name.md).
- Logical backups made with Operator versions earlier than 1.9.0 are incompatible with later versions. Take a new backup after you upgrade from such a version.

See [Logical backups in the PBM documentation](https://docs.percona.com/percona-backup-mongodb/features/logical.html) for how PBM makes them.

## Physical backups

A physical backup copies the MongoDB data files from each replica set to the backup storage.

**Use it when** you have a large dataset and need a faster backup and restore than a logical backup gives.

**Keep in mind:**

- Physical backups support [point-in-time recovery](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-pitr.md) starting with version [1.15.0](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/RN/Kubernetes-Operator-for-PSMONGODB-RN1.15.0.md).
- A physical restore restarts all database Pods, and the cluster is unavailable until it finishes. See [How backup and restore work](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups.md#how-backup-and-restore-work) and [Downtime to expect](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-restore.md#downtime-to-expect).

See [Physical backups in the PBM documentation](https://docs.percona.com/percona-backup-mongodb/features/physical.html) for how PBM makes them.

## Physical incremental backups

An incremental backup chain starts with a full copy of the data files, the `incremental-base` backup. Each following `incremental` backup copies only the data that changed since the previous backup in the chain, so it’s smaller and faster.

**Use it when** you back up a large dataset often and want smaller, faster backups between full ones.

**Keep in mind:**

- Start every chain with an `incremental-base` backup, and keep the base and the increments on the same storage.
- Incremental backups support [point-in-time recovery](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-pitr.md): PBM uses the latest base or increment before the target time.
- PBM makes all backups of a chain on the member that made the base backup. If that member is gone, start a new chain with a new `incremental-base` backup. Do the same after a restore.
- Don’t set [`backup.configuration.backupOptions.priority`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/operator.md#backupconfigurationbackupoptionspriority). If you set priorities, the Operator applies them, and the next increment can run on another member than the base backup and fail. Starting with version 1.24.0, the Operator sets no priorities of its own, so increments stay on the member of the base backup.
- Deleting the base backup deletes all its increments from storage. The Backup resources of the increments stay in the cluster until you delete them. See [Retention and incremental backups](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-delete.md#retention-and-incremental-backups).

See [Incremental backups in the PBM documentation](https://docs.percona.com/percona-backup-mongodb/features/incremental-backup.html) for how PBM makes them.

## PVC snapshot backups

A PVC snapshot backup uses Kubernetes volume snapshots. PBM prepares the database for a consistent copy, and the Operator creates a snapshot of the data volume of each replica set. The data stays on your storage backend and isn’t uploaded to backup storage.

**Use it when** you need the fastest backup and restore for large volumes and your storage supports volume snapshots.

**Keep in mind:**

- You need a CSI driver with the Volume Snapshot API and a `VolumeSnapshotClass`. See [PVC snapshots](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-pvc-snapshots.md#requirements).
- You still need backup storage: PBM saves the backup metadata there.
- PVC snapshot backups don’t support point-in-time recovery or selective restore.
- If the cluster has a [separate journal volume](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/storage-journal-logs.md), the backup also takes a snapshot of it, and the cluster you restore to needs `journalStorage` for the same member types. Separate log volumes aren’t included in the backup.

See [PVC snapshots](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-pvc-snapshots.md) for how the Operator makes and restores them, then [Configure PVC snapshots](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-pvc-setup.md) to set them up. See [External backups in the PBM documentation](https://docs.percona.com/percona-backup-mongodb/usage/backup-external.html) for how PBM prepares the database.

## Next steps

[Configure backups](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-configure.md)

## See also

- [Backup and restore](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups.md) for how backups and restores work, storage options and point-in-time recovery
- [Known limitations](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/limitations.md#backups-and-restores) for all backup and restore limitations
- [Troubleshoot backups and restores](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/debug-backup-restore.md) if a backup fails
