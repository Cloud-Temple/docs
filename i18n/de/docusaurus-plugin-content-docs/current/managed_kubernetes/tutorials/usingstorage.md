---
title: Speicherverwaltung
---
## Ziele

In diesem Tutorial erfahren Sie, wie Sie den persistenten Speicher in Ihrem Cluster **Managed Kubernetes** verwalten. Kubernetes verwendet das Konzept von `StorageClass`, um die verschiedenen verfügbaren Speichertypen zu definieren.

Am Ende dieses Guides sind Sie in der Lage:

- Die verschiedenen angebotenen `StorageClasses` zu verstehen.
- Einen `PersistentVolumeClaim` (PVC) zu erstellen, um Speicher anzufordern.
- Diesen Speicher in Ihren Pods zu mounten.

## Verfügbare StorageClasses

Cloud Temple bietet mehrere Speicherklassen (StorageClasses) an, um Ihre verschiedenen Anforderungen in Bezug auf Leistung und Anwendungsfälle zu erfüllen:

1. **`ceph-block` (Standard)**

   - **Zugriffstyp** : Block (`ReadWriteOnce`).
   - **Replikationsfaktor** : X3 (hohe Verfügbarkeit).
   - **Anwendungsfall** : Dies ist die Standardklasse, ideal für Datenbanken und Anwendungen, die einen exklusiven und leistungsstarken Disk-Zugriff mit hoher Resilienz benötigen.
2. **`ceph-filesystem`**

   - **Zugriffstyp** : Dateisystem (`ReadWriteMany`).
   - **Anwendungsfall** : Nützlich, wenn mehrere Pods (auf verschiedenen Knoten verteilt) gleichzeitig auf denselben Volume lesen und schreiben müssen (z. B. Dateifreigabe, CMS, statische Assets).
3. **`topolvm-ssd`**

   - **Zugriffstyp** : Lokal (`ReadWriteOnce`).
   - **Replikationsfaktor** : keiner, die Daten verbleiben auf der lokalen Festplatte des Workers.
   - **Anwendungsfall** : Dies ist die Klasse für nicht replizierten Speicher. Sie bietet eine geringe Latenz und eignet sich für Anwendungen, die ihre Daten selbst replizieren (Kafka, MongoDB, PostgreSQL im Cluster…) oder für ephemere Daten. Dieser Speicher ist an den Knoten gebunden: Wenn der Knoten gelöscht wird, werden auch die Daten gelöscht.

:::warning[Sicherung der TopoLVM-Volumes]

TopoLVM unterstützt keine Snapshots. Ein Namespace, der von Kasten gesichert wird und ein `topolvm-ssd`-Volume enthält, schlägt bei der Sicherung vollständig fehl, einschließlich der Ceph-Volumes. Diese Volumes können nur im Blueprint-Modus gesichert werden, der auf Anfrage und nach Prüfung eingerichtet wird (siehe [Sicherung und Kontinuität](../concepts.md#sicherung-und-kontinuität)).

:::

---

## Schritt 1: Einen PersistentVolumeClaim (PVC) erstellen

Ein PVC ist eine Speicheranforderung. So erstellen Sie einen PVC für jeden Speichertyp.

### Beispiel 1: Volume `ceph-block` (Standard)

Wenn Sie keine `storageClassName` angeben, wird die Klasse `ceph-block` standardmäßig verwendet.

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

### Beispiel 2: Geteiltes Volume `ceph-filesystem`

Für ein Volume, das gleichzeitig von mehreren Pods gemountet werden kann, verwenden Sie `ceph-filesystem` mit dem Zugriffsmodus `ReadWriteMany`.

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

### Beispiel 3: Lokales, nicht repliziertes Volume mit `topolvm-ssd`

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

Wenden Sie das gewünschte Manifest mit dem folgenden Befehl an:

```bash
kubectl apply -f mon-pvc.yaml
```

Sie können den Status Ihres PVC überprüfen:

```bash
kubectl get pvc
```

Der Status wechselt zu `Bound`, sobald das Volume zugewiesen wurde.

---

## Schritt 2: Den Speicher in einem Pod verwenden

Sobald der PVC erstellt wurde, können Sie ihn in einem Pod mounten, indem Sie ihn in den Abschnitten `volumes` und `volumeMounts` hinzufügen.

Hier ist ein Beispiel für einen Pod, der den zuvor erstellten PVC `pvc-ceph-block` verwendet:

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

Wenden Sie das Manifest an:

```bash
kubectl apply -f pod.yaml
```

Prüfen Sie, ob der Pod läuft:

```bash
kubectl get pods
```

---

## Aufräumen

Um die Speicherressourcen freizugeben, löschen Sie zuerst den Pod, dann den PVC:

```bash
kubectl delete pod app-storage-demo
kubectl delete pvc pvc-ceph-block
```

> **Achtung** : Die Löschung des PVC führt standardmäßig zur Löschung des zugrunde liegenden Volumes und der darin enthaltenen Daten (je nach `ReclaimPolicy` der StorageClass, die in der Regel `Delete` ist).
