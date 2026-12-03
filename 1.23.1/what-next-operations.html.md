> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/llms.txt).

# What’s next for operators

The cluster is running. These are the tasks that keep it running.

- **[Configure backups](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-configure.md)** — Set up storage, then [run scheduled backups](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-scheduled.md) and define retention.
- **[Restore from a backup](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-restore.md)** — Restore on the same cluster or [provision a new cluster from a backup](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups-restore.md#restore-on-a-new-cluster).
- **[Monitor the database and Kubernetes](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/monitoring.md)** — Use PMM [to monitor the database](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/monitoring.md) and [Kubernetes](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/monitor-kubernetes.md) health and performance for full observability.
- **[Set up persistent logging](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/persistent-logging.md)** — Retain and rotate logs for troubleshooting.
- **[Scale the cluster](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/scaling.md)** — Add replica set members or plan for [sharding](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/sharding.md) when you need more capacity.
- **[Upgrade the Operator and database](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update.md)** — Keep the [Operator](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-operator.md) and [Percona Server for MongoDB](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/update-db.md) up to date.
- **Secure your data** — [Encrypt client and server-side traffic](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/TLS.md) either with the [cert-manager](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/tls-cert-manager.md) or [manual certificates](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/tls-manual.md). Configure [data-at-rest encryption](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/encryption.md) to ensure data safety when it is written on disk.
- **[Control Pod placement](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/constraints.md)** — Use affinity and anti-affinity so Pods run on the right nodes.
- **[Plan multi-region or disaster recovery](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/replication-plan-deployment.md)** — Replicate across sites and [fail over](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/replication-failover.md) when needed.
- **[Remove a deployment](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/delete.md)** — Delete a test cluster or decommission an environment.

You can also operate the Operator and database via the [Open Everest](https://openeverest.io/docs/) web interface. Navigate to the **Get started with Open Everest** guide in the Open Everest documentation to try it.

Building an application against the cluster rather than operating it? See [What’s next for developers](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/what-next.md).
