> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/llms.txt).

# Log rotation

`logrotate` is a tool to manage the log file growth. MongoDB logs can grow quickly. Without rotation, logs may fill the filesystem and disrupt the database. `logrotate` ensures predictable log retention and disk usage.

When [log collection](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/persistent-logging.md) is enabled, `logrotate` runs in a `logrotate` sidecar container next to the MongoDB container. Each Pod gets its own `logrotate` sidecar, which rotates the log files of that Pod. This applies to replica set and config server Pods. Starting with Operator version 1.23.1, the `logrotate` sidecar also runs in `mongos` Pods.

## How log rotation works

Each Pod keeps two kinds of log files in `/data/db/logs`:

- `mongod.full.log`, or `mongos.full.log` in `mongos` Pods. The log collector writes it. `logrotate` copies and truncates this file and keeps the copies as `mongod.full.log.1`, `mongod.full.log.2.gz` and so on.
- `mongod.log`, or `mongos.log` in `mongos` Pods. The database server writes it. When the server gets the `logRotate` command, it renames the file to `mongod.log.<timestamp>` and starts a new one.

By default, the `logrotate` sidecar runs every hour. On each run, it checks whether `mongod.full.log` is due for rotation: a day has passed since the last rotation, or the file is larger than 500 MB. It skips missing and empty files. When the file is due, the sidecar does the following. In `mongos` Pods, it does the same with the `mongos` files.

1. Rotates `mongod.full.log` and keeps 7 rotated copies. The newest copy stays uncompressed so that you can read it. Older copies are compressed with gzip, and the oldest one is deleted.
1. Connects to the local `mongod` or `mongos` as the `clusterAdmin` [system user](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/system-users.md) and runs `db.adminCommand({ logRotate: 1 })`. The server then starts a new `mongod.log` or `mongos.log`.
1. If the command succeeds, cleans up the `mongod.log.<timestamp>` files: deletes files older than 7 days, keeps at most 7 files, and compresses them. An uncompressed file larger than 500 MiB is shortened to its last 500 MiB before compression.

When the sidecar connects to the server:

