# Configure Vault for system user management

This document guides you through the configuration of the Operator and Vault for system user management. By default, the Operator and Vault communicate over an unencrypted HTTP protocol. You can enable encrypted HTTPS protocol with TLS as an additional security layer to protect the data transmitted between Vault and your Percona Server for MongoDB nodes. HTTPS ensures that sensitive information, such as encryption keys and secrets, cannot be intercepted or tampered with on the network.

## About this guide

1. This guide is provided as a best effort and builds upon procedures described in the official Vault documentation. Since Vault's setup steps may change in future releases, this document may become outdated; we cannot guarantee ongoing accuracy or responsibility for such changes. For the most up-to-date and reliable information, please always refer to [the official Vault documentation](https://developer.hashicorp.com/vault/tutorials/kubernetes/kubernetes-minikube-tls#kubernetes-minikube-tls).
2. In the following sections we deploy the Vault server in High Availability (HA) mode on Kubernetes via Helm with TLS enabled. The HA setup uses Raft storage backend and consists of 3 replicas for redundancy. Using Helm is not mandatory. Any supported Vault deployment (on-premises, in the cloud, or a managed Vault service) works as long as the Operator can reach it.
3. This guide uses Vault Helm chart version 0.30.0. You may want to change it to the required version by setting the `VAULT_HELM_VERSION` variable.

## Before you begin

Ensure you have the following tools installed:

* `kubectl`- Kubernetes command-line interface
* `helm` - Helm package manager
* `jq` - JSON processor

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

2. Create a working directory for certificate and configuration files:

    ```bash
    mkdir -p /tmp/vault
    ```

3. It is a good practice to isolate workloads in Kubernetes using namespaces. Create namespaces with the following command:

    * For Vault server:
    
       ```bash
       kubectl create namespace vault
       ```

    * For Percona Server for MongoDB cluster:

       ```bash
       kubectl create namespace psmdb
       ```
       

---8<--- "vault-generate-tls-certs.md"

---8<--- "vault-install-tls.md"

## Configure Vault

### Enable secrets engine

---8<--- "vault-enable-kv.md"

5. Exit the Vault pod:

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

