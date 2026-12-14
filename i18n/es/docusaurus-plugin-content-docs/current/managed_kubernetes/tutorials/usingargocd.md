---
title: Usar ArgoCD para tus despliegues GitOps
---

import argocdguestbook from '@site/docs/managed_kubernetes/tutorials/images/argocdguestbook.png'

## Objetivos

Este tutorial te explica cómo utilizar **ArgoCD**, la herramienta de despliegue continuo GitOps integrada en tu clúster **Managed Kubernetes**. Al finalizar esta guía, sabrás:

- Qué es el enfoque GitOps.
- Cómo acceder a la interfaz de ArgoCD.
- Cómo desplegar una aplicación utilizando ArgoCD para sincronizar un repositorio Git.

## El principio de GitOps con ArgoCD

El **GitOps** es una práctica que consiste en utilizar un repositorio Git como única fuente de verdad para declarar el estado deseado de tu infraestructura y de tus aplicaciones.

**ArgoCD** es la herramienta que implementa este principio. Supervisa de forma permanente un repositorio Git y compara el estado definido en él (mediante manifiestos de Kubernetes) con el estado real de tu clúster. Si detecta una diferencia, aplica automáticamente los cambios para que el clúster coincida con lo declarado en Git.

Las ventajas son numerosas:

- **Despliegues fiables y reproducibles.**
- **Trazabilidad completa** de todos los cambios a través del historial de Git.
- **Recuperación rápida** tras un incidente volviendo a un commit anterior.
- **Seguridad mejorada** limitando los accesos directos al clúster.

## Acceder a la interfaz de ArgoCD

La interfaz web de ArgoCD se expone en una URL interna de tu clúster. Para acceder a ella, debes estar conectado a la red interna del clúster (por ejemplo, a través de un bastión o un VPN).

La URL a utilizar es la siguiente, reemplazando `<votre-identifiant-de-cluster>` :

`http://argocd.internal.<votre-identifiant-de-cluster>.mk.ms-cloud-temple.com`

Puedes obtener la dirección IP interna del Ingress de ArgoCD con el siguiente comando :

```bash
kubectl get ingress argocd-server -n argocd
```

:::info

La contraseña para la cuenta `admin` te es proporcionada por los equipos de Cloud Temple durante la entrega de tu clúster.

:::


## Desplegar una aplicación con ArgoCD

Ahora vamos a desplegar una aplicación de prueba utilizando el enfoque GitOps.

### 1. El repositorio Git

ArgoCD necesita un repositorio Git que contenga los manifiestos de Kubernetes de la aplicación a desplegar. Para este tutorial, utilizaremos el repositorio de ejemplos de ArgoCD : `https://github.com/argoproj/argocd-example-apps`. Desplegaremos la aplicación `guestbook` que se encuentra en este repositorio.

### 2. Preparar el Namespace de destino

Para que la aplicación pueda desplegarse en un namespace gestionado por Capsule, primero debemos crear este namespace y aplicarles la etiqueta de tenant apropiada.

Ejecuta los siguientes comandos :

```bash
# Crée le namespace
kubectl create namespace guestbook

# Applique le label pour l'associer au tenant "default" de Capsule (si besoin, car le namespace a sûrement déjà été associé avec votre tenant lors de sa création)
kubectl label namespace guestbook capsule.clastix.io/tenant=default
```

### 3. Crear la aplicación en ArgoCD

Ahora que el namespace está listo, podemos declarar la aplicación a ArgoCD.

1. Crea un archivo llamado `app-guestbook.yaml` con el siguiente contenido :

    ```yaml
    apiVersion: argoproj.io/v1alpha1
    kind: Application
    metadata:
      name: guestbook
      namespace: argocd
    spec:
      project: default
      source:
        repoURL: https://github.com/argoproj/argocd-example-apps.git
        targetRevision: HEAD
        path: guestbook
      destination:
        server: https://kubernetes.default.svc
        namespace: guestbook
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
    ```

    Este manifiesto le pide a ArgoCD que :
    - Cree una aplicación llamada `guestbook`.
    - Supervise el repositorio `argocd-example-apps`.
    - Se centre en la carpeta `guestbook` de este repositorio.
    - Despliegue los manifiestos encontrados en el namespace `guestbook` del clúster local.
    - Mantenga la sincronización de forma automática (`automated`).

