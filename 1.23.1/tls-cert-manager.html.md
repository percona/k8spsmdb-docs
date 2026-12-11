> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/llms.txt).

# Configure TLS using cert-manager

Export your namespace so the commands below can use it. Replace `<namespace>` with your value:

```bash
export NAMESPACE=<namespace>
```

## About the *cert-manager*

The [cert-manager](https://cert-manager.io/docs/) is a Kubernetes certificate management controller which is widely used to automate the management and issuance of TLS certificates. It is community-driven and open source.

When the Operator creates a database cluster, it checks if the [cert-manager is installed](#install-the-cert-manager) and if you haven’t provided custom TLS secrets. If these conditions are met, the Operator creates the self-signed `Issuer` or `ClusterIssuer` resource within the cert-manager and requests a certificate from it. The cert-manager generates certificates and stores them in Kubernetes Secrets. The Operator uses these Secrets for TLS in the cluster. The cert-manager manages the certificate lifecycle.

Starting with version 1.24.0, the Operator checks for cert-manager only when the cluster’s TLS Secrets don’t exist yet. When both `<cluster-name>-ssl` and `<cluster-name>-ssl-internal` exist, the Operator decides from the cert-manager label on these Secrets whether cert-manager manages them. As a result:

- If one of the Secrets is missing, the Operator checks for cert-manager again, and cert-manager issues the missing certificate.
- Installing cert-manager later doesn’t move an existing cluster with certificates that the Operator generated to cert-manager.
- Uninstalling cert-manager while it still manages a cluster’s certificates puts the cluster into the `error` state. Before you uninstall it, see [Uninstall cert-manager](#uninstall-cert-manager).

You can use cert-manager in two ways:

- **Operator-managed issuers (default)** — By default, the Operator creates a Kubernetes `Issuer` resource, which is namespace-scoped, along with a local self-signed Certificate Authority (CA) in the same database namespace. The `Issuer` is used for clusters that are deployed within a single namespace and handles certificate generation for that specific namespace.

For deployments spanning multiple namespaces, the Operator can instead use a `ClusterIssuer` resource, which is cluster-scoped and can issue certificates across any namespace. Use a `ClusterIssuer` for [multi-namespace](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/cluster-wide.md) setups. Managing `ClusterIssuer` resources requires extra RBAC permissions that are not in the default Operator roles. See [Operator-managed issuers with ClusterIssuer scope](#operator-managed-issuers-with-clusterissuer-scope).

- **Your existing issuer** — you point the Operator at a cert-manager `Issuer` or `ClusterIssuer` that your platform team already manages (for example, Smallstep, ACME, or a corporate CA). Percona Server for MongoDB certificates are then signed and renewed under your organization’s PKI policies.

See [Transport Layer Security (TLS)](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/TLS.md) for a comparison of cert-manager integration with manual certificate generation.

## Install the *cert-manager*

The cert-manager requires its own namespace. By default, this is the `cert-manager` namespace.

1. Run the following command to install cert-manager:

   ```bash
   kubectl apply -f https://github.com/jetstack/cert-manager/releases/download/v1.21.0/cert-manager.yaml
   ```

   This creates the dedicated namespace cert-manager and installs cert-manager Deployments, Pods and Services in this namespace. It also creates cluster-wide resources such as Custom Resource Definitions and RBAC to enable the use of cert-manager in any namespace in the Kubernetes cluster.

1. Verify the cert-manager by running the following command:

   ```bash
   kubectl get pods -n cert-manager
   ```

   The result should display the cert-manager and webhook active and running:

   ```text
   NAME                                       READY   STATUS    RESTARTS   AGE
   cert-manager-7d59dd4888-tmjqq              1/1     Running   0          3m8s
   cert-manager-cainjector-85899d45d9-8ncw9   1/1     Running   0          3m8s
   cert-manager-webhook-84fcdcd5d-697k4       1/1     Running   0          3m8s
   ```

At this point you are ready [to install the Operator and deploy Percona Server for MongoDB cluster](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/kubectl.md).

See the sections below for how you can fine-tune the Operator and cert-manager to better meet your security requirements when managing TLS for your cluster:

- [Customize certificate duration for cert-manager](#customize-certificate-duration-for-cert-manager)
- [Configure TLS certificate management policy](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/tls-cert-management-policy.md)
- [Configure TLS using cert-manager](#configure-tls-using-cert-manager)

## Customize certificate duration for cert-manager

When you deploy the cluster using the default configuration, the Operator triggers the cert-manager to create certificates with default duration of 90 days.

You can customize the certificate duration. For example, to align certificate lifetimes with your organization’s security and compliance policies.

### Rules and limitations

Check the following rules and limitations for setting up the certificate duration:

1. You can set the duration **only when you create a new cluster**. Updating it in a running cluster is not supported.

1. The TLS certificate duration is subject to the following requirements:

   - The minimum accepted value is 1 hour. Durations below 1 hour are rejected.
   - Do **not** set the duration to exactly 1 hour; the Operator will fail to generate the correct certificate object if you do.
   - By default, cert-manager starts the renewal process when a certificate has one-third of its lifetime remaining, ensuring renewal before expiration. For example, if a certificate is valid for 1 hour, renewal will begin after approximately 40 minutes.

1. Minimum CA certificate duration is 730 hours (approximately 30 days). Do not set the duration to exactly 730 hours; the Operator will fail to generate the correct certificate object if you do.

### Configuration

To set the custom duration, specify the `.spec.tls.certValidityDuration` option in the Custom Resource. This option defines the validity period for TLS certificates

Here’s the example configuration:

```yaml
  tls:
    mode: preferTLS
    certValidityDuration: 2160h
    allowInvalidCertificates: true
```

Create a new cluster with this configuration:

```bash
kubectl apply -f deploy/cr.yaml -n <namespace>
```

To verify the duration, you can [check certificates for expiration](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/tls-update.md#check-your-certificates-for-expiration) at any time. This ensures your certificates are valid and helps you plan for renewals before they expire.

## Operator-managed namespace-scoped issuers (default)

Once you create the database with the Operator and cert-manager is running, the Operator automatically creates:

- a self-signed CA `Issuer` and CA `Certificate` in the database namespace,
- a signing `Issuer` that references the CA,
- external and internal TLS `Certificate` resources (`<cluster-name>-ssl` and `<cluster-name>-ssl-internal`),
- the PBM client `Certificate` `<cluster-name>-pbm` when backups are enabled and the `crVersion` is 1.24.0 or higher. It’s a client-only certificate that the Operator and the backup agents present to MongoDB. See [Transport Layer Security (TLS)](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/TLS.md) for how the certificates work together. If you set `secrets.sslPBM`, the `Certificate` keeps the name `<cluster-name>-pbm` and writes to the Secret you named.

cert-manager issues short-lived certificates (90 days by default) and renews them on schedule. Set [`tls.allowInvalidCertificates`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/operator.md#tlsallowinvalidcertificates) to `true` (the default) for this self-signed setup.

## Update certificates for split-horizon names

Version availability: [1.24.0](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/RN/Kubernetes-Operator-for-PSMONGODB-RN1.24.0.md)

With `tls.certManagementPolicy: auto`, the Operator updates `dnsNames` on the `<cluster-name>-ssl` and `<cluster-name>-ssl-internal` Certificate resources when you add or change [split-horizon DNS](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/expose.md#exposing-replica-set-with-split-horizon-dns) names. cert-manager reissues the certificates. You do not edit `dnsNames` yourself. However, for user-managed Certificate resources or `tls.certManagementPolicy: userProvidedOnly`, update `dnsNames` yourself.

This applies to every issuer on this page: Operator-managed issuers, and an existing `Issuer` or `ClusterIssuer`.

## Operator-managed issuers with ClusterIssuer scope

Version availability: [1.23.0](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/RN/Kubernetes-Operator-for-PSMONGODB-RN1.23.0.md)

If you want the Operator to manage the CA chain and issue certificates across all namespaces, use the `ClusterIssuer` resource rather than namespace-scoped `Issuer` resources.

The Operator requires additional permissions to create and manage the `ClusterIssuer` resource. Default Operator RBAC covers only namespace-scoped objects. Therefore, you must grant cluster-scoped access to let the Operator create and update the shared CA `ClusterIssuer` resources across the Kubernetes cluster.

1. Create a ClusterRole and ClusterRoleBinding. Replace the `<operator-namespace>` placeholder with the namespace where the Operator is deployed:

   ```bash
   kubectl create clusterrole psmdb-clusterissuer-manager \
     --verb=get,list,watch,create,update,patch \
     --resource=clusterissuers.cert-manager.io

   kubectl create clusterrolebinding psmdb-clusterissuer-manager \
     --clusterrole=psmdb-clusterissuer-manager \
     --serviceaccount=<operator-namespace>:percona-server-mongodb-operator
   ```

1. Configure the Custom Resource. Set the `tls.issuerConf.kind` option to `ClusterIssuer` without pre-creating issuers yourself:

   ```yaml
   spec:
     tls:
       allowInvalidCertificates: false
       issuerConf:
         kind: ClusterIssuer
         group: cert-manager.io
   ```

1. Apply the configuration. Replace the `<namespace>` placeholder with the namespace where your cluster is deployed:

   ```bash
   kubectl apply -f deploy/cr.yaml -n <namespace>
   ```

   The Operator creates the CA `Certificate` and the `ClusterIssuer` resource in the cert-manager namespace (`cert-manager` by default). The cert-manager generates signed certificates using the `ClusterIssuer`.

If you installed cert-manager in a custom namespace, set the [`CERTMANAGER_NAMESPACE`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/env-vars-operator.md#certmanager_namespace) environment variable on the Operator Deployment.

## Use an existing ClusterIssuer

Version availability: [1.23.0](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/RN/Kubernetes-Operator-for-PSMONGODB-RN1.23.0.md)

If your cluster already runs cert-manager with a cluster-wide issuer, such as Smallstep, Let’s Encrypt, or an internal CA, you can configure the Operator to request Percona Server for MongoDB certificates from that issuer instead of creating its own CA chain.

Configure the Custom Resource as follows:

```yaml
spec:
  tls:
    allowInvalidCertificates: false
    issuerConf:
      name: my-org-issuer        # name of your existing ClusterIssuer
      kind: ClusterIssuer
      group: cert-manager.io
```

Replace `my-org-issuer` with the name of your existing `ClusterIssuer`. Set [`tls.allowInvalidCertificates`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/operator.md#tlsallowinvalidcertificates) to `false` so clients validate certificates against your trusted CA. Starting with version 1.24.0, this includes the Operator and the backup agent as well as MongoDB. Include every hostname those clients use in the certificate. See [Turn on server certificate checks](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/TLS.md#turn-on-server-certificate-checks).

When you deploy the cluster, the Operator creates `Certificate` resources that reference your `ClusterIssuer`. cert-manager signs the resulting Secrets; the Operator does not create a parallel CA or overwrite your issuer.

The Operator updates `dnsNames` when split-horizon names change. See [Update certificates for split-horizon names](#update-certificates-for-split-horizon-names).

Note

The Operator’s default RBAC does not grant access to cluster-scoped `ClusterIssuer` resources. This is expected: cert-manager resolves the issuer when processing `Certificate` objects. You do not need to add extra Operator permissions to use an existing `ClusterIssuer`.

## Use an existing namespace-scoped Issuer

To use a cert-manager `Issuer` that already exists in the database namespace, set [`tls.issuerConf.name`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/operator.md#tlsissuerconfname) to that issuer’s name. You can leave `kind` at the default value (`Issuer`).

```yaml
spec:
  tls:
    allowInvalidCertificates: false
    issuerConf:
      name: my-org-issuer        # name of your existing Issuer
      kind: Issuer
      group: cert-manager.io
```

When the issuer name refers to an existing resource, the Operator creates TLS `Certificate` resources that cert-manager signs through your issuer. It does not recreate the issuer or its CA chain.

The Operator updates `dnsNames` when split-horizon names change. See [Update certificates for split-horizon names](#update-certificates-for-split-horizon-names).

## Pre-create certificates before deployment

If your platform team manages cert-manager objects directly, you can create `Certificate` (and optionally `ClusterIssuer`) resources before deploying the cluster. When the Operator starts reconciliation, it preserves user-created cert-manager resources that are not owned by the Operator.

To use this approach:

1. Create the `Certificate` resources (and issuers, if needed) in the database namespace with the names the Operator expects: `<cluster-name>-ssl` and `<cluster-name>-ssl-internal`. If backups are enabled, also create the `<cluster-name>-pbm` `Certificate` as a client certificate: usages `digital signature`, `key encipherment` and `client auth`, no DNS names, and an organization that differs from the member certificates, for example `PBM`. Or let the Operator create it.
1. Configure [`tls.issuerConf`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/operator.md#tlsissuerconfname) in the Custom Resource if your certificates are signed by a specific issuer.
1. Deploy the cluster with the Operator.

Alternatively, you can supply TLS material as Kubernetes Secrets and reference them in [`secrets.ssl`, `secrets.sslInternal` and `secrets.sslPBM`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/tls-manual.md#configure-your-cluster) without using cert-manager at all.

## Operator environment variable

When the Operator manages a CA chain with `tls.issuerConf.kind: ClusterIssuer`, it stores the intermediate CA `Certificate` in the cert-manager namespace. By default this namespace is `cert-manager`. If you installed cert-manager elsewhere, set the [`CERTMANAGER_NAMESPACE`](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/env-vars-operator.md#certmanager_namespace) environment variable on the Operator Deployment.

For more details on all cert-manager-related Custom Resource options, see the [`tls.issuerConf` section](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/operator.md#tlsissuerconfname) in the Operator spec reference.

## Verify the certificates

Confirm cert-manager issued the Secrets and that they are populated. The `my-cluster-name-pbm` Secret exists only when backups are enabled:

```bash
kubectl get secret my-cluster-name-ssl my-cluster-name-ssl-internal my-cluster-name-pbm -n $NAMESPACE
kubectl get certificate -n $NAMESPACE
```

Each `Certificate` must report `READY=True`. A certificate stuck in `False` usually means the issuer does not exist or is not ready - check `kubectl describe certificate` for the reason. The cluster itself stays in `initializing` until all of these Secrets exist, so a cluster that never reaches `ready` after enabling cert-manager is nearly always an issuance problem, not a database problem.

## Uninstall cert-manager

cert-manager is installed once for the Kubernetes cluster. Uninstalling it affects every Percona Server for MongoDB cluster that uses cert-manager for TLS, in every namespace. It also affects any other application in this Kubernetes cluster that uses cert-manager.

Set `tls.certManagementPolicy` to `userProvidedOnly` on every such cluster before you uninstall cert-manager. The certificates stay in place, and you renew them yourself. See [Migrate from cert-manager to custom TLS certificates](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/tls-migrate-from-cert-manager.md).

If you already uninstalled cert-manager and a cluster is in the `error` state, see [The cluster is in `error` after cert-manager was uninstalled](https://docs.percona.com/percona-operator-for-mongodb/1.23.1/troubleshoot-operator.md#the-cluster-is-in-error-after-cert-manager-was-uninstalled).
