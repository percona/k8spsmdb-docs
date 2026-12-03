> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/llms.txt).

# Backups with cross-site replication

Before the Operator version 1.19.0 [Backups](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups.html) were supported for the primary (managed) cluster only. Now backups can be taken on primary and replica clusters.

Still, backups on cross-site configurations have some specifics.

- Even though you can run backups in unmanaged clusters, you can’t run restores on them.
- Even if the backup is started in primary (managed) cluster, most likely it will be taken from a secondary instance, even if such instance is on a separate cluster, because Percona Backup for MongoDB (PBM) automatically assigns lower priority to primary member to avoid affecting the write performance. Starting with version 1.24.0, the Operator no longer lowers the priority of external members, so a backup can also run on a member in another cluster. To choose the members, set [backup priorities](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/operator.html#backupconfigurationbackupoptionspriority). Don’t set them if you use incremental backups.
- PBM configuration is shared across all clusters. The Operator will reconfigure PBM every time it runs a backup, and setting PBM configuration in one cluster will affect other clusters too. For example, setting `backup.configuration.backupOptions.oplogSpanMin` to 2 in a secondary cluster will be applied to primary cluster as well.

## See also

- [Backup and restore](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/backups.html)
- [About multi-cluster and multi-region deployments](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/replication.html)
- [High availability and topology](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/ha-topology.html)
