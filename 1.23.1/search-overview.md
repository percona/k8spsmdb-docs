> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/llms.txt).

# About full-text and vector search

Version added: [1.23.0](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/RN/Kubernetes-Operator-for-PSMONGODB-RN1.23.0.md)

Tech preview

Search capabilities feature is in the tech preview stage. We don’t recommend using it in production yet, but we encourage you to try it in a staging or testing environment and share your feedback. Your feedback helps us shape the feature in future releases.

Percona Search for MongoDB is a search engine that enables you to run [vector search](https://www.mongodb.com/docs/vector-search/) and [full-text search](https://www.mongodb.com/docs/search/) queries in Percona Server for MongoDB managed by the Operator.

- **Full-text search** finds documents by matching keywords and phrases in the text.
- **Vector search** finds documents by meaning. It compares numerical representations (embeddings) of content, such as text or images so that results can be relevant even when they don’t share the same words.

You get the same capability that MongoDB Atlas customers and self-managed upstream users already have. The Operator automates the deployment and lifecycle of search, providing the same experience it offers for Percona Server for MongoDB clusters.

## What you can achieve with Percona Search for MongoDB

Typical use cases include:

- **Semantic search** — find documents that are close in meaning to a query, even when they don’t share the same keywords
- **Hybrid search** — combine vector search with full-text search for richer ranking
- **Generative AI / RAG** — retrieve the most relevant context for large language models and AI agents from data already stored in MongoDB

[Configure vector search](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/search-setup.md)

## Architecture and components

Full-text and vector search are provided by a separate tool called Percona Search for MongoDB. You manage Percona Search for MongoDB declaratively through the cluster Custom Resource.

When you enable full-text and vector search, the Operator deploys Percona Search for MongoDB as a dedicated StatefulSet — one per data-bearing replica set or shard.

The StatefulSet is named `<cluster-name>-<rs-name>-search` and has its own PVC and headless Service.

*Image: image*

Existing deployments continue to work as before after you upgrade the Operator: if you haven’t enabled search for the cluster, the Operator does not deploy search components.

## How `mongod` and `mongot` communicate

Percona Search for MongoDB runs as a separate `mongot` process. Your applications and users never connect to it directly. They still connect to Percona Server for MongoDB (to `mongod` or to `mongos` in a sharded cluster). The database acts as a proxy: it forwards search commands to Percona Search for MongoDB (`mongot`), then returns the results to the client.

When a client runs `$search`, `$vectorSearch`, or `$searchMeta`, this is what happens:

1. `mongod` forwards the query to `mongot` over [gRPC](https://grpc.io/).
1. `mongot` searches its indexes and returns matching document IDs and scores. It can use ANN (Approximate Nearest Neighbor) for faster approximate results, or ENN (Exact Nearest Neighbor) for exact matches.
1. `mongod` loads the matching documents and sends them back to the client.

Each `mongot` serves one replica set (or one shard) and keeps search indexes on its own persistent volume, separate from database data. Those indexes are Lucene-style structures built for search workloads. Index *definitions* (what to index) live in Percona Server for MongoDB while the index *data* lives on Percona Search for MongoDB volume.

To stay in sync with the database, Percona Search for MongoDB opens a long-lived change-stream connection to a `mongod` in the same replica set — usually a secondary — and reads data changes as they happen.

So the connection works both ways:

- **`mongot` → `mongod`** — reads source data to build and refresh indexes
- **`mongod` → `mongot`** — forwards client search queries and index-management commands

### Replica set workflow

From the client’s perspective, a search query looks like any other aggregation against `mongod`:

```
flowchart LR
    A[Client] --> B[mongod]
    B -- gRPC --> C[mongot]
    C --> D[mongod]
    D -- loads matching documents --> A
```

1. The client sends a `$vectorSearch` (or `$search` / `$searchMeta`) aggregation to `mongod`.
1. `mongod` forwards the request to its bound `mongot` over gRPC.
1. `mongot` runs the search against its local indexes and returns matching document identifiers and scores.
1. `mongod` loads the corresponding documents and returns the result set to the client.

### Sharded cluster workflow

In a sharded cluster, the Operator deploys one `mongot` StatefulSet per shard. `mongos` is the client entry point and coordinates cross-shard search queries. It scatter-gathers the search across shards and merges results by `$searchScore`:

```
flowchart TD
    A[client] --> B[mongos]
    B --> C0[shard0.mongod]
    C0 -- gRPC --> D0[shard0.mongot]
    D0 --> E0[shard0.mongod]
    E0 --> B

    B --> C1[shard1.mongod]
    C1 -- gRPC --> D1[shard1.mongot]
    D1 --> E1[shard1.mongod]
    E1 --> B

    B --> CN[shardN.mongod]
    CN -- gRPC --> DN[shardN.mongot]
    DN --> EN[shardN.mongod]
    EN --> B

    B -- merge by $searchScore --> A
```

Each shard’s `mongod` members point at that shard’s `mongot`. For index management, `mongos` is configured with the `mongot` endpoint of the first shard (`shard0`).

## Authentication

When you enable search, the Operator creates a dedicated MongoDB system user with the built-in `searchCoordinator` role. Credentials are stored in the cluster users Secret under `MONGODB_SEARCH_USER` and `MONGODB_SEARCH_PASSWORD`.

Percona Search for MongoDB uses this user to authenticate to `mongod` (and to `mongos` in sharded clusters) over the cluster’s existing internal authentication method. The Operator does not require a separate auth mechanism for search.

When cluster TLS is enabled (the Operator default), Percona Search for MongoDB reuses the cluster’s internal TLS material. The Operator extends the TLS certificate SANs so they cover the `<cluster>-<rs>-search` Service names.

Don’t use the `searchCoordinator` system user from your applications. Create application users with the privileges your workloads need, the same as for any other MongoDB feature.

## Backups and restores

Percona Backup for MongoDB (PBM) does **not** back up Percona Search for MongoDB PVCs. Search indexes are derivable from `mongod` data through change streams, so only database data is included in backups.

After a PBM restores `mongod` data, the Operator restarts Percona Search for MongoDB pods. Each new Percona Search for MongoDB Pod performs a full initial sync from the restored `mongod` and rebuilds its indexes.

Restore completion does **not** wait for Percona Search for MongoDB to become ready. Database availability returns when the restore finishes; search availability is eventual and depends on how long index rebuild takes for your dataset.

## Observability and metrics

You can scrape metrics from the headless search Service (`<cluster>-<rs>-search`) on port `9946`. Dedicated PMM dashboards for `mongot` are not included in this tech preview; use the metrics endpoint with your existing Prometheus-compatible stack, and watch `status.search` on the cluster Custom Resource for readiness.

## Availability and requirements

To use full-text and vector search with the Operator, you must meet the following requirements:

1. **Percona Server for MongoDB 8.3 or later.** Percona Search for MongoDB is available only starting with MongoDB 8.3. You must explicitly specify [Percona Server for MongoDB 8.3 images](https://hub.docker.com/r/percona/percona-server-mongodb/tags?name=8.3) in the Custom Resource to use search capabilities.
1. **Dedicated persistent storage for each Percona Search for MongoDB pod.** Each Percona Search for MongoDB needs its own PVC; volumes cannot be shared. Index data is typically about 0.25×–2× the source data size, with 2× headroom recommended for rebuilds. Percona Search for MongoDB becomes read-only at about 90% disk usage. The default PVC size of `10Gi` is enough for small datasets; tune storage for larger workloads. Starting with version 1.24.0, you can increase the size on a running cluster or let the Operator grow it automatically. See [Search volumes](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/scaling-storage-resize.md#search-volumes).
1. **Resource requirements**. The Operator follows upstream [resource requirements](https://www.mongodb.com/docs/vector-search/deployment/deployment-options/#resource-usage)
1. **Kubernetes resources.** Default requests are 2 CPU and 2Gi memory per Percona Search for MongoDB pod. Size resources for your index and query load.

## Implementation specifics

- One Percona Search for MongoDB deployment per data-bearing replica set (or per shard in a sharded cluster).
- The config server replica set has no Percona Search for MongoDB StatefulSet.
- The Operator injects the required `setParameter` values that point to the search endpoint into `mongod` and `mongos` configuration. Operator-managed keys override conflicting user values so the search endpoint does not drift.
- You configure cluster-wide defaults under `spec.search` and can fine-tune resources, storage, and placement per replica set or shard with `spec.replsets[].search`. Enable/disable, image, and raw Percona Search for MongoDB configuration stay cluster-wide.
- You can supply a partial Percona Search for MongoDB YAML under `spec.search.configuration`. The Operator merges it onto the generated defaults and overrides only the fields you set.
- Cluster status exposes `status.search` keyed by replica set or shard name (`size`, `ready`, `status`, `message`). Read more about available statuses in [Custom resource statuses](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/cr-statuses.md)

## Limitations

- **Single Percona Search for MongoDB pod per replica set or shard.** The search StatefulSet is limited to `size: 1`. Kubernetes `Service` ClusterIP load balancing is L4-only and cannot correctly distribute long-lived gRPC streams across multiple backends. Multi-replica Percona Search for MongoDB HA (which needs an L7 gRPC-aware load balancer) is postponed to a later release.
- **Search storage can’t shrink.** You can increase the size of the search PVC, but not reduce it. See [Search volumes](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/scaling-storage-resize.md#search-volumes).
- **No automated embedding.** Generating and managing embeddings through an external embedding API (for example automated / Voyage AI embedding) is not supported. You provide and store vector embeddings yourself.
- **No migration from externally managed `mongot`.** Deployments that already run `mongot` outside the Operator are not imported. Manage them manually, or switch to Operator-managed Percona Search for MongoDB.
- **Logical restores on sharded clusters with MongoDB 8.3 can leave the cluster broken.** This is a known PBM 2.15.0 limitation tracked in [PBM-1764](https://perconadev.atlassian.net/browse/PBM-1764) .
- **Search index data are not included in backups.** Plan for reindex time after restore when you estimate recovery objectives for the search surface.

## Next step

[Configure search and vector search](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/search-setup.md)

## See also

- [About security](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/security.md) - `mongot` authenticates to the database like any other client
