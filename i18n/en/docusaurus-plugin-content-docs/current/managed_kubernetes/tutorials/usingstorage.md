---
title: Storage Management
---
## Objectives

In this tutorial, you will learn how to manage persistent storage in your **Managed Kubernetes** cluster. Kubernetes uses the `StorageClass` concept to define the different types of storage available.

By the end of this guide, you will be able to:

- Understand the different `StorageClasses` offered.
- Create a `PersistentVolumeClaim` (PVC) to request storage.
- Mount this storage in your Pods.

## Available StorageClasses

Cloud Temple offers several storage classes (StorageClasses) to meet your various needs in terms of performance and use cases:

1. **`ceph-block` (default)**

   - **Access type**: Block (`ReadWriteOnce`).
   - **Replication factor**: X3 (high availability).
   - **Use case**: This is the default class, ideal for databases and applications requiring exclusive and high-performance disk access, with strong resilience.
2. **`ceph-filesystem`**

   - **Access type**: Filesystem (`ReadWriteMany`).
   - **Use case**: Useful when multiple Pods (spread across different nodes) need to read and write simultaneously on the same volume (e.g., file sharing, CMS, static assets).
3. **`topolvm-ssd`**

   - **Access type**: Local (`ReadWriteOnce`).
   - **Replication factor**: none, data remains on the worker's local disk.
   - **Use case**: This is the class to use for non-replicated storage. It offers low latency and is suitable for applications that replicate their own data (Kafka, MongoDB, PostgreSQL in cluster…) or for ephemeral data. This storage is bound to the node: if the node is deleted, the data is deleted as well.

:::warning[Sauvegarde des volumes TopoLVM]

TopoLVM does not manage snapshots. A namespace backed up by Kasten that contains a `topolvm-ssd` volume will have its entire backup fail, including Ceph volumes. These volumes can only be backed up in blueprint mode, set up upon request after a study (see [Sauvegarde et continuité](../concepts.md#backup-and-continuity)).

:::

---

## Step 1: Create a PersistentVolumeClaim (PVC)

A PVC is a storage request. Here is how to create a PVC for each storage type.

### Example 1: `ceph-block` Volume (Default)

If you do not specify a `storageClassName`, the `ceph-block` class will be used by default.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-ceph-block
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: ceph-block
```

### Example 2: Shared `ceph-filesystem` Volume

For a volume that can be mounted by multiple Pods simultaneously, use `ceph-filesystem` with the `ReadWriteMany` access mode.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-ceph-fs
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 20Gi
  storageClassName: ceph-filesystem
```

### Example 3: Non-replicated local volume with `topolvm-ssd`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-topolvm
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
  storageClassName: topolvm-ssd
```

Apply your chosen manifest with the following command:

```bash
kubectl apply -f mon-pvc.yaml
```

You can check the status of your PVC:

```bash
kubectl get pvc
```

The status will change to `Bound` once the volume is allocated.

---

## Step 2: Use the Storage in a Pod

Once the PVC is created, you can mount it in a Pod by adding it to the `volumes` and `volumeMounts` sections.

Here is an example of a Pod using the `pvc-ceph-block` PVC created previously:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-storage-demo
spec:
  containers:
  - name: nginx
    image: nginx
    volumeMounts:
    - mountPath: "/usr/share/nginx/html/data"
      name: my-storage
  volumes:
  - name: my-storage
    persistentVolumeClaim:
      claimName: pvc-ceph-block
```

Apply the manifest:

```bash
kubectl apply -f pod.yaml
```

Verify that the Pod is running:

```bash
kubectl get pods
```

---

## Cleanup

To free up storage resources, delete the Pod first, then the PVC:

```bash
kubectl delete pod app-storage-demo
kubectl delete pvc pvc-ceph-block
```

> **Warning**: Deleting the PVC will by default delete the underlying volume and the data it contains (according to the `ReclaimPolicy` of the StorageClass, which is generally `Delete`).
