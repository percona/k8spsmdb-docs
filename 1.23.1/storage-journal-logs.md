> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/llms.txt).

# Use separate volumes for the journal and logs

Version added: [1.24.0](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/RN/Kubernetes-Operator-for-PSMONGODB-RN1.24.0.md)

By default, each replica set member stores the database data, the WiredTiger journal and the logs on one Persistent Volume Claim (PVC).

You can move the journal and the logs to PVCs of their own. This enables you to achieve the following:

- **Journal on its own volume.** The WiredTiger journal is the write-ahead log that MongoDB uses to recover after a crash, so every write reaches it first. Put it on faster storage than the data, or size it on its own. See [Journaling in the MongoDB documentation](https://www.mongodb.com/docs/manual/core/journaling/) . Journal PVC requires WiredTiger as the storage engine and is not supported for In-Memory storage engine.
- **Logs on their own volume.** Growing logs can’t fill the data volume, and you can size and resize them separately.

Both options are opt-in. If you don’t set them, the Operator keeps using the single PVC, also after the upgrade.

## What moves to the new volumes

| Directory          | Option           | PVC name                                | Content                                                                                                                                                                                                                  |
| ------------------ | ---------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `/data/db/journal` | `journalStorage` | `mongod-journal-<statefulset-name>-<N>` | The WiredTiger journal                                                                                                                                                                                                   |
| `/data/db/logs`    | `logStorage`     | `mongod-logs-<statefulset-name>-<N>`    | The `mongod` log, the log that the [log collector](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/persistent-logging.md) writes and its rotated files, and the audit log if it’s written to this directory |

Everything else, including the data files and the diagnostic data in `diagnostic.data`, stays on the data volume. To move more files to the log volume, see [Store more files on the log volume](#store-more-files-on-the-log-volume).

### Where you can add the volumes

You set the journal and log volumes separately for each member type, so each type can have its own sizes and storage classes:

- `replsets.journalStorage` and `replsets.logStorage` for the regular members of a replica set
- `replsets.nonvoting.journalStorage` and `replsets.nonvoting.logStorage` for non-voting members
- `replsets.hidden.journalStorage` and `replsets.hidden.logStorage` for hidden members
- `sharding.configsvrReplSet.journalStorage` and `sharding.configsvrReplSet.logStorage` for the config server replica set

Arbiters store no data and get no extra volumes. For `mongos` logs, see [Persistent logging](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/persistent-logging.md#for-mongos-pods).

### Adding the journal volume is one-way

You can add and remove the log volume at any time. Once you add the journal volume, you can’t remove it. When you add it to a running cluster, an init container copies the existing journal from the data volume to the new volume before `mongod` starts.

## Before you start

- The Operator version is 1.24.0 and Percona Server for MongoDB cluster has `crVersion` 1.24.0 or later.
- For `logStorage`, the [log collector](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/persistent-logging.md#configure-log-collector) is enabled: `logcollector.enabled: true`.
- For `journalStorage`, the storage engine is WiredTiger and the data volume is a PVC, not `emptyDir` or `hostPath`.
- For a running cluster, `updateStrategy` is `SmartUpdate`. The Operator recreates the StatefulSet to add the volumes, and only Smart Update restarts the Pods with them. See [Update strategies](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update.md#update-strategies).
- You decided that you want a separate journal for good. You can’t remove `journalStorage` later, only make the journal volume bigger. You can remove `logStorage`.

## Configure separate volumes for a new cluster

Add `journalStorage`, `logStorage` or both to a member type in the `deploy/cr.yaml` file. `resources.requests.storage` is required. `accessModes` defaults to `ReadWriteOnce`. `storageClassName` can differ from the data volume, for example a faster class for the journal:

```yaml
spec:
  crVersion: 1.24.0
  updateStrategy: SmartUpdate
  logcollector:
    enabled: true
  replsets:
  - name: rs0
    size: 3
    volumeSpec:
      persistentVolumeClaim:
        resources:
          requests:
            storage: 10Gi
    journalStorage:
      persistentVolumeClaim:
        storageClassName: <fast-storage-class>
        resources:
          requests:
            storage: 2Gi
    logStorage:
      persistentVolumeClaim:
        resources:
          requests:
            storage: 2Gi
```

For a new cluster, apply the file. The Pods start with all three volumes.

## Add separate volumes to a running cluster

1. Check the update strategy of the cluster. The output must be `SmartUpdate` or empty:

   ```bash
   kubectl get psmdb <cluster-name> -n <namespace> -o jsonpath='{.spec.updateStrategy}{"\n"}'
   ```

   If the output is different, set the update strategy:

   ```bash
   kubectl patch psmdb <cluster-name> -n <namespace> --type=merge -p '{"spec":{"updateStrategy":"SmartUpdate"}}'
   ```

1. Edit the Custom Resource, and configure logs and / or journal storages as in [Configure separate volumes](#configure-separate-volumes-for-a-new-cluster).

1. Apply the Custom Resource.

   ```bash
   kubectl apply -f deploy/cr.yaml -n <namespace>
   ```

   The Operator recreates the StatefulSet with the new volumes and keeps the data PVCs. Then it restarts the members one at a time, starting with the lowest Pod index. When the primary’s turn comes, the Operator steps it down first. If a member that hasn’t restarted yet becomes the new primary, the Operator steps that member down too when it reaches it. So expect at least one primary election and at most one per member. Applications lose their connection to the primary for a few seconds each time.

   For the journal, the `journal-migration` init container copies the existing journal from the data volume to the new volume before `mongod` starts.

1. Wait until the cluster is `ready`:

   ```bash
   kubectl get psmdb <cluster-name> -n <namespace>
   ```

1. After you added `logStorage`, delete the old log files from the data volume. The Operator doesn’t move or delete them. `logrotate` can’t reach them because it mounts only the new log volume. They stay hidden under the new mount point and can take several gigabytes.

   If backups are enabled, delete them through the `backup-agent` container, which mounts the data volume without the log volume. Run this for each Pod:

   ```bash
   kubectl exec <pod-name> -n <namespace> -c backup-agent -- sh -c 'rm -f /data/db/logs/mongod.log* /data/db/logs/mongod.full.log* /data/db/logs/audit*'
   ```

   Without backups, mount the data PVC in a temporary Pod on the same node.

## Verify the volumes

1. List the new PVCs:

   ```bash
   kubectl get pvc -n <namespace> | grep -E 'mongod-(journal|logs)-'
   ```

1. Check that the `mongod` container uses them:

   ```bash
   kubectl exec <pod-name> -n <namespace> -c mongod -- df -h /data/db /data/db/journal /data/db/logs
   ```

   Each path shows a different device.

1. For the journal, check the copy:

   ```bash
   kubectl logs <pod-name> -n <namespace> -c journal-migration
   ```

   Expected output

   ```text
   migrating journal from /data/db/journal to /mnt/journal
   journal migrated to /mnt/journal
   ```

## Store more files on the log volume

Any file that `mongod` writes to `/data/db/logs` is stored on the log volume. Point these files there in the `configuration` subsection of each member type:

- **Audit log.** Set `auditLog.destination: file`, and leave `auditLog.path` unset or set it to a path in `/data/db/logs`.
- **Diagnostic data.** Set the `diagnosticDataCollectionDirectoryPath` parameter to a path in `/data/db/logs`. `mongod` creates the directory. You can delete the old `diagnostic.data` on the data volume.

```yaml
spec:
  replsets:
  - name: rs0
    configuration: |
      auditLog:
        destination: file
        format: JSON
      setParameter:
        diagnosticDataCollectionDirectoryPath: /data/db/logs/diagnostic.data
```

Size the log volume for these files. The diagnostic data limits itself to 250 MB, or 500 MB starting with Percona Server for MongoDB 8.3. Audit logs grow until you rotate them, because the Operator doesn’t rotate or delete them.

The log collector and `logrotate` sidecars see the same directory. To collect a file there, add a Fluent Bit input with [`logcollector.configuration`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/persistent-logging.md#configure-log-collector). To rotate it, for example the audit log, add a rule with [`logcollector.logrotate.extraConfig`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/logrotate.md#add-extra-logrotate-configuration).

## Resize the volumes

The journal and log volumes resize like the data volume. Automatic resizing grows the volumes of one type in one StatefulSet: if a log volume of an `rs0` Pod crosses the threshold, all log volumes of `rs0` grow, and the other volumes keep their size. You can’t shrink the journal and log volumes. See [Resize storage](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/scaling-storage-resize.md).

## Remove the log volume

1. Remove `logStorage` from the Custom Resource and apply it. The cluster must use Smart Update.

   The Operator recreates the StatefulSet and restarts the members one at a time, primary last. The logs go back to the data volume.

1. Delete the old log PVCs. The Operator keeps them with the logs they hold, and uses them again if you add `logStorage` later:

   ```bash
   kubectl delete pvc mongod-logs-<statefulset-name>-<N> -n <namespace>
   ```

To turn off the log collector, remove `logStorage` first. The Operator rejects a log volume without the log collector.

**You can’t remove the journal volume.**

## Backups and restores

- **Physical backups** include the journal, and a physical restore restores it to the journal volume. Log volumes keep their content.

- **PVC snapshot backups** also take a snapshot of the journal volume, named `<snapshot-name>-journal`. The backup status lists it in `status.snapshots[].journalSnapshotName`. The provisioner of the journal volume’s StorageClass must be the same CSI driver as for the data volume and the VolumeSnapshotClass. Otherwise, the snapshot backup fails. To restore such a backup, the target cluster must have `journalStorage` for the same member types. To check the drivers, see [PVC snapshot requirements](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-pvc-snapshots.md#requirements).

  Log volumes aren’t snapshotted.

- **Logical backups** don’t change.

## Limitations

- You can’t remove a journal volume once you added it.
- You can’t shrink the journal and log volumes.
- The Operator doesn’t rotate or delete audit log files on the log volume.
- The Operator doesn’t delete old log files or log PVCs when you add or remove the log volume.

## Troubleshooting

### The cluster goes to `error` with `wrong psmdb options`

**Symptom:** after you add an option, the cluster state is `error`, and `status.message` shows one of the following errors.

**Cause and fix:**

| Error                                                                   | Cause                                       | Fix                                                      |
| ----------------------------------------------------------------------- | ------------------------------------------- | -------------------------------------------------------- |
| `dedicated storage requires crVersion 1.24.0 or newer`                  | `crVersion` is older than 1.24.0            | Set `crVersion` to 1.24.0 or later                       |
| `logStorage requires the log collector to be enabled`                   | The log collector is off                    | Set `logcollector.enabled: true`, or remove `logStorage` |
| `journalStorage is not supported with the inMemory storage engine`      | `storage.engine` is `inMemory`              | Remove `journalStorage`                                  |
| `journalStorage requires the data volume to be a persistentVolumeClaim` | The data volume is `emptyDir` or `hostPath` | Remove `journalStorage`                                  |

### The cluster goes to `error` with `requires updateStrategy SmartUpdate`

**Symptom:** `status.message` shows `adding or removing log or journal storage on running pods requires updateStrategy SmartUpdate`. The Pods keep running without the new volume.

**Cause:** the cluster uses `RollingUpdate` or `OnDelete`.

**Fix:** set `updateStrategy` to `SmartUpdate`. The Operator then adds the volume.

### The cluster goes to `error` with `journalStorage can't be disabled`

**Symptom:** after you remove `journalStorage`, `status.message` shows `journalStorage can't be disabled on a running statefulset`. The Pods keep running.

**Cause:** the journal lives on its own volume, and the Operator doesn’t move it back.

**Fix:** add `journalStorage` back to the Custom Resource with its current size.

### A Pod doesn’t start after you add the journal volume

**Symptom:** a Pod stays in `Init:Error` or `Init:CrashLoopBackOff`, and `kubectl logs <pod-name> -n <namespace> -c journal-migration` shows `size mismatch for <file>, keeping the original journal`.

**Cause:** the copy of the journal to the new volume didn’t match the original. The init container keeps the journal on the data volume and stops, so `mongod` doesn’t start with an incomplete journal.

**Fix:**

1. Check that the journal volume has free space and that the storage works: `kubectl describe pvc mongod-journal-<statefulset-name>-<N> -n <namespace>`.
1. Delete the Pod to run the copy again: `kubectl delete pod <pod-name> -n <namespace>`.
1. If the copy keeps failing, contact [Percona support](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/get-help.md). The other members keep running, and the replica set stays available while it has a majority.

### A restore fails with `backup has a journal snapshot`

**Symptom:** a restore from a PVC snapshot backup fails with `backup has a journal snapshot for replset <replset-name> but statefulset <statefulset-name> has no journalStorage`.

**Cause:** the backup was taken with a separate journal volume, and the target cluster has none.

**Fix:** add `journalStorage` to the target cluster, wait until it’s `ready`, and start the restore again.

For other storage problems, see [Troubleshoot storage](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/debug-storage.md).

## Next steps

[Resize storage](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/scaling-storage-resize.md)