* [Kubernetes Service Account authentication](#kubernetes-service-account-authentication)
* [Authentication with Vault token](#authentication-with-vault-token)

#### Kubernetes Service Account authentication

With the Kubernetes authentication method, the Operator logs in to Vault with a token of a service account that you create in the cluster namespace. For each login, the Operator requests a short-lived token for this service account with the audience `vault`. Vault checks the token with the Kubernetes TokenReview API.

1. Enable the Kubernetes authentication method in Vault:

    ```bash
    kubectl -n "$NAMESPACE" exec vault-0 -- sh -c "vault auth enable kubernetes"
    ```

    ??? example "Expected output"

        ```{.text .no-copy}
        Success! Enabled kubernetes auth method at: kubernetes/
        ```

2. Configure the Kubernetes endpoint in Vault:

    ```bash
    kubectl -n "$NAMESPACE" exec vault-0 -- sh -c 'vault write auth/kubernetes/config kubernetes_host=https://$KUBERNETES_SERVICE_HOST:$KUBERNETES_SERVICE_PORT'
    ```

    ??? example "Expected output"

        ```{.text .no-copy}
        Success! Data written to: auth/kubernetes/config
        ```

    Check the stored address. It must include a host and a port, not `https://:`:

    ```bash
    kubectl -n "$NAMESPACE" exec vault-0 -- vault read -field=kubernetes_host auth/kubernetes/config
    ```

    ??? example "Sample output"

        ```{.text .no-copy}
        https://10.96.0.1:443
        ```

3. Create a service account for Vault authentication in the cluster namespace. This example names it `vault-sync`:

    ```bash
    kubectl create serviceaccount vault-sync -n $CLUSTER_NAMESPACE
    ```

    ??? example "Expected output"

        ```{.text .no-copy}
        serviceaccount/vault-sync created
        ```

4. Create a Vault role bound to this service account. Set `audience` to `vault`, because the Operator requests tokens with this audience:

    ```bash
    kubectl -n "$NAMESPACE" exec vault-0 -- sh -c "vault write auth/kubernetes/role/operator \
     bound_service_account_names=vault-sync \
     bound_service_account_namespaces=$CLUSTER_NAMESPACE \
     policies=operator \
     audience=vault \
     ttl=1h"
    ```

    ??? example "Expected output"

        ```{.text .no-copy}
        Success! Data written to: auth/kubernetes/role/operator
        ```

Vault calls the TokenReview API with the token of its own service account. The Vault Helm chart grants this service account the `system:auth-delegator` cluster role by default, with the `vault-server-binding` ClusterRoleBinding. To check it, run `kubectl get clusterrolebinding -o wide | grep -i vault`. If you installed Vault in another way, grant this role to the Vault service account. Without it, Vault rejects every login with `permission denied`.

#### Authentication with Vault token

1. Create a non-root token in Vault using the [access policy](#create-the-access-policy-for-the-operator) you created before:

    ```bash
    kubectl -n "${NAMESPACE}" exec pod/vault-0 -- sh -c "vault token create -policy="operator" -format=json" > "${WORKDIR}/vault-token.json"
    ```

2. Export a token as an environment variable:

    ```bash
    export NEW_TOKEN=$(jq -r '.auth.client_token' "${WORKDIR}/vault-token.json")
    ```

3. Create a Kubernetes Secret with the token for the namespace where Percona Server for MongoDB is deployed

    ```bash
    kubectl create secret generic vault-sync-secret \
     --from-literal=token="$NEW_TOKEN" -n $CLUSTER_NAMESPACE
    ```

    ??? example "Sample output"

        ```{.text .no-copy}
        secret/vault-sync-secret created
        ```

## Upload data to Vault

The default path in Vault to store user passwords is `secret/data/psmdb/{role}/{namespace}/{name}/users`, where:

* `{role}` is the role for the Operator that you create in Vault
* `{namespace}` is the namespace where Percona Server for MongoDB is deployed
* `{name}` is the Percona Server for MongoDB cluster name as defined in the Custom Resource

For testing purposes, let's insert the credentials from the sample `deploy/secrets.yaml` file in the JSON format.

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

2. Copy the file to a folder inside the Vault Pod:

    ```bash
    kubectl cp $WORKDIR/passwords.json $NAMESPACE/vault-0:/tmp/passwords.json
    ```

3. Upload the file in Vault:

    ```bash
    kubectl exec -it vault-0 -n $NAMESPACE -- /bin/sh -c "vault kv put -mount=secret psmdb/operator/$CLUSTER_NAMESPACE/my-cluster-name/users/ @/tmp/passwords.json"
    ```

    ??? example "Sample output"

        ```{.text .no-copy}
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

4. Verify the insertion:

    ```bash
    kubectl exec -it vault-0 -n $NAMESPACE -- /bin/sh -c "vault kv get -mount=secret psmdb/operator/$CLUSTER_NAMESPACE/my-cluster-name/users"
    ```

    ??? example "Sample output"

        ```{.text .no-copy}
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

If you don't set the `tlsSecret`, the Operator authenticates to Vault over an unencrypted HTTP protocol. 

Create the Secret with the following command. Specify the path to your TLS certificate:

```bash
kubectl create secret generic my-tls-vault-secret --from-file=ca.crt=$WORKDIR/vault.ca -n $CLUSTER_NAMESPACE
```

### Reference Vault configuration in the Custom Resource

Now, configure Vault in the Custom Resource to make the Operator aware of it.

1. Specify the following information:

    * `endpointURL`: Where your Vault server is running.
    * `tlsSecret` (optional): The Secret name that contains TLS certificates for accessing Vault via TLS. This is the Secret object that you created at the previous step
    * `reinitInterval` (optional): How often the Operator creates a new Vault client. The default is 30 minutes. See [Control how often the Operator contacts Vault](system-users-vault.md#control-how-often-the-operator-contacts-vault).
    * `requestInterval` (optional): How often the Operator reads user passwords from Vault. Leave it unset to read Vault on every reconciliation. See [Control how often the Operator contacts Vault](system-users-vault.md#control-how-often-the-operator-contacts-vault).
    * Specify the Vault-related information for the `syncUsers` subsection:

        * `role`: The role you have created for the Operator in Vault
        * `mountPath`: The mount path at which you have enabled the secrets engine
        * `keyPath`: The path to store user passwords
        * `serviceAccountName`: The service account that the Operator uses to log in to Vault. Specify it if you configured [Kubernetes Service Account authentication](#kubernetes-service-account-authentication). The service account must be in the cluster namespace
        * `tokenSecret`: The Secret object that contains the authentication token. Specify it if you configured [authentication with Vault tokens](#authentication-with-vault-token)

2. Add the Vault configuration to your Custom Resource.

    === "Kubernetes authentication"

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

    === "Authentication with Vault token"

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

To verify that the Operator retrieves passwords from Vault, we'll do the following:

* deploy a separate  `mongo` client Pod
* authenticate in Percona Server for MongoDB with the current password
* change the password in Vault
* authenticate with the new password

Here's how to do it:

1. Get the connection string from the `<cluster-name>-databaseadmin-conn-str` Secret:

    === "sharding is on"

        ```bash
        kubectl get secret my-cluster-name-databaseadmin-conn-str -n $CLUSTER_NAMESPACE \
          -o jsonpath='{.data.databaseAdmin_mongos_connectionString}' | base64 --decode && echo
        ```

    === "sharding is off"

        ```bash
        kubectl get secret my-cluster-name-databaseadmin-conn-str -n $CLUSTER_NAMESPACE \
          -o jsonpath='{.data.databaseAdmin_rs0_connectionString}' | base64 --decode && echo
        ```

    See [Connection secrets](connection-secrets.md) for other key names.

2. Your cluster uses TLS by default, and MongoDB requires a client certificate for any TLS
    connection. Retrieve the certificate, key, and CA certificate from the
    `<cluster-name>-ssl` Secret:

    ```bash
    kubectl get secret my-cluster-name-ssl -n $CLUSTER_NAMESPACE -o jsonpath='{.data.tls\.crt}' | base64 -d > tls.crt
    kubectl get secret my-cluster-name-ssl -n $CLUSTER_NAMESPACE -o jsonpath='{.data.tls\.key}' | base64 -d > tls.key
    kubectl get secret my-cluster-name-ssl -n $CLUSTER_NAMESPACE -o jsonpath='{.data.ca\.crt}' | base64 -d > ca.crt
    cat tls.crt tls.key > client.pem
    ```

3. Spin up a `mongo` client Pod and copy the certificate files into it:

    ```bash
    kubectl -n $CLUSTER_NAMESPACE run percona-client --image=percona/percona-server-mongodb:{{ mongodb83recommended }} --restart=Never -- sleep 3600
    kubectl -n $CLUSTER_NAMESPACE cp client.pem percona-client:/tmp/client.pem
    kubectl -n $CLUSTER_NAMESPACE cp ca.crt percona-client:/tmp/ca.crt
    ```

4. Open a shell inside the Pod:

    ```bash
    kubectl -n $CLUSTER_NAMESPACE exec -it percona-client -- bash -il
    ```

5. Inside the Pod, connect using the connection string from step 1 and the certificate
    files you copied in:

    ```bash
    mongosh "<connection-string>" --tlsCertificateKeyFile /tmp/client.pem --tlsCAFile /tmp/ca.crt
    ```

    ??? example "Expected output"

        The prompt shows `[direct: mongos] admin>` when sharding is on, and the replica set member, for example `rs0 [primary] admin>`, when sharding is off:

        ```{.text .no-copy}
        .....
        [direct: mongos] admin>
        ```

    If your cluster has TLS disabled, drop the `--tlsCertificateKeyFile`/`--tlsCAFile`
    flags and connect with just `mongosh "<connection-string>"`.

6. Update the password for the `MONGODB_DATABASE_ADMIN_PASSWORD` user:

    ```bash
    kubectl exec -it vault-0 -n $NAMESPACE -- /bin/sh -c "vault kv patch -mount=secret psmdb/operator/$CLUSTER_NAMESPACE/my-cluster-name/users MONGODB_DATABASE_ADMIN_PASSWORD="newStrongPass""
    ```

7. Wait a few seconds for the Operator to update the users Secret. Then repeat step 1 to get the updated connection string, which now includes the new password, and repeat steps 4-5 with it. As a result you should be successfully authenticated. The connection string you got before the password change no longer works.

8. When you're done, delete the client Pod:

    ```bash
    kubectl delete pod percona-client -n $CLUSTER_NAMESPACE
    ```

## Troubleshooting

### The Operator doesn't read passwords from Vault with Kubernetes authentication

**Symptom:** password changes in Vault don't reach the cluster. The Operator log shows one of these errors:

* `spec.vault.syncUsers.serviceAccountName must be set when spec.vault.syncUsers.tokenSecret is empty`
* `request token for service account <name>`
* `unable to log in with Kubernetes auth`

The errors appear only in the Operator log. The cluster status doesn't show them.

The Operator stops reconciling the cluster in these cases. The cluster stays in the `initializing` state until you fix the error:

* `serviceAccountName` isn't set and the cluster uses `crVersion` 1.24.0 or later.
* `serviceAccountName` is set, but the service account doesn't exist in the cluster namespace. This applies to any `crVersion`.

With the other causes, the Operator logs the error and keeps reconciling the cluster without Vault. If the users Secret doesn't exist yet, the Operator creates it with randomly generated passwords.

If you change the Vault role or Kubernetes settings of a working setup, the error can appear only at the next Vault login. By default, the Operator logs in to Vault every 30 minutes. See [`vault.reinitInterval`](operator.md#vaultreinitinterval).

**Cause:** the Operator can't log in to Vault with the service account. One of the following applies:

* `serviceAccountName` isn't set.
* The service account doesn't exist in the cluster namespace.
* The Operator can't request a token for the service account, because its Role doesn't allow `create` on `serviceaccounts/token`.
* The Vault role doesn't accept the token. The error ends with `invalid audience (aud) claim` if the role's `audience` isn't `vault`, or with `service account name not authorized` if the role is bound to another service account or namespace.
* Vault can't validate the token. The error ends with `permission denied` if the Vault service account doesn't have the `system:auth-delegator` cluster role, or if `kubernetes_host` in the Vault Kubernetes authentication configuration is wrong.

**Fix:**

1. Find the exact error in the Operator log:

    ```bash
    kubectl logs deploy/percona-server-mongodb-operator -n <operator-namespace> | grep -iE 'vault|service account'
    ```

2. Set `spec.vault.syncUsers.serviceAccountName` in the Custom Resource. See [Reference Vault configuration in the Custom Resource](#reference-vault-configuration-in-the-custom-resource).
3. Check that the service account exists in the cluster namespace:

    ```bash
    kubectl get serviceaccount <name> -n $CLUSTER_NAMESPACE
    ```

4. If the error says that the Operator is forbidden to create `serviceaccounts/token`, apply `deploy/rbac.yaml` of your Operator version, or `deploy/cw-rbac.yaml` in cluster-wide mode. If you manage the Operator RBAC yourself, add this rule to the Operator Role or ClusterRole:

    ```yaml
    - apiGroups: [""]
      resources: ["serviceaccounts/token"]
      verbs: ["create"]
    ```

5. Check that the Vault role is bound to this service account and namespace and has `audience` set to `vault`:

    ```bash
    kubectl -n "$NAMESPACE" exec vault-0 -- vault read auth/kubernetes/role/operator
    ```

    If it isn't, run the command from step 4 of [Kubernetes Service Account authentication](#kubernetes-service-account-authentication) again.

6. If the error ends with `permission denied`, check that the stored Kubernetes address isn't empty, and that the Vault service account has the `system:auth-delegator` cluster role:

    ```bash
    kubectl -n "$NAMESPACE" exec vault-0 -- vault read -field=kubernetes_host auth/kubernetes/config
    kubectl get clusterrolebinding -o wide | grep -i vault
    ```