2. Tienes dos opciones para crear la aplicación en ArgoCD :

    **Opción A : A través de `kubectl` (Enfoque GitOps)**

    Aplica este manifiesto directamente a tu clúster. Este es el método recomendado ya que sigue el principio GitOps de gestión declarativa.

    ```bash
    kubectl apply -f app-guestbook.yaml
    ```

    **Opción B : A través de la interfaz web de ArgoCD**

    También puedes crear la aplicación directamente desde la interfaz gráfica :
    - En la UI de ArgoCD, haz clic en **"+ NEW APP"**.
    - En la parte superior derecha de la pantalla de creación, haz clic en **"EDIT AS YAML"**.
    - Pega el contenido de tu archivo `app-guestbook.yaml` en el editor.
    - Haz clic en **"CREATE"**.

### 4. Verificar la sincronización

En cuanto aplicas el manifiesto, ArgoCD detecta este nuevo recurso `Application` y comienza su trabajo.

1. **A través de la interfaz web :**
    - Conéctate a la interfaz de ArgoCD.
    - Deberías ver una nueva tarjeta para la aplicación `guestbook`.
    - Tras unos instantes, su estado debería cambiar a `Healthy` y `Synced`.
    - Haciendo clic en la tarjeta, puedes visualizar todos los recursos de Kubernetes (Deployment, Service, etc.) que han sido creados.

<img src={argocdguestbook} />

1. **A través de la línea de comandos :**
    - Verifica que el namespace `guestbook` ha sido creado :

      ```bash
      kubectl get ns guestbook
      ```

    - Verifica que los recursos de la aplicación están correctamente desplegados en este namespace :

      ```bash
      kubectl get all -n guestbook
      NAME                                READY   STATUS    RESTARTS   AGE
      pod/guestbook-ui-85db984648-br6r2   1/1     Running   0          19m

      NAME                   TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
      service/guestbook-ui   ClusterIP   10.111.160.90   <none>        80/TCP    19m

      NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
      deployment.apps/guestbook-ui   1/1     1            1           19m

      NAME                                      DESIRED   CURRENT   READY   AGE
      replicaset.apps/guestbook-ui-85db984648   1         1         1       19m
      ```

### 5. El ciclo GitOps

Ahora, si modificas un manifiesto en el repositorio Git, ArgoCD detectará el cambio y actualizará automáticamente la aplicación en el clúster. ¡Esa es la magia del GitOps!

## Limpieza

Para eliminar la aplicación y todos los recursos asociados, simplemente puedes eliminar el recurso `Application` de ArgoCD.

1. **A través de la interfaz web :**
    - En la UI de ArgoCD, encuentra la aplicación `guestbook`.
    - Haz clic en los tres puntos (...) para abrir el menú y selecciona **"Delete"**.
    - Marca la opción **"Foreground"** para asegurarte de que todos los recursos gestionados (pods, services, etc.) también sean eliminados en cascada.
2. **A través de `kubectl` :**
    - Elimina el archivo `app-guestbook.yaml` que has creado :

      ```bash
      kubectl delete -f app-guestbook.yaml
      ```

ArgoCD ahora eliminará todos los componentes de la aplicación `guestbook`. Una vez finalizada la sincronización de eliminación, el namespace `guestbook` estará vacío. Entonces puedes eliminarlo con el siguiente comando :

```bash
kubectl delete namespace guestbook
```

:::info[Para ir más allá : la gestión de secrets]

Este tutorial utiliza un repositorio público sin datos sensibles. Para tus aplicaciones en producción, es crucial no almacenar nunca secrets (contraseñas, claves de API) en texto plano en tu repositorio Git. Soluciones como **Sealed Secrets** o **External Secrets Operator** se integran con ArgoCD para gestionar tus secrets de forma segura.

:::


## Conclusión

Has desplegado tu primera aplicación con ArgoCD siguiendo los principios de GitOps. Este enfoque potente te permite gestionar tus despliegues de manera declarativa, fiable y segura. Te animamos a adoptarlo para la totalidad de tus aplicaciones en Managed Kubernetes.
