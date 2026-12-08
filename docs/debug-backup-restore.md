# Troubleshoot backups and restores

You can troubleshoot failed backups or restores by checking the status of backup and restore objects, reviewing Percona Backup for MongoDB (PBM) agent logs, and verifying storage and cluster configuration.

Percona Operator for MongoDB uses PBM as a `backup-agent` sidecar in every database Pod. Backup and restore work through PBM control collections. For an overview of the flow, see [How backup and restore work](backups.md#how-backup-and-restore-work).

The overall troubleshooting workflow looks like this:

1. Check the object status. Use `kubectl get psmdb-backup` or `kubectl get psmdb-restore` to see the current state.
2. Review error details. Use `kubectl describe` or `kubectl get ... -o yaml` and check the `status.error` field.
3. Find which Pod ran the operation. For backups, use the `status.pbmPods` field.
4. Check PBM logs. View logs from the `backup-agent` container (logical backups and restores) or from the `mongod` container and `/data/db/pbm-restore-logs` (physical restores).
5. Verify configuration. Ensure storage settings, credentials, and the cluster `PBMReady` condition are correct.

Refer to the following sections for details. For status field reference, see [Custom resource statuses](cr-statuses.md).

Export your namespace so the commands below can use it. Replace `<namespace>`
with your value:

```bash
export NAMESPACE=<namespace>
```

## Backups

### Check backup status

Start by checking the status of your backup objects:

```bash
kubectl get psmdb-backup -n $NAMESPACE
```

This shows you all backup objects with their current state. The `STATUS` column indicates whether a backup succeeded, failed, or is in progress. A successful backup has the `ready` status.

??? example "Example output"

    ```{.text .no-copy}
    NAME      CLUSTER           STORAGE      DESTINATION                         TYPE      SIZE       STATUS   COMPLETED   AGE
    backup1   my-cluster-name   s3-us-west   s3://my-bucket/2025-09-23T10:34:59Z logical   105.44MB   ready    43s         43s
    backup2   my-cluster-name   s3-us-west                                       logical              error               2m
    ```

### Check backup error details

When a backup fails, use `kubectl describe` or inspect the full object to get detailed error information:

```bash
kubectl describe psmdb-backup <backup-name> -n $NAMESPACE
```

```bash
kubectl get psmdb-backup <backup-name> -n $NAMESPACE -o yaml
```

The `Status` section contains the `State` and `Error` fields that explain why the backup failed.

??? example "Example error output"

    ```{.text .no-copy}
    Name:         backup2
    Namespace:    default
    ...
    Status:
      Error:         unable to get storage 'missing-storage'
      State:         error
      Storage Name:  missing-storage
      Type:          logical
    ```

Common error scenarios include:

* **Storage not found**: The storage name specified in the backup doesn’t exist in `spec.backup.storages` of the cluster Custom Resource
* **Authentication failures**: Invalid credentials for accessing cloud storage
* **Network issues**: Problems connecting to the storage service
* **PBM not ready**: PBM agents or storage configuration are not ready yet (check the cluster `PBMReady` condition)

### Check PBM readiness on the cluster

Before you start a backup, confirm that PBM is ready on the cluster:

```bash
kubectl get psmdb <cluster-name> -n $NAMESPACE \
  -o jsonpath='{range .status.conditions[?(@.type=="PBMReady")]}{.type}{"\n"}{.status}{"\n"}{.reason}{"\n"}{.message}{"\n"}{end}'
```

If `PBMReady` is `False`, resolve the reported reason before retrying the backup. See [Custom resource statuses](cr-statuses.md#conditions) for condition details.

### Find the Pod that ran the backup

Each backup object records which Pod ran PBM for the operation. Retrieve the Pod map as follows:

```bash
kubectl get psmdb-backup <backup-name> -n $NAMESPACE -o jsonpath='{.status.pbmPods}'
```

You can also inspect the full status:

```bash
kubectl get psmdb-backup <backup-name> -n $NAMESPACE -o yaml
```

Look for the `pbmPods` field.

The keys of `pbmPods` are replica set names, and the values are the host and port of the `mongod` node that PBM used. The first part of the hostname is the Pod name:

```{.text .no-copy}
{"cfg":"my-cluster-name-cfg-1.my-cluster-name-cfg.<namespace>.svc.cluster.local:27017","rs0":"my-cluster-name-rs0-2.my-cluster-name-rs0.<namespace>.svc.cluster.local:27017"}
```

In this example, check the `my-cluster-name-cfg-1` and `my-cluster-name-rs0-2` Pods.

### View backup-agent logs

To see detailed logs from the Pod that ran the backup, check the `backup-agent` container:

```bash
kubectl logs pod/<pod-name> -c backup-agent -n $NAMESPACE
```

For example:

```bash
kubectl logs pod/my-cluster-name-rs0-2 -c backup-agent -n $NAMESPACE
```

These logs show PBM backup execution, including storage uploads and any errors that occurred.

Starting with version 1.24.0, the backup agent checks the MongoDB server certificate when [`tls.allowInvalidCertificates`](operator.md#tlsallowinvalidcertificates) is `false`. If the log reports `tls: failed to verify certificate`, the certificate is untrusted or the hostname does not match. Fix the certificate, or set the option back to `true`. See [Turn on server certificate checks](TLS.md#turn-on-server-certificate-checks).

You can also run PBM diagnostics inside the container. See [Exec into the container](debug-shell.md) and the [PBM troubleshooting guide :octicons-link-external-16:](https://docs.percona.com/percona-backup-mongodb/troubleshoot/troubleshooting.html).

### Backups or restores fail with an access error with temporary S3 credentials

**Symptom:** backups or restores to Amazon S3 or MinIO fail with HTTP status 403 or an expired token error, although the IAM policy allows access to the bucket. The Secret holds temporary credentials, for example from AWS Security Token Service.

**Cause:** the Secret has no `AWS_SESSION_TOKEN` key, the credentials have expired, or the Operator version is earlier than 1.24.0 and doesn't pass the token to PBM.

**Fix:**

1. Check that the Secret has the `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` and `AWS_SESSION_TOKEN` keys. The command lists the keys without their values:

    ```bash
    kubectl describe secret <secret-name> -n $NAMESPACE
    ```

2. Request new credentials and update the Secret. See [Use temporary credentials](backups-storage-s3.md#use-temporary-credentials) for how the Operator applies them.
3. If the Operator version is earlier than 1.24.0, [upgrade the Operator](update-operator.md).

### An incremental backup fails with `NoSuchKey`

**Symptom:** an `incremental` backup goes to `error`, and the error contains `get backup files: create backupCursor: (NoSuchKey) 2: No such file or directory`.

**Cause:** the increment ran on another member than the `incremental-base` backup of its chain, usually because `backup.configuration.backupOptions.priority` is set or changed. Only the member that made the base backup can make its increments.

**Fix:**

1. If the Operator version is earlier than 1.24.0, [upgrade the Operator](update-operator.md) so it no longer generates backup priorities.
2. Remove `backup.configuration.backupOptions.priority` from the Custom Resource and apply it.
3. Start a new chain with an `incremental-base` backup. See [Make an on-demand backup](backups-ondemand.md).

## Restores

### Check restore status

To check the status of restore operations, run:

```bash
kubectl get psmdb-restore -n $NAMESPACE
```

This shows all restore objects with their current state. A successful restore has the `ready` status.

??? example "Example output"

    ```{.text .no-copy}
    NAME       CLUSTER           STATUS    AGE
    restore1   my-cluster-name   error     5m56s
    restore2   my-cluster-name   ready     5m37s
    ```

### Check restore error details

When a restore fails, use the `kubectl describe` command or inspect the full object:

```bash
kubectl describe psmdb-restore <restore-name> -n $NAMESPACE
```

```bash
kubectl get psmdb-restore <restore-name> -n $NAMESPACE -o yaml
```

The `Status` section contains the `State` and `Error` fields that explain why the restore failed.

??? example "Example error output"

    ```{.text .no-copy}
    Name:         restore1
    Namespace:    default
    ...
    Status:
      Error:  backup not found
      State:  error
    ```

Common restore error scenarios include:

* **Backup not found**: The backup specified in the restore doesn’t exist
* **Storage access issues**: Problems reading from the backup storage location
* **Cluster state conflicts**: The cluster is not in a state that allows restore
* **Insufficient resources**: Not enough disk space or memory to complete the restore

### View restore logs

How you view restore logs depends on the restore type.

#### Logical restore

For a logical restore, PBM runs in the `backup-agent` sidecar. Check logs from a replica set Pod:

```bash
kubectl logs pod/<pod-name> -c backup-agent -n $NAMESPACE
```

#### Physical restore

For a physical restore, the Operator moves PBM into the `mongod` container and removes the `backup-agent` sidecar for the duration of the restore. Check `mongod` logs:

```bash
kubectl logs pod/<pod-name> -c mongod -n $NAMESPACE
```

PBM also stores logs for the latest restore under `/data/db/pbm-restore-logs` inside the data directory. You can inspect them by executing into the `mongod` container:

```bash
kubectl exec -it <pod-name> -c mongod -n $NAMESPACE -- ls -la /data/db/pbm-restore-logs
```

PBM keeps only the latest restore logs because it cleans up the data directory during the process.

### All Pods terminate when a physical or snapshot restore starts

Starting with Operator 1.24.0, a physical or PVC snapshot restore deletes the replica set and config server replica set Pods together, after it stops the `mongos` and arbiter Pods. This is expected, and you don't need to take any action. See [Downtime to expect](backups-restore.md#downtime-to-expect).

To watch the restore, run:

```bash
kubectl get psmdb-restore -n $NAMESPACE
```

### Restore stays in the `waiting` state

A physical or PVC snapshot restore can stay in the `waiting` state while `status.error` remains empty. This happens when at least one replica set member is not ready, for example because its Pod can't be scheduled. The Operator has no timeout for this wait. If only one member is down, the Operator has already stopped the healthy members.

The Operator log repeats `Waiting for statefulsets to be ready before restore` or `Waiting for pbm-agent.` while it waits.

To recover, bring the missing member back:

1. Check the Operator log for the waiting message:

    ```bash
    kubectl logs deploy/<operator-deployment-name> -n $NAMESPACE
    ```

2. Find the Pods that are not ready and check why:

    ```bash
    kubectl get pods -n $NAMESPACE
    kubectl describe pod <pod-name> -n $NAMESPACE
    ```

3. Fix the cause, for example free up resources or restore the node the Pod needs.

The restore continues without further action once all members are ready.

### If a physical restore fails

If a physical restore fails, the Operator does not roll back the changes it made when preparing for the restore. You must either retry the restore or delete the StatefulSet yourself to return the cluster to its normal configuration. Deleting the StatefulSet can revert the cluster to its pre-restore configuration, but data loss or corruption is still possible depending on when the failure occurred.

The Operator cannot guarantee data consistency after a failed restore because it does not know at which stage the failure happened. Data can be lost, corrupted, incomplete, or only partially restored.

See also [If a physical restore fails](backups-restore.md#if-a-physical-restore-fails) in the restore guide.

### A Pod is in `CrashLoopBackOff` after a physical or snapshot restore

**Symptom:** a physical, incremental or PVC snapshot restore is `ready`, but one `mongod` Pod, often a config server Pod, goes into `CrashLoopBackOff` soon after the Pods start again. The cluster stays in `initializing`. The log of the previous `mongod` container ends with a fatal assertion `31049`:

```bash
kubectl logs <pod-name> -c mongod --previous -n $NAMESPACE | grep 31049
```

??? example "Sample output"

    ```{.text .no-copy}
    {"t":{"$date":"2026-12-08T12:24:19.074+00:00"},"s":"F",  "c":"ASSERT",   "id":23093,   "svc":"S", "ctx":"BackgroundSync","msg":"Fatal assertion","attr":{"msgid":31049,"error":"UnrecoverableRollbackError: No stable timestamp available to recover to. Initial data timestamp: Timestamp(1796732637, 1), Stable timestamp: Timestamp(0, 0)", ...}}
    ```

**Cause:** after the restore, the members start one by one. One member can become primary for a moment and write to its oplog before the other members can reach it. When another member becomes primary, the first member has to roll back that write. The restored data has no stable checkpoint to roll back to, so `mongod` stops, and it stops again on every start. The restored data on the other members is not affected. See [PBM-1554 :octicons-link-external-16:](https://perconadev.atlassian.net/browse/PBM-1554).

**Fix:** recreate the affected member with an empty volume. It then runs an [initial sync](glossary.md#initial-sync) from the other members. The data on the member's volume is deleted. **Do this for one member at a time, and only while the rest of the replica set has a primary and a majority.**

1. Check that the other members of the affected replica set are healthy. Open [mongosh](connection-secrets.md#open-an-interactive-shell-with-mongosh), connecting to a healthy member of the affected shard or config server replica set (`cfg`), not through `mongos`. Authenticate as a user authorized to run `replSetGetStatus`, and run `rs.status()`. One member must be `PRIMARY`, and together with the `SECONDARY` members it must be a majority of the replica set.

2. Delete the PVC and the Pod of the affected member:

    ```bash
    kubectl delete pvc mongod-data-<pod-name> -n $NAMESPACE --wait=false
    kubectl delete pod <pod-name> -n $NAMESPACE
    ```

    The `--wait=false` option keeps the first command from blocking while the Pod still uses the claim. The StatefulSet recreates the Pod with a new, empty PVC.

3. Wait until the recreated member is `SECONDARY` in `rs.status()`. For up to a minute, the other members can report it as `not reachable/healthy` with `Host not found` while DNS catches up. The initial sync takes longer for a larger data set. `kubectl get psmdb` can show `ready` before the initial sync finishes.

## See also

* [Backup and restore](backups.md)
