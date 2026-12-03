> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/llms.txt).

# Backup Resource options

A Backup resource is a Kubernetes object that tells the Operator how to create and manage your database backups. The `deploy/backup/backup.yaml` file is a template for creating backup resources when you make an on-demand backup. It defines the `PerconaServerMongoDBBackup` resource.

This document describes all available options that you can use to customize your backups.

## `apiVersion`

Specifies the API version of the Custom Resource. `psmdb.percona.com` indicates the group, and `v1` is the version of the API.

## `kind`

Defines the type of resource being created: `PerconaServerMongoDBBackup`.

## `metadata`

The metadata part of the `deploy/backup/backup.yaml` contains metadata about the resource, such as its name and other attributes. It includes the following keys:

- `finalizers` ensure safe deletion of resources in Kubernetes under certain conditions. This subsection includes the following finalizers:

  - `percona.com/delete-backup` - deletes the backup resource after the backup data is deleted from storage. Note that it is ignored for incremental backups.

- `name` - The name of the backup resource used to identify it in your deployment. You also use the backup name for the restore operation.

- `annotations` - The Operator reads the following annotations:

  - `percona.com/cancel-backup: "true"` - cancels the backup if it is still running. Available starting with version 1.24.0. See [Cancel a running backup](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-cancel.html).

## `spec`

This subsection includes the configuration of a backup resource.

### `clusterName`

Specifies the name of the MongoDB cluster to back up.

| Value type | Example           |
| ---------- | ----------------- |
| string     | `my-cluster-name` |

### `storageName`

Specifies the name of the storage where to save a backup. It must match the name you specified in the `spec.backup.storages` subsection of the `deploy/cr.yaml` file.

Not required when `type` is `external` (PVC snapshot backups). PBM still uses the cluster backup configuration for metadata.

| Value type | Example      |
| ---------- | ------------ |
| string     | `s3-us-west` |

### `type`

Specifies the [backup type](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-types.html):

- `logical` for a [logical backup](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-types.html#logical-backups). The default if you leave `type` empty.
- `physical` for a [physical backup](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-types.html#physical-backups).
- `incremental-base` and `incremental` for [physical incremental backups](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-types.html#physical-incremental-backups).
- `external` for a [PVC snapshot backup](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-types.html#pvc-snapshot-backups).

| Value type | Example    |
| ---------- | ---------- |
| string     | `physical` |

### `volumeSnapshotClass`

The name of the Kubernetes `VolumeSnapshotClass` to use when creating [PVC snapshot backups](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-pvc-snapshots.html). **Required** when the `type` is `external`.

| Value type | Example              |
| ---------- | -------------------- |
| string     | `gke-snapshot-class` |

### `compressionType`

Specifies the compression algorithm for backups. Supported values are: `gzip`, `pgzip`, `zstd`, `snappy`. Read more about compression types in the [Configure backup compression](https://docs.percona.com/percona-backup-mongodb/usage/compression.html#configure-backup-compression) section of PBM documentation.

| Value type | Example |
| ---------- | ------- |
| string     | `gzip`  |

### `compressionLevel`

Specifies the compression level. Note that the higher value you specify, the more time and computing resources it will take to compress the data. The default value depends on the compression method used. Read more about compression levels in the [Configure backup compression](https://docs.percona.com/percona-backup-mongodb/usage/compression.html#configure-backup-compression) section of PBM documentation.

| Value type | Example |
| ---------- | ------- |
| string     | `6`     |

### `startingDeadlineSeconds`

The maximum time in seconds for a backup to start. The Operator compares the timestamp of the backup object against the current time. If the backup is not started within the set time, the Operator automatically marks it as “failed”.

If undefined, the Operator uses the value specified in the Custom Resource, or defaults to 120 seconds. Minimum allowed value is 1 second.

| Value type | Example |
| ---------- | ------- |
| int        | `300`   |
