---
title: Gestione dello storage
---
## Obiettivi

In questo tutorial, scoprirete come gestire lo storage persistente nel vostro cluster **Managed Kubernetes**. Kubernetes utilizza il concetto di `StorageClass` per definire i diversi tipi di storage disponibili.

Al termine di questa guida, sarete in grado di:

- Comprendere le diverse `StorageClasses` proposte.
- Creare un `PersistentVolumeClaim` (PVC) per richiedere dello storage.
- Montare questo storage nei vostri Pod.

## Le StorageClasses disponibili

Cloud Temple propone diverse classi di storage (StorageClasses) per rispondere ai vostri diversi bisogni in termini di prestazioni e casi d'uso:

1. **`ceph-block` (predefinita)**

   - **Tipo di accesso** : Blocco (`ReadWriteOnce`).
   - **Fattore di replicazione** : X3 (alta disponibilità).
   - **Caso d'uso** : È la classe predefinita, ideale per i database e le applicazioni che richiedono un accesso esclusivo e performante al disco, con un'elevata resilienza.
2. **`ceph-filesystem`**

   - **Tipo di accesso** : File system (`ReadWriteMany`).
   - **Caso d'uso** : Utile quando più Pod (distribuiti su diversi nodi) hanno bisogno di leggere e scrivere simultaneamente sullo stesso volume (es: condivisione di file, CMS, asset statici).
3. **`topolvm-ssd`**

   - **Tipo di accesso** : Locale (`ReadWriteOnce`).
   - **Fattore di replicazione** : nessuno, i dati restano sul disco locale del worker.
   - **Caso d'uso** : È la classe da utilizzare per uno storage non replicato. Offre una bassa latenza ed è adatta alle applicazioni che replicano da sole i propri dati (Kafka, MongoDB, PostgreSQL in cluster…) o ai dati effimeri. Questo storage è legato al nodo: se il nodo viene eliminato, i dati vengono eliminati anch'essi.

:::warning[Backup dei volumi TopoLVM]

TopoLVM non gestisce gli snapshot. Un namespace backupato da Kasten che contiene un volume `topolvm-ssd` vede fallire l'intero backup, volumi Ceph compresi. Questi volumi si backupano esclusivamente in modalità blueprint, configurato su studio, su vostra richiesta (vedi [Backup e continuità](../concepts.md#backup-e-continuità)).

:::

---

## Passo 1: Creare un PersistentVolumeClaim (PVC)

Un PVC è una richiesta di storage. Ecco come creare un PVC per ogni tipo di storage.

### Esempio 1: Volume `ceph-block` (Predefinito)

Se non specificate un `storageClassName`, la classe `ceph-block` verrà utilizzata per impostazione predefinita.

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

### Esempio 2: Volume condiviso `ceph-filesystem`

Per un volume che può essere montato da più Pod contemporaneamente, utilizzate `ceph-filesystem` con la modalità di accesso `ReadWriteMany`.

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

### Esempio 3: Volume locale non replicato con `topolvm-ssd`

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

Applicate il manifest di vostra scelta con il seguente comando:

```bash
kubectl apply -f mon-pvc.yaml
```

Potete verificare lo stato del vostro PVC:

```bash
kubectl get pvc
```

Lo stato passerà a `Bound` una volta allocato il volume.

---

## Passo 2: Utilizzare lo storage in un Pod

Una volta creato il PVC, potete montarlo in un Pod aggiungendolo nella sezione `volumes` e `volumeMounts`.

Ecco un esempio di Pod che utilizza il PVC `pvc-ceph-block` creato precedentemente:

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

Applicate il manifest:

```bash
kubectl apply -f pod.yaml
```

Verificate che il Pod sia in esecuzione:

```bash
kubectl get pods
```

---

## Pulizia

Per liberare le risorse di storage, eliminate prima il Pod, poi il PVC:

```bash
kubectl delete pod app-storage-demo
kubectl delete pvc pvc-ceph-block
```

> **Attenzione** : L'eliminazione del PVC comporta di default l'eliminazione del volume sottostante e dei dati in esso contenuti (secondo la `ReclaimPolicy` della StorageClass, che è generalmente `Delete`).
