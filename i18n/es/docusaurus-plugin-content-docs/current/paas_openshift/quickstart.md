---
title: Guía de inicio de OpenShift
---
import oshiftMenu_001 from '@site/docs/console/images/console_navigation.jpg'
import oshiftSubMenu_001 from '@site/docs/paas_openshift/images/oshift_sub_menu_001.png'
import oshiftClusterDetail_001 from '@site/docs/paas_openshift/images/oshift_cluster_detail_001.png'
import oshiftMenu_002 from '@site/docs/paas_openshift/images/oshift_menu_002.png'
import oshiftMenu_003 from '@site/docs/paas_openshift/images/oshift_menu_003.png'
import oshiftOrder_001 from '@site/docs/paas_openshift/images/oshift_order_001.png'

# Guía de inicio de OpenShift

Esta página le guía a través de los pasos iniciales para utilizar el producto **OpenShift** desde la consola Cloud Temple. Siga estas instrucciones para descubrir los menús y funcionalidades disponibles.

---

## Prerrequisitos

Antes de comenzar, asegúrese de lo siguiente:

1. **Suscripción activada**: Su organización debe haber suscrito el producto OpenShift.
2. **Permisos de usuario**: Su cuenta de usuario debe contar con los derechos necesarios para acceder y gestionar los recursos de OpenShift.

---

## Primer acceso y pedido

Durante su primer acceso al producto OpenShift, tras la activación de la suscripción y la configuración de los permisos, se muestra una pantalla de inicio:

<img src={oshiftOrder_001} />

Esta pantalla indica que aún no tiene clusters OpenShift SecNumCloud desplegados.

**Para pedir su primer cluster OpenShift SecNumCloud, póngase en contacto con el soporte de Cloud Temple.**

Una vez que su pedido haya sido procesado por el soporte y su cluster desplegado, podrá acceder al menú OpenShift.

---

## Acceso a la interfaz de OpenShift

Una vez desplegado su primer cluster, un nuevo menú titulado **OpenShift** aparece en la consola Cloud Temple. Este menú contiene un submenú principal: **Clusters**.

<img src={oshiftMenu_001} alt="Navigation de la Console contenant l'entrée OpenShift" style={{maxWidth: 270}} />

---

### 1. Lista de clusters

El submenú **Clusters** le presenta una tabla que lista todos los clusters OpenShift disponibles, desplegados dentro de su tenant. Esta tabla incluye la información principal de cada cluster:

- **Nombre del cluster**
- **URL de acceso**
- **URL API**
- **Versión**
- **Estado**
- **Última actualización**

<img src={oshiftSubMenu_001} />

💡 **Para acceder a los detalles completos de un cluster, haga clic en su nombre en la tabla.**

---

### 2. Detalle de un cluster

Cuando hace clic en el **nombre de un cluster** en la lista, se muestra una página detallada con la información completa del cluster:

**Información de conectividad:**

- **URL de acceso**: Interfaz web del cluster
- **URL de API**: Punto de entrada API para las operaciones CLI

**Información general:**

- **Estado**: Estado actual del cluster
- **Última actualización**: Fecha de la última modificación
- **Versión**: Versión de OpenShift desplegada

**Nodos del cluster:**

Una tabla detalla cada nodo con la siguiente información:

- **Nombre del nodo**
- **Tipo**
- **AZ** (Availability Zone)
- **Estado**
- **CPU**
- **RAM**

<img src={oshiftClusterDetail_001} />

---

## Acceso a la interfaz de administración de OpenShift

Haga clic en la **URL de acceso** del cluster que desea administrar. Accederá al entorno de administración del cluster:

<img src={oshiftMenu_002} />

Tras la autenticación, podrá administrar su cluster:

<img src={oshiftMenu_003} />

### Recursos de su entorno

A continuación se muestran las información de conexión y configuración propias de su entorno OpenShift.

#### Detalles de conexión

Para acceder a los diferentes componentes de OpenShift, asegúrese de que su tenant esté registrado en la lista blanca en la consola (consulte la documentación: [Cloud Temple Documentation](https://docs.cloud-temple.com/)).

- **URL Console Tenant**:
  [https://**votre-id-locataire**.shiva.cloud-temple.com/](https://**votre-id-locataire**.shiva.cloud-temple.com/)

- **OpenShift UI**:
  [https://ui-ocp01-**votre-id**.paas.cloud-temple.com/](https://ui-ocp01-**votre-id**.paas.cloud-temple.com/)

- **API externa**:
  [https://api-ocp01-**votre-id**.paas.cloud-temple.com](https://api-ocp01-**votre-id**.paas.cloud-temple.com)

- **GitOps (ARGOCD)**:
  [https://gitops-ocp01-**votre-id**.paas.cloud-temple.com/applications](https://gitops-ocp01-**votre-id**.paas.cloud-temple.com/applications)

#### Conexión al cluster vía CLI

Para conectarse a través de la línea de comandos (CLI), utilice el siguiente comando:

```bash
oc login https://api-ocp01-{votre-id}.paas.cloud-temple.com/ --web
```

#### Acceso al registro

Para acceder al registro, conéctese utilizando los siguientes comandos:

```bash
oc login https://api-ocp01-{votre-id}.paas.cloud-temple.com --web
docker login -u {votre-utilisateur} -p $(oc whoami -t) registry-ocp01-{votre-id}.paas.cloud-temple.com
```

A continuación, pruebe la construcción y el envío de una imagen Docker:

```bash
docker build -t <namespace>/temp:latest .
docker tag <namespace>/temp:latest registry-ocp01-{votre-id}.paas.cloud-temple.com/<namespace>/temp:latest
docker push registry-ocp01-{votre-id}.paas.cloud-temple.com/<namespace>/temp:latest
```

#### Configuración de routers y Load Balancers

La plataforma ofrece opciones flexibles para el **encaminamiento de flujos** y el **equilibrado de carga**:

- Por defecto, se utilizan load balancers privados para las rutas y los ingress.
- Dominios:
  - `*.apps-priv-ocp01-{votre-id}.paas.cloud-temple.com`
  - `*.apps-ocp01-{votre-id}.paas.cloud-temple.com`

Asegúrese de que sus rutas o ingress estén configurados con las etiquetas o clases de ingress apropiadas para garantizar un encaminamiento correcto.

Ejemplo:

```yaml
metadata:
  labels:
    ct-router-type: public
```

#### Interconexión IaaS

Las configuraciones de red desempeñan un papel crucial para asegurar las comunicaciones con OpenShift.

- **Red de interconexión**: 100.67.0.0/28
- **VIP del load balancer privado**: 100.67.0.3

Verifique que su firewall disponga de una interfaz dedicada y autorice el tráfico entre las redes especificadas.
