> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/llms.txt).

# Log rotation

`logrotate` is a tool to manage the log file growth. MongoDB logs can grow quickly. Without rotation, logs may fill the filesystem and disrupt the database. `logrotate` ensures predictable log retention and disk usage.

When [log collection](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/persistent-logging.md) is enabled, `logrotate` runs in a `logrotate` sidecar container next to the MongoDB container. Each Pod gets its own `logrotate` sidecar, which rotates the log file of that Pod:

- replica set and config server Pods: `/data/db/logs/mongod.full.log`
- `mongos` Pods: `/data/db/logs/mongos.full.log` (starting with Operator version 1.23.1)

Both log files are rotated under the same default policy. By default, `logrotate` in Percona Operator for MongoDB works as follows:

- Rotates the log file daily.
- If the log file exceeds 100 MB, it will be rotated on the next run, regardless of the schedule.
- Keeps up to 7 rotated log files.
- Skips missing or empty log files.
- Leaves rotated logs uncompressed.
- Copies the current file to the rotated file and then truncates this file to zero in place.
- Ensures pre-rotation scripts run only once per rotation with `sharedscripts`.
- Before rotating, performs the following in the `prerotate` script:
- Runs the `db.adminCommand({ logRotate: 1 })` command against the local `mongod` or `mongos` instance so that it closes its current log and starts a new one.
- Deletes any `mongod.log.*` files (for `mongod`) or `mongos.log.*` files (for `mongos`) in `/data/db/logs/` that are older than 7 days.

## Configure log rotation

You can customize log rotation if you need different retention, size limits, or want to rotate additional files (for example, audit logs). This gives you predictable disk usage and keeps compliance or troubleshooting logs available for as long as you need.

You can configure log rotation in the following ways:

- Override the default logrotate configuration via the Custom Resource
- Add additional configuration via ConfigMap
- Set a custom log rotation schedule

Regardless of the method you use, after you apply the new configuration, the Operator will restart the database Pods.

### Override the default logrotate configuration

Use the `logcollector.logrotate.configuration` section in the Custom Resource to completely override the default `logrotate` settings. For example, you can configure it to rotate logs when their size is between 100 KB (minimum) and 200 MB (maximum).

Important

1. You must provide the full `logrotate` configuration because the Operator replaces the default configuration with the one you provide. Refer to the [default configuration](https://github.com/percona/percona-server-mongodb-operator/blob/v1.23.1/build/logcollector/logrotate/logrotate.conf) to see the built-in logrotate rules and use it as a guide for your custom settings.

1. The `logcollector.logrotate.configuration` option is a single cluster-wide setting: the same configuration is used by the `logrotate` sidecars in replica set, config server, and `mongos` Pods. It fully replaces the built-in configuration, including the `mongos.full.log` rules.

   In a sharded cluster, if your custom configuration includes only the `/data/db/logs/mongod.full.log` rules, the Operator silently stops rotating `mongos.full.log`. To rotate logs on all Pods, include rules for both files, as shown in the example below.

Here’s an example configuration:

```yaml
spec:
  logcollector:
    logrotate:
      configuration: |
        /data/db/logs/mongod.full.log {
           daily
           minsize 100K
           maxsize 200M
           rotate 7
           missingok
           nocompress
           notifempty
           copytruncate
           sharedscripts
           prerotate
               # rotate mongod.log using 'db.adminCommand({ logRotate: 1 })'
               mongosh "mongodb://${MONGODB_USER}:${MONGODB_PASSWORD}@${MONGODB_HOST}:${MONGODB_PORT}/admin" \
                       --eval 'db.adminCommand({ logRotate: 1 })'
               find /data/db/logs/ -type f -name 'mongod.log.*' -mtime +7 -delete
           endscript
        }

        /data/db/logs/mongos.full.log {
           daily
           minsize 100K
           maxsize 200M
           rotate 7
           missingok
           nocompress
           notifempty
           copytruncate
           sharedscripts
           prerotate
               # rotate mongos.log using 'db.adminCommand({ logRotate: 1 })'
               mongosh "mongodb://${MONGODB_USER}:${MONGODB_PASSWORD}@${MONGODB_HOST}:${MONGODB_PORT}/admin" \
                       --eval 'db.adminCommand({ logRotate: 1 })'
               find /data/db/logs/ -type f -name 'mongos.log.*' -mtime +7 -delete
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

Starting with version 1.22.0, the default logrotate schedule changed from running once per hour to running once per day.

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

## See also

- [Scaling and storage](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/scaling-about.md)
- [Security](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/security.md)
