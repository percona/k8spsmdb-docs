# Custom Resource options

The Operator uses Custom Resources (CRs) to manage the database cluster and related objects such as backups and restores. A CR defines the desired state of an object. The Operator reads the CR and reconciles that object to bring it to the state you define.

There are the following Custom Resources:

* `PerconaServerMongoDB` contains options to configure Percona Server for MongoDB.
* `PerconaServerMongoDBBackup` contains options for PBM to make backups.
* `PerconaServerMongoDBRestore` contains options to restore Percona Server for MongoDB from backups.
* `PerconaServerMongoDBClusterSync` contains options to deploy and manage Percona ClusterSync for MongoDB (PCSM). See [ClusterSync Resource options](clustersync-options.md).

## PerconaServerMongoDB Custom Resource options

To customize PerconaServerMongoDB Custom Resource, edit the `spec` section in the [deploy/cr.yaml  :octicons-link-external-16:](https://github.com/percona/percona-server-mongodb-operator/blob/main/deploy/cr.yaml).

This document explains every section of the `deploy/cr.yaml` Custom Resource manifest and describes available options.

## `apiVersion`

Specifies the API version of the Custom Resource.
`psmdb.percona.com` indicates the group, and `v1` is the version of the API.

This tells Kubernetes which version of the custom resource definition (CRD) to use.

## `kind`

Defines the type of resource being created.

## `metadata`

The metadata part of the `deploy/cr.yaml` contains  metadata about the resource, such as its name and other attributes. It includes the following keys:

* `name` sets the name of your Percona Server for MongoDB Cluster. The name must follow these rules:

    * include only [URL-compatible characters  :octicons-link-external-16:](https://datatracker.ietf.org/doc/html/rfc3986#section-2.3), 
    * not exceed 22 characters, 
    * start and end with an alphanumeric character

    The default name is  `my-cluster-name`. 

* `finalizers` ensure safe deletion of resources in Kubernetes under certain conditions. This subsection includes the following finalizers:

    * `percona.com/delete-psmdb-pods-in-order` if present, activates the [Finalizer  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#finalizers) which controls the proper Pods deletion order in case of the cluster deletion event (on by default)
    * `percona.com/delete-psmdb-pvc` if present, activates the [Finalizer  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#finalizers) which deletes appropriate [Persistent Volume Claims  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) after the cluster deletion event (off by default). It also deletes Secrets.
    * `percona.com/delete-pitr-chunks` if present, activates the [Finalizer  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#finalizers) which deletes all [point-in-time recovery chunks from the cloud storage](backups-pitr.md) on cluster deletion (off by default)

## Toplevel `spec` elements

The spec part of the [deploy/cr.yaml  :octicons-link-external-16:](https://github.com/percona/percona-server-mongodb-operator/blob/main/deploy/cr.yaml) file contains the following keys and sections:

### `platform`

Override/set the Kubernetes platform: `kubernetes` or `openshift`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `kubernetes` |

### `pause`

Pause/resume: setting it to `true` gracefully stops the cluster, and setting it to `false` after shut down starts the cluster back.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`    |

### `enableVolumeExpansion`

Enables or disables [volume expansion](scaling-storage-resize.md#resize-storage-yourself). The Operator needs it to resize the PVCs, both when you change the size and when it resizes them automatically.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true`  |  

This option is deprecated and will be removed in version 1.25.0. Use the 
[`storageScaling.enableVolumeScaling`](#storagescalingenablevolumescaling) option instead.

### `enableExternalVolumeAutoscaling`

Enables or disables the use of external volume autoscaler. When disabled, the Operator uses its own expansion logic with Volume Expansion capability.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`    |

This option is deprecated and will be removed in version 1.25.0. Use the
[`storageScaling.enableExternalAutoscaling`](#storagescalingenableexternalautoscaling) option instead.

### `unmanaged`

Setting it to `true` instructs the Operator to run the cluster in unmanaged state - the Operator does not form replica sets, and does not generate TLS certificates or user credentials. This can be useful for migration scenarios and for [cross-site replication](replication.md). 

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`    |

### `storageScaling.enableVolumeScaling`

Enables or disables [volume expansion](scaling-storage-resize.md#resize-storage-yourself). The Operator needs it to resize the PVCs, both when you change the size and when it resizes them automatically.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`  |

### `storageScaling.enableVolumeShrink`

Enables or disables [shrinking storage](scaling-storage-resize.md#shrink-storage). When enabled and you set a smaller storage size, the Operator replaces the PVCs one member at a time, and each member resyncs its data through an initial sync. Turned off by default. Available starting with version 1.24.0.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`  |

### `storageScaling.shrinkOpts.maxDiskUsagePercent`

The maximum disk usage on any Pod, as a percentage of the new, smaller size. If the usage is higher, the Operator rejects the shrink. Minimum value is 1, maximum is 99. Default value is 80. Available starting with version 1.24.0.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `80`        |

### `storageScaling.enableExternalAutoscaling`

Enables or disables the use of external volume autoscaler. When disabled, the Operator uses its own expansion logic with Volume Expansion capability. Read more about it in [Use an external autoscaler](scaling-storage-resize.md#use-an-external-autoscaler)

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`  |

### `storageScaling.autoscaling.enabled`

Enables or disables automatic storage resizing based on user-defined thresholds. Read more about this feature in [Resize storage automatically](scaling-storage-resize.md#resize-storage-automatically).

Applies to all PVCs that the Operator resizes: database data and, starting with version 1.24.0, `mongos` logs and search index data. All of them use the same `storageScaling.autoscaling` settings. See [Volumes and their size](scaling-storage-resize.md#volumes-and-their-size).

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`  |

### `storageScaling.autoscaling.triggerThresholdPercent`

The percentage of the storage usage that triggers automatic resizing. It applies to all PVCs that the Operator resizes. Minimum value is 50, maximum is 95. If you use [search](search-overview.md), set it below 90: Percona Search for MongoDB becomes read-only at about 90% disk usage.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `80`        |

### `storageScaling.autoscaling.growthStep`

The amount to increase the storage during automatic resizing. It applies to all PVCs that the Operator resizes. Default value is 2Gi

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string        | `2Gi`        |

### `storageScaling.autoscaling.maxSize`

The maximum size to which storage can be automatically resized. It applies to all PVCs that the Operator resizes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string        | `10Gi`        |

### `crVersion`

The Operator version whose behavior the cluster follows. Changing this value rolls the database Pods.

The option is optional. If you omit it, the Operator writes its own version into the Custom Resource on the first reconcile and keeps that value after later Operator upgrades. We recommend setting it explicitly. See [What `crVersion` does](update-crversion.md#what-crversion-does).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `{{ release }}` |

### `image`

The Docker image of [Percona Server for MongoDB  :octicons-link-external-16:](https://docs.percona.com/percona-server-for-mongodb/) to deploy (actual image names can be found [in the list of certified images](images.md)).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `percona/percona`-`server`-`mongodb:{{ mongodb80recommended }}` |

### `imagePullPolicy`

The [policy used to update images  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/containers/images/#updating-images).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Always`   |

### `imagePullSecrets.name`

The [Kubernetes ImagePullSecret  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/secret/#using-imagepullsecrets) to access the [custom registry](custom-registry.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `private`-`registry`-`credentials` |

### `initImage`

An alternative image for the initial Operator installation.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `percona/percona-server-mongodb-operator:{{ release }}` |

### `initContainerSecurityContext`

A custom [Kubernetes Security Context for a Container  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) for the initImage (image, which can be used instead of the default one while the initial Operator installation).

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      | `{}`       |

### `ClusterServiceDNSSuffix`

The (non-standard) cluster domain to be used as a suffix of the Service name.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `svc.cluster.local` |

### `clusterServiceDNSMode`

Can be `internal` (local fully-qualified domain names will be used in replset configuration even if the replset is exposed - the default value), `external` (exposed MongoDB instances will use ClusterIP addresses, [should be applied with caution](expose.md#controlling-hostnames-in-replset-configuration)) or `ServiceMesh` (use a [special FQDN based on the Pod name](expose.md#application-protocol-support-for-service-mesh-integrations)). Being set, `ServiceMesh` value suprecedes multiCluster settings, and therefore these two modes cannot be combined together.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Internal` |

### `allowUnsafeConfigurations`

Prevents users from configuring a cluster with unsafe parameters: starting it with less than 3 replica set instances, with an [even number of replica set instances without additional arbiter](arbiter.md), or without TLS/SSL certificates, or running a sharded cluster with less than 3 config server Pods or less than 2 mongos Pods (if `false`, the Operator will automatically change unsafe parameters to safe defaults). *After switching to unsafe configurations permissive mode you will not be able to switch the cluster back by setting `spec.allowUnsafeConfigurations` key to `false`, the flag will be ignored*. **This option is deprecated and will be removed in future releases**. Use `unsafeFlags` subsection instead 

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`    |

### `updateStrategy`

A strategy the Operator uses for [upgrades](update.md). Possible values are [SmartUpdate](update.md#update-strategies), [RollingUpdate  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#rolling-updates) and [OnDelete  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#on-delete).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `SmartUpdate` |

### `revisionHistoryLimit`

The maximum number of [revisions  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#revision-history-limit) the Operator keeps for Percona Server for MongoDB StatefulSets (replica set members, config servers, and `mongos` Pods). Kubernetes uses this history when you roll a StatefulSet back to a previous Pod template. Lower values reduce the number of retained revisions and help keep the cluster namespace tidy; higher values keep more rollback points. When unset, the default number of revisions is `10`. Available since Operator version 1.23.0.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10` |

### `ignoreAnnotations`

The list of annotations [to be ignored](annotations.md#specifying-labels-and-annotations-ignored-by-the-operator) by the Operator.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      | `service.beta.kubernetes.io/aws-load-balancer-backend-protocol` |

### `ignoreLabels`

The list of labels [to be ignored](annotations.md#setting-labels-and-annotations-in-the-custom-resource) by the Operator.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      | `rack`     |

### `multiCluster.enabled`

[Multi-cluster Services (MCS)](replication-mcs.md): setting it to `true` enables [MCS cluster mode  :octicons-link-external-16:](https://cloud.google.com/kubernetes-engine/docs/concepts/multi-cluster-services).

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`    |

### `multiCluster.DNSSuffix`

The cluster domain to be used as a suffix for [multi-cluster Services](replication-mcs.md) used by Kubernetes (`svc.clusterset.local` [by default  :octicons-link-external-16:](https://cloud.google.com/kubernetes-engine/docs/how-to/multi-cluster-services)).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `svc.clusterset.local` |

### `defaultRWConcern.readConcern`

The default [read concern  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/read-concern/) level for the cluster. The Operator applies it with MongoDB's [`setDefaultRWConcern`  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/command/setDefaultRWConcern/) command. Allowed values are `local`, `available`, and `majority`.

If you leave this option and `defaultRWConcern.writeConcern.w` unset, the Operator does not change the current value—except for replica sets with an [Arbiter](arbiter.md#default-read-and-write-concern-for-replica-sets-with-an-arbiter). For those, it defaults to `majority`. Without that, MongoDB can fall back to write concern `w: 1` after you add an Arbiter, which risks silent rollback of acknowledged writes on failover.

The Operator sets the default read/write concern for every sharded cluster (through `mongos`). For individual replica sets, it sets them when an Arbiter is enabled or when you configure this section explicitly.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `majority` |

### `defaultRWConcern.writeConcern.w`

The `w` field of the default [write concern  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/write-concern/) that the Operator sets cluster-wide. Accepts `majority`, a whole number of nodes, or a custom [`getLastErrorModes`  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/replica-configuration/#mongodb-rsconf-rsconf.settings.getLastErrorModes) tag name. Defaults to `majority`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `majority` |

### `defaultRWConcern.writeConcern.wtimeout`

The `wtimeout` field (in milliseconds) of the default write concern: how long to wait for the write concern to be satisfied before the write is considered failed.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `5000`      |

## <a name="operator-vpa-section"></a>VPA section

The `vpa` section controls how the Operator reads and applies [Vertical Pod Autoscaler :octicons-link-external-16:](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler) recommendations for CPU and memory. The Operator only reads VerticalPodAutoscaler objects. It doesn't install VPA or create the objects. Each replica set, non-voting and hidden member group, config server replica set and `mongos` can override some options in its own `vpa` subsection. Learn more in [Vertical scaling](scaling-vertical.md#scale-automatically-with-vpa) and [Configure vertical autoscaling](scaling-vpa.md).

### `vpa.enabled`

Enables reading VPA recommendations. Defaults to `false`. Required when the `vpa` section is present.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`  |

### `vpa.updateMode`

Controls what the Operator does with recommendations. `Off` records them in `status.vpaStatus` without changing Pods. `Auto` applies them within the bounds and the stabilization window. Defaults to `Off`. Quote the value, because YAML reads an unquoted `Off` as a boolean.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `"Off"`    |

### `vpa.controlledValues`

Controls which resource values the Operator changes. `RequestsOnly` changes requests and caps them at the declared limits. `RequestsAndLimits` changes requests and scales limits to keep the declared ratio between limit and request. Defaults to `RequestsOnly`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `RequestsOnly` |

### `vpa.minAllowed.cpu`

The minimum CPU request the Operator applies to any component. Must not exceed [`vpa.maxAllowed.cpu`](#vpamaxallowedcpu). The Custom Resource is rejected otherwise.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `100m`     |

### `vpa.minAllowed.memory`

The minimum memory request the Operator applies to any component. Must not exceed [`vpa.maxAllowed.memory`](#vpamaxallowedmemory). The Custom Resource is rejected otherwise.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `256Mi`    |

### `vpa.maxAllowed.cpu`

The maximum CPU request the Operator applies to any component.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `"8"`      |

### `vpa.maxAllowed.memory`

The maximum memory request the Operator applies to any component.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `16Gi`     |

### `vpa.stabilizationWindow`

The minimum time between two recommendations the Operator accepts. Edits to `resources` in the spec aren't delayed by it. Defaults to `5m`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `2h`       |

### `vpa.inPlaceResize`

Resizes running Pods in place instead of recreating them, and adjusts the WiredTiger cache size at runtime. Requires `updateStrategy: SmartUpdate`, `crVersion` 1.24.0 or later and `vpa.updateMode: Auto`. Turning it on or off causes one rolling restart. Defaults to `false`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true`   |

## <a name="operator-unsafeflags-section"></a>Unsafe flags section

The `unsafeFlags` section in the [deploy/cr.yaml  :octicons-link-external-16:](https://github.com/percona/percona-server-mongodb-operator/blob/main/deploy/cr.yaml) file contains various configuration options to prevent users from configuring a cluster with unsafe parameters. 

*Once you enable permissive mode with unsafe settings, you cannot disable it by simply turning the same settings back (e.g. by setting a configuration option to `false`). These settings will be ignored if you try to revert them. Reverting the cluster to a secure state may require additional steps or reinitialization.*

### `unsafeFlags.tls`

Prevents users from configuring a cluster without TLS/SSL certificates (if `false`, the Operator will automatically change unsafe parameters to safe defaults).

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     |`false` |

### `unsafeFlags.replsetSize`

Prevents users from configuring a cluster with unsafe parameters: starting it with less than 3 replica set instances or with an [even number of replica set instances without additional arbiter](arbiter.md) (if `false`, the Operator will automatically change unsafe parameters to safe defaults).

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     |`false` |

### `unsafeFlags.mongosSize`

Prevents users from configuring a sharded cluster with less than 3 config server Pods or less than 2 mongos Pods (if `false`, the Operator will automatically change unsafe parameters to safe defaults).

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     |`false` |

### `unsafeFlags.terminationGracePeriod`

Prevents users from configuring a sharded cluster without termination grace period for [replica set](operator.md#replsetsterminationgraceperiodseconds), [config servers](operator.md#shardingconfigsvrreplsetterminationgraceperiodseconds) and [mongos](operator.md#shardingmongosterminationgraceperiodseconds) Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     |`false` |

### `unsafeFlags.backupIfUnhealthy`

Prevents running backup on a cluster with [failed health checks :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes).

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     |`false` |

### <a name="operator-issuerconf-section"></a>TLS (extended cert-manager configuration section)

The `tls` section in the [deploy/cr.yaml  :octicons-link-external-16:](https://github.com/percona/percona-server-mongodb-operator/blob/main/deploy/cr.yaml) file contains various configuration options for additional customization of the [Transport Layer Security](TLS.md).

The [`tls.issuerConf`](#tlsissuerconfname) options below control which cert-manager issuer
signs MongoDB TLS certificates. See [Configure TLS using cert-manager](tls-cert-manager.md)
for setup examples.

### `tls.mode`

Controls if the [TLS encryption](TLS.md) should be used and/or enforced. Can be
 `disabled`, `allowTLS`, `preferTLS`, or `requireTLS`. If set to `disabled`,
 it also requires setting `unsafeFlags.tls option to `true`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `preferTLS`    |

### `tls.certValidityDuration`

The validity duration of the external certificate for cert manager (90 days by default). This value is used only at cluster creation time and can’t be changed for existing clusters.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `2160h`    |

### `tls.allowInvalidCertificates`

Controls whether invalid TLS certificates are accepted. If `true` (the default):

* `mongod` and `mongos` don't check that the cluster CA signed the certificates that clients present. See [Connect with a client certificate](TLS.md#connect-with-a-client-certificate).
* With `crVersion` 1.24.0 or later, the Operator, the backup agent and [PCSM](clustersync.md) don't check the MongoDB server certificate. The backup agent connection string includes `tlsInsecure=true`, and the Operator uses the same string during a physical restore. With an earlier `crVersion`, they don't check the server certificate, whatever the option says.

!!! warning "Deprecated default"

    By default, the Operator sets up the cluster to accept invalid certificates. This default behavior is deprecated. Starting with version 1.27.0, the Operator won't accept invalid certificates by default.

Keep the option `true` if your cluster uses any of the following setups. The certificates that the Operator issues, itself or through cert-manager, don't include the hostnames if they use:

* External nodes, set in [`replsets.externalNodes`](#replsetsexternalnodeshost). These are members that run outside the cluster, for example on another site.
* A [`clusterServiceDNSMode`](#clusterservicednsmode) other than `Internal`. With `ServiceMesh`, the Operator connects to the Pods by names in the form `<pod-name>.<namespace>.<cluster-DNS-suffix>`. With `External`, it connects to exposed replica set members by their external IP addresses or hostnames.
* Host overrides, set in [`replsets.replsetOverrides.MEMBER-NAME.host`](#replsetsreplsetoverridesmember-namehost).

To use `false` with these setups, [generate your own certificates](tls-manual.md) that include these hostnames.

Set the option to `false` when both of these are true:

* The certificates include every hostname that clients, the Operator and the backup agent use to connect.
* The `ca.crt` key of the `<cluster-name>-ssl` Secret holds the CA that signed the server certificate.

If a check fails, the Operator cannot reconcile the cluster and backups fail. The Operator log and the backup agent log report `tls: failed to verify certificate`.

On a sharded cluster that uses `SmartUpdate`, the Operator restarts `mongos` before the other components when this option is `false` and `mongos` is still running a certificate that does not include a hostname the Operator needs. This happens, for example, right after you enable Service per Pod.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true`    |

### `tls.certManagementPolicy`

Controls how the Operator manages TLS certificates when it loses access to the Secret that stores them. Supported values are:

* `auto` (default) — Keeps the existing behavior. If TLS Secrets are missing, the Operator creates new certificates automatically.
* `userProvidedOnly` — The Operator does not create or replace TLS certificates if a TLS Secret is temporarily unavailable. Certificate lifecycle stays entirely under user control. The Operator reports the `TLSSecretsReady` cluster condition and logs an error. Restore the Secrets to return the cluster to a healthy state.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     |  `auto` |

### `tls.issuerConf.name`

The name of the cert-manager [Issuer :octicons-link-external-16:](https://cert-manager.io/docs/concepts/issuer/) resource that signs MongoDB TLS certificates.

When set, the Operator creates `Certificate` resources that reference this issuer
and does not create its own CA chain. Use this to integrate with an existing
organizational PKI. See [Use an existing ClusterIssuer](tls-cert-manager.md#use-an-existing-clusterissuer)
for setup steps.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     |  `my-org-issuer` |

### `tls.issuerConf.kind`

The cert-manager [issuer type :octicons-link-external-16:](https://cert-manager.io/docs/configuration/) referenced by MongoDB `Certificate` resources.

Supported values:

* `Issuer` (default) — namespace-scoped issuer in the database namespace.
* `ClusterIssuer` — cluster-scoped issuer. Available starting with Operator 1.23.0.
  Use this when your platform team manages a cluster-wide issuer (for example, Smallstep or ACME). Read more in [Use an existing ClusterIssuer](tls-cert-manager.md#use-an-existing-clusterissuer)

| Value type  |  Example    |
| ----------- | ---------- |
| :material-code-string: string     | `ClusterIssuer` |


### `tls.issuerConf.group`

The cert-manager API group for the issuer referenced in `issuerConf`. Use the `cert-manager.io` for built-in cert-manager certificate issuers

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `cert-manager.io` |


## <a name="operator-upgradeoptions-section"></a>Upgrade Options Section

The `upgradeOptions` section in the [deploy/cr.yaml  :octicons-link-external-16:](https://github.com/percona/percona-server-mongodb-operator/blob/main/deploy/cr.yaml) file contains various configuration options to control Percona Server for MongoDB upgrades.

### `upgradeOptions.versionServiceEndpoint`

The Version Service URL used to check versions compatibility for upgrade.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     |`https://check.percona.com` |

### `upgradeOptions.apply`

Specifies how [updates are processed](update-db.md) by the Operator. `Never` or `Disabled` will completely disable automatic upgrades, otherwise it can be set to `Latest` or `Recommended` or to a specific version :material-code-string: stringof Percona Server for MongoDB (e.g. `{{ mongodb70recommended }}`) that is wished to be version-locked (so that the user can control the version running, but use automatic upgrades to move between them).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     |`disabled`  |

### `upgradeOptions.schedule`

Scheduled time to check for updates, specified in the [crontab format  :octicons-link-external-16:](https://en.wikipedia.org/wiki/Cron).

| Value type  | Example        |
| ----------- | -------------- |
| :material-code-string: string     | `0 2 \* \* \*` |

### `upgradeOptions.setFCV`

If enabled, [FeatureCompatibilityVersion (FCV)  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/command/setFeatureCompatibilityVersion/) will be set to match the version during major version upgrade.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`    |

## <a name="operator-secrets-section"></a>Secrets section

Each spec in its turn may contain some key-value pairs. The secrets one
has only two of them:

### `secrets.keyFile`

The secret name for the [MongoDB Internal Auth Key file :octicons-link-external-16:](https://www.mongodb.com/docs/manual/core/security-internal-authentication/). This secret is auto-created by the operator if it doesn’t exist.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster-name-mongodb-keyfile` |

### `secrets.users`

The name of the Secrets object for the MongoDB users required to run the operator.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster-name-secrets` |

### `secrets.sse`

The name of the Secrets object for [server side encryption credentials](backups-encryption.md)

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster-name-sse` |


### `secrets.ssl`

A secret with TLS certificate generated for *external* communications. When generated by the Operator, the name defaults to `<cluster-name>-ssl`. See [Transport Layer Security (TLS)](TLS.md) for details.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-custom-ssl` |

### `secrets.sslInternal`

A secret with TLS certificate generated for *internal* communications. When generated by the Operator, the name defaults to `<cluster-name>-ssl-internal`. See [Transport Layer Security (TLS)](TLS.md) for details.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-custom-ssl-internal` |

### `secrets.sslPBM`

A Secret with the client TLS certificate that the Operator and the backup agents present when they connect to the database. The Secret holds the `tls.crt` and `tls.key` keys. The name defaults to `<cluster-name>-pbm`. The Operator creates this certificate when TLS and backups are enabled and `crVersion` is 1.24.0 or later, unless you provide your own external certificate in `secrets.ssl`. With cert-manager, the `Certificate` is always named `<cluster-name>-pbm`. This option sets only the Secret name. Available starting with version 1.24.0. See [Transport Layer Security (TLS)](TLS.md) for how the certificates work together.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster-name-pbm` |

### `secrets.encryptionKey`

Specifies a secret object with the [encryption key  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/tutorial/configure-encryption/#local-key-management).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster-name-mongodb-encryption-key` |

### `secrets.vault`

Specifies a secret object [to provide integration with HashiCorp Vault](encryption.md#use-hashicorp-vault-to-store-and-manage-encryption-keys).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster-name-vault` |

### `secrets.ldapSecret`

Specifies a secret object for [LDAP over TLS](ldap.md#using-ldap-over-tls-connection) connection between MongoDB and OpenLDAP server.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-ldap-secret` |

## <a name="operator-vault-section"></a>Vault section

The Vault section defines how the Operator connects to HashiCorp Vault to sync system user credentials. Read more about this feature in [Manage system users with Vault](system-users-vault.md)

### `vault.endpointURL`

The Vault server address.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `https://vault-service:8200` |

### `vault.tlsSecret`

The Kubernetes Secret with Vault TLS certificates. If set, the Operator uses these certificates for TLS connections to Vault.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-tls-vault-secret` |

### `vault.reinitInterval`

How often the Operator creates a new Vault client and authenticates again. The default is 30 minutes. If you change Vault configuration in `spec.vault` or update the Secret named by `vault.syncUsers.tokenSecret`, the Operator creates a new client on the next reconciliation. See [Control how often the Operator contacts Vault](system-users-vault.md#control-how-often-the-operator-contacts-vault).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `30m` |

### `vault.requestInterval`

How often the Operator reads system user credentials from Vault. If this value is unset, the Operator reads Vault on every reconciliation. When this value is set, the time of the last read is stored in [`status.vaultLastRequestedAt`](cr-statuses.md#perconaservermongodb-status).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `1m` |

### `vault.syncUsers.role`

The Vault Kubernetes auth role name. 

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `operator` |

### `vault.syncUsers.mountPath`

The root path where a specific secrets engine is enabled inside Vault.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `secret` |

### `vault.syncUsers.keyPath`

The Vault path where system user credentials are stored. 

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `psmdb/operator/{namespace}/my-cluster-name/users` |

### `vault.syncUsers.serviceAccountName`

The service account in the cluster namespace that the Operator uses for Vault Kubernetes authentication. The Operator requests a short-lived token for this service account with the audience `vault`. Ensure the Vault role is bound to this service account and has `audience=vault`. Required when `vault.syncUsers.tokenSecret` is not set. With `crVersion` 1.24.0 or later, the Operator doesn't reconcile the cluster until this field is set. See [Kubernetes Service Account authentication](system-users-vault-setup.md#kubernetes-service-account-authentication).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `vault-sync` |

### `vault.syncUsers.tokenSecret`

The Kubernetes Secret that contains a Vault token for token-based
authentication. If this value is set, the Operator uses the provided token to authenticate with Vault. If this value is not set, the Operator uses Vault Kubernetes authentication with the service account named in `vault.syncUsers.serviceAccountName`. If you change the data in this Secret, the Operator creates a new Vault client on the next reconciliation. It does not wait for `vault.reinitInterval`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `vault-token-operator` |

## <a name="operator-replsets-section"></a>Replsets Section

The replsets section controls the MongoDB Replica Set.

NOTE: Replsets create Kubernetes StatefulSets, and certain fields, such as spec.volumeClaimTemplates, are immutable after creation. Any subsequent changes to these fields in the Replset configuration will not be applied to the existing StatefulSets. Such changes may require manual intervention, depending on the field being modified.

### `replsets.name`

The name of the [MongoDB Replica Set  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/replication/).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `rs 0`     |

### `replsets.size`

The size of the MongoDB Replica Set, must be >= 3 for [High-Availability  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/replication/#redundancy-and-data-availability).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `3`        |

### `replsets.terminationGracePeriodSeconds`

The amount of seconds Kubernetes will wait for a clean replica set Pods termination.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `300`      |

### `replsets.serviceAccountName`

Name of the separate privileged service account for Replica Set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `default` |

### `replsets.topologySpreadConstraints.labelSelector.matchLabels`

The label selector for the [Kubernetes Pod Topology Spread Constraints  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | `app.kubernetes.io/name: percona-server-mongodb` |

### `replsets.topologySpreadConstraints.maxSkew`

The degree to which Pods may be unevenly distributed under the [Kubernetes Pod Topology Spread Constraints  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `replsets.topologySpreadConstraints.topologyKey`

The key of node labels for the [Kubernetes Pod Topology Spread Constraints  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `kubernetes.io/hostname` |

### `replsets.topologySpreadConstraints.whenUnsatisfiable`

What to do with a Pod if it doesn't satisfy the [Kubernetes Pod Topology Spread Constraints  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `DoNotSchedule` |

### `replsets.replsetOverrides.MEMBER-NAME.host`

Use if you need to [override the replica set members FQDNs with custom host names](expose.md#override-hostnames-with-external-domain-names) (for example, external domain names). Each key (`MEMBER-NAME`) under `replsetOverrides` should be name of a Pod. The Operator won’t perform any validation for hostnames, so it's the user’s responsibility to ensure connectivity.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster-name-rs0-0.example.net:27017` |

### `replsets.replsetOverrides.MEMBER-NAME.horizons.HORIZON-NAME`

DNS name for one [split-horizon](expose.md#exposing-replica-set-with-split-horizon-dns) entry on this Pod. `HORIZON-NAME` is the horizon key, such as `external`. The value may include a port number. The certificate lists the DNS name without the port. Starting with version 1.24.0, the Operator adds this name to the TLS certificates. If the same key is set in `splitHorizons`, this value replaces it.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `rs0-0.example.com` |

### `replsets.replsetOverrides.MEMBER-NAME.priority`

Use if you need to override the [replica set members priorities  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/tutorial/adjust-replica-set-member-priority/). 

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `3` |

### `replsets.replsetOverrides.MEMBER-NAME.tags`

Optional custom tags which can be added to the replset members to make their identification easier.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label     | `key: value-0` |

### `replsets.externalNodes.host`

The URL or IP address of the [external replica set instance](replication-main.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `34.124.76.90` |

### `replsets.externalNodes.port`

The port number of the [external replset instance](replication-main.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `27017` |

### `replsets.externalNodes.votes`

The number of [votes  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/replica-configuration/#mongodb-rsconf-rsconf.members-n-.votes) of the [external replset instance](replication-main.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `0` |

### `replsets.externalNodes.priority`

The [priority :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/replica-configuration/#mongodb-rsconf-rsconf.members-n-.priority) of the [external replset instance](replication-main.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `0` |

### `replsets.externalNodes.arbiterOnly`

Defines whether this [external replset instance](replication-multi-dc.md) acts as an [arbiter :octicons-link-external-16:](https://www.mongodb.com/docs/manual/core/replica-set-arbiter/) and makes an odd number of voting members in the multi-cluster setup. Available with the Operator version 1.23.0+.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true` |

### `replsets.configuration`

Custom configuration options for mongod. Please refer to the [official manual  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/configuration-options/) for the full list of options, and [specific  :octicons-link-external-16:](https://docs.percona.com/percona-server-for-mongodb/rate-limit.html) [Percona  :octicons-link-external-16:](https://docs.percona.com/percona-server-for-mongodb/inmemory.html) [Server  :octicons-link-external-16:](https://docs.percona.com/percona-server-for-mongodb/data-at-rest-encryption.html) [for MongoDB  :octicons-link-external-16:](https://docs.percona.com/percona-server-for-mongodb/log-redaction.html) [docs  :octicons-link-external-16:](https://docs.percona.com/percona-server-for-mongodb/audit-logging.html).

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | <pre>&#124;<br>operationProfiling:<br>  mode: slowOp<br>systemLog:<br>  verbosity: 1<br>storage:<br>  engine: wiredTiger<br>  wiredTiger:<br>    engineConfig:<br>      directoryForIndexes: false<br>      journalCompressor: snappy<br>    collectionConfig:<br>      blockCompressor: snappy<br>    indexConfig:<br>      prefixCompression: true</pre> |

### `replsets.env.name`

The name of a custom environment variable for mongod containers in this replica set (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `MY_ENV` |

### `replsets.env.value`

The vallue for a custom environment variable for mongod containers in this replica set (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `MY_VALUE` |

### `replsets.envFrom.configMapRef.name`

The name of a ConfigMap from where environment variables will be loaded for mongod containers in this replica set (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: | `my-configmap` |

### `replsets.envFrom.secretRef.name`

The name of a Sexcret object from where environment variables will be loaded for mongod containers in this replica set (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: | `custom-secret` |

### `replsets.affinity.antiAffinityTopologyKey`

The [Kubernetes topologyKey  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#inter-pod-affinity-and-anti-affinity-beta-feature) node affinity constraint for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `kubernetes.io/hostname` |

### `replsets.affinity.advanced`

In cases where the pods require complex tuning the advanced option turns off the `topologykey` effect. This setting allows the standard Kubernetes affinity constraints of any complexity to be used.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      |            |

### `replsets.tolerations.key`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) key for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `node.alpha.kubernetes.io/unreachable` |

### `replsets.tolerations.operator`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) operator for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Exists`   |

### `replsets.tolerations.effect`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) effect for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `NoExecute` |

### `replsets.tolerations.tolerationSeconds`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) time limit  for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `6000`     |

### `replsets.primaryPreferTagSelector.region` 

Ensures the MongoDB instance is selected as Primary based on specified region

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `us-west-2` |

### `replsets.primaryPreferTagSelector.zone`

Ensures the MongoDB instance is selected as Primary based on specified zone

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `us-west-2c` |

### `replsets.priorityClassName`

The [Kuberentes Pod priority class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#priorityclass)  for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `high priority` |

### `replsets.annotations`

The [Kubernetes annotations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) metadata for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `iam.amazonaws.com/role: role-arn` |

### `replsets.labels`

The [Kubernetes affinity labels  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/) for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | `rack: rack-22` |

### `replsets.nodeSelector`

The [Kubernetes nodeSelector  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#nodeselector) affinity constraint  for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | `disktype: ssd` |

### `replsets.storage.engine`

Sets the [Storage engine](https://www.mongodb.com/docs/manual/core/storage-engines/) for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `wiredTiger` |

### `replsets.storage.wiredTiger.engineConfig.cacheSizeRatio`

The ratio used to compute the [storage.wiredTiger.engineConfig.cacheSizeGB option  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/configuration-options/#mongodb-setting-storage.wiredTiger.engineConfig.cacheSizeGB) for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-decimal: float       | `0.5`      |

The Operator sets the cache size to `(memory limit − 1 GiB) × ratio`, with a minimum of 0.25 GB. Without a memory limit, the Operator doesn't set the cache size, and `mongod` sizes it from the memory of the node. See [How the Operator sizes the cache](debug-oom.md#how-the-operator-sizes-the-cache).

### `replsets.storage.wiredTiger.engineConfig.directoryForIndexes`

Sets the [storage.wiredTiger.engineConfig.directoryForIndexes option  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/configuration-options/#mongodb-setting-storage.wiredTiger.engineConfig.directoryForIndexes) for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`    |

### `replsets.storage.wiredTiger.engineConfig.journalCompressor`

Sets the [storage.wiredTiger.engineConfig.journalCompressor option  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/configuration-options/#mongodb-setting-storage.wiredTiger.engineConfig.journalCompressor) for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `snappy`   |

### `replsets.storage.wiredTiger.collectionConfig.blockCompressor`

Sets the [storage.wiredTiger.collectionConfig.blockCompressor option  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/configuration-options/#mongodb-setting-storage.wiredTiger.collectionConfig.blockCompressor) for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `snappy`   |

### `replsets.storage.wiredTiger.indexConfig.prefixCompression`

Sets the [storage.wiredTiger.indexConfig.prefixCompression option  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/configuration-options/#mongodb-setting-storage.wiredTiger.indexConfig.prefixCompression) for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true`     |

### `replsets.storage.inMemory.engineConfig.inMemorySizeRatio`

The ratio used to compute the [storage.engine.inMemory.inMemorySizeGb option  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/configuration-options/#mongodb-setting-storage.inMemory.engineConfig.inMemorySizeGB) for the Replica Set nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-decimal: float       |  `0.9`     |

The in-memory size is `memory limit × ratio`. Unlike the WiredTiger cache, it has no 1 GiB subtracted.

### `replsets.livenessProbe.failureThreshold`

Number of consecutive unsuccessful tries of the [liveness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) to be undertaken before giving up.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `4`        |

### `replsets.livenessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the [liveness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `60`       |

### `replsets.livenessProbe.periodSeconds`

How often to perform a [liveness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) (in seconds).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `30`       |

### `replsets.livenessProbe.timeoutSeconds`

Number of seconds after which the [liveness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) times out.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10`       |

### `replsets.livenessProbe.startupDelaySeconds`

Deprecated. Starting with version 1.23.0, this option has no effect. To give `mongod` more time to start, use [`replsets.startupProbe.failureThreshold`](#replsetsstartupprobefailurethreshold).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `7200`     |

### `replsets.readinessProbe.failureThreshold`

Number of consecutive unsuccessful tries of the [readiness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) to be undertaken before giving up.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `8`        |

### `replsets.readinessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the [readiness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10`       |

### `replsets.readinessProbe.periodSeconds`

How often to perform a [readiness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) (in seconds).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `3`        |

### `replsets.readinessProbe.successThreshold`

Minimum consecutive successes for the [readiness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) to be considered successful after having failed.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `replsets.readinessProbe.timeoutSeconds`

Number of seconds after which the [readiness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) times out.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `2`        |

### `replsets.startupProbe.failureThreshold`

Number of consecutive failed tries of the [startup probe](architecture-probes.md#mongod-pods) before the kubelet restarts the `mongod` container. The startup probe checks that `mongod` accepts connections. Kubernetes runs the liveness and readiness probes only after it passes. With the default period, the default value gives `mongod` 24 hours to start. Non-voting, hidden members and the arbiter inherit the startup probe of their replica set unless you set `replsets.nonvoting.startupProbe` or `replsets.hidden.startupProbe`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `8640`     |

### `replsets.startupProbe.periodSeconds`

How often to perform the [startup probe](architecture-probes.md#mongod-pods), in seconds.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10`       |

### `replsets.startupProbe.timeoutSeconds`

Number of seconds after which the [startup probe](architecture-probes.md#mongod-pods) times out.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10`       |

### `replsets.containerSecurityContext`

A custom [Kubernetes Security Context for a Container :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) to be used instead of the default one.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      | `privileged: false`          |

### `replsets.podSecurityContext`

A custom [Kubernetes Security Context for a Pod :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) to be used instead of the default one.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      | <pre>runAsUser: 1001<br>runAsGroup: 1001<br>supplementalGroups: [1001]</pre> |

### `replsets.runtimeClassName`

Name of the [Kubernetes Runtime Class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/containers/runtime-class/) for Replica Set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `image-rc` |

### `replsets.hookScript.configMapRef.name`

The name of the ConfigMap that contains a custom hook script that you can apply to the replica set Pods before the main process.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `hookscript-configmap` |

### `replsets.hookScript.script`

The inline hook script that you can apply to the replica set Pods before the main process.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `#!/usr/bin/env bash <br> echo "Hookscript started"` |

### `replsets.sidecars.image`

Image for the [custom sidecar container](sidecar.md) for Replica Set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `busybox`  |

### `replsets.sidecars.command`

Command for the [custom sidecar container](sidecar.md) for Replica Set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-application-array-outline: array       | `["/bin/sh"]` |

### `replsets.sidecars.args`

Command arguments for the [custom sidecar container](sidecar.md) for Replica Set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-application-array-outline: array       | `["-c", "while true; do echo echo $(date -u) 'test' >> /dev/null; sleep 5;done"]` |

### `replsets.sidecars.name`

Name of the [custom sidecar container](sidecar.md) for Replica Set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `rs-sidecar-1` |

### `replsets.sidecars.volumeMounts.mountPath`

Mount path of the [custom sidecar container](sidecar.md) volume for Replica Set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `/volume1` |

### `replsets.sidecars.volumeMounts.name`

Name of the [custom sidecar container](sidecar.md) volume for Replica Set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `sidecar-volume-claim` |

### `replsets.sidecarVolumes.name`

Name of the [custom sidecar container](sidecar.md) volume for Replica Set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `sidecar-config` |

### `replsets.sidecarVolumes.configMap.name`

Name of the [ConfigMap  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volumes/#configmap) for a [custom sidecar container](sidecar.md) volume for Replica Set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `myconfigmap` |

### `replsets.sidecarVolumes.secret.secretName`

Name of the [Secret  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volumes/#secret) for a [custom sidecar container](sidecar.md) volume for Replica Set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `sidecar-secret` |

### `replsets.sidecarVolumes.nfs.server`

The hostname of the NFS server that will provide remote filesystem to the [custom sidecar container](sidecar.md) volume for Replica Set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `nfs-service.storage.svc.cluster.local` |

### `replsets.sidecarVolumes.nfs.path`

The path on the NFS server that will be provided as a remote filesystem to the [custom sidecar container](sidecar.md) volume for Replica Set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `/psmdb-some-name-rs0` |

### `replsets.sidecarPVCs`

[Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) for the [custom sidecar container](sidecar.md) volume for Replica Set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      |            |

### `replsets.podDisruptionBudget.maxUnavailable`

The [Kubernetes Pod distribution budget  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) limit specifying the maximum value for unavailable Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `replsets.podDisruptionBudget.minAvailable`

The [Kubernetes Pod distribution budget  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) limit specifying the minimum value for available Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `replsets.splitHorizons.REPLICASET-POD-NAME.external`

External URI for [Split-horizon](expose.md#exposing-replica-set-with-split-horizon-dns) for replica set Pods of the exposed cluster. Starting with version 1.24.0, the Operator adds this name to the TLS certificates when you set or change it.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `rs0-0.mycluster.xyz` |

### `replsets.splitHorizons.REPLICASET-POD-NAME.external-2`

External URI for [Split-horizon](expose.md#exposing-replica-set-with-split-horizon-dns) for replica set Pods of the exposed cluster. Starting with version 1.24.0, the Operator adds this name to the TLS certificates when you set or change it.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `rs0-0.mycluster2.xyz` |

### `replsets.expose.enabled`

Enable or disable exposing [MongoDB Replica Set  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/replication/) nodes with dedicated IP addresses.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`    |

### `replsets.expose.type`

The [IP address type  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types) to be exposed.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `ClusterIP`|

### `replsets.expose.loadBalancerClass`

Define the implementation of the load balancer you want to use. This setting enables you to select a custom or specific load balancer class instead of the default one provided by the cloud provider.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `eks.amazonaws.com/nlb`|

### `replsets.expose.loadBalancerSourceRanges`

The range of client IP addresses from which the load balancer should be reachable (if not set, there is no limitations).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `10.0.0.0/8` |

### `replsets.expose.annotations`

The [Kubernetes annotations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) metadata for the MongoDB mongod daemon.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http` |

### `replsets.expose.labels`

The [Kubernetes labels  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) for the MongoDB Replica Set Service.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `rack: rack-22` |

### `replsets.expose.internalTrafficPolicy`

Specifies whether Service for MongoDB instances should [route internal traffic to cluster-wide or to node-local endpoints :octicons-link-external-16:](https://kubernetes.io/docs/concepts/services-networking/service-traffic-policy/) (it can influence the load balancing effectiveness).

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `Local` |

### `replsets.expose.externalTrafficPolicy`

Specifies whether Service for MongoDB instances [should route external traffic :octicons-link-external-16:](https://kubernetes.io/docs/tasks/access-application-cluster/create-external-load-balancer/#preserving-the-client-source-ip) to cluster-wide (`Cluster`) or to node-local (`Local`) endpoints. It [can influence the load balancing effectiveness](expose.md#connecting-from-outside-kubernetes).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Local` |

!!! note "Service protocol configuration"

    Starting from Operator version 1.22.0, the Operator automatically sets `appProtocol: mongo` on Service ports for replica sets. This is required for service mesh implementations (such as Istio) because MongoDB uses a server-first protocol, which breaks mTLS without explicit protocol specification. The `appProtocol` field is set automatically and cannot be configured manually.

### `replsets.expose.externalDNS.prefix`

DNS label prefix for automatically generated hostnames for each per-Pod Service using the External DNS controller. The hostnames are generated in the form `{prefix}-{replsetName}-{podIndex}.{domain}`.

!!! note

    The Operator owns `external-dns.alpha.kubernetes.io/hostname` and `/ttl` on Services marked with `percona.com/external-dns-managed: "true"`. Customize those values through this section; do not edit the annotations on the Service directly. See [How the Operator manages External DNS annotations](expose.md#how-the-operator-manages-external-dns-annotations).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster` |

### `replsets.expose.externalDNS.domain`

Base domain for automatically generated hostnames by the External DNS Controller. Must be a valid domain name.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `mongo.example.com` |

### `replsets.expose.externalDNS.ttl`

Optional TTL in seconds for the `external-dns.alpha.kubernetes.io/ttl` annotation on each per-Pod Service.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `300`        |

### `replsets.nonvoting.enabled`

Enable or disable creation of [Replica Set non-voting instances](arbiter.md#non-voting-nodes) within the cluster.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`    |

### `replsets.nonvoting.size`

The number of [Replica Set non-voting instances](arbiter.md#non-voting-nodes) within the cluster.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `replsets.nonvoting.podSecurityContext`

A custom [Kubernetes Security Context for a Pod :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) to be used instead of the default one.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `{}` |

### `replsets.nonvoting.containerSecurityContext`

A custom [Kubernetes Security Context for a Container :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) to be used instead of the default one.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `{}` |

### `replsets.nonvoting.affinity.antiAffinityTopologyKey`

The [Kubernetes topologyKey  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#inter-pod-affinity-and-anti-affinity-beta-feature) node affinity constraint for the non-voting nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `kubernetes.io/hostname` |

### `replsets.nonvoting.affinity.advanced`

In cases where the pods require complex tuning the advanced option turns off the `topologykey` effect. This setting allows the standard Kubernetes affinity constraints of any complexity to be used.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      |            |

### `replsets.nonvoting.tolerations.key`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) key for the non-voting nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `node.alpha.kubernetes.io/unreachable` |

### `replsets.nonvoting.tolerations.operator`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) operator for the non-voting nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Exists`   |

### `replsets.nonvoting.tolerations.effect`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) effect for the non-voting nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `NoExecute`|

### `replsets.nonvoting.tolerations.tolerationSeconds`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) time limit for the non-voting nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `6000`     |

### `replsets.nonvoting.priorityClassName`

The [Kuberentes Pod priority class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#priorityclass) for the non-voting nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `high priority` |

### `replsets.nonvoting.hookScript.configMapRef.name`

The name of the ConfigMap that contains a custom hook script that you can apply to the non-voting replica set members before the main process.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `hookscript-configmap` |

### `replsets.nonvoting.hookScript.script`

The inline hook script that you can apply to the non-voting replica set members before the main process.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `#!/usr/bin/env bash <br> echo "Hookscript started"` |


### `replsets.nonvoting.annotations`

The [Kubernetes annotations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) metadata for the non-voting nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `iam.amazonaws.com/role: role-arn` |

### `replsets.nonvoting.labels`

The [Kubernetes affinity labels  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/) for the non-voting nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | `rack: rack-22` |

### `replsets.nonvoting.nodeSelector`

The [Kubernetes nodeSelector  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#nodeselector) affinity constraint for the non-voting nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | `disktype: ssd` |

### `replsets.nonvoting.podDisruptionBudget.maxUnavailable`

The [Kubernetes Pod distribution budget  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) limit specifying the maximum value for unavailable Pods among non-voting nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `replsets.nonvoting.podDisruptionBudget.minAvailable`

The [Kubernetes Pod distribution budget  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) limit specifying the minimum value for available Pods among non-voting nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `replsets.nonvoting.resources.limits.cpu`

[Kubernetes CPU limit  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for MongoDB container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `300m`     |

### `replsets.nonvoting.resources.limits.memory`

[Kubernetes Memory limit  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for MongoDB container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `0.5G`     |

### `replsets.nonvoting.resources.requests.cpu`

The [Kubernetes CPU requests  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for MongoDB container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `300m`     |

### `replsets.nonvoting.resources.requests.memory`

The [Kubernetes Memory requests  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for MongoDB container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `0.5G`     |

### `replsets.nonvoting.vpa.objectName`

The name of the VerticalPodAutoscaler object the Operator reads recommendations from for this component. When not set, the Operator uses `<cluster-name>-<replset-name>-nv-vpa`. Requires [`vpa.enabled`](#vpaenabled). See [Configure vertical autoscaling](scaling-vpa.md#use-your-own-vpa-object-names).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-custom-vpa` |

### `replsets.nonvoting.vpa.minAllowed.cpu`

The minimum CPU request the Operator applies to this component. Overrides [`vpa.minAllowed.cpu`](#vpaminallowedcpu). If you leave it out, the global value applies. Must not exceed the component's `maxAllowed.cpu`, or the Operator doesn't update the cluster until you fix the bounds.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `500m`     |

### `replsets.nonvoting.vpa.minAllowed.memory`

The minimum memory request the Operator applies to this component. Overrides [`vpa.minAllowed.memory`](#vpaminallowedmemory). If you leave it out, the global value applies. Must not exceed the component's `maxAllowed.memory`, or the Operator doesn't update the cluster until you fix the bounds.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `512Mi`    |

### `replsets.nonvoting.vpa.maxAllowed.cpu`

The maximum CPU request the Operator applies to this component. Overrides [`vpa.maxAllowed.cpu`](#vpamaxallowedcpu). If you leave it out, the global value applies.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `"4"`      |

### `replsets.nonvoting.vpa.maxAllowed.memory`

The maximum memory request the Operator applies to this component. Overrides [`vpa.maxAllowed.memory`](#vpamaxallowedmemory). If you leave it out, the global value applies.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `16Gi`     |

### `replsets.nonvoting.vpa.stabilizationWindow`

The minimum time between two recommendations the Operator accepts for this component. Overrides [`vpa.stabilizationWindow`](#vpastabilizationwindow).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `4h`       |

### `replsets.nonvoting.volumeSpec.emptyDir`

The [Kubernetes emptyDir volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir), i.e. the directory which will be created on a node, and will be accessible to the MongoDB Pod containers.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `{}`       |

### `replsets.nonvoting.volumeSpec.hostPath.path`

[Kubernetes hostPath volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath), i.e. the file or directory of a node that will be accessible to the MongoDB Pod containers.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `/data`    |

### `replsets.nonvoting.volumeSpec.hostPath.type`

The [Kubernetes hostPath volume type  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Directory`|

### `replsets.nonvoting.volumeSpec.persistentVolumeClaim.annotations`

The [Kubernetes annotations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) metadata for [Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http` |

### `replsets.nonvoting.volumeSpec.persistentVolumeClaim.labels`

The [Kubernetes labels  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) metadata for [Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `rack: rack-22` |

### `replsets.nonvoting.volumeSpec.persistentVolumeClaim.storageClassName`

The [Kubernetes Storage Class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/storage-classes/) to use with the MongoDB container [Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims) for the non-voting nodes. Use Storage Class with XFS as the default filesystem if possible, [for better MongoDB performance  :octicons-link-external-16:](https://dba.stackexchange.com/questions/190578/is-xfs-still-the-best-choice-for-mongodb.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `standard` |

### `replsets.nonvoting.volumeSpec.persistentVolumeClaim.volumeAttributesClassName`

The name of the [volumeAttributesClassName :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volume-attributes-classes/) used to modify the provisioned PVCs bound to MongoDB Pods. See [How to configure VolumeAttributesClass for Persistent Volumes](volume-attributes-class.md) to learn more.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `silver` |

### `replsets.nonvoting.volumeSpec.persistentVolumeClaim.accessModes`

The [Kubernetes Persistent Volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) access modes for the MongoDB container for the non-voting nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-application-array-outline: array       | `[ "ReadWriteOnce" ]` |

### `replsets.nonvoting.volumeSpec.persistentVolumeClaim.resources.requests.storage`

The [Kubernetes Persistent Volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) size for the MongoDB container for the non-voting nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `3Gi`      |


### `replsets.nonvoting.journalStorage.persistentVolumeClaim.resources.requests.storage`

The size of the PVC that stores the WiredTiger journal of non-voting members. Required when the `replsets.nonvoting.journalStorage.persistentVolumeClaim` subsection is set. Supports the same options as [`replsets.journalStorage.persistentVolumeClaim`](#replsetsjournalstoragepersistentvolumeclaimstorageclassname). See [Use separate volumes for the journal and logs](storage-journal-logs.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `2Gi` |

### `replsets.nonvoting.logStorage.persistentVolumeClaim.resources.requests.storage`

The size of the PVC that stores `mongod` logs of non-voting members. Required when the `replsets.nonvoting.logStorage.persistentVolumeClaim` subsection is set. Supports the same options as [`replsets.logStorage.persistentVolumeClaim`](#replsetslogstoragepersistentvolumeclaimstorageclassname). See [Use separate volumes for the journal and logs](storage-journal-logs.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `2Gi` |

### `replsets.hidden.enabled`

Enable or disable creation of [Replica Set hidden instances](arbiter.md#hidden-nodes) within the cluster.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`    |

### `replsets.hidden.size`

The number of [Replica Set hidden instances](arbiter.md#hidden-nodes) within the cluster.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `replsets.hidden.podSecurityContext`

A custom [Kubernetes Security Context for a Pod :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) to be used instead of the default one.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `{}` |

### `replsets.hidden.containerSecurityContext`

A custom [Kubernetes Security Context for a Container :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) to be used instead of the default one.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `{}` |

### `replsets.hidden.affinity.antiAffinityTopologyKey`

The [Kubernetes topologyKey  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#inter-pod-affinity-and-anti-affinity-beta-feature) node affinity constraint for the hidden nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `kubernetes.io/hostname` |

### `replsets.hidden.affinity.advanced`

In cases where the pods require complex tuning, the advanced option turns off the `topologykey` effect. This setting allows the standard Kubernetes affinity constraints of any complexity to be used.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      |            |

### `replsets.hidden.tolerations.key`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) key for the hidden nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `node.alpha.kubernetes.io/unreachable` |

### `replsets.hidden.tolerations.operator`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) operator for the hidden nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Exists`   |

### `replsets.hidden.tolerations.effect`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) effect for the hidden nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `NoExecute`|

### `replsets.hidden.tolerations.tolerationSeconds`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) time limit for the hidden nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `6000`     |

### `replsets.hidden.priorityClassName`

The [Kuberentes Pod priority class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#priorityclass) for the hidden nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `high priority` |

### `replsets.hidden.hookScript.configMapRef.name`

The name of the ConfigMap that contains a custom hook script that you can apply to the hidden replica set members before the main process.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `hookscript-configmap` |

### `replsets.hidden. hookScript.script`

The inline hook script that you can apply to the hidden replica set members before the main process.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `#!/usr/bin/env bash <br> echo "Hookscript started"` |

### `replsets.hidden.annotations`

The [Kubernetes annotations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) metadata for the hidden nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `iam.amazonaws.com/role: role-arn` |

### `replsets.hidden.labels`

The [Kubernetes affinity labels  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/) for the hidden nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | `rack: rack-22` |

### `replsets.hidden.nodeSelector`

The [Kubernetes nodeSelector  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#nodeselector) affinity constraint for the hidden nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | `disktype: ssd` |

### `replsets.hidden.podDisruptionBudget.maxUnavailable`

The [Kubernetes Pod distribution budget  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) limit specifying the maximum value for unavailable Pods among hidden nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `replsets.hidden.podDisruptionBudget.minAvailable`

The [Kubernetes Pod distribution budget  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) limit specifying the minimum value for available Pods among hidden nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `replsets.hidden.resources.limits.cpu`

[Kubernetes CPU limit :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for MongoDB container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `300m`     |

### `replsets.hidden.resources.limits.memory`

[Kubernetes Memory limit  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for MongoDB container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `0.5G`     |

### `replsets.hidden.vpa.objectName`

The name of the VerticalPodAutoscaler object the Operator reads recommendations from for this component. When not set, the Operator uses `<cluster-name>-<replset-name>-hidden-vpa`. Requires [`vpa.enabled`](#vpaenabled). See [Configure vertical autoscaling](scaling-vpa.md#use-your-own-vpa-object-names).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-custom-vpa` |

### `replsets.hidden.vpa.minAllowed.cpu`

The minimum CPU request the Operator applies to this component. Overrides [`vpa.minAllowed.cpu`](#vpaminallowedcpu). If you leave it out, the global value applies. Must not exceed the component's `maxAllowed.cpu`, or the Operator doesn't update the cluster until you fix the bounds.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `500m`     |

### `replsets.hidden.vpa.minAllowed.memory`

The minimum memory request the Operator applies to this component. Overrides [`vpa.minAllowed.memory`](#vpaminallowedmemory). If you leave it out, the global value applies. Must not exceed the component's `maxAllowed.memory`, or the Operator doesn't update the cluster until you fix the bounds.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `512Mi`    |

### `replsets.hidden.vpa.maxAllowed.cpu`

The maximum CPU request the Operator applies to this component. Overrides [`vpa.maxAllowed.cpu`](#vpamaxallowedcpu). If you leave it out, the global value applies.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `"4"`      |

### `replsets.hidden.vpa.maxAllowed.memory`

The maximum memory request the Operator applies to this component. Overrides [`vpa.maxAllowed.memory`](#vpamaxallowedmemory). If you leave it out, the global value applies.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `16Gi`     |

### `replsets.hidden.vpa.stabilizationWindow`

The minimum time between two recommendations the Operator accepts for this component. Overrides [`vpa.stabilizationWindow`](#vpastabilizationwindow).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `4h`       |

### `replsets.hidden.volumeSpec.emptyDir`

The [Kubernetes emptyDir volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir), i.e. the directory which will be created on a node, and will be accessible to the MongoDB Pod containers.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `{}`       |

### `replsets.hidden.volumeSpec.hostPath.path`

[Kubernetes hostPath volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath), i.e. the file or directory of a node that will be accessible to the MongoDB Pod containers.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `/data`    |

### `replsets.hidden.volumeSpec.hostPath.type`

The [Kubernetes hostPath volume type  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Directory`|

### `replsets.hidden.volumeSpec.persistentVolumeClaim.annotations`

The [Kubernetes annotations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) metadata for [Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http` |

### `replsets.hidden.volumeSpec.persistentVolumeClaim.labels`

The [Kubernetes labels  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) metadata for [Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `rack: rack-22` |

### `replsets.hidden.volumeSpec.persistentVolumeClaim.storageClassName`

The [Kubernetes Storage Class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/storage-classes/) to use with the MongoDB container [Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims) for the hidden nodes. Use Storage Class with XFS as the default filesystem if possible, [for better MongoDB performance  :octicons-link-external-16:](https://dba.stackexchange.com/questions/190578/is-xfs-still-the-best-choice-for-mongodb).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `standard` |

### `replsets.hidden.volumeSpec.persistentVolumeClaim.volumeAttributesClassName`

The name of the [volumeAttributesClassName :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volume-attributes-classes/) used to modify the provisioned PVCs bound to MongoDB Pods. See [How to configure VolumeAttributesClass for Persistent Volumes](volume-attributes-class.md) to learn more.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `silver` |

### `replsets.hidden.volumeSpec.persistentVolumeClaim.accessModes`

The [Kubernetes Persistent Volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) access modes for the MongoDB container for the hidden nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-application-array-outline: array       | `[ "ReadWriteOnce" ]` |

### `replsets.hidden.volumeSpec.persistentVolumeClaim.resources.requests.storage`

The [Kubernetes Persistent Volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) size for the MongoDB container for the hidden nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `3Gi`      |


### `replsets.hidden.journalStorage.persistentVolumeClaim.resources.requests.storage`

The size of the PVC that stores the WiredTiger journal of hidden members. Required when the `replsets.hidden.journalStorage.persistentVolumeClaim` subsection is set. Supports the same options as [`replsets.journalStorage.persistentVolumeClaim`](#replsetsjournalstoragepersistentvolumeclaimstorageclassname). See [Use separate volumes for the journal and logs](storage-journal-logs.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `2Gi` |

### `replsets.hidden.logStorage.persistentVolumeClaim.resources.requests.storage`

The size of the PVC that stores `mongod` logs of hidden members. Required when the `replsets.hidden.logStorage.persistentVolumeClaim` subsection is set. Supports the same options as [`replsets.logStorage.persistentVolumeClaim`](#replsetslogstoragepersistentvolumeclaimstorageclassname). See [Use separate volumes for the journal and logs](storage-journal-logs.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `2Gi` |

### `replsets.arbiter.enabled`

Enable or disable creation of [Replica Set Arbiter  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/core/replica-set-arbiter/) nodes within the cluster.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`    |

### `replsets.arbiter.size`

The number of [Replica Set Arbiter  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/core/replica-set-arbiter/) instances within the cluster.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `replsets.arbiter.affinity.antiAffinityTopologyKey`

The [Kubernetes topologyKey  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#inter-pod-affinity-and-anti-affinity-beta-feature) node affinity constraint for the Arbiter.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `kubernetes.io/hostname` |

### `replsets.arbiter.affinity.advanced`

In cases where the pods require complex tuning the advanced option turns off the `topologykey` effect. This setting allows the standard Kubernetes affinity constraints of any complexity to be used.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      |            |

### `replsets.arbiter.tolerations.key`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) key for the Arbiter nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `node.alpha.kubernetes.io/unreachable` |

### `replsets.arbiter.tolerations.operator`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) operator for the Arbiter nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Exists`   |

### `replsets.arbiter.tolerations.effect`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) effect for the Arbiter nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `NoExecute`|

### `replsets.arbiter.tolerations.tolerationSeconds`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) time limit for the Arbiter nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `6000`     |

### `replsets.arbiter.priorityClassName`

The [Kuberentes Pod priority class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#priorityclass) for the Arbiter nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `high priority` |

### `replsets.arbiter.hookScript.configMapRef.name`

The name of the ConfigMap that contains a custom hook script that you can apply to the arbiter replica set members before the main process.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `hookscript-configmap` |

### `replsets.arbiter.hookScript.script`

The inline hook script that you can apply to the arbiter replica set members before the main process.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `#!/usr/bin/env bash <br> echo "Hookscript started"` |

### `replsets.arbiter.annotations`

The [Kubernetes annotations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) metadata for the Arbiter nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `iam.amazonaws.com/role: role-arn` |

### `replsets.arbiter.labels`

The [Kubernetes affinity labels  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/) for the Arbiter nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | `rack: rack-22` |

### `replsets.arbiter.nodeSelector`

The [Kubernetes nodeSelector  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#nodeselector) affinity constraint for the Arbiter nodes.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | `disktype: ssd` |

### `replsets.resources.limits.cpu`

[Kubernetes CPU limit  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for MongoDB container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `300m`     |

### `replsets.resources.limits.memory`

[Kubernetes Memory limit  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for MongoDB container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `0.5G`     |

### `replsets.resources.requests.cpu`

The [Kubernetes CPU requests  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for MongoDB container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `300m`     |

### `replsets.resources.requests.memory`

The [Kubernetes Memory requests  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for MongoDB container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `0.5G`     |

### `replsets.vpa.objectName`

The name of the VerticalPodAutoscaler object the Operator reads recommendations from for this component. When not set, the Operator uses `<cluster-name>-<replset-name>-vpa`. Requires [`vpa.enabled`](#vpaenabled). See [Configure vertical autoscaling](scaling-vpa.md#use-your-own-vpa-object-names).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-custom-vpa` |

### `replsets.vpa.minAllowed.cpu`

The minimum CPU request the Operator applies to this component. Overrides [`vpa.minAllowed.cpu`](#vpaminallowedcpu). If you leave it out, the global value applies. Must not exceed the component's `maxAllowed.cpu`, or the Operator doesn't update the cluster until you fix the bounds.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `500m`     |

### `replsets.vpa.minAllowed.memory`

The minimum memory request the Operator applies to this component. Overrides [`vpa.minAllowed.memory`](#vpaminallowedmemory). If you leave it out, the global value applies. Must not exceed the component's `maxAllowed.memory`, or the Operator doesn't update the cluster until you fix the bounds.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `512Mi`    |

### `replsets.vpa.maxAllowed.cpu`

The maximum CPU request the Operator applies to this component. Overrides [`vpa.maxAllowed.cpu`](#vpamaxallowedcpu). If you leave it out, the global value applies.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `"4"`      |

### `replsets.vpa.maxAllowed.memory`

The maximum memory request the Operator applies to this component. Overrides [`vpa.maxAllowed.memory`](#vpamaxallowedmemory). If you leave it out, the global value applies.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `16Gi`     |

### `replsets.vpa.stabilizationWindow`

The minimum time between two recommendations the Operator accepts for this component. Overrides [`vpa.stabilizationWindow`](#vpastabilizationwindow).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `4h`       |

### `replsets.volumeSpec.emptyDir`

The [Kubernetes emptyDir volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir), i.e. the directory which will be created on a node, and will be accessible to the MongoDB Pod containers.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `{}`       |

### `replsets.volumeSpec.hostPath.path`

[Kubernetes hostPath volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath), i.e. the file or directory of a node that will be accessible to the MongoDB Pod containers.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `/data`    |

### `replsets.volumeSpec.hostPath.type`

The [Kubernetes hostPath volume type  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Directory`|

### `replsets.volumeSpec.persistentVolumeClaim.annotations`

The [Kubernetes annotations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) metadata for [Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http` |

### `replsets.volumeSpec.persistentVolumeClaim.labels`

The [Kubernetes labels  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) metadata for [Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `rack: rack-22` |

### `replsets.volumeSpec.persistentVolumeClaim.storageClassName`

The [Kubernetes Storage Class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/storage-classes/) to use with the MongoDB container [Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims). Use Storage Class with XFS as the default filesystem if possible, [for better MongoDB performance  :octicons-link-external-16:](https://dba.stackexchange.com/questions/190578/is-xfs-still-the-best-choice-for-mongodb).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `standard` |

### `replsets.volumeSpec.persistentVolumeClaim.volumeAttributesClassName`

The name of the [volumeAttributesClassName :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volume-attributes-classes/) used to modify the provisioned PVCs bound to MongoDB Pods. See [How to configure VolumeAttributesClass for Persistent Volumes](volume-attributes-class.md) to learn more.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `silver` |

### `replsets.volumeSpec.persistentVolumeClaim.accessModes`

The [Kubernetes Persistent Volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) access modes for the MongoDB container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-application-array-outline: array       | `[ "ReadWriteOnce" ]` |

### `replsets.volumeSpec.persistentVolumeClaim.resources.requests.storage`

The [Kubernetes Persistent Volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) size for the MongoDB container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `3Gi`      |


### `replsets.journalStorage.persistentVolumeClaim.storageClassName`

The [Kubernetes Storage Class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/storage-classes/) for the PVC that stores the WiredTiger journal of replica set members, mounted at `/data/db/journal`. Starting with version 1.24.0, setting `journalStorage` moves the WiredTiger journal off the data volume. Can't be removed once set. See [Use separate volumes for the journal and logs](storage-journal-logs.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `standard` |

### `replsets.journalStorage.persistentVolumeClaim.accessModes`

The [Kubernetes Persistent Volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) access modes for the PVC that stores the WiredTiger journal of replica set members. Defaults to `ReadWriteOnce` if not set.

| Value type  | Example    |
| ----------- | ---------- |
| :material-application-array-outline: array       | `[ "ReadWriteOnce" ]` |

### `replsets.journalStorage.persistentVolumeClaim.resources.requests.storage`

The size of the PVC that stores the WiredTiger journal of replica set members. Required when the `replsets.journalStorage.persistentVolumeClaim` subsection is set. The Operator creates one PVC of this size per Pod.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `2Gi` |

### `replsets.logStorage.persistentVolumeClaim.storageClassName`

The [Kubernetes Storage Class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/storage-classes/) for the PVC that stores `mongod` logs of replica set members, mounted at `/data/db/logs`. Starting with version 1.24.0, setting `logStorage` moves `mongod` logs off the data volume. Requires the log collector. See [Use separate volumes for the journal and logs](storage-journal-logs.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `standard` |

### `replsets.logStorage.persistentVolumeClaim.accessModes`

The [Kubernetes Persistent Volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) access modes for the PVC that stores `mongod` logs of replica set members. Defaults to `ReadWriteOnce` if not set.

| Value type  | Example    |
| ----------- | ---------- |
| :material-application-array-outline: array       | `[ "ReadWriteOnce" ]` |

### `replsets.logStorage.persistentVolumeClaim.resources.requests.storage`

The size of the PVC that stores `mongod` logs of replica set members. Required when the `replsets.logStorage.persistentVolumeClaim` subsection is set. The Operator creates one PVC of this size per Pod.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `2Gi` |

### `replsets.hostAliases.ip`

The IP address for [Kubernetes host aliases  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/network/customize-hosts-file-for-pods/) for replica set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `"10.10.0.2"` |

### `replsets.hostAliases.hostnames`

Hostnames for [Kubernetes host aliases  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/network/customize-hosts-file-for-pods/) for replica set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      |            |

### `replsets.search.size`

Per-replica-set override for the number of `mongot` pods for this replica set
or shard. Fully replaces [`search.size`](#searchsize) for this replica set.
The value must be `1`. Has no effect unless
[`search.enabled`](#searchenabled) is `true`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `replsets.search.storage.persistentVolumeClaim.resources.requests.storage`

Per-replica-set override for the `mongot` PVC size. Fully replaces the
cluster-wide [`search.storage`](#searchstoragepersistentvolumeclaimresourcesrequestsstorage)
value for this replica set or shard. Starting with version 1.24.0, the Operator sets this option when it [grows the search PVC automatically](scaling-storage-resize.md#search-volumes).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `20Gi`     |

### `replsets.search.resources.requests.cpu`

Per-replica-set override for `mongot` CPU requests. Fully replaces the
cluster-wide [`search.resources`](#searchresourcesrequestscpu) value for this
replica set or shard.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `"2"`      |

### `replsets.search.resources.requests.memory`

Per-replica-set override for `mongot` memory requests. Fully replaces the
cluster-wide value for this replica set or shard.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `2Gi`      |

### `replsets.search.resources.limits.cpu`

Per-replica-set override for `mongot` CPU limits. Fully replaces the
cluster-wide value for this replica set or shard.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `"2"`      |

### `replsets.search.resources.limits.memory`

Per-replica-set override for `mongot` memory limits. Fully replaces the
cluster-wide value for this replica set or shard.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `2Gi`      |

### `replsets.search.jvmFlags`

Per-replica-set override for `mongot` JVM flags. Fully replaces the
cluster-wide [`search.jvmFlags`](#searchjvmflags) value for this replica set
or shard.

| Value type  | Example    |
| ----------- | ---------- |
| :material-application-array-outline: array       | `["-Xmx1g", "-Xms1g"]` |

### `replsets.search.affinity.antiAffinityTopologyKey`

Per-replica-set override for the `mongot`
[topologyKey :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#inter-pod-affinity-and-anti-affinity-beta-feature).
Fully replaces the cluster-wide affinity for this replica set or shard.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `kubernetes.io/hostname` |

### `replsets.search.affinity.advanced`

Per-replica-set override that allows advanced Kubernetes affinity constraints
for this replica set's `mongot` Pods. Fully replaces the cluster-wide affinity.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      |            |

### `replsets.search.nodeSelector`

Per-replica-set override for the `mongot` node selector. Fully replaces the cluster-wide value.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | `disktype: ssd` |

### `replsets.search.tolerations.key`

Per-replica-set override for `mongot` Pod tolerations. Setting tolerations here
replaces the full cluster-wide tolerations list for this replica set or shard.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `node.alpha.kubernetes.io/unreachable` |

### `replsets.search.tolerations.operator`

The tolerations operator for this replica set’s `mongot` Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Exists` |

### `replsets.search.tolerations.effect`

The tolerations effect for this replica set’s `mongot` Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `NoExecute` |

### `replsets.search.tolerations.tolerationSeconds`

The toleration seconds for this replica set’s `mongot` Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `6000`     |

### `replsets.search.annotations`

Per-replica-set override for `mongot` Pod annotations. Fully replaces the
cluster-wide value.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | |

### `replsets.search.labels`

Per-replica-set override for `mongot` Pod labels. Fully replaces the
cluster-wide value.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | |

### `replsets.search.containerSecurityContext`

Per-replica-set override for the `mongot` container security context. Fully
replaces the cluster-wide value.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `{}` |

### `replsets.search.podSecurityContext`

Per-replica-set override for the `mongot` Pod security context. Fully replaces
the cluster-wide value.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `{}` |

## <a name="operator-pmm-section"></a>PMM Section

The `pmm` section in the deploy/cr.yaml file contains configuration
options for Percona Monitoring and Management.

### `pmm.enabled`

Enables or disables monitoring Percona Server for MongoDB with [PMM  :octicons-link-external-16:](https://www.percona.com/doc/percona-monitoring-and-managementindex.metrics-monitor.dashboard.html).

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`    |

### `pmm.image`

PMM Client Docker image to use.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `percona/pmm-client:{{ pmm3recommended }}` |

### `pmm.serverHost`

Address of the PMM Server to collect data from the Cluster.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `monitoring-service` |

### `pmm.authenticationMechanism`

The authentication mechanism to use when establishing a connection to MongoDB for monitoring with PMM. Supported values are `SCRAM-SHA-256` and `SCRAM-SHA-1`. Available starting with Operator version 1.23.0.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `SCRAM-SHA-256` |

### `pmm.containerSecurityContext`

A custom [Kubernetes Security Context for a Container :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) to be used instead of the default one.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `{}` |

### pmm.customClusterName

A custom name to define for a cluster. PMM Server uses this name to properly parse the metrics and display them on dashboards. Using a custom name is useful for clusters deployed in different data centers - PMM Server connects them and monitors them as one deployment. Another use case is for clusters deployed with the same name in different namespaces - PMM treats each cluster separately.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `mongo-cluster` |

### `pmm.querySource`

Defines the source for Query Analytics (QAN) data collection. The Operator passes this value to PMM Client as the `--query-source` flag when adding the MongoDB service. Available starting with Operator version 1.23.0.

Supported values:

* `profiler` — collect queries via the MongoDB profiler (default). Requires profiling to be enabled in PMM and in MongoDB. See [Configure the profiler query source](monitoring.md#configure-the-profiler-query-source).
* `mongolog` — collect queries from mongod log files. Requires [log collector](persistent-logging.md) to be enabled so that logs are written to `/data/db/logs/`. See [Configure the mongolog query source](monitoring.md#configure-the-mongolog-query-source).

If omitted, the Operator does not pass the `--query-source` flag and PMM uses the profiler method.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `mongolog` |

### `pmm.mongodParams`

Additional parameters which will be passed to the [pmm-admin add mongodb  :octicons-link-external-16:](https://docs.percona.com/percona-monitoring-and-management/3/use/commands/pmm-admin/add.html#add-mongodb) command for `mongod` Pods. For example, pass `--enable-all-collectors` to [collect database and collection metrics](monitoring.md#collect-database-and-collection-metrics). Changing this value restarts the Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `--environment=DEV-ENV --custom-labels=DEV-ENV` |

### `pmm.mongosParams`

Additional parameters which will be passed to the [pmm-admin add mongodb  :octicons-link-external-16:](https://docs.percona.com/percona-monitoring-and-management/3/use/commands/pmm-admin/add.html#add-mongodb) command for `mongos` Pods. For example, pass `--enable-all-collectors` to [collect database and collection metrics](monitoring.md#collect-database-and-collection-metrics). Changing this value restarts the Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `--environment=DEV-ENV --custom-labels=DEV-ENV` |

### `pmm.resources.requests.cpu`

The [Kubernetes CPU requests  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for PMM Client container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `300m`     |

### `pmm.resources.requests.memory`

The [Kubernetes Memory requests  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for PMM Client container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `150M`     |

### `pmm.resources.limits.cpu`

[Kubernetes CPU limit  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for PMM Client container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `400m`     |

### `pmm.resources.limits.memory`

[Kubernetes Memory limit  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for PMM Client container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `256M`     |

### `pmm.livenessProbe.httpGet`

A custom [Kubernetes liveness probe :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) for the `pmm-client` sidecar container. When not set, the Operator uses its built-in HTTP GET call on its status page on port 7777 (`:7777/local/Status`). Available starting with Operator version 1.23.0.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | <pre> path: /local/Status <br> port: 7777 </pre> |

### `pmm.livenessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the liveness probe

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `60` |

### `pmm.livenessProbe.timeoutSeconds`

Number of seconds after which the liveness probe times out

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `5` |

### `pmm.livenessProbe.periodSeconds`

How often to perform the liveness probe (in seconds)

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `10` |

### `pmm.livenessProbe.failureThreshold`

Number of consecutive unsuccessful tries of the liveness probe to be undertaken before giving up.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `5` |

### `pmm.readinessProbe`

A custom [Kubernetes readiness probe :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) for the `pmm-client` sidecar container. When not set, the container has no readiness probe. Available starting with Operator version 1.23.0.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `tcpSocket: { port: 7777 }` |

### `pmm.readinessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the readiness probe

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `60` |

### `pmm.readinessProbe.periodSeconds`

How often to perform the readiness probe (in seconds)

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `10` |

### `pmm.readinessProbe.failureThreshold`

Number of consecutive unsuccessful tries of the readiness probe to be undertaken before giving up.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `5` |

## <a name="operator-search-section"></a>Search section

The `search` section in the `deploy/cr.yaml` file contains configuration
options for [Search](search-overview.md) process called `mongot`.

### `search.enabled`

Enables or disables vector search for the cluster. 
Default: `false`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true`    |

### `search.image`

`mongot` Docker image to use. **Required** when `search.enabled` is `true`.
The same image applies to every `mongot` pod in the cluster.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `percona/percona-search-mongodb:1.70.1-1` |

### `search.imagePullPolicy`

The image pull policy for the `mongot` image. Applies to every `mongot` pod in
the cluster.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Always` |

### `search.configuration`

Raw `mongot` YAML merged on top of the Operator-generated `mongot.conf`. Only
the fields you set are overridden; other generated defaults are preserved.
Applies to every `mongot` pod in the cluster.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | <pre> server: <br>     grpc:<br>       tls: <br>         mode: Disabled </pre>|

### `search.size`

Number of `mongot` pods per replica set or shard. Default: `1`. Per-replica-set overrides are accepted for forward
compatibility, but every effective value must equal `1`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `search.storage.persistentVolumeClaim.resources.requests.storage`

The [Kubernetes Persistent Volume :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
size for `mongot` index data. Each `mongot` pod needs its own PVC, separate from the database storage. Refer to [Requirements](search-overview.md#availability-and-requirements) for guidance on estimating storage size search indexes based on your data set size. Starting with version 1.24.0, you can [increase this size](scaling-storage-resize.md#resize-storage-yourself) on a running cluster.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `10Gi`     |

### `search.resources.requests.cpu`

The [Kubernetes CPU requests :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container)
for the `mongot` container. Per-replica-set override is allowed.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `"2"`      |

### `search.resources.requests.memory`

The [Kubernetes Memory requests :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container)
for the `mongot` container. Per-replica-set override is allowed. Default is 2Gi.

If you do not
set `-Xmx` / `-Xms` in [`search.jvmFlags`](#searchjvmflags), the Operator sets the JVM heap to
50% of the effective memory request or limit.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `2Gi`      |

### `search.resources.limits.cpu`

[Kubernetes CPU limit :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container)
for the `mongot` container. Per-replica-set override is allowed. Default is 2 CPU.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `"2"`      |

### `search.resources.limits.memory`

[Kubernetes Memory limit :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container)
for the `mongot` container. Per-replica-set override is allowed.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `2Gi`      |

### `search.jvmFlags`

Extra JVM flags for `mongot`. If you do not set `-Xmx` or `-Xms`, the Operator
sets both to half of the effective `resources` memory. Per-replica-set override
is allowed.

| Value type  | Example    |
| ----------- | ---------- |
| :material-application-array-outline: array       | <pre>"-XX:+UseG1GC"<br> "-XX:MaxGCPauseMillis=200"</pre> |

### `search.affinity.antiAffinityTopologyKey`

The [Kubernetes topologyKey :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#inter-pod-affinity-and-anti-affinity-beta-feature)
node affinity constraint for `mongot` Pods. Per-replica-set override replaces
the cluster-wide value.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `kubernetes.io/hostname` |

### `search.affinity.advanced`

In cases where the pods require complex tuning, the advanced option turns off the topologyKey effect. This setting allows using the standard Kubernetes affinity constraints of any complexity.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     |  |


### `search.annotations`

[Kubernetes annotations :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/)
for `mongot` Pods. Per-replica-set override replaces the cluster-wide value.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | |

### `search.labels`

[Kubernetes labels :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
for `mongot` Pods. Per-replica-set override replaces the cluster-wide value.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | |

### `search.containerSecurityContext`

A custom [Kubernetes Security Context for a Container :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
for `mongot`. If omitted, the Operator sets a default non-root context
(`runAsUser` / `runAsGroup` `1001` on Kubernetes). Per-replica-set override
replaces the cluster-wide value.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `{}` |

### `search.podSecurityContext`

A custom [Kubernetes Security Context :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
for `mongot` Pod. If omitted, the Operator sets a default context (`runAsUser` /
`runAsGroup` / `fsGroup` `1001` on Kubernetes). Per-replica-set override
replaces the cluster-wide value.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `{}` |

### `search.livenessProbe.failureThreshold`

Number of consecutive unsuccessful tries of the
[liveness probe :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes)
before giving up. Applies to every `mongot` pod. When no probe handler is set,
the Operator keeps the default HTTP GET against `/health` on port `8080`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `4`        |

### `search.livenessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the
liveness probe.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `60`       |

### `search.livenessProbe.periodSeconds`

How often to perform a liveness probe (in seconds).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `30`       |

### `search.livenessProbe.timeoutSeconds`

Number of seconds after which the liveness probe times out.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `5`        |

### `search.readinessProbe.failureThreshold`

Number of consecutive unsuccessful tries of the
[readiness probe :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes)
before marking the container not ready.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `3`        |

### `search.readinessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the
readiness probe.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10`       |

### `search.readinessProbe.periodSeconds`

How often to perform a readiness probe (in seconds).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10`       |

### `search.readinessProbe.timeoutSeconds`

Number of seconds after which the readiness probe times out.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `2`        |


## <a name="operator-sharding-section"></a>Sharding Section

The `sharding` section in the deploy/cr.yaml file contains configuration
options for Percona Server for MondoDB [sharding](sharding.md).

NOTE: sharding.configsvrReplSet create Kubernetes StatefulSets, and certain fields, such as spec.volumeClaimTemplates, are immutable after creation. Any subsequent changes to these fields in the sharding.configsvrReplSet configuration will not be applied to the existing StatefulSets. Such changes may require manual intervention, depending on the field being modified.


### `sharding.enabled`

Enables or disables [Percona Server for MondoDB sharding  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/sharding/).

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true`     |

### `sharding.configsvrReplSet.size`

The number of [Config Server instances  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/core/sharded-cluster-config-servers/) within the cluster.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `3`        |

### `sharding.configsvrReplSet.terminationGracePeriodSeconds`

The amount of seconds Kubernetes will wait for a clean config server Pods termination.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `300`      |

### `sharding.configsvrReplSet.serviceAccountName`

Name of the separate privileged service account for Config Server Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `default` |

### `sharding.configsvrReplSet.topologySpreadConstraints.labelSelector.matchLabels`

The label selector for the [Kubernetes Pod Topology Spread Constraints  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | `app.kubernetes.io/name: percona-server-mongodb` |

### `sharding.configsvrReplSet.topologySpreadConstraints.maxSkew`

The degree to which Pods may be unevenly distributed under the [Kubernetes Pod Topology Spread Constraints  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `sharding.configsvrReplSet.topologySpreadConstraints.topologyKey`

The key of node labels for the [Kubernetes Pod Topology Spread Constraints  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `kubernetes.io/hostname` |

### `sharding.configsvrReplSet.topologySpreadConstraints.whenUnsatisfiable`

What to do with a Pod if it doesn't satisfy the [Kubernetes Pod Topology Spread Constraints  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `DoNotSchedule` |

### `sharding.configsvrReplSet.externalNodes.host`

The URL or IP address of the [external config server instance](replication-main.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `34.124.76.90` |

### `sharding.configsvrReplSet.externalNodes.port`

The port number of the [external config server instance](replication-main.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `27017` |

### `sharding.configsvrReplSet.externalNodes.votes`

The number of [votes  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/replica-configuration/#mongodb-rsconf-rsconf.members-n-.votes) of the [external config server instance](replication-main.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `0` |

### `sharding.configsvrReplSet.externalNodes.priority`

The [priority :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/replica-configuration/#mongodb-rsconf-rsconf.members-n-.priority) of the [external config server instance](replication-main.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `0` |


### `sharding.configsvrReplSet.configuration`

Custom configuration options for Config Servers. Please refer to the [official manual  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/configuration-options/) for the full list of options.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | <pre>&#124;<br>operationProfiling:<br>  mode: slowOp<br>systemLog:<br>  verbosity: 1</pre> |

### `sharding.configsvrReplSet.priorityClassName`

The [Kubernetes Pod priority class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#priorityclass) for Config Server Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `high-priority` |

### `sharding.configsvrReplSet.env.name`

The name of a custom environment variable for Config Server mongod containers (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `MY_ENV` |

### `sharding.configsvrReplSet.env.value`

The value of a custom environment variable for Config Server mongod containers (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `MY_VALUE` |

### `sharding.configsvrReplSet.envFrom.ConfigMapRef.name`

The name of a ConfigMap from where environment variables will be loaded for Config Server mongod containers (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: | `my-configmap` |

### `sharding.configsvrReplSet.envFrom.secretRef.name`

The name of a Secret from where environment variables will be loaded for Config Server mongod containers (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: | `my-secret` |

### `sharding.configsvrReplSet.livenessProbe.failureThreshold`

Number of consecutive unsuccessful tries of the [liveness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) to be undertaken before giving up.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `4`        |

### `sharding.configsvrReplSet.livenessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the [liveness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `60`       |

### `sharding.configsvrReplSet.livenessProbe.periodSeconds`

How often to perform a [liveness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) (in seconds).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `30`       |

### `sharding.configsvrReplSet.livenessProbe.timeoutSeconds`

Number of seconds after which the [liveness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) times out.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10`       |

### `sharding.configsvrReplSet.livenessProbe.startupDelaySeconds`

Deprecated. Starting with version 1.23.0, this option has no effect. To give `mongod` more time to start, use [`sharding.configsvrReplSet.startupProbe.failureThreshold`](#shardingconfigsvrreplsetstartupprobefailurethreshold).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `7200`     |

### `sharding.configsvrReplSet.readinessProbe.failureThreshold`

Number of consecutive unsuccessful tries of the [readiness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) to be undertaken before giving up.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `3`        |

### `sharding.configsvrReplSet.readinessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the [readiness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10`       |

### `sharding.configsvrReplSet.readinessProbe.periodSeconds`

How often to perform a [readiness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) (in seconds).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `3`        |

### `sharding.configsvrReplSet.readinessProbe.successThreshold`

Minimum consecutive successes for the [readiness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) to be considered successful after having failed.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `sharding.configsvrReplSet.readinessProbe.timeoutSeconds`

Number of seconds after which the [readiness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) times out.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `2`        |

### `sharding.configsvrReplSet.startupProbe.failureThreshold`

Number of consecutive failed tries of the [startup probe](architecture-probes.md#mongod-pods) before the kubelet restarts the `mongod` container. The startup probe checks that `mongod` accepts connections. Kubernetes runs the liveness and readiness probes only after it passes. With the default period, the default value gives `mongod` 24 hours to start.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `8640`     |

### `sharding.configsvrReplSet.startupProbe.periodSeconds`

How often to perform the [startup probe](architecture-probes.md#mongod-pods), in seconds.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10`       |

### `sharding.configsvrReplSet.startupProbe.timeoutSeconds`

Number of seconds after which the [startup probe](architecture-probes.md#mongod-pods) times out.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10`       |

### `sharding.configsvrReplSet.containerSecurityContext`

A custom [Kubernetes Security Context for a Container :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) to be used instead of the default one.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      | `privileged: false`          |

### `sharding.configsvrReplSet.podSecurityContext`

A custom [Kubernetes Security Context for a Pod :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) to be used instead of the default one.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      | <pre>runAsUser: 1001<br>runAsGroup: 1001<br>supplementalGroups: [1001]</pre> |

### `sharding.configsvrReplSet.runtimeClassName`

Name of the [Kubernetes Runtime Class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/containers/runtime-class/) for Config Server Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `image-rc` |

### `sharding.configsvrReplSet.hookScript.configMapRef.name`

The name of the ConfigMap that contains a custom hook script that you can apply to the config server replica set Pods before the main process.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `hookscript-configmap` |

### `sharding.configsvrReplSet.hookScript.script`

The inline hook script that you can apply to the config server replica set Pods before the main process.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `#!/usr/bin/env bash <br> echo "Hookscript started"` |

### `sharding.configsvrReplSet.sidecars.image`

Image for the [custom sidecar container](sidecar.md) for Config Server Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `busybox`  |

### `sharding.configsvrReplSet.sidecars.command`

Command for the [custom sidecar container](sidecar.md) for Config Server Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-application-array-outline: array       | `["/bin/sh"]` |

### `sharding.configsvrReplSet.sidecars.args`

Command arguments for the [custom sidecar container](sidecar.md) for Config Server Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-application-array-outline: array       | `["-c", "while true; do echo echo $(date -u) 'test' >> /dev/null; sleep 5;done"]` |

### `sharding.configsvrReplSet.sidecars.name`

Name of the [custom sidecar container](sidecar.md) for Config Server Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `rs-sidecar-1` |

### `sharding.configsvrReplSet.sidecarVolumes.name`

Name of the [custom sidecar container](sidecar.md) volume for Config Server Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `sidecar-config` |

### `sharding.configsvrReplSet.sidecarVolumes.nfs.server`

The hostname of the NFS server that will provide remote filesystem to the [custom sidecar container](sidecar.md) volume for Config Server Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `nfs-service.storage.svc.cluster.local` |

### `sharding.configsvrReplSet.sidecarVolumes.nfs.path`

The path on the NFS server that will be provided as a remote filesystem to the [custom sidecar container](sidecar.md) volume for Config Server Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `/psmdb-some-name-rs0` |


<a name="shardingconfigsvrreplsetlimitscpu"></a>

### `sharding.configsvrReplSet.resources.limits.cpu`

[Kubernetes CPU limit  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for Config Server container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `300m`     |

<a name="shardingconfigsvrreplsetlimitsmemory"></a>

### `sharding.configsvrReplSet.resources.limits.memory`

[Kubernetes Memory limit  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for Config Server container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `0.5G`     |

### `sharding.configsvrReplSet.resources.requests.cpu`

The [Kubernetes CPU requests  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for Config Server container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `300m`     |

<a name="shardingconfigsvrreplsetrequestsmemory"></a>

### `sharding.configsvrReplSet.resources.requests.memory`

The [Kubernetes Memory requests  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for Config Server container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `0.5G`     |

### `sharding.configsvrReplSet.vpa.objectName`

The name of the VerticalPodAutoscaler object the Operator reads recommendations from for this component. When not set, the Operator uses `<cluster-name>-<configsvrReplSet.name>-vpa`, which is `<cluster-name>-cfg-vpa` by default. Requires [`vpa.enabled`](#vpaenabled). See [Configure vertical autoscaling](scaling-vpa.md#use-your-own-vpa-object-names).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-custom-vpa` |

### `sharding.configsvrReplSet.vpa.minAllowed.cpu`

The minimum CPU request the Operator applies to this component. Overrides [`vpa.minAllowed.cpu`](#vpaminallowedcpu). If you leave it out, the global value applies. Must not exceed the component's `maxAllowed.cpu`, or the Operator doesn't update the cluster until you fix the bounds.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `500m`     |

### `sharding.configsvrReplSet.vpa.minAllowed.memory`

The minimum memory request the Operator applies to this component. Overrides [`vpa.minAllowed.memory`](#vpaminallowedmemory). If you leave it out, the global value applies. Must not exceed the component's `maxAllowed.memory`, or the Operator doesn't update the cluster until you fix the bounds.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `512Mi`    |

### `sharding.configsvrReplSet.vpa.maxAllowed.cpu`

The maximum CPU request the Operator applies to this component. Overrides [`vpa.maxAllowed.cpu`](#vpamaxallowedcpu). If you leave it out, the global value applies.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `"4"`      |

### `sharding.configsvrReplSet.vpa.maxAllowed.memory`

The maximum memory request the Operator applies to this component. Overrides [`vpa.maxAllowed.memory`](#vpamaxallowedmemory). If you leave it out, the global value applies.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `16Gi`     |

### `sharding.configsvrReplSet.vpa.stabilizationWindow`

The minimum time between two recommendations the Operator accepts for this component. Overrides [`vpa.stabilizationWindow`](#vpastabilizationwindow).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `4h`       |

### `sharding.configsvrReplSet.expose.enabled`

Enable or disable exposing [Config Server  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/core/sharded-cluster-config-servers/) nodes with dedicated IP addresses.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`    |

### `sharding.configsvrReplSet.expose.type`

The [IP address type  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types) to be exposed.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `ClusterIP`|

### `sharding.configsvrReplSet.expose.loadBalancerClass`

Define the implementation of the load balancer you want to use. This setting enables you to select a custom or specific load balancer class instead of the default one provided by the cloud provider.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `eks.amazonaws.com/nlb`|

### `sharding.configsvrReplSet.expose.loadBalancerSourceRanges`

The range of client IP addresses from which the load balancer should be reachable (if not set, there is no limitations).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `10.0.0.0/8` |

### `sharding.configsvrReplSet.expose.annotations`

The [Kubernetes annotations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) metadata for the Config Server daemon.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http` |

### `sharding.configsvrReplSet.expose.labels`

The [Kubernetes labels  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) for the Config Server Service.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `rack: rack-22` |

### `sharding.configsvrReplSet.expose.internalTrafficPolicy`

Specifies whether Service for config servers should [route internal traffic to cluster-wide or to node-local endpoints :octicons-link-external-16:](https://kubernetes.io/docs/concepts/services-networking/service-traffic-policy/) (it can influence the load balancing effectiveness).

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `Local` |

### `sharding.configsvrReplSet.expose.externalTrafficPolicy`

Specifies whether Service for config servers [should route external traffic :octicons-link-external-16:](https://kubernetes.io/docs/tasks/access-application-cluster/create-external-load-balancer/#preserving-the-client-source-ip) to cluster-wide (`Cluster`) or to node-local (`Local`) endpoints. It [can influence the load balancing effectiveness](expose.md#connecting-from-outside-kubernetes).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Local` |

!!! note "Service protocol configuration"

    Starting from Operator version 1.22.0, the Operator automatically sets `appProtocol: mongo` on Service ports for config servers. This is required for service mesh implementations (such as Istio) because MongoDB uses a server-first protocol, which breaks mTLS without explicit protocol specification. The `appProtocol` field is set automatically and cannot be configured manually.

### `sharding.configsvrReplSet.expose.externalDNS.prefix`

DNS label prefix for automatically generated hostnames for each per-Pod Service for the config servers using the External DNS controller. The hostnames are generated in the form `{prefix}-cfgsvr-{podIndex}.{domain}`.

!!! note

    The Operator owns `external-dns.alpha.kubernetes.io/hostname` and `/ttl` on Services marked with `percona.com/external-dns-managed: "true"`. Customize those values through this section; do not edit the annotations on the Service directly. See [How the Operator manages External DNS annotations](expose.md#how-the-operator-manages-external-dns-annotations).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster` |

### `sharding.configsvrReplSet.expose.externalDNS.domain`

Base domain for automatically generated hostnames by the External DNS controller for config servers. Must be a valid domain name.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `mongo.example.com` |

### `sharding.configsvrReplSet.expose.externalDNS.ttl`

Optional TTL in seconds for the `external-dns.alpha.kubernetes.io/ttl` annotation on each per-Pod Service.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `300`        |

### `sharding.configsvrReplSet.volumeSpec.emptyDir`

The [Kubernetes emptyDir volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volumes/#emptydir), i.e. the directory which will be created on a node, and will be accessible to the Config Server Pod containers.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `{}`       |

### `sharding.configsvrReplSet.volumeSpec.hostPath.path`

[Kubernetes hostPath volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath), i.e. the file or directory of a node that will be accessible to the Config Server Pod containers.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `/data`    |

### `sharding.configsvrReplSet.volumeSpec.hostPath.type`

The [Kubernetes hostPath volume type  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Directory`|

### `sharding.configsvrReplSet.volumeSpec.persistentVolumeClaim.annotations`

The [Kubernetes annotations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) metadata for [Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http` |

### `sharding.configsvrReplSet.volumeSpec.persistentVolumeClaim.labels`

The [Kubernetes labels  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) metadata for [Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `rack: rack-22` |

### `sharding.configsvrReplSet.volumeSpec.persistentVolumeClaim.storageClassName`

The [Kubernetes Storage Class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/storage-classes/) to use with the Config Server container [Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims). Use Storage Class with XFS as the default filesystem if possible, [for better MongoDB performance  :octicons-link-external-16:](https://dba.stackexchange.com/questions/190578/is-xfs-still-the-best-choice-for-mongodb).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `standard` |

### `sharding.configsvrReplSet.volumeSpec.persistentVolumeClaim.volumeAttributesClassName`

The name of the [volumeAttributesClassName :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volume-attributes-classes/) used to modify the provisioned PVCs bound to MongoDB Pods. See [How to configure VolumeAttributesClass for Persistent Volumes](volume-attributes-class.md) to learn more.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `silver` |

### `sharding.configsvrReplSet.volumeSpec.persistentVolumeClaim.accessModes`

The [Kubernetes Persistent Volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) access modes for the Config Server container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-application-array-outline: array       | `[ "ReadWriteOnce" ]` |

### `sharding.configsvrReplSet.volumeSpec.persistentVolumeClaim.resources.requests.storage`

The [Kubernetes Persistent Volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) size for the Config Server container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `3Gi`      |


### `sharding.configsvrReplSet.journalStorage.persistentVolumeClaim.resources.requests.storage`

The size of the PVC that stores the WiredTiger journal of config server replica set members. Required when the `sharding.configsvrReplSet.journalStorage.persistentVolumeClaim` subsection is set. Supports the same options as [`replsets.journalStorage.persistentVolumeClaim`](#replsetsjournalstoragepersistentvolumeclaimstorageclassname). See [Use separate volumes for the journal and logs](storage-journal-logs.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `2Gi` |

### `sharding.configsvrReplSet.logStorage.persistentVolumeClaim.resources.requests.storage`

The size of the PVC that stores `mongod` logs of config server replica set members. Required when the `sharding.configsvrReplSet.logStorage.persistentVolumeClaim` subsection is set. Supports the same options as [`replsets.logStorage.persistentVolumeClaim`](#replsetslogstoragepersistentvolumeclaimstorageclassname). See [Use separate volumes for the journal and logs](storage-journal-logs.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `2Gi` |

### `sharding.configsvrReplSet.hostAliases.ip`

The IP address for [Kubernetes host aliases  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/network/customize-hosts-file-for-pods/) for replica set Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `"10.10.0.2"` |

### `sharding.configsvrReplSet.hostAliases.hostnames`

Hostnames for [Kubernetes host aliases  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/network/customize-hosts-file-for-pods/) for config server Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      |            |

### `sharding.configsvrReplSet.splitHorizons.CFGREPLICASET-POD-NAME.external`

External URI for [Split-horizon](expose.md#exposing-replica-set-with-split-horizon-dns) for Config Server replica set Pods of the exposed cluster. The Operator does not add this name to TLS certificates.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `cfg-0.mycluster.xyz` |

### `sharding.configsvrReplSet.splitHorizons.CFGREPLICASET-POD-NAME.external-2`

External URI for [Split-horizon](expose.md#exposing-replica-set-with-split-horizon-dns) for Config Server replica set Pods of the exposed cluster. The Operator does not add this name to TLS certificates.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `cfg-0.mycluster2.xyz` |

### `sharding.mongos.size`

The number of [mongos  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/core/sharded-cluster-query-router/) instances within the cluster.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `3`        |

### `sharding.mongos.terminationGracePeriodSeconds`

The amount of seconds Kubernetes will wait for a clean mongos Pods termination.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `300`      |

### `sharding.mongos.serviceAccountName`

Name of the separate privileged service account for mongos Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `default` |

### `sharding.mongos.topologySpreadConstraints.labelSelector.matchLabels`

The label selector for the [Kubernetes Pod Topology Spread Constraints  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | `app.kubernetes.io/name: percona-server-mongodb` |

### `sharding.mongos.topologySpreadConstraints.maxSkew`

The degree to which Pods may be unevenly distributed under the [Kubernetes Pod Topology Spread Constraints  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `sharding.mongos.topologySpreadConstraints.topologyKey`

The key of node labels for the [Kubernetes Pod Topology Spread Constraints  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `kubernetes.io/hostname` |

### `sharding.mongos.topologySpreadConstraints.whenUnsatisfiable`

What to do with a Pod if it doesn't satisfy the [Kubernetes Pod Topology Spread Constraints  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `DoNotSchedule` |

### `sharding.mongos.configuration`

Custom configuration options for mongos. Please refer to the [official manual  :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/configuration-options/) for the full list of options.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | <pre>&#124;<br>systemLog:<br>  verbosity: 1</pre> |

### `sharding.mongos.env.name`

The name of a custom environment variable for mongos containers (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `MY_ENV` |

### `sharding.mongos.env.value`

The value of a custom environment variable for mongos containers (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `MY_VALUE` |

### `sharding.mongos.envFrom.configMapRef.name`

The name of a ConfigMap from where environment variables will be loaded for mongos containers (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: | `my-configmap` |

### `sharding.mongos.envFrom.secretRef.name`

The name of a Secret from where environment variables will be loaded for mongos containers (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: | `my-secret` |

### `sharding.mongos.affinity.antiAffinityTopologyKey`

The [Kubernetes topologyKey  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#inter-pod-affinity-and-anti-affinity-beta-feature) node affinity constraint for mongos.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `kubernetes.io/hostname` |

### `sharding.mongos.affinity.advanced`

In cases where the Pods require complex tuning the advanced option turns off the `topologykey` effect. This setting allows the standard Kubernetes affinity constraints of any complexity to be used.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      |            |

### `sharding.mongos.tolerations.key`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) key for mongos instances.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `node.alpha.kubernetes.io/unreachable` |

### `sharding.mongos.tolerations.operator`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) operator for mongos instances.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Exists`   |

### `sharding.mongos.tolerations.effect`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) effect for mongos instances.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `NoExecute`|

### `sharding.mongos.tolerations.tolerationSeconds`

The [Kubernetes Pod tolerations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/#concepts) time limit for mongos instances.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `6000`     |

### `sharding.mongos.priorityClassName`

The [Kuberentes Pod priority class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#priorityclass) for mongos instances.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `high priority` |

### `sharding.mongos.annotations`

The [Kubernetes annotations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) metadata for the mongos instances.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `iam.amazonaws.com/role: role-arn` |

### `sharding.mongos.labels`

The [Kubernetes affinity labels  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/) for mongos instances.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | `rack: rack-22` |

### `sharding.mongos.nodeSelector`

The [Kubernetes nodeSelector  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#nodeselector) affinity constraint for mongos instances.

| Value type  | Example    |
| ----------- | ---------- |
| :material-label-outline: label       | `disktype: ssd` |

### `sharding.mongos.livenessProbe.failureThreshold`

Number of consecutive unsuccessful tries of the [liveness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) to be undertaken before giving up.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `4`        |

### `sharding.mongos.livenessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the [liveness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `60`       |

### `sharding.mongos.livenessProbe.periodSeconds`

How often to perform a [liveness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) (in seconds).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `30`       |

### `sharding.mongos.livenessProbe.timeoutSeconds`

Number of seconds after which the [liveness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) times out.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10`       |

### `sharding.mongos.livenessProbe.startupDelaySeconds`

Deprecated. Starting with version 1.23.0, this option has no effect.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `7200`     |

### `sharding.mongos.readinessProbe.failureThreshold`

Number of consecutive unsuccessful tries of the [readiness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) to be undertaken before giving up.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `3`        |

### `sharding.mongos.readinessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the [readiness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10`       |

### `sharding.mongos.readinessProbe.periodSeconds`

How often to perform a [readiness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) (in seconds).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `3`        |

### `sharding.mongos.readinessProbe.successThreshold`

Minimum consecutive successes for the [readiness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) to be considered successful after having failed.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `1`        |

### `sharding.mongos.readinessProbe.timeoutSeconds`

Number of seconds after which the [readiness probe  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) times out.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `2`        |

### `sharding.mongos.containerSecurityContext`

A custom [Kubernetes Security Context for a Container :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) to be used instead of the default one.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      | `privileged: false`          |

### `sharding.mongos.podSecurityContext`

A custom [Kubernetes Security Context for a Pod :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) to be used instead of the default one.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      | <pre>runAsUser: 1001<br>runAsGroup: 1001<br>supplementalGroups: [1001]</pre> |

### `sharding.mongos.runtimeClassName`

Name of the [Kubernetes Runtime Class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/containers/runtime-class/) for mongos Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `image-rc` |

### `sharding.mongos.hookScript.configMapRef.name`

The name of the ConfigMap that contains a custom hook script that you can apply to the `mongos` Pods before the main process.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `hookscript-configmap` |

### `sharding.mongos.hookScript.script`

The inline hook script that you can apply to the `mongos` Pods before the main process.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `#!/usr/bin/env bash <br> echo "Hookscript started"` |

### `sharding.mongos.sidecars.image`

Image for the [custom sidecar container](sidecar.md) for mongos Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `busybox`  |

### `sharding.mongos.sidecars.command`

Command for the [custom sidecar container](sidecar.md) for mongos Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-application-array-outline: array       | `["/bin/sh"]` |

### `sharding.mongos.sidecars.args`

Command arguments for the [custom sidecar container](sidecar.md) for mongos Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-application-array-outline: array       | `["-c", "while true; do echo echo $(date -u) 'test' >> /dev/null; sleep 5;done"]` |

### `sharding.mongos.sidecars.name`

Name of the [custom sidecar container](sidecar.md) for mongos Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `rs-sidecar-1` |

<a name="shardingmongoslimitscpu"></a>

### `sharding.mongos.resources.limits.cpu`

[Kubernetes CPU limit  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for mongos container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `300m`     |

<a name="shardingmongoslimitsmemory"></a>

### `sharding.mongos.resources.limits.memory`

[Kubernetes Memory limit  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for mongos container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `0.5G`     |

### `sharding.mongos.resources.requests.cpu`

The [Kubernetes CPU requests  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for mongos container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `300m`     |

<a name="shardingmongosrequestsmemory"></a>

### `sharding.mongos.resources.requests.memory`

The [Kubernetes Memory requests  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for mongos container.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `0.5G`     |

### `sharding.mongos.vpa.objectName`

The name of the VerticalPodAutoscaler object the Operator reads recommendations from for this component. When not set, the Operator uses `<cluster-name>-mongos-vpa`. Requires [`vpa.enabled`](#vpaenabled). See [Configure vertical autoscaling](scaling-vpa.md#use-your-own-vpa-object-names).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-custom-vpa` |

### `sharding.mongos.vpa.minAllowed.cpu`

The minimum CPU request the Operator applies to this component. Overrides [`vpa.minAllowed.cpu`](#vpaminallowedcpu). If you leave it out, the global value applies. Must not exceed the component's `maxAllowed.cpu`, or the Operator doesn't update the cluster until you fix the bounds.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `500m`     |

### `sharding.mongos.vpa.minAllowed.memory`

The minimum memory request the Operator applies to this component. Overrides [`vpa.minAllowed.memory`](#vpaminallowedmemory). If you leave it out, the global value applies. Must not exceed the component's `maxAllowed.memory`, or the Operator doesn't update the cluster until you fix the bounds.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `512Mi`    |

### `sharding.mongos.vpa.maxAllowed.cpu`

The maximum CPU request the Operator applies to this component. Overrides [`vpa.maxAllowed.cpu`](#vpamaxallowedcpu). If you leave it out, the global value applies.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `"4"`      |

### `sharding.mongos.vpa.maxAllowed.memory`

The maximum memory request the Operator applies to this component. Overrides [`vpa.maxAllowed.memory`](#vpamaxallowedmemory). If you leave it out, the global value applies.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `16Gi`     |

### `sharding.mongos.vpa.stabilizationWindow`

The minimum time between two recommendations the Operator accepts for this component. Overrides [`vpa.stabilizationWindow`](#vpastabilizationwindow).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `4h`       |

### `sharding.mongos.expose.type`

The [IP address type  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types) to be exposed.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `ClusterIP`|

### `sharding.mongos.expose.servicePerPod`

If set to `true`, a separate ClusterIP Service is created for each mongos instance. Starting with version 1.24.0, the certificates that the Operator issues include the hostnames of these Services. See [Hostnames in the certificates](TLS.md#hostnames-in-the-certificates).

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true`     |

### `sharding.mongos.expose.loadBalancerClass`

Define the implementation of the load balancer you want to use. This setting enables you to select a custom or specific load balancer class instead of the default one provided by the cloud provider.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `eks.amazonaws.com/nlb`|

### `sharding.mongos.expose.loadBalancerSourceRanges`

The range of client IP addresses from which the load balancer should be reachable (if not set, there is no limitations).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `10.0.0.0/8` |

### `sharding.mongos.expose.annotations`

The [Kubernetes annotations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) metadata for the MongoDB mongos daemon.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http` |

### `sharding.mongos.expose.labels`

The [Kubernetes labels  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) for the MongoDB mongos Service.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `rack: rack-22` |

### `sharding.mongos.expose.nodePort`

The [Node port number :octicons-link-external-16:](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport) to be allocated for the MongoDB mongos Service when the  `sharding.mongos.expose.type` is set to the `NodePort`, and `sharding.mongos.expose.servicePerPod` is not turned on.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `32017`        |

### `sharding.mongos.internalTrafficPolicy`

Specifies whether Services for the mongos instances should [route internal traffic to cluster-wide or to node-local endpoints :octicons-link-external-16:](https://kubernetes.io/docs/concepts/services-networking/service-traffic-policy/) (it can influence the load balancing effectiveness).

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `Local` |

### `sharding.mongos.externalTrafficPolicy`

Specifies whether Service for the mongos instances [should route external traffic :octicons-link-external-16:](https://kubernetes.io/docs/tasks/access-application-cluster/create-external-load-balancer/#preserving-the-client-source-ip) to cluster-wide (`Cluster`) or to node-local (`Local`) endpoints. It [can influence the load balancing effectiveness](expose.md#connecting-from-outside-kubernetes).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `Local` |

!!! note "Service protocol configuration"

    Starting from Operator version 1.22.0, the Operator automatically sets `appProtocol: mongo` on Service ports for mongos instances. This is required for service mesh implementations (such as Istio) because MongoDB uses a server-first protocol, which breaks mTLS without explicit protocol specification. The `appProtocol` field is set automatically and cannot be configured manually.

### `sharding.mongos.expose.externalDNS.prefix`

DNS label prefix for automatically generated hostnames for each per-Pod Service for the mongos using the External DNS controller. The hostnames are generated in the form `{prefix}-mongos-{podIndex}.{domain}`.

!!! note

    The Operator owns `external-dns.alpha.kubernetes.io/hostname` and `/ttl` on Services marked with `percona.com/external-dns-managed: "true"`. Customize those values through this section; do not edit the annotations on the Service directly. See [How the Operator manages External DNS annotations](expose.md#how-the-operator-manages-external-dns-annotations).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster` |

### `sharding.mongos.expose.externalDNS.domain`

Base domain for automatically generated hostnames by the External DNS controller for mongos. Must be a valid domain name.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `mongo.example.com` |

### `sharding.mongos.expose.externalDNS.ttl`

Optional TTL in seconds for the `external-dns.alpha.kubernetes.io/ttl` annotation on each per-Pod Service.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `300`        |

### `sharding.mongos.hostAliases.ip`

The IP address for [Kubernetes host aliases  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/network/customize-hosts-file-for-pods/) for mongos Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `"10.10.0.2"` |

### `sharding.mongos.hostAliases.hostnames`

Hostnames for [Kubernetes host aliases  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/network/customize-hosts-file-for-pods/) for mongos   Pods.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      |            |

### `sharding.mongos.logs.persistentVolumeClaim.annotations`

The [Kubernetes annotations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) metadata for the [Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims) that stores mongos logs when [persistent logging](persistent-logging.md#for-mongos-pods) is enabled.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `service.beta.kubernetes.io/aws-load-balancer-backend-protocol: http` |

### `sharding.mongos.logs.persistentVolumeClaim.labels`

The [Kubernetes labels  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) metadata for the [Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims) that stores mongos logs.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `rack: rack-22` |

### `sharding.mongos.logs.persistentVolumeClaim.storageClassName`

The [Kubernetes Storage Class  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/storage-classes/) to use for the [Persistent Volume Claim  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims) that stores mongos logs.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `standard` |

### `sharding.mongos.logs.persistentVolumeClaim.volumeAttributesClassName`

The name of the [volumeAttributesClassName :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/volume-attributes-classes/) used to modify the provisioned PVCs that store mongos logs. See [How to configure VolumeAttributesClass for Persistent Volumes](volume-attributes-class.md) to learn more.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `silver` |

### `sharding.mongos.logs.persistentVolumeClaim.accessModes`

The [Kubernetes Persistent Volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) access modes for the PVC that stores mongos logs. Defaults to `ReadWriteOnce` if not set.

| Value type  | Example    |
| ----------- | ---------- |
| :material-application-array-outline: array       | `[ "ReadWriteOnce" ]` |

### `sharding.mongos.logs.persistentVolumeClaim.resources.requests.storage`

The [Kubernetes Persistent Volume  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) size for the PVC that stores mongos logs. Required when the `sharding.mongos.logs.persistentVolumeClaim` subsection is set. The Operator creates one PVC of this size per mongos Pod. See [Resize storage yourself](scaling-storage-resize.md#resize-storage-yourself) to change it.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `1Gi`      |

## Roles section

The `roles` section in the [deploy/cr.yaml  :octicons-link-external-16:](https://github.com/percona/percona-server-mongodb-operator/blob/main/deploy/cr.yaml) file contains various configuration options [to configure custom MongoDB user roles via the Custom Resource](app-users.md#create-users-via-custom-resource).

### `roles.role`

The [custom MongoDB role :octicons-link-external-16:](https://www.mongodb.com/docs/manual/core/security-user-defined-roles/) name.

| Value type | Example |
| ---------- | ------- |
| :material-code-string: string | `myClusterwideAdmin` |

### `roles.db`

Database in which you want to store the user-defined role.

| Value type | Example |
| ---------- | ------- |
| :material-code-string: string | `admin

### `roles.authenticationRestrictions.clientSource`

List of the IP addresses or CIDR blocks *from which* users assigned this role can connect. MongoDB servers reject connection requests from users with this role if the requests come from a client that is not present in this array.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      | `127.0.0.1` |

### `roles.authenticationRestrictions.serverAddress`

List of the  IP addresses or CIDR blocks *to which* users assigned this role can connect. MongoDB servers reject connection requests from users with this role if the client requests to connect to a server that is not present in this array.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      | `127.0.0.1` |

### `roles.privileges.actions`

List of custom role actions  that users granted this role can perform: For a list of accepted values, see [Privilege Actions :octicons-link-external-16:](https://www.mongodb.com/docs/manual/reference/privilege-actions/#database-management-actions) in the MongoDB Manual.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      | `addShard` |

### `roles.privileges.resource.db`

Database for which the custom role actions apply. An empty string ("") indicates that the privilege actions apply to all databases.

| Value type | Example |
| ---------- | ------- |
| :material-code-string: string | `""` |

### `roles.privileges.resource.collection`

Collection for which the custom role actions apply. An empty string ("") indicates that the privilege actions apply to all of the database's collections.

| Value type | Example |
| ---------- | ------- |
| :material-code-string: string | `""` |

### `roles.privileges.resource.cluster`

If true, the custom role actions apply to all databases and collections in the MongoDB deployment. False by default. If set to true, values for `roles.privileges.resource.db` and `roles.privileges.resource.collection` shouldn't be provided.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true`     |

### `roles.roles`

An array of roles (with names of the role and the database) from which this role inherits privileges, if any.

| Value type | Example |
| ---------- | ------- |
| :material-text-long: subdoc | <pre>role: read<br>db: admin</pre> |

## <a name="operator-users-section"></a>Users section

The `users` section in the [deploy/cr.yaml  :octicons-link-external-16:](https://github.com/percona/percona-server-mongodb-operator/blob/main/deploy/cr.yaml) file contains various configuration options [to configure custom MongoDB users via the Custom Resource](app-users.md#create-users-via-custom-resource).

### `users.name`

The username of the MongoDB user.

| Value type | Example |
| ---------- | ------- |
| :material-code-string: string | `my-user` |

### `users.db`

Database that the user authenticates against.

| Value type | Example |
| ---------- | ------- |
| :material-code-string: string | `admin` |

### `users.passwordSecretRef.name`

Name of the secret that contains the user's password. If `passwordSecretRef` is not present, password will be [generated automatically](app-users.md#create-users-manually).

| Value type | Example |
| ---------- | ------- |
| :material-code-string: string | `my-user-password` |

### `users.passwordSecretRef.key`

Key in the secret that corresponds to the value of the user's password (`password` by default).

| Value type | Example |
| ---------- | ------- |
| :material-code-string: string | `password` |

### `users.roles.role.name`

Name of the MongoDB role assigned to the user. As [built-in roles](https://www.mongodb.com/docs/manual/reference/built-in-roles/#built-in-roles), so [custom roles](https://github.com/mongodb/mongodb-kubernetes-operator/blob/master/docs/deploy-configure.md#define-a-custom-database-role) are supported.

| Value type | Example |
| ---------- | ------- |
| :material-code-string: string | `clusterAdmin` |

### `users.roles.role.db`

Database that the MongoDB role applies to.

| Value type | Example |
| ---------- | ------- |
| :material-code-string: string | `admin` |

## <a name="operator-backup-section"></a>Backup Section

The `backup` section in the
[deploy/cr.yaml  :octicons-link-external-16:](https://github.com/percona/percona-server-mongodb-operator/blob/main/deploy/cr.yaml)
file contains the following configuration options for the regular
Percona Server for MongoDB backups.

### `backup.enabled`

Enables or disables making backups.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true`     |

### `backup.image`

The Percona Server for MongoDB Docker image to use for the backup.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `percona/percona-server-mongodb-operator:{{ release }}-backup` |

### `backup.startingDeadlineSeconds`

The maximum time in seconds for a backup to start. The Operator compares the timestamp of the backup object against the current time. If the backup is not started within the set time, the Operator automatically marks it as “failed”. 

If your cluster is starting or is not in the READY state when you start a backup, such backup will be marked as `failed`.

You can override this setting for a specific backup in the `deploy/backup/backup.yaml` configuration file.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `300` |

### `backup.hookScript.configMapRef.name`

The name of the ConfigMap that contains a custom hook script that you can apply to the `pbm-agent` container before the main process.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `hookscript-configmap` |

### `backup.hookScript.script`

The inline hook script that you can apply to tthe `pbm-agent` container before the main process.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `#!/usr/bin/env bash <br> echo "Hookscript started"` |

### `backup.serviceAccountName`

Name of the separate privileged service account for backups; **service account for backups is not used by the Operator any more, and the option is deprecated since the Operator version 1.16.0**.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `percona-server-mongodb-operator` |

### `backup.annotations`

The [Kubernetes annotations  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/) metadata for the backup job.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `sidecar.istio.io/inject: "false"` |

### `backup.resources.limits.cpu`

[Kubernetes CPU limit  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for backups.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `300m`     |

### `backup.resources.limits.memory`

[Kubernetes Memory limit  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for backups.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `1.2G`     |

### `backup.resources.requests.cpu`

The [Kubernetes CPU requests  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for backups.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `300m`     |

### `backup.resources.requests.memory`

The [Kubernetes Memory requests  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for backups.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `1G`     |

### `backup.containerSecurityContext`

A custom [Kubernetes Security Context for a Container :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) to be used instead of the default one.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      | `privileged: false`          |

### `backup.livenessProbe`

A custom [Kubernetes liveness probe :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) for the `backup-agent` sidecar container. When not set, the container has no liveness probe. Available starting with Operator version 1.23.0.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `exec: { command: [/bin/true] }` |

### `backup.livenessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the liveness probe

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `30` |


### `backup.livenessProbe.periodSeconds`

How often to perform the liveness probe (in seconds)

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `15` |

### `backup.livenessProbe.failureThreshold`

Number of consecutive unsuccessful tries of the liveness probe to be undertaken before giving up.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `5` |

### `backup.readinessProbe`

A custom [Kubernetes readiness probe :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) for the `backup-agent` sidecar container. When not set, the container has no readiness probe. Available starting with Operator version 1.23.0.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `exec: { command: [/bin/true] }` |

### `backup.readinessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the readiness probe

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `30` |

### `backup.readinessProbe.periodSeconds`

How often to perform the readiness probe (in seconds)

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `15` |

### `backup.readinessProbe.failureThreshold`

Number of consecutive unsuccessful tries of the readiness probe to be undertaken before giving up.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `5` |

### `backup.storages.STORAGE-NAME.main`

Marks the storage as main. All other storages you define are added as profiles. The Operator saves backups to all storages but it saves oplog chunks for point-in-time recovery only to the main storage. You can define only one storage as main. Read more about [multiple storages for backups](multi-storage.md).


| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true`     |


### `backup.storages.STORAGE-NAME.type`

The cloud storage type used for backups. Supported types are: `s3`, `gcs`, `minio`, `azure`, `oss`, and `filesystem`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `s3`       |

### `backup.storages.STORAGE-NAME.s3.insecureSkipTLSVerify`

Enable or disable verification of the storage server TLS certificate. Disabling it may be useful e.g. to skip TLS verification for private S3-compatible storage with a self-issued certificate.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true`     |

### `backup.storages.STORAGE-NAME.s3.credentialsSecret`

The [Kubernetes secret  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/secret/) for backups. It should contain `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` keys. For temporary credentials, it also contains the `AWS_SESSION_TOKEN` key, starting with version 1.24.0. See [Use temporary credentials](backups-storage-s3.md#use-temporary-credentials).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster-name-backup-s3` |

### `backup.storages.STORAGE-NAME.s3.bucket`

The [Amazon S3 bucket  :octicons-link-external-16:](https://docs.aws.amazon.com/AmazonS3/latest/dev/UsingBucket.html) name for backups.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     |            |

### `backup.storages.STORAGE-NAME.s3.prefix`

The path (sub-folder) to the backups inside the [bucket  :octicons-link-external-16:](https://docs.aws.amazon.com/AmazonS3/latest/dev/UsingBucket.html).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `""`       |

### `backup.storages.STORAGE-NAME.s3.uploadPartSize`

The size of data chunks in bytes to be uploaded to the storage bucket (10 MiB by default).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10485760` |

### `backup.storages.STORAGE-NAME.s3.maxUploadParts`

The maximum number of data chunks to be uploaded to the storage bucket (10000 by default).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10000`    |

### `backup.storages.STORAGE-NAME.s3.storageClass`

The [storage class name  :octicons-link-external-16:](https://aws.amazon.com/s3/storage-classes) of the S3 storage.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `STANDARD` |

### `backup.storages.STORAGE-NAME.s3.retryer.numMaxRetries`

The maximum number of retries to upload data to S3 storage.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `3`|

### `backup.storages.STORAGE-NAME.s3.retryer.minRetryDelay`

The minimum time in milliseconds to wait till the next retry.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `10`|

### `backup.storages.STORAGE-NAME.s3.retryer.maxRetryDelay`

The maximum time in minutes to wait till the next retry.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `5`|

### `backup.storages.STORAGE-NAME.s3.region`

The [AWS region  :octicons-link-external-16:](https://docs.aws.amazon.com/general/latest/gr/rande.html) to use. Please note **this option is mandatory** for Amazon and all S3-compatible storages.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `us-east-1`|

### `backup.storages.STORAGE-NAME.s3.endpointUrl`

The  URL of the S3-compatible storage to be used. It is required for Minio storage and is not needed for the original Amazon S3 cloud.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     |            |

### `backup.storages.STORAGE-NAME.s3.serverSideEncryption.kmsKeyID`

The [ID of the key stored in the AWS KMS  :octicons-link-external-16:](https://docs.aws.amazon.com/kms/latest/developerguide/concepts.html#kms_keys) used by the Operator for [backups server-side encryption](backups-encryption.md)

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `""`       |

### `backup.storages.STORAGE-NAME.s3.serverSideEncryption.sseAlgorithm`

The key management mode used for [backups server-side encryption](backups-encryption.md) with the encryption keys stored in [AWS KMS  :octicons-link-external-16:](https://aws.amazon.com/kms/) - `aws:kms` is the only supported value for now.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `aws:kms`  |

### `backup.storages.STORAGE-NAME.s3.serverSideEncryption.sseCustomerAlgorithm`

The key management mode for [backups server-side encryption with customer-provided keys](backups-encryption.md) - `AES256` is the only supported value for now.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `AES256`   |

### `backup.storages.STORAGE-NAME.s3.serverSideEncryption.sseCustomerKey`

The locally-stored base64-encoded custom encryption key used by the Operator for [backups server-side encryption](backups-encryption.md) on S3-compatible storages.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `""`       |

### `backup.storages.STORAGE-NAME.minio.insecureSkipTLSVerify`

Disables verification of the storage server TLS certificate. This enables data upload to S3-compatible storage with a self-issued certificate bypassing TLS verification for private. Read more about [using custom CA certificates for S3 storage](backups-storage-minio.md#configure-tls-verification-with-custom-certificates-for-s3-storage)

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true`     |

### `backup.storages.STORAGE-NAME.minio.credentialsSecret`

The [Kubernetes secret  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/secret/) for backups. It contains the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` keys. Starting with version 1.24.0, it also contains the `AWS_SESSION_TOKEN` key, if your storage gives you temporary credentials, for example through MinIO Security Token Service. See [Use temporary credentials](backups-storage-s3.md#use-temporary-credentials).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster-name-backup-minio` |

### `backup.storages.STORAGE-NAME.minio.bucket`

The bucket name for backups.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     |            |

### `backup.storages.STORAGE-NAME.minio.prefix`

The path (sub-folder) to the backups inside the bucket.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `""`       |

### `backup.storages.STORAGE-NAME.minio.region`

The region name of the bucket. This is where the bucket is located

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `us-east-1` |

### `backup.storages.STORAGE-NAME.minio.endpointUrl`

The endpoint URL of the S3-compatible storage service. This points to your storage service and is specific to your cloud provider.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `minio.psmdb.svc.cluster.local:9000/minio/` |

### `backup.storages.STORAGE-NAME.minio.secure`

Defines whether to use HTTP or HTTPS protocol for communication with the S3 storage.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false` |

### `backup.storages.STORAGE-NAME.minio.caBundle.name`

The name of the Secret that stores custom TLS certificates for TLS communication with S3 storage. See [Configure TLS verification with custom certificates for S3 storage](backups-storage-minio.md#configure-tls-verification-with-custom-certificates-for-s3-storage) for more information.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `minio-ca-bundle` |

### `backup.storages.STORAGE-NAME.minio.caBundle.key`

The custom CA certificate for TLS communication with S3 storage. See [Configure TLS verification with custom certificates for S3 storage](backups-storage-minio.md#configure-tls-verification-with-custom-certificates-for-s3-storage) for more information.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `ca.crt` |

### `backup.storages.STORAGE-NAME.gcs.bucket`

The name of the storage bucket. See the [GCS bucket naming guidelines :octicons-link-external-16:](https://cloud.google.com/storage/docs/naming-buckets#requirements) for bucket name requirements.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `""`       |

### `backup.storages.STORAGE-NAME.gcs.prefix`

The path to the data directory in the bucket. If undefined, backups are stored in the bucket's root directory.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `""`       |

### `backup.storages.STORAGE-NAME.gcs.credentialsSecret`

The [Kubernetes Secret :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/secret/) with GCS credentials (service account email and JSON private key, or HMAC keys).

This option is optional. Omit it when you use [GKE Workload Identity](backups-storage-gcp.md#automate-access-to-google-cloud-storage-using-workload-identity). 

If both a Secret and Workload Identity are available, a defined `credentialsSecret` takes precedence.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `"my-cluster-name-backup-gcs"`       |


### `backup.storages.STORAGE-NAME.gcs.chunkSize`

The size of data chunks in bytes to be uploaded to the GCS storage bucket in a single request. Larger data chunks will be split over multiple requests. Default data chunk size is 10MB.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `10485760`       |

### `backup.storages.STORAGE-NAME.gcs.retryer.backoffInitial`

The time to wait to make an initial retry, in seconds. Default value is 1 sec

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-int: int     | `1`       |

### `backup.storages.STORAGE-NAME.gcs.retryer.backoffMax`

The maximum amount of time between retries, in seconds. Default value is 30 sec.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-int: int     | `30`       |

### `backup.storages.STORAGE-NAME.gcs.retryer.backoffMultiplier`

Defines the time to increase the wait time after each retry. For example, with the default value of 2 seconds, if the first wait time is 1 second, the next will be 2 seconds, then 4 seconds, and so on, until it reaches the maximum. 

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-int: int     | `2`       |

### `backup.storages.STORAGE-NAME.azure.credentialsSecret`

The [Kubernetes secret  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/secret/) for backups. It must contain these keys:

* `AZURE_STORAGE_ACCOUNT_NAME` and `AZURE_STORAGE_ACCOUNT_KEY`, or
* `AZURE_STORAGE_CONNECTION_STRING` (available starting with version 1.24.0). 
  
If the Secret has a connection string, the Operator uses it and ignores the other two keys. See [Microsoft Azure Blob storage](backups-storage-azure.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster-azure-secret` |

### `backup.storages.STORAGE-NAME.azure.container`

Name of the [container  :octicons-link-external-16:](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction#containers) for backups.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-container` |

### `backup.storages.STORAGE-NAME.azure.prefix`

The path (sub-folder) to the backups inside the [container  :octicons-link-external-16:](https://docs.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction#containers).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `""`       |

### `backup.storages.STORAGE-NAME.azure.endpointUrl`

The [private endpoint URL :octicons-link-external-16:](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview) to use instead of the public endpoint.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `https://accountName.blob.core.windows.net` |

### `backup.storages.STORAGE-NAME.oss.credentialsSecret`

The [Kubernetes secret  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/secret/) for backups. It should contain `ALIBABA_ACCESS_KEY_ID` and `ALIBABA_ACCESS_KEY_SECRET` keys. See [Alibaba Cloud OSS storage](backups-storage-oss.md) for setup steps.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster-name-backup-oss` |

### `backup.storages.STORAGE-NAME.oss.bucket`

The [Alibaba Cloud OSS bucket :octicons-link-external-16:](https://www.alibabacloud.com/help/en/oss/user-guide/bucket-overview) name for backups.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     |            |

### `backup.storages.STORAGE-NAME.oss.prefix`

The path (sub-folder) to the backups inside the bucket. If undefined, backups are stored in the bucket's root directory.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `""`       |

### `backup.storages.STORAGE-NAME.oss.endpointUrl`

The endpoint URL of the Alibaba Cloud OSS service for the selected region.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `https://oss-eu-central-1.aliyuncs.com` |

### `backup.storages.STORAGE-NAME.oss.region`

The [Alibaba Cloud OSS region :octicons-link-external-16:](https://www.alibabacloud.com/help/en/oss/user-guide/regions-and-endpoints) where the bucket is located.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `eu-central-1` |

### `backup.storages.STORAGE-NAME.oss.connectTimeout`

The timeout for establishing a connection to Alibaba Cloud OSS.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `10s`      |

### `backup.storages.STORAGE-NAME.oss.uploadPartSize`

The size of data chunks in bytes to be uploaded to the storage bucket (10 MiB by default).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10485760` |

### `backup.storages.STORAGE-NAME.oss.maxUploadParts`

The maximum number of data chunks to be uploaded to the storage bucket (10000 by default).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10000`    |

### `backup.storages.STORAGE-NAME.oss.retryer.maxAttempts`

The maximum number of retries to upload data to Alibaba Cloud OSS.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `3` |

### `backup.storages.STORAGE-NAME.oss.retryer.maxBackoff`

The maximum time to wait until the next retry.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `5m` |

### `backup.storages.STORAGE-NAME.oss.retryer.baseDelay`

The base delay before the first retry. Later retries use exponential backoff up to `maxBackoff`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `1s` |

### `backup.storages.STORAGE-NAME.oss.serverSideEncryption.secretName`

The [Kubernetes secret  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/secret/) that stores the encryption key for [OSS server-side encryption](backups-storage-oss.md#server-side-encryption). It must contain the `SSE_CUSTOMER_KEY` key. Use either `secretName` or [`encryptionKeyId`](#backupstoragesstorage-nameossserversideencryptionencryptionkeyid).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster-name-backup-oss-sse` |

### `backup.storages.STORAGE-NAME.oss.serverSideEncryption.encryptionMethod`

The encryption method used for [OSS server-side encryption](backups-storage-oss.md#server-side-encryption). Supported value: `sse`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `sse`      |

### `backup.storages.STORAGE-NAME.oss.serverSideEncryption.encryptionAlgorithm`

The encryption algorithm used for [OSS server-side encryption](backups-storage-oss.md#server-side-encryption). Use `AES256` for OSS-managed keys (SSE-OSS) or `KMS` for Alibaba Cloud Key Management Service (SSE-KMS).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `KMS`      |

### `backup.storages.STORAGE-NAME.oss.serverSideEncryption.encryptionKeyId`

The ID of the customer master key in [Alibaba Cloud Key Management Service :octicons-link-external-16:](https://www.alibabacloud.com/help/en/kms/product-overview/what-is-key-management-service) used for [OSS server-side encryption](backups-storage-oss.md#server-side-encryption). Use either `encryptionKeyId` or [`secretName`](#backupstoragesstorage-nameossserversideencryptionsecretname).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `""`       |

### `backup.storages.STORAGE-NAME.filesystem.path`

The mount point for a remote filesystem configured to store backups.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `/mnt/nfs/` |

### `backup.storages.STORAGE-NAME.oci.bucket`

The name of the Oracle Cloud Infrastructure Object Storage bucket for backups.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `""`       |

### `backup.storages.STORAGE-NAME.oci.namespace`

The Object Storage namespace that the bucket belongs to.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `""`       |

### `backup.storages.STORAGE-NAME.oci.region`

The region where the bucket is located.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `us-ashburn-1` |

### `backup.storages.STORAGE-NAME.oci.prefix`

The path (sub-folder) to the backups inside the bucket. If undefined, backups are stored in the bucket's root directory.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `""`       |

### `backup.storages.STORAGE-NAME.oci.credentials.type`

The authentication method used to access OCI Object Storage. Possible values are `userPrincipal` and `okeWorkloadIdentity`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `userPrincipal` |

### `backup.storages.STORAGE-NAME.oci.credentials.secretName`

The [Kubernetes secret  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/secret/) for backups. It contains the OCI user principal credentials (`OCI_TENANCY`, `OCI_USER`, `OCI_FINGERPRINT`, `OCI_PRIVATE_KEY`, and optionally `OCI_PRIVATE_KEY_PASSPHRASE`). Required when `credentials.type` is `userPrincipal`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster-name-backup-oci` |

### `backup.storages.STORAGE-NAME.oci.serverSideEncryption.kmsKeyID`

The OCID of the OCI Vault key used for server-side encryption of backups.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `""`       |

### `backup.storages.STORAGE-NAME.oci.serverSideEncryption.secretName`

The [Kubernetes secret  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/secret/) that contains the customer-provided (SSE-C) encryption key in the `OCI_SSE_CUSTOMER_KEY` field.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-cluster-name-backup-oci-sse` |

### `backup.storages.STORAGE-NAME.oci.retryer.maxAttempts`

The total number of attempts, including the first call, to make when uploading a backup. The value `0` uses the PBM default, and `1` disables retries. Unlimited retries are not supported.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-int: int     | `3`       |

### `backup.storages.STORAGE-NAME.oci.retryer.maxBackoff`

The maximum time to wait between retries. The value `0` uses the PBM default.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `5m`       |

### `backup.storages.STORAGE-NAME.oci.uploadPartSize`

The size of data chunks in bytes to be uploaded to the bucket in a single request.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-int: int     | `10485760`       |

### `backup.storages.STORAGE-NAME.oci.maxObjSizeGB`

The maximum size in gigabytes of an object stored in the bucket.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-int: number     | `10`       |

### `backup.storages.STORAGE-NAME.oci.uploadConcurrency`

The number of concurrent upload requests. Increasing this value is not recommended by the OCI SDK because it can cause `409` responses or client timeouts.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-int: int     | `1`       |

### `backup.volumeMounts.mountPath`

Mount path for the [remote backup storage](backups-storage-filesystem.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `/mnt/nfs/` |

### `backup.volumeMounts.name`

Name of the [remote backup storage](backups-storage-filesystem.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `backup-nfs` |

### `backup.pitr.enabled`

Enables or disables [point-in-time-recovery functionality](backups-pitr.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `false`    |

### `backup.pitr.oplogOnly`

If true, Percona Backup for MongoDB saves oplog chunks even without the base logical backup snapshot (oplog chunks without a base backup can't be used with logical backups to restore a backup by the Operator, [but can still be useful for manual restore operations  :octicons-link-external-16:](https://docs.percona.com/percona-backup-mongodb/usage/oplog-replay.html)).

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | false      |

### `backup.pitr.oplogSpanMin`

Number of minutes between the uploads of oplogs.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10`       |

### `backup.pitr.compressionType`

The point-in-time-recovery chunks compression format, [can be gzip, snappy, lz4, pgzip, zstd, s2, or none  :octicons-link-external-16:](https://docs.percona.com/percona-backup-mongodb/features/point-in-time-recovery.html#compressed-oplog-slices).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `gzip`     |

### `backup.pitr.compressionLevel`

The point-in-time-recovery chunks compression level ([higher values result in better but slower compression  :octicons-link-external-16:](https://docs.percona.com/percona-backup-mongodb/features/point-in-time-recovery.html#compressed-oplog-slices)).

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `6`        |

### `backup.configuration.backupOptions.priority`

The list of `mongod` members and their priority for making backups. In each replica set, PBM makes the backup on the member with the highest priority. Only members with a running PBM agent count. See [Adjust node priority for backups in the PBM documentation :octicons-link-external-16:](https://docs.percona.com/percona-backup-mongodb/usage/backup-priority.html).

The Operator passes your list to PBM unchanged, in every version, and PBM uses it for every backup, incremental ones included. Members you don't list get priority 1.0, the same as secondaries. This includes the primary and hidden members, which then lose their default order.

If you don't set this option, PBM uses its default order: hidden members first, then secondaries, the primary last. Starting with version 1.24.0, the Operator adds no priorities of its own. In earlier versions, it gave priority 0.5 to the primary and to external members, so backups ran on the secondaries of the local cluster.

**External members.** In [cross-site deployments](replication-backups.md), an [external member](replication-main.md) can make backups when a PBM agent runs next to it, for example when the cluster at the other site has backups enabled. Starting with version 1.24.0, these members rank the same as local secondaries, so a backup can run in the other cluster. To keep backups in one cluster, give its members a higher priority. Priorities break incremental backups, so you can't combine the two.

!!! warning

    Don't set this option if you use [physical incremental backups](backups-types.md#physical-incremental-backups). The Operator applies your priorities, and PBM chooses the member for each increment by them. The next increment can then run on another member than the base backup of its chain, and that increment fails. If you have set or changed priorities, remove them and start a new chain with an `incremental-base` backup.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc      | <pre>"localhost:28019": 2.5<br>"localhost:27018": 2.5</pre> |

### `backup.configuration.backupOptions.timeouts.startingStatus`

The wait time in seconds Percona Backup for MongoDB should use to start physical backups on all shards. The 0 (zero) value resets the timeout to the default 33 seconds. 

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `33` |

### `backup.configuration.backupOptions.oplogSpanMin`

The duration (in minutes) of oplog slices saved by Percona Backup for MongoDB with the logical backup snapshot.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10` |

### `backup.configuration.restoreOptions.batchSize`

The number of documents Percona Backup for MongoDB should buffer.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `500` |

### `backup.configuration.restoreOptions.numInsertionWorkers`

The number of workers that Percona Backup for MongoDB should use to add the documents to buffer.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `10` |

### `backup.configuration.restoreOptions.numDownloadWorkers`

The number of workers that Percona Backup for MongoDB should use to request data chunks from the storage during the restore.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `4` |

### `backup.configuration.restoreOptions.maxDownloadBufferMb`

The maximum size of the in-memory buffer that Percona Backup for MongoDB should use use when downloading files from the S3 storage.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `0` |

### `backup.configuration.restoreOptions.downloadChunkMb`

The size of the data chunk in MB, that Percona Backup for MongoDB should use when downloading from the S3 storage.

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `32` |

### `backup.configuration.restoreOptions.mongodLocation`

The custom path to mongod binaries which Percona Backup for MongoDB should use during restore.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `/usr/bin/mongo`     |

### `backup.configuration.restoreOptions.mongodLocationMap`

The list of custom paths to mongod binaries on every node, which Percona Backup for MongoDB should use during restore. 

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | <pre>"node01:2017": /usr/bin/mongo<br>"node03:27017": /usr/bin/mongo</pre>     |

### `backup.tasks.name`

The name of the backup.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     |            |

### `backup.tasks.enabled`

Enables or disables this exact backup.

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true`     |

### `backup.tasks.schedule`

The scheduled time to make a backup, specified in the [crontab format  :octicons-link-external-16:](https://en.wikipedia.org/wiki/Cron). The Operator runs the schedule itself. Starting with version 1.24.0, it can create one catch-up backup after a restart if it missed a scheduled time. See [If the Operator misses a scheduled backup](backups-scheduled.md#if-the-operator-misses-a-scheduled-backup) for the conditions and exceptions.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `0 0 \* \* 6` |

### `backup.tasks.keep`

This option is deprecated and kept for backward compatibility. Use the `backup.tasks.retention` subsection instead.

The amount of most recent backups to store. Older backups are automatically deleted. Set `keep` to zero or completely remove it to disable automatic deletion of backups.  

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int         | `3`        |

### `backup.tasks.retention.type`

Defines how to retain backups. The type of retention defaults to `count`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `count` |

### `backup.tasks.retention.count`

Defines the number of backups to store. Older backups are automatically deleted from the cluster.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `count` |

### `backup.tasks.retention.deleteFromStorage`

Defines if the backups are deleted from the cloud storage too. 

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true` |

### `backup.tasks.storageName`

The name of the S3-compatible storage for backups, configured in the storages subsection.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `st-us-west` |

### `backup.tasks.compressionType`

The backup compression format, [can be gzip, snappy, lz4, pgzip, zstd, s2, or none  :octicons-link-external-16:](https://docs.percona.com/percona-backup-mongodb/usage/compression.html#configure-backup-compression).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `gzip`     |

### `backup.tasks.compressionLevel`

The backup compression level ([higher values result in better but slower compression  :octicons-link-external-16:](https://docs.percona.com/percona-backup-mongodb/usage/compression.html#compression-level-setup)).

| Value type  | Example    |
| ----------- | ---------- |
| :octicons-number-24: int         | `6`        |

### `backup.tasks.type`

The backup type. Can be `logical` (default), `physical`, `incremental`, `incremental-base`, or `external` (PVC snapshot). See [backup types](backups.md#backup-types).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `physical` |

### `backup.tasks.volumeSnapshotClass`

The name of the Kubernetes `VolumeSnapshotClass` for scheduled PVC snapshot backups. **Required** when `backup.tasks.type` is `external`.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `gke-snapshot-class` |

## <a name="operator-logcollector-section"></a>Log Collector section

The `logcollector` section contains configuration options for [Fluent Bit Log Collector :octicons-link-external-16:](https://fluentbit.io).

### `logcollector.enabled`

Enables or disables [persistent logging with Fluent Bit](persistent-logging.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-toggle-switch-outline: boolean     | `true` |

### `logcollector.image`

Log Collector Docker image to use.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `perconalab/fluentbit:main-logcollector` |

### `logcollector.configuration`

Additional configuration options (see [Fluent Bit official documentation :octicons-link-external-16:](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/classic-mode/configuration-file) for details).

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | |

### `logcollector.env.name`

The name of a custom environment variable for the log collector sidecar container (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `MY_ENV` |

### `logcollector.env.value`

The value of a custom environment variable for the log collector sidecar container (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `MY_VALUE` |

### `logcollector.envFrom.configMapRef.name`

The name of a ConfigMap from where environment variables will be loaded for the log collector sidecar container (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-configmap` |

### `logcollector.envFrom.secretRef.name`

The name of a Secret from where environment variables will be loaded for the log collector sidecar container (available since Operator 1.22.0). See [Define custom environment variables](env-vars-custom.md).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `my-secret` |

### `logcollector.livenessProbe`

A custom [Kubernetes liveness probe :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) for the `logs` (Fluent Bit) sidecar container. When not set, the container has no liveness probe. A `tcpSocket` or `httpGet` probe on port `2020` requires the Fluent Bit HTTP server to be enabled via `logcollector.configuration`:

```yaml
logcollector:
  enabled: true
  configuration: |
    [SERVICE]
        HTTP_Server  On
```

Available starting with Operator version 1.23.0.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `tcpSocket: { port: 2020 }` |

### `logcollector.livenessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the readiness probe

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `30` |

### `logcollector.livenessProbe.periodSeconds`

How often to perform the readiness probe (in seconds)

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `15` |

### `logcollector.readinessProbe`

A custom [Kubernetes readiness probe :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) for the `logs` (Fluent Bit) sidecar container. When not set, the container has no readiness probe. A `tcpSocket` or `httpGet` probe on port `2020` requires the Fluent Bit HTTP server to be enabled via `logcollector.configuration` (`HTTP_Server On` under `[SERVICE]`):

```yaml
logcollector:
  enabled: true
  configuration: |
    [SERVICE]
        HTTP_Server  On
```

Available starting with Operator version 1.23.0.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `tcpSocket: { port: 2020 }` |

### `logcollector.readinessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the readiness probe

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `5` |

### `logcollector.readinessProbe.periodSeconds`

How often to perform the readiness probe (in seconds)

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `15` |

### `logcollector.logrotate.configuration`

Replaces the default logrotate configuration used by the `logrotate` sidecar container. You must provide the full configuration. See [Override the default logrotate configuration](logrotate.md#override-the-default-logrotate-configuration).

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | |

### `logcollector.logrotate.extraConfig.name`

References a ConfigMap or a Secret containing additional logrotate configuration. The key name must end with `.conf`. The `mongodb.conf` key name is reserved for the main configuration and is not allowed to use.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `logrotate-config` |

### `logcollector.logrotate.schedule`

How often the `logrotate` sidecar runs, specified in the [crontab format  :octicons-link-external-16:](https://en.wikipedia.org/wiki/Cron). The default is `0 * * * *`, every hour. The rotation rules in the configuration decide whether a file is rotated on a run. See [Log rotation](logrotate.md#set-a-custom-schedule).

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `0 * * * *` |

### `logcollector.logrotate.livenessProbe`

A custom [Kubernetes liveness probe :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) for the `logrotate` sidecar container. When not set, the container has no liveness probe. Available starting with Operator version 1.23.0.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `exec: { command: [/bin/true] }` |

### `logcollector.logrotate.livenessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the liveness probe

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `30` |

### `logcollector.logrotate.livenessProbe.periodSeconds`

How often to perform the liveness probe (in seconds)

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `15` |

### `logcollector.logrotate.readinessProbe`

A custom [Kubernetes readiness probe :octicons-link-external-16:](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/#configure-probes) for the `logrotate` sidecar container. When not set, the container has no readiness probe. Available starting with Operator version 1.23.0.

| Value type  | Example    |
| ----------- | ---------- |
| :material-text-long: subdoc     | `exec: { command: [/bin/true] }` |

### `logcollector.logrotate.readinessProbe.initialDelaySeconds`

Number of seconds to wait after the container start before initiating the readiness probe

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `5` |

### `logcollector.logrotate.readinessProbe.periodSeconds`

How often to perform the readiness probe (in seconds)

| Value type  | Example    |
| ----------- | ---------- |
| :material-numeric-1-box: int     | `15` |

### `logcollector.resources.requests.memory`

The [Kubernetes memory requests :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for a Log Collector sidecar container in a Percona Server for MongoDB Pod.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `100M` |

### `logcollector.resources.requests.cpu`

[Kubernetes CPU requests :octicons-link-external-16:](https://kubernetes.io/docs/concepts/configuration/manage-compute-resources-container/#resource-requests-and-limits-of-pod-and-container) for a Log collector sidecar container in a Percona Server for MongoDB Pod.

| Value type  | Example    |
| ----------- | ---------- |
| :material-code-string: string     | `200m` |
