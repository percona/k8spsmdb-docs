> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/llms.txt).

# Configure Vault for system user management

This document guides you through the configuration of the Operator and Vault for system user management. By default, the Operator and Vault communicate over an unencrypted HTTP protocol. You can enable encrypted HTTPS protocol with TLS as an additional security layer to protect the data transmitted between Vault and your Percona Server for MongoDB nodes. HTTPS ensures that sensitive information, such as encryption keys and secrets, cannot be intercepted or tampered with on the network.

## About this guide

1. This guide is provided as a best effort and builds upon procedures described in the official Vault documentation. Since Vault’s setup steps may change in future releases, this document may become outdated; we cannot guarantee ongoing accuracy or responsibility for such changes. For the most up-to-date and reliable information, please always refer to [the official Vault documentation](https://developer.hashicorp.com/vault/tutorials/kubernetes/kubernetes-minikube-tls#kubernetes-minikube-tls).
1. In the following sections we deploy the Vault server in High Availability (HA) mode on Kubernetes via Helm with TLS enabled. The HA setup uses Raft storage backend and consists of 3 replicas for redundancy. Using Helm is not mandatory. Any supported Vault deployment (on-premises, in the cloud, or a managed Vault service) works as long as the Operator can reach it.
1. This guide uses Vault Helm chart version 0.30.0. You may want to change it to the required version by setting the `VAULT_HELM_VERSION` variable.

## Before you begin

Ensure you have the following tools installed:

- `kubectl`- Kubernetes command-line interface
- `helm` - Helm package manager
- `jq` - JSON processor

## Prepare your environment

1. Export the namespaces and other variables as environment variables to simplify further configuration:

   ```bash
   export NAMESPACE="vault"
   export CLUSTER_NAMESPACE="psmdb"
   export VAULT_HELM_VERSION="0.30.0"
   export SERVICE="vault"
   export CSR_NAME="vault-csr"
   export SECRET_NAME_VAULT="vault-secret"
   export POLICY_NAME="operator"
   export WORKDIR="/tmp/vault"
   ```

1. Create a working directory for certificate and configuration files:

   ```bash
   mkdir -p /tmp/vault
   ```

1. It is a good practice to isolate workloads in Kubernetes using namespaces. Create namespaces with the following command:

   - For Vault server:

   ```bash
   kubectl create namespace vault
   ```

   - For Percona Server for MongoDB cluster:

   ```bash
   kubectl create namespace psmdb
   ```

## Generate TLS certificates

To use TLS, you’ll need the following certificates:

- A private key for the Vault server
- A certificate for the Vault server signed by the Kubernetes CA
- The Kubernetes CA certificate

These files store sensitive information. Make sure to keep them in a secure location.

### Generate the private key

Generate a private key for the Vault server:

```bash
openssl genrsa -out ${WORKDIR}/vault.key 2048
```

### Create the Certificate Signing Request (CSR)

A Certificate Signing Request (CSR) is a file that contains information about your server and the certificate you need. You create it using your private key, and then submit it to Kubernetes to get a certificate signed by the Kubernetes Certificate Authority (CA). The signed certificate proves your server’s identity and enables secure TLS connections.

1. Create the Certificate Signing Request configuration file:

   Specify the certificate details that Kubernetes needs to sign your certificate:

   - **Request settings** (`[req]`): References the sections for certificate extensions and distinguished name. The distinguished name section is left empty as Kubernetes will populate it automatically.
   - **Certificate extensions** (`[v3_req]`): Defines how the certificate can be used. `serverAuth` allows the certificate for server authentication, while `keyUsage` specifies the cryptographic operations the certificate supports (non-repudiation, digital signature, and key encipherment).
   - **Subject Alternative Names** (`[alt_names]`): Lists all DNS names and IP addresses where your Vault service can be accessed. This includes the service name, fully qualified domain names (FQDNs) for different Kubernetes DNS contexts (namespace-scoped, cluster-scoped with `.svc`, and fully qualified with `.svc.cluster.local`), and the localhost IP address.

   ```bash
   cat > "${WORKDIR}/csr.conf" <<'EOF'
   [req]
   default_bits = 2048
   prompt = no
   encrypt_key = yes
   default_md = sha256
   distinguished_name = kubelet_serving
   req_extensions = v3_req
   [ kubelet_serving ]
   O = system:nodes
   CN = system:node:*.vault.svc.cluster.local
   [ v3_req ]
   basicConstraints = CA:FALSE
   keyUsage = nonRepudiation, digitalSignature, keyEncipherment, dataEncipherment
   extendedKeyUsage = serverAuth, clientAuth
   subjectAltName = @alt_names
   [alt_names]
   DNS.1 =*.vault-internal
   DNS.2 = *.vault-standby
   DNS.3 =*.vault-internal.vault.svc.cluster.local
   DNS.4 = *.vault-standby.vault.svc.cluster.local
   DNS.5 =*.vault
   DNS.6 = vault.vault.svc.cluster.local
   IP.1 = 127.0.0.1
   EOF
   ```

1. Generate the CSR. The following command creates the Certificate Signing Request file using your private key and the configuration file.

   The `-subj` parameter specifies the distinguished name directly: the Common Name (CN) identifies your Vault service using the Kubernetes node naming convention (`system:node:${SERVICE}.${NAMESPACE}.svc`), and the Organization (O) field is set to `system:nodes`, which Kubernetes requires to recognize and sign the certificate. The command combines these subject fields with the certificate extensions defined in the configuration file to produce the complete CSR.

   ```bash
   openssl req -new -key $WORKDIR/vault.key \
     -subj "/CN=system:node:${SERVICE}.${NAMESPACE}.svc;/O=system:nodes" \
     -out $WORKDIR/server.csr -config $WORKDIR/csr.conf
   ```

### Issue the certificate

To get your certificate signed by Kubernetes, you need to submit the CSR through the Kubernetes API. The CSR file you generated with OpenSSL must be wrapped in a Kubernetes CertificateSigningRequest resource.

1. Create the CSR YAML file to send it to Kubernetes:

   This YAML file creates a Kubernetes CertificateSigningRequest object that contains your CSR. The file embeds the base64-encoded CSR content and specifies:

   - The signer name (`kubernetes.io/kubelet-serving`) that tells Kubernetes which CA should sign the certificate
   - The groups field (`system:authenticated`) that identifies who can approve this CSR
   - The certificate usages that define how the certificate can be used (digital signature, key encipherment, and server authentication)

   ```bash
   cat > $WORKDIR/csr.yaml <<EOF
   apiVersion: certificates.k8s.io/v1
   kind: CertificateSigningRequest
   metadata:
     name: ${CSR_NAME}
   spec:
     groups:
     - system:authenticated
     request: $(cat $WORKDIR/server.csr | base64 | tr -d '\n')
     signerName: kubernetes.io/kubelet-serving
     usages:
     - digital signature
     - key encipherment
     - server auth
   EOF
   ```

1. Create the CertificateSigningRequest (CSR) object:

   ```bash
   kubectl create -f ${WORKDIR}/csr.yaml
   ```

1. Approve the CSR in Kubernetes:

   ```bash
   kubectl certificate approve ${CSR_NAME}
   ```

1. Confirm the certificate was issued:

   ```bash
   kubectl get csr ${CSR_NAME}
   ```

   Sample output

   ```text
   NAME        AGE   SIGNERNAME                      REQUESTOR       REQUESTEDDURATION   CONDITION
   vault-csr   16s   kubernetes.io/kubelet-serving   minikube-user   <none>              Approved,Issued
   ```

### Retrieve the certificates

After Kubernetes approves and signs your CSR, you need to retrieve the signed certificate and the Kubernetes CA certificate. These certificates are required to configure TLS for your Vault server.

1. Retrieve the signed certificate from the CertificateSigningRequest object. The certificate is base64-encoded in Kubernetes, so you decode it and save it to a file.

   ```bash
   kubectl get csr ${CSR_NAME} -o jsonpath='{.status.certificate}' | base64 -d > $WORKDIR/vault.crt
   ```

1. Retrieve Kubernetes CA certificate:

   This command retrieves the Kubernetes cluster’s Certificate Authority (CA) certificate from your `kubeconfig` file. The CA certificate is needed to verify that the signed certificate is valid and was issued by the Kubernetes CA. The command uses `kubectl config view` with flags to get the raw, flattened configuration and extract the CA certificate data, which is also base64-encoded.

   ```bash
   kubectl config view \
     --raw \
     --minify \
     --flatten \
     -o jsonpath='{.clusters[].cluster.certificate-authority-data}' \
     | base64 -d > ${WORKDIR}/vault.ca
   ```

### Store certificates in Kubernetes secrets

Create a TLS secret in Kubernetes to store the certificates and key:

```bash
kubectl create secret generic ${SECRET_NAME_VAULT} \
  --namespace ${NAMESPACE} \
  --from-file=vault.key=$WORKDIR/vault.key \
  --from-file=vault.crt=$WORKDIR/vault.crt \
  --from-file=vault.ca=$WORKDIR/vault.ca
```

## Install Vault with TLS

For this setup, we install Vault in Kubernetes using the [Helm 3 package manager](https://helm.sh/) in High Availability (HA) mode with Raft storage backend and with TLS enabled.

1. Add and update the Vault Helm repository:

   ```bash
   helm repo add hashicorp https://helm.releases.hashicorp.com
   helm repo update
   ```

1. Install Vault with TLS enabled:

   ```bash
   helm upgrade --install ${SERVICE} hashicorp/vault \
     --disable-openapi-validation \
     --version ${VAULT_HELM_VERSION} \
     --namespace ${NAMESPACE} \
     --set "global.enabled=true" \
     --set "global.tlsDisable=false" \
     --set "global.platform=kubernetes" \
     --set server.extraEnvironmentVars.VAULT_CACERT=/vault/userconfig/${SECRET_NAME_VAULT}/vault.ca \
     --set "server.extraEnvironmentVars.VAULT_TLSCERT=/vault/userconfig/${SECRET_NAME_VAULT}/vault.crt" \
     --set "server.extraEnvironmentVars.VAULT_TLSKEY=/vault/userconfig/${SECRET_NAME_VAULT}/vault.key" \
     --set "server.volumes[0].name=userconfig-${SECRET_NAME_VAULT}" \
     --set "server.volumes[0].secret.secretName=${SECRET_NAME_VAULT}" \
     --set "server.volumes[0].secret.defaultMode=420" \
     --set "server.volumeMounts[0].mountPath=/vault/userconfig/${SECRET_NAME_VAULT}" \
     --set "server.volumeMounts[0].name=userconfig-${SECRET_NAME_VAULT}" \
     --set "server.volumeMounts[0].readOnly=true" \
     --set "server.ha.enabled=true" \
     --set "server.ha.replicas=3" \
     --set "server.ha.raft.enabled=true" \
     --set "server.ha.raft.setNodeId=true" \
     --set-string "server.ha.raft.config=cluster_name = \"vault-integrated-storage\"
   ui = true
   listener \"tcp\" {
     tls_disable = 0
     address = \"[::]:8200\"
     cluster_address = \"[::]:8201\"
     tls_cert_file = \"/vault/userconfig/${SECRET_NAME_VAULT}/vault.crt\"
     tls_key_file  = \"/vault/userconfig/${SECRET_NAME_VAULT}/vault.key\"
     tls_client_ca_file = \"/vault/userconfig/${SECRET_NAME_VAULT}/vault.ca\"
   }
   storage \"raft\" {
     path = \"/vault/data\"
   }
   disable_mlock = true
   service_registration \"kubernetes\" {}"
   ```

   This command does the following:

   - Installs HashiCorp Vault in High Availability (HA) mode with secure TLS enabled in your Kubernetes cluster.
   - Configures Vault pods to use certificates from a Kubernetes Secret via volume mounts for secure HTTPS communication between Vault and clients.
   - Sets up Raft as the backend storage with three replicas for fault tolerance, and configures the Vault TCP listener to enforce TLS with your specified certificate files. Sample output

   ```text
   NAME: vault
   LAST DEPLOYED: Wed Aug 20 12:55:38 2025
   NAMESPACE: vault
   STATUS: deployed
   REVISION: 1
   NOTES:
   Thank you for installing HashiCorp Vault!

   Now that you have deployed Vault, you should look over the docs on using
   Vault with Kubernetes available here:

   https://developer.hashicorp.com/vault/docs
   ```

1. Retrieve the Pod name where Vault is running:

   ```bash
   kubectl -n $NAMESPACE get pod -l app.kubernetes.io/name=${SERVICE} -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}'
   ```

   Sample output

   ```text
   vault-0
   vault-1
   vault-2
   ```

## Initialize and unseal Vault

1. After Vault is installed, you need to initialize it. Run the following command to initialize the first pod:

   ```bash
   kubectl exec -it pod/vault-0 -n $NAMESPACE -- vault operator init -key-shares=1 -key-threshold=1 -format=json > ${WORKDIR}/vault-init
   ```

   The command does the following:

   - Connects to the Vault Pod
   - Initializes Vault server with TLS enabled
   - Creates 1 unseal key share which is required to unseal the server
   - Outputs the init response to a local file. The file includes unseal keys and root token.

1. Vault is started in a sealed state. In this state Vault can access the storage but it cannot decrypt data. In order to use Vault, you need to unseal it.

   Retrieve the unseal key from the file:

   ```bash
   unsealKey=$(jq -r ".unseal_keys_b64[]" < ${WORKDIR}/vault-init)
   ```

   Now, unseal Vault. Run the following command:

   ```bash
   kubectl exec -it pod/vault-0 -n $NAMESPACE -- vault operator unseal "$unsealKey"
   ```

   Sample output

   ```text
   Key                     Value
   ---                     -----
   Seal Type               shamir
   Initialized             true
   Sealed                  false
   Total Shares            1
   Threshold               1
   Version                 1.19.0
   Build Date              2025-03-04T12:36:40Z
   Storage Type            raft
   Cluster Name            vault-integrated-storage
   Cluster ID              ed275c91-e227-681b-5aaa-f7a9fc19e37e
   Removed From Cluster    false
   HA Enabled              true
   HA Cluster              <https://vault-0.vault-internal:8201>
   HA Mode                 active
   Active Since            2025-12-15T13:36:42.542059059Z
   Raft Committed Index    37
   Raft Applied Index      37
   ```

1. Add the remaining Pods to the Vault cluster. If you have another secret name, replace the `vault-secret` with your value in the following for loop:

   ```bash
   for POD in vault-1 vault-2; do
     kubectl -n "$NAMESPACE" exec $POD -- sh -c '
       vault operator raft join -address=https://${HOSTNAME}.vault-internal:8200 \
         -leader-ca-cert="$(cat /vault/userconfig/vault-secret/vault.ca)" \
         -leader-client-cert="$(cat /vault/userconfig/vault-secret/vault.crt)" \
         -leader-client-key="$(cat /vault/userconfig/vault-secret/vault.key)" \
         https://vault-0.vault-internal:8200;
     '
   done
   ```

   The command connects to each Vault Pod (`vault-1` and `vault-2`) and issues the `vault operator raft join` command, which: * Joins the Pods to the Vault Raft cluster, enabling HA mode. * Uses the necessary TLS certificates to securely connect to the cluster leader (`vault-0`). * Ensures all nodes participate in the Raft consensus and share storage responsibilities.

   Sample output

   ```text
   Key       Value
   ---       -----
   Joined    true
   ```

1. Unseal the remaining Pods. Use this for loop:

   ```bash
   for POD in vault-1 vault-2; do
       kubectl -n "$NAMESPACE" exec $POD -- sh -c "
           vault operator unseal \"$unsealKey\"
       "
   done
   ```

   Expected output

   ```text
   Key                     Value
   ---                     -----
   Seal Type               shamir
   Initialized             true
   Sealed                  true
   Total Shares            1
   Threshold               1
   Unseal Progress         0/1
   Unseal Nonce            n/a
   Version                 1.19.0
   Build Date              2025-03-04T12:36:40Z
   Storage Type            raft
   Removed From Cluster    false
   HA Enabled              true
   ```

## Configure Vault

### Enable secrets engine

At this step you need to configure Vault and enable secrets within it. To do so you must first authenticate in Vault.

When you started Vault, it generates and starts with a [root token](https://developer.hashicorp.com/vault/docs/concepts/tokens) that provides full access to Vault. Use this token to authenticate.

Run the following command on a leader node. The remaining ones will synchronize from the leader.

1. Extract the Vault root token from the file where you saved the init response output:

   ```bash
   cat ${WORKDIR}/vault-init | jq -r ".root_token"
   ```

   Sample output

   ```text
   hvs.*************Jg9r
   ```

1. Connect to Vault Pod:

   ```bash
   kubectl exec -it vault-0 -n $NAMESPACE -- /bin/sh
   ```

1. Authenticate in Vault with this token:

   ```bash
   vault login hvs.*************Jg9r
   ```

1. Enable the secrets engine at the mount path. The following command enables KV secrets engine v2 at the `secret` mount-path:

   ```bash
   vault secrets enable --version=2 -path=secret kv
   ```

   Sample output

   ```text
   Success! Enabled the kv secrets engine at: secret/
   ```

1. Exit the Vault pod:

   ```bash
   exit
   ```

### Create the access policy for the Operator

Create a policy for accessing the kv engine path and define the required permissions in the `capabilities` parameter:

```bash
kubectl -n "$NAMESPACE" exec vault-0 -- sh -c "vault policy write $POLICY_NAME - << 'EOF'
path \"secret/psmdb/operator/*\" {
  capabilities = [\"read\"]
}

path \"secret/data/psmdb/operator/*\" {
  capabilities = [\"read\"]
}
EOF"
```

### Configure authentication in Vault

Depending on your Vault setup, configure one of the authentication methods:

- [Kubernetes Service Account authentication](#kubernetes-service-account-authentication)
- [Authentication with Vault token](#authentication-with-vault-token)

#### Kubernetes Service Account authentication

With the Kubernetes authentication method, the Operator logs in to Vault with a token of a service account that you create in the cluster namespace. For each login, the Operator requests a short-lived token for this service account with the audience `vault`. Vault checks the token with the Kubernetes TokenReview API.

1. Enable the Kubernetes authentication method in Vault:

   ```bash
   kubectl -n "$NAMESPACE" exec vault-0 -- sh -c "vault auth enable kubernetes"
   ```

   Expected output

   ```text
   Success! Enabled kubernetes auth method at: kubernetes/
   ```

1. Configure the Kubernetes endpoint in Vault:

   ```bash
   kubectl -n "$NAMESPACE" exec vault-0 -- sh -c 'vault write auth/kubernetes/config kubernetes_host=https://$KUBERNETES_SERVICE_HOST:$KUBERNETES_SERVICE_PORT'
   ```

   Expected output

   ```text
   Success! Data written to: auth/kubernetes/config
   ```

   Check the stored address. It must include a host and a port, not `https://:`:

   ```bash
   kubectl -n "$NAMESPACE" exec vault-0 -- vault read -field=kubernetes_host auth/kubernetes/config
   ```

   Sample output

   ```text
   https://10.96.0.1:443
   ```

1. Create a service account for Vault authentication in the cluster namespace. This example names it `vault-sync`:

   ```bash
   kubectl create serviceaccount vault-sync -n $CLUSTER_NAMESPACE
   ```

   Expected output

   ```text
   serviceaccount/vault-sync created
   ```

1. Create a Vault role bound to this service account. Set `audience` to `vault`, because the Operator requests tokens with this audience:

   ```bash
   kubectl -n "$NAMESPACE" exec vault-0 -- sh -c "vault write auth/kubernetes/role/operator \
    bound_service_account_names=vault-sync \
    bound_service_account_namespaces=$CLUSTER_NAMESPACE \
    policies=operator \
    audience=vault \
    ttl=1h"
   ```

   Expected output

   ```text
   Success! Data written to: auth/kubernetes/role/operator
   ```

Vault calls the TokenReview API with the token of its own service account. The Vault Helm chart grants this service account the `system:auth-delegator` cluster role by default, with the `vault-server-binding` ClusterRoleBinding. To check it, run `kubectl get clusterrolebinding -o wide | grep -i vault`. If you installed Vault in another way, grant this role to the Vault service account. Without it, Vault rejects every login with `permission denied`.

#### Authentication with Vault token

1. Create a non-root token in Vault using the [access policy](#create-the-access-policy-for-the-operator) you created before:

   ```bash
   kubectl -n "${NAMESPACE}" exec pod/vault-0 -- sh -c "vault token create -policy="operator" -format=json" > "${WORKDIR}/vault-token.json"
   ```

1. Export a token as an environment variable:

   ```bash
   export NEW_TOKEN=$(jq -r '.auth.client_token' "${WORKDIR}/vault-token.json")
   ```

1. Create a Kubernetes Secret with the token for the namespace where Percona Server for MongoDB is deployed

   ```bash
   kubectl create secret generic vault-sync-secret \
    --from-literal=token="$NEW_TOKEN" -n $CLUSTER_NAMESPACE
   ```

   Sample output

   ```text
   secret/vault-sync-secret created
   ```

## Upload data to Vault

The default path in Vault to store user passwords is `secret/data/psmdb/{role}/{namespace}/{name}/users`, where:

- `{role}` is the role for the Operator that you create in Vault
- `{namespace}` is the namespace where Percona Server for MongoDB is deployed
- `{name}` is the Percona Server for MongoDB cluster name as defined in the Custom Resource

For testing purposes, let’s insert the credentials from the sample `deploy/secrets.yaml` file in the JSON format.

1. Create a file in JSON format:

   ```bash
   cat <<EOF | tee $WORKDIR/passwords.json
   {
       "MONGODB_USER_ADMIN_USER": "userAdmin",
       "MONGODB_USER_ADMIN_PASSWORD": "strongPass",
       "MONGODB_DATABASE_ADMIN_USER": "dbAdmin",
       "MONGODB_DATABASE_ADMIN_PASSWORD": "strongPass",
       "MONGODB_BACKUP_USER": "backup",
       "MONGODB_BACKUP_PASSWORD": "strongPass",
       "MONGODB_CLUSTER_ADMIN_USER": "clusterAdmin",
       "MONGODB_CLUSTER_ADMIN_PASSWORD": "strongPass",
       "MONGODB_CLUSTER_MONITOR_USER": "clusterMonitor",
       "MONGODB_CLUSTER_MONITOR_PASSWORD": "strongPass"
   }
   EOF
   ```

1. Copy the file to a folder inside the Vault Pod:

   ```bash
   kubectl cp $WORKDIR/passwords.json $NAMESPACE/vault-0:/tmp/passwords.json
   ```

1. Upload the file in Vault:

   ```bash
   kubectl exec -it vault-0 -n $NAMESPACE -- /bin/sh -c "vault kv put -mount=secret psmdb/operator/$CLUSTER_NAMESPACE/my-cluster-name/users/ @/tmp/passwords.json"
   ```

   Sample output

   ```text
   =========================== Secret Path ===========================
   secret/data/psmdb/operator/psmdb/my-cluster-name/users
   ======= Metadata =======
   Key                Value
   ---                -----
   created_time       2026-02-05T14:32:48.376356584Z
   custom_metadata    <nil>
   deletion_time      n/a
   destroyed          false
   version            1
   ```

1. Verify the insertion:

   ```bash
   kubectl exec -it vault-0 -n $NAMESPACE -- /bin/sh -c "vault kv get -mount=secret psmdb/operator/$CLUSTER_NAMESPACE/my-cluster-name/users"
   ```

   Sample output

   ```text
   =========================== Secret Path ===========================
   secret/data/psmdb/operator/psmdb/my-cluster-name/users
   ======= Metadata =======
   Key                Value
   ---                -----
   created_time       2026-02-06T11:22:18.96780783Z
   custom_metadata    <nil>
   deletion_time      n/a
   destroyed          false
   version            1

   ================== Data ==================
   Key                                 Value
   ---                                 -----
   MONGODB_BACKUP_PASSWORD             strongPass
   MONGODB_BACKUP_USER                 backup
   MONGODB_CLUSTER_ADMIN_PASSWORD      strongPass
   MONGODB_CLUSTER_ADMIN_USER          clusterAdmin
   MONGODB_CLUSTER_MONITOR_PASSWORD    strongPass
   MONGODB_CLUSTER_MONITOR_USER        clusterMonitor
   MONGODB_DATABASE_ADMIN_PASSWORD     strongPass
   MONGODB_DATABASE_ADMIN_USER         dbAdmin
   MONGODB_USER_ADMIN_PASSWORD         strongPass
   MONGODB_USER_ADMIN_USER             userAdmin
   ```

See the [Vault documentation](https://developer.hashicorp.com/vault/docs/commands/kv/put) for more usage examples of manipulating the data.

## Configure the Operator

Now you must configure the Operator to communicate with Vault.

### Create a Secret for Vault (optional)

You can specify what TLS certificate the Operator should use when it connects to Vault over TLS. To do that, you must create a Secret object with this data and reference it in the `tlsSecret` option in the Custom Resource.

If you don’t set the `tlsSecret`, the Operator authenticates to Vault over an unencrypted HTTP protocol.

Create the Secret with the following command. Specify the path to your TLS certificate:

```bash
kubectl create secret generic my-tls-vault-secret --from-file=ca.crt=$WORKDIR/vault.ca -n $CLUSTER_NAMESPACE
```

### Reference Vault configuration in the Custom Resource

Now, configure Vault in the Custom Resource to make the Operator aware of it.

1. Specify the following information:

   - `endpointURL`: Where your Vault server is running.

   - `tlsSecret` (optional): The Secret name that contains TLS certificates for accessing Vault via TLS. This is the Secret object that you created at the previous step

   - `reinitInterval` (optional): How often the Operator creates a new Vault client. The default is 30 minutes. See [Control how often the Operator contacts Vault](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/system-users-vault.md#control-how-often-the-operator-contacts-vault).

   - `requestInterval` (optional): How often the Operator reads user passwords from Vault. Leave it unset to read Vault on every reconciliation. See [Control how often the Operator contacts Vault](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/system-users-vault.md#control-how-often-the-operator-contacts-vault).

   - Specify the Vault-related information for the `syncUsers` subsection:

     - `role`: The role you have created for the Operator in Vault
     - `mountPath`: The mount path at which you have enabled the secrets engine
     - `keyPath`: The path to store user passwords
     - `serviceAccountName`: The service account that the Operator uses to log in to Vault. Specify it if you configured [Kubernetes Service Account authentication](#kubernetes-service-account-authentication). The service account must be in the cluster namespace
     - `tokenSecret`: The Secret object that contains the authentication token. Specify it if you configured [authentication with Vault tokens](#authentication-with-vault-token)

1. Add the Vault configuration to your Custom Resource.

   **Kubernetes authentication**

   ```yaml
   spec:
     vault:
       endpointURL: https://vault.vault.svc.cluster.local:8200
       tlsSecret: my-tls-vault-secret
       syncUsers:
         role: operator
         mountPath: secret
         keyPath: psmdb/operator/psmdb/my-cluster-name/users
         serviceAccountName: vault-sync
   ```

   **Authentication with Vault token**

   ```yaml
   spec:
     vault:
       endpointURL: https://vault.vault.svc.cluster.local:8200
       tlsSecret: my-tls-vault-secret
       syncUsers:
         role: operator
         mountPath: secret
         keyPath: psmdb/operator/psmdb/my-cluster-name/users
         tokenSecret: vault-sync-secret
   ```

## Authenticate in Percona Server for MongoDB to verify password management

To verify that the Operator retrieves passwords from Vault, we’ll do the following:

- deploy a separate `mongo` client Pod
- authenticate in Percona Server for MongoDB with the current password
- change the password in Vault
- authenticate with the new password

Here’s how to do it:

1. Get the connection string from the `<cluster-name>-databaseadmin-conn-str` Secret:

   **sharding is on**

   ```bash
   kubectl get secret my-cluster-name-databaseadmin-conn-str -n $CLUSTER_NAMESPACE \
     -o jsonpath='{.data.databaseAdmin_mongos_connectionString}' | base64 --decode && echo
   ```

   **sharding is off**

   ```bash
   kubectl get secret my-cluster-name-databaseadmin-conn-str -n $CLUSTER_NAMESPACE \
     -o jsonpath='{.data.databaseAdmin_rs0_connectionString}' | base64 --decode && echo
   ```

   See [Connection secrets](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/connection-secrets.md) for other key names.

1. Your cluster uses TLS by default, and MongoDB requires a client certificate for any TLS connection. Retrieve the certificate, key, and CA certificate from the `<cluster-name>-ssl` Secret:

   ```bash
   kubectl get secret my-cluster-name-ssl -n $CLUSTER_NAMESPACE -o jsonpath='{.data.tls\.crt}' | base64 -d > tls.crt
   kubectl get secret my-cluster-name-ssl -n $CLUSTER_NAMESPACE -o jsonpath='{.data.tls\.key}' | base64 -d > tls.key
   kubectl get secret my-cluster-name-ssl -n $CLUSTER_NAMESPACE -o jsonpath='{.data.ca\.crt}' | base64 -d > ca.crt
   cat tls.crt tls.key > client.pem
   ```

1. Spin up a `mongo` client Pod and copy the certificate files into it:

   ```bash
   kubectl -n $CLUSTER_NAMESPACE run percona-client --image=percona/percona-server-mongodb:8.3.17-5 --restart=Never -- sleep 3600
   kubectl -n $CLUSTER_NAMESPACE cp client.pem percona-client:/tmp/client.pem
   kubectl -n $CLUSTER_NAMESPACE cp ca.crt percona-client:/tmp/ca.crt
   ```

1. Open a shell inside the Pod:

   ```bash
   kubectl -n $CLUSTER_NAMESPACE exec -it percona-client -- bash -il
   ```

1. Inside the Pod, connect using the connection string from step 1 and the certificate files you copied in:

   ```bash
   mongosh "<connection-string>" --tlsCertificateKeyFile /tmp/client.pem --tlsCAFile /tmp/ca.crt
   ```

   Expected output

   The prompt shows `[direct: mongos] admin>` when sharding is on, and the replica set member, for example `rs0 [primary] admin>`, when sharding is off:

   ```text
   .....
   [direct: mongos] admin>
   ```

   If your cluster has TLS disabled, drop the `--tlsCertificateKeyFile`/`--tlsCAFile` flags and connect with just `mongosh "<connection-string>"`.

1. Update the password for the `MONGODB_DATABASE_ADMIN_PASSWORD` user:

   ```bash
   kubectl exec -it vault-0 -n $NAMESPACE -- /bin/sh -c "vault kv patch -mount=secret psmdb/operator/$CLUSTER_NAMESPACE/my-cluster-name/users MONGODB_DATABASE_ADMIN_PASSWORD="newStrongPass""
   ```

1. Wait a few seconds for the Operator to update the users Secret. Then repeat step 1 to get the updated connection string, which now includes the new password, and repeat steps 4-5 with it. As a result you should be successfully authenticated. The connection string you got before the password change no longer works.

1. When you’re done, delete the client Pod:

   ```bash
   kubectl delete pod percona-client -n $CLUSTER_NAMESPACE
   ```

## Troubleshooting

### The Operator doesn’t read passwords from Vault with Kubernetes authentication

**Symptom:** password changes in Vault don’t reach the cluster. The Operator log shows one of these errors:

- `spec.vault.syncUsers.serviceAccountName must be set when spec.vault.syncUsers.tokenSecret is empty`
- `request token for service account <name>`
- `unable to log in with Kubernetes auth`

The errors appear only in the Operator log. The cluster status doesn’t show them.

The Operator stops reconciling the cluster in these cases. The cluster stays in the `initializing` state until you fix the error:

- `serviceAccountName` isn’t set and the cluster uses `crVersion` 1.24.0 or later.
- `serviceAccountName` is set, but the service account doesn’t exist in the cluster namespace. This applies to any `crVersion`.

With the other causes, the Operator logs the error and keeps reconciling the cluster without Vault. If the users Secret doesn’t exist yet, the Operator creates it with randomly generated passwords.

If you change the Vault role or Kubernetes settings of a working setup, the error can appear only at the next Vault login. By default, the Operator logs in to Vault every 30 minutes. See [`vault.reinitInterval`](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/operator.md#vaultreinitinterval).

**Cause:** the Operator can’t log in to Vault with the service account. One of the following applies:

- `serviceAccountName` isn’t set.
- The service account doesn’t exist in the cluster namespace.
- The Operator can’t request a token for the service account, because its Role doesn’t allow `create` on `serviceaccounts/token`.
- The Vault role doesn’t accept the token. The error ends with `invalid audience (aud) claim` if the role’s `audience` isn’t `vault`, or with `service account name not authorized` if the role is bound to another service account or namespace.
- Vault can’t validate the token. The error ends with `permission denied` if the Vault service account doesn’t have the `system:auth-delegator` cluster role, or if `kubernetes_host` in the Vault Kubernetes authentication configuration is wrong.

**Fix:**

1. Find the exact error in the Operator log:

   ```bash
   kubectl logs deploy/percona-server-mongodb-operator -n <operator-namespace> | grep -iE 'vault|service account'
   ```

1. Set `spec.vault.syncUsers.serviceAccountName` in the Custom Resource. See [Reference Vault configuration in the Custom Resource](#reference-vault-configuration-in-the-custom-resource).

1. Check that the service account exists in the cluster namespace:

   ```bash
   kubectl get serviceaccount <name> -n $CLUSTER_NAMESPACE
   ```

1. If the error says that the Operator is forbidden to create `serviceaccounts/token`, apply `deploy/rbac.yaml` of your Operator version, or `deploy/cw-rbac.yaml` in cluster-wide mode. If you manage the Operator RBAC yourself, add this rule to the Operator Role or ClusterRole:

   ```yaml
   - apiGroups: [""]
     resources: ["serviceaccounts/token"]
     verbs: ["create"]
   ```

1. Check that the Vault role is bound to this service account and namespace and has `audience` set to `vault`:

   ```bash
   kubectl -n "$NAMESPACE" exec vault-0 -- vault read auth/kubernetes/role/operator
   ```

   If it isn’t, run the command from step 4 of [Kubernetes Service Account authentication](#kubernetes-service-account-authentication) again.

1. If the error ends with `permission denied`, check that the stored Kubernetes address isn’t empty, and that the Vault service account has the `system:auth-delegator` cluster role:

   ```bash
   kubectl -n "$NAMESPACE" exec vault-0 -- vault read -field=kubernetes_host auth/kubernetes/config
   kubectl get clusterrolebinding -o wide | grep -i vault
   ```
