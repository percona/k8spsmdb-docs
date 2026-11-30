# Upgrade PCSM from 0.9.0 to {{clustersync}}

Percona Operator for MongoDB 1.24.0 uses Percona ClusterSync for MongoDB (PCSM) {{clustersync}}. If you created a ClusterSync with an earlier Operator version, it runs PCSM 0.9.0. Upgrade it to use [high availability](clustersync.md#high-availability) and the other improvements of PCSM 1.x.

You do this upgrade once. PCSM 1.0.0 changed the format of the replication state that PCSM stores on the target cluster, and PCSM 1.x must not reuse the state that PCSM 0.9.0 created. To upgrade, stop PCSM, delete the stored state with the `pcsm reset` command, and start PCSM with a new version. PCSM then starts a new sync with a full initial clone. Later PCSM upgrades keep the replication state and don't need a reset. See [Upgrade Percona ClusterSync for MongoDB in the PCSM documentation :octicons-link-external-16:](https://docs.percona.com/percona-clustersync-for-mongodb/upgrade.html).

The Operator doesn't run `pcsm reset` for you, so you run it yourself from a temporary Pod with the new PCSM image.

!!! tip "Migrations close to cutover"

    If the ClusterSync is a migration that is close to cutover, consider finishing it with PCSM 0.9.0 instead: [finalize the replication](clustersync-setup.md#finalize-the-replication) and delete the ClusterSync. A new migration that you start with the Operator 1.24.0 uses PCSM 1.1.0 from the beginning.

    When you create the new ClusterSync on the same target, the PCSM Pod can restart for up to a minute with the `live pre-0.10.0 PCSM instance detected` message before it starts the sync. To avoid this, run steps 2 to 4 of this procedure before you create the new ClusterSync.

## Before you start

* The Operator and the CRDs are upgraded to version 1.24.0. See [Upgrade the Operator and CRD](update-operator.md).
* You planned for a new initial clone. Replication stops from the moment you stop PCSM until the new clone finishes, and the new clone takes about as long as the first one. The initial clone [can't resume](clustersync.md#limitations) if it's interrupted.
* You know that the new sync replaces the data on the target. PCSM drops and recreates the target collections that it replicates. Save any data on the target that you need to keep.
* You exported the names of your ClusterSync, its target cluster and their namespace:

    ```bash
    export NAMESPACE=<namespace>
    export CLUSTERSYNC_NAME=<clustersync-name>
    export TARGET_CLUSTER=$(kubectl get psmdb-clustersync $CLUSTERSYNC_NAME -n $NAMESPACE -o jsonpath='{.spec.clusterName}')
    ```

* You know whether PCSM connects to the target cluster with TLS. It does if the target cluster has TLS enabled and `crVersion` is 1.24.0 or later. To check, look for `tls=true` in the connection string:

    ```bash
    kubectl get secret ${CLUSTERSYNC_NAME}-pcsm-secret -n $NAMESPACE -o jsonpath='{.data.target-uri}' | base64 --decode | grep -o 'tls=true'
    ```

    No output means that PCSM connects without TLS. Then use the **TLS off** tabs in the steps.

* You saved the ClusterSync configuration, so you can restore it if something goes wrong:

    ```bash
    kubectl get psmdb-clustersync $CLUSTERSYNC_NAME -n $NAMESPACE -o yaml > clustersync-backup.yaml
    ```

## Upgrade PCSM {.power-number}

Run the steps one after another, without other changes to the ClusterSync or the target cluster in between. A change that affects the PCSM Pod makes the Operator update the PCSM Deployment and start the PCSM 0.9.0 Pod again. Examples of changes: the ClusterSync `image`, `size`, `pcsmConfig`, `resources`, `env`, labels, annotations or scheduling options, or the target cluster's `crVersion`, TLS mode or TLS certificates.

1. Stop PCSM by scaling its Deployment to zero:

    ```bash
    kubectl scale deployment ${CLUSTERSYNC_NAME}-pcsm --replicas=0 -n $NAMESPACE
    ```

    Wait until the PCSM Pod is gone:

    ```bash
    kubectl wait --for=delete pod -l app.kubernetes.io/instance=${CLUSTERSYNC_NAME},app.kubernetes.io/component=pcsm -n $NAMESPACE --timeout=120s
    ```

    The Operator keeps the Deployment at zero replicas until you change the ClusterSync image in step 5. Until then, `kubectl get psmdb-clustersync` shows the last state that PCSM reported, not the current one.

2. Create a temporary Pod with the new PCSM image. The Pod reads the target connection string from the `<clustersync-name>-pcsm-secret` Secret that the Operator created for PCSM.

    === "TLS off"

        ```bash
        kubectl apply -n $NAMESPACE -f - <<EOF
        apiVersion: v1
        kind: Pod
        metadata:
          name: pcsm-reset
        spec:
          restartPolicy: Never
          terminationGracePeriodSeconds: 0
          containers:
          - name: pcsm
            image: percona/percona-clustersync-mongodb:{{clustersync}}
            command: ["sleep", "infinity"]
            env:
            - name: PCSM_TARGET_URI
              valueFrom:
                secretKeyRef:
                  name: ${CLUSTERSYNC_NAME}-pcsm-secret
                  key: target-uri
        EOF
        ```

    === "TLS on"

        If the target cluster has TLS enabled and `crVersion` is 1.24.0 or later, the connection string refers to TLS files. The Pod mounts the same TLS Secret as the PCSM Pod. Find its name first:

        ```bash
        export TLS_SECRET=$(kubectl get deployment ${CLUSTERSYNC_NAME}-pcsm -n $NAMESPACE -o jsonpath='{.spec.template.spec.volumes[?(@.name=="ssl")].secret.secretName}')
        echo $TLS_SECRET
        ```

        The output is the Secret name, for example `my-target-cluster-ssl`. If it's empty, PCSM connects without TLS: use the **TLS off** tab.

        Then create the Pod:

        ```bash
        kubectl apply -n $NAMESPACE -f - <<EOF
        apiVersion: v1
        kind: Pod
        metadata:
          name: pcsm-reset
        spec:
          restartPolicy: Never
          terminationGracePeriodSeconds: 0
          containers:
          - name: pcsm
            image: percona/percona-clustersync-mongodb:{{clustersync}}
            command: ["sleep", "infinity"]
            env:
            - name: PCSM_TARGET_URI
              valueFrom:
                secretKeyRef:
                  name: ${CLUSTERSYNC_NAME}-pcsm-secret
                  key: target-uri
            volumeMounts:
            - name: ssl
              mountPath: /etc/mongodb-ssl
              readOnly: true
          volumes:
          - name: ssl
            secret:
              secretName: ${TLS_SECRET}
        EOF
        ```

    Wait until the Pod is ready:

    ```bash
    kubectl wait --for=condition=Ready pod/pcsm-reset -n $NAMESPACE --timeout=120s
    ```

3. Delete the stored PCSM state on the target cluster:

    === "TLS off"

        ```bash
        kubectl exec pcsm-reset -n $NAMESPACE -- pcsm reset
        ```

    === "TLS on"

        ```bash
        kubectl exec pcsm-reset -n $NAMESPACE -- bash -c \
          'cat /etc/mongodb-ssl/tls.key /etc/mongodb-ssl/tls.crt > /tmp/tls.pem && pcsm reset'
        ```

    ??? example "Expected output"

        The output ends with a log line that contains `OK: reset all`.

4. Delete the temporary Pod:

    ```bash
    kubectl delete pod pcsm-reset -n $NAMESPACE
    ```

5. Set the new PCSM image in the ClusterSync:

    ```bash
    kubectl patch psmdb-clustersync $CLUSTERSYNC_NAME -n $NAMESPACE --type=merge \
      -p '{"spec":{"image":"percona/percona-clustersync-mongodb:{{clustersync}}"}}'
    ```

    The Operator updates the PCSM Deployment with the new image and scales it back to `spec.size`, which is `1` for a ClusterSync that ran PCSM 0.9.0.

    If the ClusterSync already has this image, the patch reports `(no change)` and the Deployment stays at zero replicas. Scale it back yourself:

    ```bash
    kubectl scale deployment ${CLUSTERSYNC_NAME}-pcsm --replicas=1 -n $NAMESPACE
    ```

6. Start the new sync. Run `pcsm start` in the PCSM Pod with the same namespace filters as in the ClusterSync. To see them, run:

    ```bash
    kubectl get psmdb-clustersync $CLUSTERSYNC_NAME -n $NAMESPACE -o jsonpath='{.spec.excludeNamespaces}{"\n"}'
    ```

    Wait until the PCSM Pod is ready, then start the sync. Replace `<db1.*>,<db2.collection>` with your filters, separated by commas:

    ```bash
    kubectl wait --for=condition=Ready pod -l app.kubernetes.io/instance=${CLUSTERSYNC_NAME},app.kubernetes.io/component=pcsm -n $NAMESPACE --timeout=300s
    kubectl exec deploy/${CLUSTERSYNC_NAME}-pcsm -n $NAMESPACE -- pcsm start --exclude-namespaces "<db1.*>,<db2.collection>"
    ```

    If the ClusterSync has no filters, run `pcsm start` without options. Without the `--exclude-namespaces` option, PCSM replicates all namespaces, including the ones that the ClusterSync excludes.

    ??? note "Alternative: recreate the ClusterSync instead of steps 5 and 6"

        After step 4, you can delete the ClusterSync and create it again with the new image. The Operator then starts the new sync itself, with the namespace filters from the ClusterSync. This also works if the ClusterSync already has the new image.

        1. Delete the ClusterSync:

            ```bash
            kubectl delete psmdb-clustersync $CLUSTERSYNC_NAME -n $NAMESPACE
            ```

        2. Edit `clustersync-backup.yaml`: remove the `status` section, remove `resourceVersion`, `uid` and `creationTimestamp` from `metadata`, and set `spec.image` to `percona/percona-clustersync-mongodb:{{clustersync}}`.

        3. Create the ClusterSync:

            ```bash
            kubectl apply -f clustersync-backup.yaml -n $NAMESPACE
            ```

## Verify the upgrade

Check the ClusterSync status:

```bash
kubectl get psmdb-clustersync $CLUSTERSYNC_NAME -n $NAMESPACE
```

`STATE` is `running`, and the PCSM Pod runs the new image:

```bash
kubectl get pods -l app.kubernetes.io/instance=${CLUSTERSYNC_NAME},app.kubernetes.io/component=pcsm -n $NAMESPACE -o jsonpath='{.items[*].spec.containers[0].image}'
```

`STATE` is `running` from the start of the initial clone, so it doesn't show that the clone has finished. To check that, run:

```bash
kubectl get psmdb-clustersync $CLUSTERSYNC_NAME -n $NAMESPACE -o jsonpath='{.status.initialSync.completed}'
```

The output is `true` after the clone. PCSM first runs the initial clone, then replicates changes. To follow the progress, run `pcsm status` in the PCSM Pod, as described in [Inspect PCSM from inside the Pod](clustersync-setup.md#inspect-pcsm-from-inside-the-pod).

## Troubleshooting

### `STATE` stays `idle` after the upgrade

**Symptom:** the PCSM Pod with the new image is ready, but `STATE` stays `idle`.

**Cause:** the new sync hasn't started. After the reset, PCSM waits for a `start` command, and the Operator doesn't send it for a ClusterSync that already started a sync once.

**Fix:** run step 6.

### The temporary Pod doesn't start

**Symptom:** `kubectl wait` in step 2 times out, and the Pod has the status `CreateContainerConfigError`. `kubectl describe pod pcsm-reset -n $NAMESPACE` shows `Error: secret "<name>-pcsm-secret" not found`. If `CLUSTERSYNC_NAME` is empty, `kubectl apply` fails with `Invalid value: "-pcsm-secret"`.

**Cause:** the Secret name in the Pod is wrong, usually because `CLUSTERSYNC_NAME` is empty or wrong.

**Fix:**

1. Check the Secret name: `kubectl get secret -n $NAMESPACE | grep pcsm-secret`.
2. Set `CLUSTERSYNC_NAME`, delete the Pod and repeat steps 2 to 4.

If the Pod runs but `pcsm reset` stops with `required flag --target not set`, the Pod has no `PCSM_TARGET_URI` environment variable. Delete the Pod and create it again from step 2.

### The reset fails with `open /tmp/tls.pem: no such file or directory`

**Symptom:** `pcsm reset` stops with `connect: open /tmp/tls.pem: no such file or directory`.

**Cause:** PCSM connects to the target cluster with TLS, but you ran the **TLS off** command.

**Fix:** run step 3 with the **TLS on** command. If the Pod has no `/etc/mongodb-ssl` mount, delete it and create it again with the **TLS on** manifest in step 2.

### The PCSM 0.9.0 Pod starts again before the reset

**Symptom:** after step 1, a PCSM Pod with the 0.9.0 image appears again.

**Cause:** a change to the ClusterSync or the target cluster changed the PCSM Pod, for example `pcsmConfig`, `resources`, or the target cluster's `crVersion` or TLS certificates, and the Operator updated the PCSM Deployment.

**Fix:** delete the temporary Pod if it exists, and repeat the procedure from step 1.

### The PCSM Pod restarts with `live pre-0.10.0 PCSM instance detected`

**Symptom:** after the ClusterSync image changes to {{clustersync}}, the PCSM Pod restarts, and its log shows `live pre-0.10.0 PCSM instance detected on target cluster; stop it and run 'pcsm reset' before upgrading`.

**Cause:** the image was changed without steps 1 to 4. The state of PCSM 0.9.0 is still on the target cluster. After about 35 seconds, PCSM {{clustersync}} starts with this state, which isn't supported.

**Fix:** follow the procedure from step 1. In step 5, the image is already set, so scale the Deployment back with `kubectl scale`, as described in that step.

For other PCSM problems, see [Troubleshooting](clustersync-setup.md#troubleshooting) in the PCSM tutorial.

## Next steps

After the new sync is `running`, you can run PCSM with [high availability](clustersync.md#high-availability) by setting `spec.size` to `2` or more.

[Configure high availability](clustersync.md#high-availability){.md-button}
