> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/llms.txt).

# Persistent logging

In a distributed Kubernetes environment, it’s often difficult to debug issues because logs are tied to the lifecycle of individual Pods and containers. If a Pod fails and restarts, its logs are lost, making it hard to identify the root cause of an issue.

Percona Operator for MongoDB addresses this challenge with **persistent logging**, ensuring logs are stored persistently, independent of the Pods. This approach helps ensure that logs are available for review even after a Pod restarts.

The Operator uses [Fluent Bit](https://fluentbit.io/) , a lightweight log processor with versatile output plugins and forwarding features, to collect logs. Fluent Bit runs as a `logs` sidecar container alongside the database container in a Pod, adds metadata to the collected logs, and saves them in a single log file in the `/data/db/logs/` directory. When this directory is backed by a Persistent Volume Claim (PVC), logs persist across Pod restarts and remain available for later debugging.

See [What gets collected](#what-gets-collected) below — this works differently depending on the Pod type.

Logs are also streamed to standard output, making them accessible via the `kubectl logs` command for quick troubleshooting. For example, to view MongoDB logs, run:

```bash
kubectl logs my-cluster-name-rs0-0 -c logs
```

A `logrotate` sidecar container runs next to the `logs` container and rotates the collected log file. By default, the sidecar runs every hour and rotates the file once a day or when it is larger than 500 MB. It keeps 7 rotated copies and compresses all but the newest one. See [Log rotation](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/logrotate.md) for details.

Logs of all other containers in the Pods are ephemeral, meaning they will not persist after a Pod restart.

## What gets collected

### For replica set and config server Pods

Fluent Bit gathers logs from the `mongod` container and saves them to the `/data/db/logs/mongod.full.log` file. By default, the file is stored on the same PVC as the MongoDB data, so logs persist across Pod restarts without any additional configuration. Alternatively, you can store the logs on a PVC of their own starting with Operator version 1.24.0, so that they can’t fill the data volume. See [Use separate volumes for the journal and logs](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/storage-journal-logs.md).

### For mongos Pods

Version added: [1.23.1](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/RN/Kubernetes-Operator-for-PSMONGODB-RN1.23.1.md)

Important

Enabling log collection alone does not persist `mongos` logs. You must configure the storage for the `mongos` Pod in the `sharding.mongos.logs.persistentVolumeClaim` subsection of the Custom Resource. Otherwise, the Operator stores `mongos` logs on an `emptyDir` volume and they are lost when the Pod restarts.

In a sharded cluster, the Operator also adds the `logs` and `logrotate` sidecar containers to `mongos` Pods when log collection is enabled. Fluent Bit gathers logs from the `mongos` container and saves them to the `/data/db/logs/mongos.full.log` file.

`mongos` Pods don’t store data, so they have no PVC by default. To keep `mongos` logs across Pod restarts, configure a dedicated PVC for them in the `sharding.mongos.logs.persistentVolumeClaim` subsection of the Custom Resource. For example:

```yaml
spec:
  logcollector:
    enabled: true
  sharding:
    mongos:
      logs:
        persistentVolumeClaim:
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 1Gi
```

The `resources.requests.storage` option is required. See the [Custom Resource reference](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/operator.md#shardingmongoslogspersistentvolumeclaimresourcesrequestsstorage) for all available options.

The Operator creates one PVC per `mongos` Pod. PVCs are named `mongos-logs-<cluster-name>-mongos-<ordinal>`, for example, `mongos-logs-my-cluster-name-mongos-0`. Check them with this command:

```bash
kubectl get pvc -l app.kubernetes.io/component=mongos -n <namespace>
```

Adding or removing the `sharding.mongos.logs.persistentVolumeClaim` subsection makes the Operator re-create the `mongos` StatefulSet and restart `mongos` Pods one by one.

To view the collected `mongos` logs, run:

```bash
kubectl logs my-cluster-name-mongos-0 -c logs
```

Starting with version 1.24.0, the Operator can grow the `mongos` log PVCs automatically when their usage reaches the threshold, using the same settings as for the data volumes. See [Resize storage automatically](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/scaling-storage-resize.md#resize-storage-automatically). To resize them yourself, see [Resize storage yourself](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/scaling-storage-resize.md#resize-storage-yourself).

## Configure log collector

Cluster-level logging is enabled by default and is controlled with the `logcollector.enabled` key in the `deploy/cr.yaml` Custom Resource manifest.

You can additionally configure Fluent Bit using the `logcollector.configuration` subsection in the `deploy/cr.yaml` Custom Resource manifest. This allows you to define custom filters or output plugins to suit your specific logging and monitoring needs.

Note that when you add a new configuration to the `logcollector.configuration`, this triggers a Smart Update.

## Disable log collection

To disable log collection, set `logcollector.enabled` to `false` in the Custom Resource and apply it. The Operator removes the `logs` and `logrotate` sidecar containers from the Pods.

Disabling log collection doesn’t delete the `mongos` log PVCs or the logs stored on them. The PVCs and their data remain in the namespace until you delete them. While the `sharding.mongos.logs.persistentVolumeClaim` subsection is set, the PVCs stay attached to `mongos` Pods, but `mongos` logs are no longer written to them.

## See also

- [Log rotation](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/logrotate.md)
- [Resize storage](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/scaling-storage-resize.md)
- [Delete the database cluster](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/delete.md#delete-the-database-cluster)
