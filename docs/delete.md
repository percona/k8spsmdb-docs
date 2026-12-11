# Delete Percona Operator for MongoDB

You may have different reasons to clean up your Kubernetes environment: moving from trial deployment to a production one, testing experimental configurations and the like. In either case, you need to remove some (or all) of these objects:

* Percona Distribution for MongoDB cluster managed by the Operator
* Percona Operator for MongoDB itself
* Custom Resource Definitions deployed with the Operator
* Resources like PVCs and Secrets

## Delete the database cluster

To delete the database cluster means to delete the Custom Resource associated with it.

There are two [finalizers  :octicons-link-external-16:](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#finalizers) defined in the Custom Resource, which are related to cluster deletion:

* `percona.com/delete-psmdb-pods-in-order`: it is enabled by default and it ensures the Pods are deleted in order on cluster deletion. PVCs are not deleted.
* `percona.com/delete-psmdb-pvc`: if present, [Persistent Volume Claims  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) for the database cluster Pods are deleted along with the cluster deletion. This includes the PVCs that store `mongos` logs, if you configured them for [persistent logging](persistent-logging.md#for-mongos-pods) in a sharded cluster.

    This finalizer is off by default in the `deploy/cr.yaml` configuration file, allowing you to recreate the cluster without losing data. If you need, you can [delete TLS-related objects and PVCs manually](#clean-up-resources). 

The steps are the following:
{.power-number}

1. List the Custom Resources. Replace the `<namespace>` placeholder with your value

    ```bash
    kubectl get psmdb -n <namespace>
    ```

2. Delete the Custom Resource with the name of your cluster

    ```bash
    kubectl delete psmdb <cluster_name> -n <namespace>
    ```

    It may take a while to stop and delete the cluster. 

    ??? example "Sample output"

        ```{.text .no-copy}
        perconaservermongodb.psmdb.percona.com "my-cluster-name" deleted
        ```

3. Check that the cluster is deleted by listing the Custom Resources again:

    ```bash
    kubectl get psmdb -n <namespace>
    ```

    ??? example "Sample output"

        ```{.text .no-copy}
        No resources found in <namespace> namespace.
        ```

## Delete the Operator

Choose the instructions relevant to the way you installed the Operator.

### Use kubectl

To uninstall the Operator, delete the [Deployments  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) related to it.
{.power-number}

1. List the deployments. Replace the `<namespace>` placeholder with your namespace.

    ```bash
    kubectl get deploy -n <namespace>
    ```

2. Delete the `percona-*` deployment

    ```bash
    kubectl delete deploy percona-server-mongodb-operator -n <namespace>
    ```

3. Check that the Operator is deleted by listing the Pods. As a result you should have no Pods related to it.

    ```bash
    kubectl get pods -n <namespace>
    ```
    
    ??? example "Sample output"

        ```{.text .no-copy}
        No resources found in <namespace> namespace.
        ```

4. If you are not just deleting the Operator and MongoDB cluster from a specific namespace, but want to clean up your entire Kubernetes environment, you can also delete the [CustomResourceDefinitions (CRDs)  :octicons-link-external-16:](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/#customresourcedefinitions).

    <i warning>:material-alert: Warning:</i> CRDs in Kubernetes are non-namespaced but are available to the whole environment. This means that you shouldn’t delete CRDs if you still have the Operator and database cluster in some namespace.

    Get the list of CRDs. 

    ```bash
    kubectl get crd
    ```

5. Delete the `percona*.psmdb.percona.com` CRDs

    ```bash
    kubectl delete crd perconaservermongodbbackups.psmdb.percona.com perconaservermongodbrestores.psmdb.percona.com perconaservermongodbs.psmdb.percona.com
    ``` 

    ??? example "Sample output"

        ```{.text .no-copy}
        customresourcedefinition.apiextensions.k8s.io "perconaservermongodbbackups.psmdb.percona.com" deleted
        customresourcedefinition.apiextensions.k8s.io "perconaservermongodbrestores.psmdb.percona.com" deleted
        customresourcedefinition.apiextensions.k8s.io "perconaservermongodbs.psmdb.percona.com" deleted
        ```

### Use Helm

To delete the Operator, do the following:
{.power-number}

1. List the Helm charts:

    ```bash
    helm list -n <namespace>
    ```

    ??? example "Sample output"

        ```{.text .no-copy}
        cluster1    <namespace>         1           2023-10-31 10:18:10.763049 +0100 CET    deployed    psmdb-db-1.14.4         {{release}}
        my-op       <namespace>         1           2023-10-31 10:15:18.41444 +0100 CET     deployed    psmdb-operator-1.14.3   {{release}}
        ```

2. Delete the [release object  :octicons-link-external-16:](https://helm.sh/docs/intro/using_helm/#three-big-concepts) for Percona Server for MongoDB 

    ```bash
    helm uninstall cluster1 --namespace <namespace>
    ```

3. Delete the [release object  :octicons-link-external-16:](https://helm.sh/docs/intro/using_helm/#three-big-concepts) for the Operator 

    ```bash
    helm uninstall my-op --namespace <namespace>
    ```

    This command deletes only the Operator deployment. The CRDs remain in the Kubernetes environment, allowing other clusters in other namespaces to run.

4. Delete Custom Resource Definitions:

    !!! warning

        Although you install the CRD Helm chart (`psmdb-operator-crds`) in a specific namespace, the CRDs themselves are cluster-scoped resources and apply to *all* namespaces in your Kubernetes environment. If you uninstall or delete this CRD chart, it will remove the CRDs from the Kubernetes environment. This will irreversibly delete *all* Percona Server for MongoDB clusters managed by these CRDs across *all* namespaces where you deployed them.

        If you run other Percona Server for MongoDB clusters in other namespaces, skip this step.

    ```bash
    helm uninstall psmdb-operator-crds --namespace <namespace>
    ```

### Use Rancher Apps

If you installed the Operator from [Rancher Apps](rancher.md), delete the apps in the Rancher UI. Delete the database cluster app first: the Operator must be running to remove the cluster resources.
{.power-number}

1. Go to **Apps > Installed Apps**, select the database cluster app, by default `psmdb-db`, select **Delete** and confirm. The log tab shows `uninstalled release psmdb-db`.
2. Wait until the database Custom Resource is deleted, for example with `kubectl wait --for=delete psmdb/<cluster-name> -n <namespace> --timeout=10m`. Replace the placeholders with your cluster name and namespace. If the wait times out, investigate the deletion while keeping the Operator running. Only after the Custom Resource is gone, delete the Operator app, by default `psmdb-operator`, the same way.

These resources stay in the cluster after you delete the apps:

* **PersistentVolumeClaims with the database data.** If you install a cluster with the same name in the same namespace again, it reuses these volumes and their data. To delete them, see [Clean up resources](#clean-up-resources).
* **The CRDs app**, `psmdb-operator-crds`, and the CRDs. Delete this app last, the same way. The CRDs stay in the cluster after you delete the app, because the chart sets `preserveCrds: true` by default. To delete the CRDs, see [Use kubectl](#use-kubectl). Deleting the CRDs deletes all Percona Server for MongoDB clusters in all namespaces, so delete them only if no cluster runs in any namespace.
* **The namespace.**

## Clean up resources
 
By default, TLS-related objects and data volumes remain in Kubernetes environment after you delete the cluster to allow you to recreate it without losing the data. 

You can automate resource cleanup by turning on `percona.com/delete-psmdb-pvc` [finalizer](operator.md#metadata). Note that in this case user Secrets will also be deleted.

You can also delete TLS-related objects and PVCs manually.

To manually clean up resources, do the following:
{.power-number}

1. Delete Persistent Volume Claims.

    1. List PVCs. Replace the `<namespace>` placeholder with your namespace:

        ```bash
        kubectl get pvc -n <namespace>
        ```    

        ??? example "Sample output"    

            ```{.text .no-copy}
            NAME                                STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
            mongod-data-my-cluster-name-cfg-0   Bound    pvc-245641fe-b172-439b-8c9c-cba5ea4ccd80   3Gi        RWO            standard-rwo   10m
            mongod-data-my-cluster-name-cfg-1   Bound    pvc-4ff7c3c4-b91c-4938-a52e-591fd559f4a4   3Gi        RWO            standard-rwo   9m19s
            mongod-data-my-cluster-name-cfg-2   Bound    pvc-acbff4a3-784a-48e7-ad4b-8b00239982d3   3Gi        RWO            standard-rwo   8m36s
            mongod-data-my-cluster-name-rs0-0   Bound    pvc-0a56e9ab-e22b-47ce-95de-a55f2676456a   3Gi        RWO            standard-rwo   10m
            mongod-data-my-cluster-name-rs0-1   Bound    pvc-cd075679-a7f5-4182-a8ce-341db1fb12d3   3Gi        RWO            standard-rwo   9m19s
            mongod-data-my-cluster-name-rs0-2   Bound    pvc-9ff0d41d-c739-494d-a45c-576f3a1fb590   3Gi        RWO            standard-rwo   8m26s
            ```

    2. Delete PVCs related to your cluster. The following command deletes PVCs for the `my-cluster-name` cluster:

        ```bash
        kubectl delete pvc mongod-data-my-cluster-name-cfg-0 mongod-data-my-cluster-name-cfg-1 mongod-data-my-cluster-name-cfg-2 mongod-data-my-cluster-name-rs0-0 mongod-data-my-cluster-name-rs0-1 mongod-data-my-cluster-name-rs0-2 -n <namespace>
        ```    

        ??? example "Sample output"       

            ```{.text .no-copy}
            persistentvolumeclaim "mongod-data-my-cluster-name-cfg-0" deleted persistentvolumeclaim "mongod-data-my-cluster-name-cfg-1" deleted
            persistentvolumeclaim "mongod-data-my-cluster-name-cfg-2" deleted
            persistentvolumeclaim "mongod-data-my-cluster-name-rs0-0" deleted
            persistentvolumeclaim "mongod-data-my-cluster-name-rs0-1" deleted
            persistentvolumeclaim "mongod-data-my-cluster-name-rs0-2" deleted
            ```    

    If you configured [persistent logging for `mongos` Pods](persistent-logging.md#for-mongos-pods) in a sharded cluster, the list also includes PVCs for each `mongos` Pod  named `mongos-logs-<cluster-name>-mongos-<ordinal>`. They store `mongos` logs and remain after you delete the cluster or disable log collection. Delete them the same way.

    Note that if your Custom Resource manifest includes the `percona.com/delete-psmdb-pvc` finalizer, all Secrets will be automatically deleted when you delete the PVCs. To prevent this from happening, disable the finalizer.

2. Delete the Secrets

    1. List Secrets:

        ```bash
        kubectl get secrets -n <namespace>
        ```    

    2. Delete the Secret:
        
        ```bash
        kubectl delete secret <secret_name> -n <namespace>
        ```

## Delete the Kubernetes cluster (platform-specific)

To remove the Kubernetes cluster itself (and all workloads in it), use the platform’s tools. This step is optional and typically done after you have deleted the Operator and database as described above.

!!! warning

    Deleting the cluster removes all data and resources in it. This cannot be undone.

### Amazon EKS

You need the cluster name and AWS region. With `eksctl`:

```bash
eksctl delete cluster --region=<region> --name="<cluster name>"
```

Deletion can take several minutes.

### Google Kubernetes Engine (GKE)

Using `gcloud` (replace placeholders with your cluster name, zone, and project ID):

```bash
gcloud container clusters delete <cluster name> \
  --zone <zone> \
  --project <project ID>
```

Type `y` when prompted to confirm. Deletion can take several minutes.

### Microsoft Azure Kubernetes Service (AKS)

Using Azure CLI (replace placeholders with your resource group and cluster name):

```bash
az aks delete --name <cluster name> --resource-group <resource group> --yes --no-wait
```

The cluster is removed asynchronously; it may take several minutes.

### Minikube

To stop the local cluster:

```bash
minikube stop
```

To delete the cluster and its data:

```bash
minikube delete
```
