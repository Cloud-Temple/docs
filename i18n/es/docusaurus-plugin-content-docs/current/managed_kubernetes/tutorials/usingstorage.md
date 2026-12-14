---
title: Gestión del almacenamiento
---
## Objetivos

En este tutorial, descubrirá cómo gestionar el almacenamiento persistente en su clúster **Managed Kubernetes**. Kubernetes utiliza el concepto de `StorageClass` para definir los diferentes tipos de almacenamiento disponibles.

Al final de esta guía, será capaz de:

- Comprender las diferentes `StorageClasses` propuestas.
- Crear un `PersistentVolumeClaim` (PVC) para solicitar almacenamiento.
- Montar este almacenamiento en sus Pods.

## Las StorageClasses disponibles

Cloud Temple ofrece varias clases de almacenamiento (StorageClasses) para satisfacer sus diferentes necesidades en términos de rendimiento y casos de uso:

1. **`ceph-block` (por defecto)**

   - **Tipo de acceso** : Bloque (`ReadWriteOnce`).
   - **Factor de replicación** : X3 (alta disponibilidad).
   - **Caso de uso** : Es la clase por defecto, ideal para bases de datos y aplicaciones que requieren un acceso exclusivo y de alto rendimiento al disco, con una fuerte resiliencia.
2. **`ceph-filesystem`**

   - **Tipo de acceso** : Sistema de archivos (`ReadWriteMany`).
   - **Caso de uso** : Útil cuando varios Pods (distribuidos en diferentes nodos) necesitan leer y escribir simultáneamente en el mismo volumen (ej: compartición de archivos, CMS, assets estáticos).
3. **`topolvm-ssd`**

   - **Tipo de acceso** : Local (`ReadWriteOnce`).
   - **Factor de replicación** : ninguno, los datos permanecen en el disco local del worker.
   - **Caso de uso** : Es la clase a utilizar para un almacenamiento no replicado. Ofrece una baja latencia y es adecuada para aplicaciones que replican ellas mismas sus datos (Kafka, MongoDB, PostgreSQL en clúster…) o para datos efímeros. Este almacenamiento está vinculado al nodo: si el nodo se elimina, los datos también se eliminan.

:::warning[Copia de seguridad de los volúmenes TopoLVM]

TopoLVM no gestiona los snapshots. Un namespace respaldado por Kasten que contiene un volumen `topolvm-ssd` verá fallar toda su copia de seguridad, incluidos los volúmenes Ceph. Estos volúmenes solo se respaldan en modo blueprint, configurado bajo estudio, a su solicitud (ver [Copia de seguridad y continuidad](../concepts.md#copia-de-seguridad-y-continuidad)).

:::

---

## Paso 1 : Crear un PersistentVolumeClaim (PVC)

Un PVC es una solicitud de almacenamiento. A continuación se muestra cómo crear un PVC para cada tipo de almacenamiento.

### Ejemplo 1 : Volumen `ceph-block` (Por defecto)

Si no especifica un `storageClassName`, la clase `ceph-block` se utilizará por defecto.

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

### Ejemplo 2 : Volumen compartido `ceph-filesystem`

Para un volumen que puede ser montado por varios Pods simultáneamente, utilice `ceph-filesystem` con el modo de acceso `ReadWriteMany`.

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

### Ejemplo 3 : Volumen local no replicado con `topolvm-ssd`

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

Aplique el manifiesto de su elección con el siguiente comando :

```bash
kubectl apply -f mon-pvc.yaml
```

Puede verificar el estado de su PVC :

```bash
kubectl get pvc
```

El estado pasará a `Bound` una vez que el volumen haya sido asignado.

---

## Paso 2 : Utilizar el almacenamiento en un Pod

Una vez creado el PVC, puede montarlo en un Pod añadiéndolo en la sección `volumes` y `volumeMounts`.

A continuación se muestra un ejemplo de Pod que utiliza el PVC `pvc-ceph-block` creado anteriormente :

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

Aplique el manifiesto :

```bash
kubectl apply -f pod.yaml
```

Verifique que el Pod está en ejecución :

```bash
kubectl get pods
```

---

## Limpieza

Para liberar los recursos de almacenamiento, elimine primero el Pod y luego el PVC :

```bash
kubectl delete pod app-storage-demo
kubectl delete pvc pvc-ceph-block
```

> **Atención** : La eliminación del PVC provoca por defecto la eliminación del volumen subyacente y de los datos que contiene (según la `ReclaimPolicy` de la StorageClass, que generalmente es `Delete`).
