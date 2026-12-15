> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/llms.txt).

# Migrate to the Operator

Move an existing MongoDB deployment into Kubernetes and let the Operator run it from then on. You can migrate from:

- MongoDB Atlas
- A self-hosted MongoDB Community, MongoDB Enterprise Advanced or Percona Server for MongoDB deployment
- Another Kubernetes cluster that runs Percona Operator for MongoDB

## Migration methods

You can migrate using these methods:

- With [Percona ClusterSync for MongoDB (PCSM)](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/clustersync.md)
- With cross-site replication
- With backup and restore

PCSM and cross-site replication are online methods. The source stays available while the data copies, so applications stop only for the cutover. With backup and restore, applications stop until the restore finishes. With Percona Backup for MongoDB and point-in-time recovery, they keep writing until the cutover. With `mongodump`, writes stop from the start of the dump.

### Choose a method

Answer the questions in the diagram to find the method for your deployment:

```
flowchart TD
    A{Is the source<br/>MongoDB Atlas?}
    A -- Yes --> B{Is the cluster<br/>M10 or higher?}
    B -- Yes --> P1[PCSM]
    B -- No --> DUMP[Backup and restore<br/>with mongodump]
    A -- No --> C{Can writes stop<br/>for the whole move?}
    C -- Yes --> BR[Backup and restore]
    C -- No --> D{Do the topology or<br/>the major version change?}
    D -- Yes --> P2[PCSM]
    D -- No --> E{Can source and Kubernetes<br/>members reach each other<br/>in both directions?}
    E -- Yes --> F{Do you want data to flow<br/>in both directions<br/>until cutover?}
    F -- Yes --> CSR[Cross-site replication]
    F -- No --> P4[PCSM]
    E -- No --> P3[PCSM]
```

When the major version and the topology stay the same and the source and Kubernetes members can reach each other, use cross-site replication if you want data to flow in both directions until cutover. Use PCSM if you want to leave the source untouched.

| Method                                                                                                                | Downtime                                                                                                                                                  | Use it when                                                                                                                                                                                                                                                               | Key constraints                                                                                                                                                                                                                                        | Procedure                                                                                                                        |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| [Percona ClusterSync for MongoDB (PCSM)](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/clustersync.md) | Cutover only                                                                                                                                              | - The source is MongoDB Atlas M10 tier or higher, - The topology or the major version changes, - Only the target can reach the source, - The major version and the topology stay the same, and you want to leave the source untouched                                     | - Users and roles aren’t copied. - Some collection types aren’t copied, see [PCSM limitations](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/clustersync.md#limitations). - Backups on the target wait until the migration is finalized | [Migrate with PCSM](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/migration-pcsm.md)                              |
| Cross-site replication                                                                                                | Cutover only                                                                                                                                              | The major version and the topology stay the same, and you want data to flow in both directions until cutover. The source is a self-hosted replica set or sharded cluster that you control. Kubernetes members join it, take over as primary, and the source members leave | - The same MongoDB major version, replica set names and internal authentication keyfile on both sides. - Every member reaches every other member in both directions. - Not for MongoDB Atlas                                                           | [Migrate with cross-site replication](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/migration-replication.md)     |
| Backup and restore                                                                                                    | With PBM and point-in-time recovery, from the cutover until the restore finishes. With `mongodump`, from the start of the dump until the restore finishes | There’s no network path between the sites, a maintenance window is acceptable, or the source is MongoDB Atlas M0 or Flex                                                                                                                                                  | - The target runs the same major version as the source. - From MongoDB Atlas, you recreate users and roles. - Physical and incremental backups need a Percona Server for MongoDB source and a target without data-at-rest encryption                   | [Migrate with backup and restore](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/backups-move-from-external-db.md) |

## Before you start

Whichever method you choose, make these checks. Each guide lists the checks specific to its method.

- **Version:** on the source, find the MongoDB version and Feature Compatibility Version (FCV):

  **Replica set**

  Run these commands on the primary:

  ```javascript
  db.version()
  db.adminCommand({ getParameter: 1, featureCompatibilityVersion: 1 })
  ```

  **Sharded cluster**

  Run these commands on `mongos`:

  ```javascript
  db.version()
  db.getSiblingDB("admin").getCollection("system.version").findOne({ _id: "featureCompatibilityVersion" })
  ```

  Use them to pick the target version. Use the same major version for cross-site replication and for backup and restore. Use the same or higher version for migration with PCSM.

- **Oplog window**, for online methods: the source oplog must hold every change made while the data copies. Check the window with `rs.printReplicationInfo()` and make it longer than the expected copy time. To grow it, use [`replSetResizeOplog`](https://www.mongodb.com/docs/manual/reference/command/replSetResizeOplog/) on a self-hosted source, or set a minimum oplog window in the Atlas cluster settings.

- **MongoDB Enterprise Advanced features:** list the ones you use, such as KMIP encryption at rest, LDAP, Kerberos or auditing. Configure their Percona Server for MongoDB equivalents on the target separately.

- **Ops Manager or Cloud Manager:** copy `mongod.conf` outside the data directory, unmanage the project, clear “Enforce users” and stop the automation agent. Otherwise the agent reverts your changes.

- **Target size:** give the target at least the CPU, memory and storage the source uses today.

- **Cutover plan:** decide how you stop writes, and list every application connection string to change. Until the cutover, you can abandon the migration and keep using the source. After it, there’s no automatic way back.

## Next step

[Migrate with PCSM](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/migration-pcsm.md) [Migrate with cross-site replication](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/migration-replication.md) [Migrate with backup and restore](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/backups-move-from-external-db.md)

New to PCSM? Read [About Percona ClusterSync for MongoDB](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/clustersync.md) to learn how the Operator runs PCSM and what it doesn’t copy. Then [try PCSM within one Kubernetes cluster](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/clustersync-setup.md) on test data before you migrate production data.
