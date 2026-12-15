> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/llms.txt).

# About multi-cluster and multi-region Percona Operator for MongoDB deployments

MongoDB is built for distributed resilience — and Percona Operator for MongoDB unlocks that power across clusters and regions.

This section introduces two powerful deployment models — **multi-cluster** and **multi-region**. It also explains how to configure cross-site replication using the Operator. You’ll learn how to structure your clusters, understand the roles of Main and Replica sites, and set up secure, synchronized Percona Server for MongoDB clusters across environments with the Operator.

## Deployment models: Multi-cluster vs Multi-region

At a glance, both models involve running Percona Server for MongoDB nodes across multiple environments. But their goals, scope, and setup differ.

- **Multi-cluster** deployments span multiple Kubernetes clusters, typically within the same cloud provider or region. This model is ideal for high availability or staging/production isolation.
- **Multi-region** deployments extend MongoDB across geographically distributed data centers or cloud regions. This setup supports disaster recovery, latency optimization, and jurisdictional data control.

While the underlying mechanics such as replica sets, TLS, and service exposure are similar, multi-region deployments introduce additional complexity around DNS, network reachability, and manual configuration.

### Cross-site replication

To maintain the same set of data in clusters within multi-cluster or multi-region deployment, the Operator uses the **cross-site replication**. This means that one cluster is the Main site and another one(s) - the Replica site(s).

The following diagram shows how the data is replicated between the sites.

*Image: image*

- **Main site**: This is the authoritative cluster. It runs the primary node which accepts the write traffic. The Operator fully controls this site, managing the replica set configuration, backups, user credentials and other operations.
- **Replica site**: These are secondary clusters that host MongoDB nodes and replicate data from the Main site. The Operator deploys this site in passive mode and doesn’t control the replica set configuration there. The passive mode is set by the `unmanaged: true` flag in the Custom Resource.

This separation ensures consistency and avoids conflicts when managing distributed deployments.

#### Unmanaged mode

With `unmanaged: true`, the Operator deploys the `mongod` Pods, their Services and Secrets, but doesn’t configure the replica set. The Pods join the replica set of the Main site: through `replsets.externalNodes` when the Operator manages the Main site, or with `rs.add()` on the primary of a replica set outside the Operator. The Pods need the same internal authentication keyfile as that replica set. They copy its `admin` database, so the Operator’s system users must exist there with the passwords from the users Secret of the Replica site.

When you set `unmanaged: false`, the Operator takes over the replica set configuration. It keeps the host names you set in `replsetOverrides` and removes every member that isn’t one of its Pods or listed in `externalNodes`.

### Voting members across sites

MongoDB needs an **odd number of voting members** in each replica set for reliable primary elections. When you interconnect Main and Replica sites, you typically add remote members through `replsets.externalNodes` and keep the total voter count odd. Common approaches:

- Add an even number of remote data-bearing members as voting, and one remote member as non-voting (`votes: 0`, `priority: 0`). The main [Interconnect sites](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/replication-interconnect.md) guide uses this pattern.
- Add an **external arbiter** as a voting member (`arbiterOnly: true`, `votes: 1`, `priority: 0`). The arbiter stores no data and cannot become primary, but it participates in elections. This is useful for a Primary-Secondary-Arbiter (PSA) layout distributed across data centers, or for two data-bearing sites plus a third arbiter site.

For a full example that deploys two data-bearing clusters and an arbiter site, then registers the arbiter on the Main site, see [Splitting a replica set across multiple data centers](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/replication-multi-dc.md).

## Disaster recovery or migration

Cross-site replication serves two goals. The mechanism is the same, but the end state differs:

|                    | Disaster recovery                                                                                                   | Migration                                                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Goal               | Keep a standby copy at another site                                                                                 | Move a deployment into the Operator                                                                                          |
| End state          | Both sites stay connected                                                                                           | Only the target stays. The source is decommissioned                                                                          |
| Kubernetes members | Stay unmanaged on the Replica site                                                                                  | Unmanaged only until the handover. Then the Operator manages them                                                            |
| Last step          | None. The sites keep replicating                                                                                    | Move the primary, remove the source members and hand the replica set to the Operator                                         |
| Guide              | [Plan your deployment](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/replication-plan-deployment.md) | [Migrate with cross-site replication](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/migration-replication.md) |

This section covers disaster recovery and other long-lived multi-site setups. To compare all ways to move into the Operator, see [Migrate to the Operator](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/migration.md).

## Why to use multi-cluster or multi-region?

Choosing the right topology depends on your goals. Here are common use cases that you can achieve with these models:

- High availability - Spread MongoDB nodes across clusters to avoid single points of failure. If one cluster goes down, others remain operational.
- Staging vs Production Isolation - Run isolated environments with shared data topology. Test changes safely without impacting production.
- Disaster recovery - Replicate data across regions to survive outages. Even if an entire data center fails, your application stays online.
- Geo-distributed applications - Serve users from the nearest region to reduce latency and improve experience.
- Compliance isolation - Keep data within specific jurisdictions to meet regulatory requirements.

## Choose a path

| Your goal                                                                                                                                          | Go to                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Haven’t decided your topology yet                                                                                                                  | [Plan your deployment](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/replication-plan-deployment.md)                          |
| Both sites are on Kubernetes, on a cloud that supports Multi-cluster Services (GKE/EKS)                                                            | [Multi-cluster Services](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/replication-mcs.md)                                    |
| Already running a cluster and want to turn on Multi-cluster Services for it                                                                        | [Apply MCS to an existing cluster](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/replication-apply-mcs-existing.md)           |
| A site lives outside Kubernetes, or you want manual, vendor-neutral control over cross-site membership instead of relying on a cloud’s MCS support | [Splitting a replica set across multiple data centers](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/replication-multi-dc.md) |
| Need to switch over or fail over to the Replica site                                                                                               | [Fail over services to the Replica site](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/replication-failover.md)               |
| Backing up a cross-site deployment                                                                                                                 | [Backups with cross-site replication](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/replication-backups.md)                   |

## Limitations

- Setting `clusterServiceDNSMode` to `ServiceMesh` cannot be combined with multi-cluster Services - the two are mutually exclusive.
- Point-in-time recovery requires oplog on a single main storage. See [Multiple storages for backups](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/multi-storage.md).
- Cross-site deployments depend on every site resolving the others’ hostnames. Review [Networking and external access](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/expose.md) before you interconnect sites.

For the full list, see [Known limitations](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/limitations.md).

## Next steps

[Plan your deployment](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/replication-plan-deployment.md)
