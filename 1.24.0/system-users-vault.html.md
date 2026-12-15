> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/llms.txt).

# Manage system users with Vault

You can integrate the Percona Server for MongoDB Operator with HashiCorp Vault to fetch and manage system user credentials.

This allows you to centralize password management, enforce rotation policies, and maintain a single source of truth for sensitive credentials.

## How it works

When [Vault is enabled](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/system-users-vault-setup.md#configure-vault), the Operator:

- Retrieves system user passwords from Vault during cluster creation
- Creates Kubernetes Secrets using those passwords
- Reads system user passwords from Vault on every reconciliation, unless you set [`requestInterval`](#limit-reads-of-user-passwords)
- Compares Vault credentials with the Kubernetes Secret and patches the Secret when the values differ
- Applies its standard password rotation routine to update credentials inside the cluster
- Ensures Vault remains the authoritative source
- Continues reconciling even if Vault is temporarily unavailable

If the Operator fails to retrieve credentials from Vault and a user Secret exists in the cluster, it logs an error and continues reconciling so the cluster stays available. If no user Secret exists, the Operator blocks the cluster reconciliation.

The following diagram outlines the workflow:

```
flowchart TD
    A["User applies CR with Vault configuration"] --> B["Operator reads spec.vault from CR"]
    B --> C["Authenticate to Vault<br/>(Kubernetes Auth or Token)"]
    C --> D["Fetch system user credentials<br/>from syncUsers.mountPath"]
    D --> E{"Vault fetch successful?"}
    E -- No --> F["Log error and continue reconciliation"]
    E -- Yes --> H["Create or read Kubernetes Secret<br/>spec.secrets.users"]
    H --> J{"Credentials changed?"}
    J -- Yes --> G["Patch Kubernetes Secret<br/>Continue reconciliation"]
    J -- No --> I["Continue normal reconciliation<br/>Create/Update StatefulSets<br/>Configure MongoDB users<br/>Initialize/Update cluster"]
```

### Default path for user credentials

By default, the user credentials are stored at the path `secret/data/psmdb/{role}/{namespace}/{name}/users`, where:

- `{role}` is the role for the Operator that you create in Vault
- `{namespace}` is the namespace where Percona Server for MongoDB is deployed
- `{name}` is the Percona Server for MongoDB cluster name as defined in the Custom Resource

You can override this path using the `vault.syncUsers.mountPath` and `vault.syncUsers.keyPath` options in the Custom Resource.

### Authentication options for Vault

The Operator can authenticate in Vault in two ways:

- **Using Kubernetes service accounts** - The Operator authenticates to Vault with a short-lived token of a service account that you create in the cluster namespace and reference in the `syncUsers.serviceAccountName`. This method is recommended when Vault runs in the same Kubernetes cluster
- **Using Vault tokens** - The Operator authenticates to Vault using a pre-created Vault token. This method is used when Vault is deployed outside Kubernetes or in another cluster.

## Control how often the Operator contacts Vault

Two options control Vault traffic. Both settings accept a time duration value, such as `30m` or `1m`.

### Reinitialize the Vault client

[`vault.reinitInterval`](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/operator.md#vaultreinitinterval) sets how often the Operator creates a new Vault client and authenticates again. The default is 30 minutes (`30m`).

The Operator also creates a new client on the next reconciliation in these cases:

- You change `spec.vault`
- You change the data in the Secret referenced in `vault.syncUsers.tokenSecret`

The Operator does not wait for `reinitInterval` in either case. With Kubernetes authentication, each new client logs in to Vault and receives a new token.

### Limit reads of user passwords

The [`vault.requestInterval`](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/operator.md#vaultrequestinterval) option sets how often the Operator reads the system user secret from Vault.

Leave it unset to read Vault on every reconciliation. Set it when password changes do not need to reach the cluster on the next reconciliation. The Operator then waits until the interval has elapsed since the last read and records that time in the [`status.vaultLastRequestedAt`](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/cr-statuses.md#perconaservermongodb-status) field.

```yaml
spec:
  vault:
    endpointURL: https://vault-service:8200
    reinitInterval: 30m
    requestInterval: 1m
```

## Configuration

See [Configure Vault for system user management](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/system-users-vault-setup.md)

## Upgrade to version 1.24.0 and later

See [Upgrade considerations](https://docs.percona.com/percona-operator-for-mongodb/1.24.0/RN/Kubernetes-Operator-for-PSMONGODB-RN1.24.0.md#vault-authentication-with-a-dedicated-service-account-for-system-user-management) if you use Kubernetes service accounts for authentication.