- If the cluster uses [TLS](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/TLS.md), the sidecar connects with TLS and the cluster certificates. It checks the server certificate against the certificate authority unless `tls.allowInvalidCertificates` is `true`. It doesn’t check the host name, because it connects to `localhost`.
- It reads the `clusterAdmin` password from the users Secret on every run. After you change the password, rotation keeps working without a restart.
- If the `logRotate` command fails, the sidecar logs an error and `logrotate` exits with an error. `mongod.full.log` is still rotated. See [Troubleshooting](#troubleshooting).

## Configure log rotation

You can customize log rotation if you need different retention, size limits, or want to rotate additional files (for example, audit logs). This gives you predictable disk usage and keeps compliance or troubleshooting logs available for as long as you need.

You can configure log rotation in the following ways:

- Override the default logrotate configuration via the Custom Resource
- Add additional configuration via ConfigMap
- Set a custom log rotation schedule

Regardless of the method you use, after you apply the new configuration, the Operator will restart the database Pods.

### Override the default logrotate configuration

Use the `logcollector.logrotate.configuration` section in the Custom Resource to replace the default `logrotate` configuration completely, for example to keep more copies or to rotate at a smaller size.

Important

1. You must provide the full `logrotate` configuration because the Operator replaces the default configuration with the one you provide. Refer to the [default configuration](https://github.com/percona/percona-server-mongodb-operator/blob/v1.23.1/build/logcollector/logrotate/logrotate.conf) to see the built-in logrotate rules and use it as a guide for your custom settings.

1. Keep the `postrotate` block unchanged. It runs the `logRotate` command with the TLS settings and credentials of the cluster, reports failures, and cleans up the `mongod.log.<timestamp>` files. Without it, `mongod.log` keeps growing. The block calls the `mongodb-log-retention.sh` script, which the Operator adds to the database Pods starting with `crVersion` 1.24.0. If you explicitly set `initImage`, use an Operator image compatible with `crVersion` that includes this helper; see [Init image](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-crversion.md#init-image).

1. The `logcollector.logrotate.configuration` option is a single cluster-wide setting: the same configuration is used by the `logrotate` sidecars in replica set, config server, and `mongos` Pods. It fully replaces the built-in configuration, including the `mongos.full.log` rules.

   In a sharded cluster, if your custom configuration includes only the `/data/db/logs/mongod.full.log` rules, the Operator silently stops rotating `mongos.full.log`. To rotate logs on all Pods, include rules for both files, as shown in the example below.

This example keeps 14 rotated copies and rotates files larger than 200 MB. It also keeps 14 `mongod.log.<timestamp>` files for 14 days: `MAX_COUNT` and `DAYS` set the count and the age for the cleanup script, and `MAX_FILE_KIB` sets the size limit of an uncompressed file in KiB. The changed lines are highlighted:

```yaml
spec:
  logcollector:
    logrotate:
      configuration: |
        /data/db/logs/mongod.full.log {
           daily
           maxsize 200M
           rotate 14
           missingok
           compress
           delaycompress
           notifempty
           copytruncate
           sharedscripts
           postrotate
               export HOME=/tmp
               if [ -d /etc/users-secret ]; then
                   MONGODB_USER=$(cat /etc/users-secret/MONGODB_CLUSTER_ADMIN_USER_ESCAPED) || exit 1
                   MONGODB_PASSWORD=$(cat /etc/users-secret/MONGODB_CLUSTER_ADMIN_PASSWORD_ESCAPED) || exit 1
               fi
               uri="mongodb://${MONGODB_USER}:${MONGODB_PASSWORD}@${MONGODB_HOST}:${MONGODB_PORT}/admin?directConnection=true"
               tls_pem=
               tls_allow_invalid=
               if [ "${MONGODB_TLS_ENABLED:-false}" = true ]; then
                   tls_dir=/etc/mongodb-ssl
                   if [ "${MONGODB_TLS_INSECURE:-false}" = true ]; then
                       tls_allow_invalid=--tlsAllowInvalidCertificates
                   fi
                   tls_pem=/tmp/logrotate-mongosh.pem
                   umask 077
                   cat "$tls_dir/tls.key" "$tls_dir/tls.crt" >"$tls_pem" || exit 1
               fi
               if ! mongosh "$uri" \
                   ${tls_pem:+--tls --tlsAllowInvalidHostnames $tls_allow_invalid --tlsCAFile "$tls_dir/ca.crt" --tlsCertificateKeyFile "$tls_pem"} \
                   --eval 'db.adminCommand({ logRotate: 1 })'; then
                   echo 'ERROR: failed to rotate mongod.log with mongosh' >&2
                   exit 1
               fi
               LOG_PATH=/data/db/logs/mongod.log MAX_FILE_KIB=512000 MAX_COUNT=14 DAYS=14 \
                   bash /opt/percona/logcollector/logrotate/mongodb-log-retention.sh || exit 1
           endscript
        }

        /data/db/logs/mongos.full.log {
           daily
           maxsize 200M
           rotate 14
           missingok
           compress
           delaycompress
           notifempty
           copytruncate
           sharedscripts
           postrotate
               export HOME=/tmp
               if [ -d /etc/users-secret ]; then
                   MONGODB_USER=$(cat /etc/users-secret/MONGODB_CLUSTER_ADMIN_USER_ESCAPED) || exit 1
                   MONGODB_PASSWORD=$(cat /etc/users-secret/MONGODB_CLUSTER_ADMIN_PASSWORD_ESCAPED) || exit 1
               fi
               uri="mongodb://${MONGODB_USER}:${MONGODB_PASSWORD}@${MONGODB_HOST}:${MONGODB_PORT}/admin"
               tls_pem=
               tls_allow_invalid=
               if [ "${MONGODB_TLS_ENABLED:-false}" = true ]; then
                   tls_dir=/etc/mongodb-ssl
                   if [ "${MONGODB_TLS_INSECURE:-false}" = true ]; then
                       tls_allow_invalid=--tlsAllowInvalidCertificates
                   fi
                   tls_pem=/tmp/logrotate-mongosh.pem
                   umask 077
                   cat "$tls_dir/tls.key" "$tls_dir/tls.crt" >"$tls_pem" || exit 1
               fi
               if ! mongosh "$uri" \
                   ${tls_pem:+--tls --tlsAllowInvalidHostnames $tls_allow_invalid --tlsCAFile "$tls_dir/ca.crt" --tlsCertificateKeyFile "$tls_pem"} \
                   --eval 'db.adminCommand({ logRotate: 1 })'; then
                   echo 'ERROR: failed to rotate mongos.log with mongosh' >&2
                   exit 1
               fi
               LOG_PATH=/data/db/logs/mongos.log MAX_FILE_KIB=512000 MAX_COUNT=14 DAYS=14 \
                   bash /opt/percona/logcollector/logrotate/mongodb-log-retention.sh || exit 1
           endscript
        }
```

The `mongos.full.log` rules are required only for sharded clusters. Because of the `missingok` option, `logrotate` skips a file that doesn’t exist in a Pod, so you can use the same configuration for both replica set and sharded clusters.

Apply the configuration:

```bash
kubectl apply -f deploy/cr.yaml -n <namespace>
```

### Add extra logrotate configuration

You can pass additional configuration options for the default logrotate configuration via a ConfigMap or a Secret. Use `logcollector.logrotate.extraConfig.name` to load an additional `.conf` file from a ConfigMap or Secret. The file name must end with `.conf`.

Important

The `mongodb.conf` name is reserved for the main configuration and you must not use it in your custom ConfigMap or Secret.

For example, you want to also rotate audit log files. Here’s how to provide this additional configuration.

1. Create a ConfigMap configuration file. For example, `auditlog.yaml`.

   ```yaml
   apiVersion: v1
   kind: ConfigMap
   metadata:
     name: logrotate-custom
   data:
     custom.conf: |
       /data/db/logs/*.json {
          minsize 10K
          maxsize 20K
          rotate 10
          missingok
          nocompress
          notifempty
          sharedscripts
          copytruncate
         }
   ```

1. Create the ConfigMap:

   ```bash
   kubectl apply -f auditlog.yaml
   ```

1. Reference the ConfigMap in your Custom Resource and specify the path to audit logs:

   ```yaml
   spec:
     # ...
     replsets:
     - name: rs0
       size: 1
       configuration: |
         auditLog:
           destination: file
           format: JSON
           path: /data/db/audit/audit.json
     logcollector:
       logrotate:
         extraConfig:
           name: logrotate-custom
   ```

1. Apply the configuration:

   ```bash
   kubectl apply -f deploy/cr.yaml -n <namespace>
   ```

### Set a custom schedule

By default, the `logrotate` sidecar runs every hour, at the start of the hour: `0 * * * *`. On each run, the rotation rules decide whether a file is rotated: by default, once a day or when the file is larger than 500 MB. If you run the sidecar less often, it also checks the file size less often, and files can grow past the limit.

Use the `logcollector.logrotate.schedule` option in the Custom Resource to set a custom rotation schedule. The value is a five-field [crontab expression](https://en.wikipedia.org/wiki/Cron) : minute, hour, day of month, month, and day of week. For example, set the new rotation time to 2:15 a.m. every Sunday:

```yaml
spec:
  logcollector:
    logrotate:
      schedule: "15 2 * * 0"   # 2:15 a.m. every Sunday
```

Apply the configuration:

```bash
kubectl apply -f deploy/cr.yaml -n <namespace>
```

## Troubleshooting

### `mongod.log` keeps growing

**Symptom:** `mongod.log` or `mongos.log` in `/data/db/logs` keeps growing, and no new `mongod.log.<timestamp>` files appear. The `logrotate` container logs show `ERROR: failed to rotate mongod.log with mongosh` or `ERROR: failed to rotate mongos.log with mongosh`.

**Cause:** the `logRotate` command fails. A common cause is a custom `logrotate.configuration` based on the default configuration of an earlier Operator version. It doesn’t connect with TLS and doesn’t read the current password from the users Secret.

**Fix:**

1. Check the `logrotate` container logs for the reason:

   ```bash
   kubectl logs <pod-name> -c logrotate -n <namespace>
   ```

1. If you set `logcollector.logrotate.configuration`, remove any old `prerotate` blocks that run `logRotate` and add the `postrotate` blocks from the new default configuration, replacing any existing rotation `postrotate` blocks. See [Override the default logrotate configuration](#override-the-default-logrotate-configuration).

1. If the logs show an authentication error, check the `clusterAdmin` user in the users Secret. See [System users](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/system-users.md).

## See also

- [Log collection](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/persistent-logging.md)
- [Scaling and storage](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/scaling-about.md)
- [Security](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/security.md)
