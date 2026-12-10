---
title: Conceptos
---
import cillium from '@site/docs/managed_kubernetes/images/cillium.png'
import grafana from '@site/docs/managed_kubernetes/images/grafana.png'
import archi_overview from '@site/docs/managed_kubernetes/images/archi_overview.png'
import arch_hld from '@site/docs/managed_kubernetes/images/archmk-prod.png'
import arch_lld from '@site/docs/managed_kubernetes/images/archmck-prod-LLD-FR.png'

:::info[Servicio gestionado, fuera de la Consola]

Managed Kubernetes se suscribe a través de los equipos de Cloud Temple. No se solicita desde la Consola de Cloud Temple, que no ofrece para este servicio ni vista ni API.

:::

<a id="nos-offres-managed-kubernetes"></a>

## Presentación

Managed Kubernetes es una plataforma de orquestación de contenedores totalmente gestionada, basada en estándares open source validados por la CNCF. Cada clúster se despliega en un entorno dedicado al cliente y distribuido en tres zonas de disponibilidad. La plataforma se entrega lista para usar, con una pila completa para la red, la seguridad, el almacenamiento, la implementación continua, la observabilidad, la copia de seguridad y la gestión de costes.

Para los equipos que prefieren construir su propia plataforma sobre una base mínima, la oferta [Managed Core Kubernetes](../managed_core_kubernetes/concepts.md) proporciona únicamente los componentes básicos.

### Tabla comparativa de las ofertas

| Componente                        | Managed Core Kubernetes | Managed Kubernetes          |
| -------------------------------- | ----------------------- | --------------------------- |
| **SO**                           | ✅Talos                 | ✅Talos                     |
| **CNI**                          | ✅Cilium                | ✅Cilium                    |
| **Load Balancer**                | ✅MetalLB               | ✅MetalLB                   |
| **Almacenamiento distribuido**   | ⚙️Rook-Ceph (opcional) | ✅Rook-Ceph                 |
| **Almacenamiento local**         | ⚙️TopoLVM               | ✅TopoLVM                   |
| **Observabilidad CNI**           | ❌                      | ✅Hubble                    |
| **Ingress**                      | ❌                      | ✅Ingress Nginx             |
| **Observabilidad**               | ❌                      | ✅Prometheus, Grafana, Loki |
| **Copia de seguridad y migración** | ❌                    | ✅Veeam Kasten              |
| **Gobernanza y seguridad**       | ❌                      | ✅Control de admisión nativo, Capsule |
| **Gestión de certificados**      | ❌                      | ✅Cert-Manager              |
| **Implementación continua (GitOps)** | ❌                   | 🔵ArgoCD                    |
| **Registro de contenedores**     | ❌                      | ✅Harbor (desactivable)     |
| **Autenticación SSO**            | ❌                      | ✅Integración OIDC (desactivable) |
| **Escalar automático de pods**   | ❌                      | 🔵Keda                      |
| **Gestión de costes (FinOps)**   | ❌                      | ✅OpenCost (desactivable)   |
| **Observabilidad (perfilado)**   | ❌                      | ✅Pyroscope                 |

✅ : incluido y gestionado por Cloud Temple
⚙️ : instalado en la entrega, y luego operado por el cliente
🔵 : desactivado por defecto, activado bajo demanda
❌ : no incluido

Los componentes marcados con ✅ están incluidos en la oferta. Los indicados como « desactivable » (Harbor, OpenCost y la autenticación SSO) pueden desactivarse.

### Públicos y casos de uso

Managed Kubernetes se dirige a equipos DevOps, a desarrolladores de aplicaciones cloud-native, a arquitectos que migran hacia arquitecturas containerizadas, y a organizaciones públicas o reguladas. Casos de uso típicos:

- **Aplicaciones cloud-native** : arquitecturas de microservicios.
- **Migración a contenedores** : modernización progresiva de aplicaciones existentes.
- **CI/CD avanzado** : pipelines de implementación automatizados en GitOps.
- **Entornos múltiples** : separación de desarrollo, prueba y producción.
- **Aplicaciones críticas** : alta disponibilidad en tres zonas de disponibilidad.
- **Cumplimiento normativo** : despliegues sujetos a requisitos de soberanía.

## Ventajas

| Ventaja                      | Descripción                                                                                                        |
|-------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Totalmente gestionado            | La configuración, el despliegue y el ciclo de vida del clúster están cubiertos.                                         |
| Alta disponibilidad           | El clúster está distribuido en tres zonas de disponibilidad.                                                           |
| Seguridad por diseño            | SO minimalista e inmutable, gestionado únicamente por API, sin shell ni acceso SSH.                                      |
| Plataforma lista para usar   | Red, observabilidad, copia de seguridad, gobernanza y certificados están integrados desde la entrega.                      |
| Compatible CNCF               | Los estándares open source evitan la dependencia tecnológica y garantizan la portabilidad de sus aplicaciones. |

<a id="présentation-des-produits-managed-core-kubernetes"></a>

## Funcionalidades

Los clústeres se basan en Talos Linux ([https://www.talos.dev/](https://www.talos.dev/)), un sistema operativo dedicado a Kubernetes, ligero y seguro. Es inmutable, sin shell ni acceso SSH, y configurado únicamente de manera declarativa a través de una API gRPC. La instalación estandarizada incluye un conjunto de componentes, mayoritariamente open source y validados por la CNCF.

### Red y exposición de servicios

- **CNI Cilium**, con la interfaz de observabilidad **Hubble** : Cilium gestiona la red de los contenedores (*Container Network Interface*) : seguridad, equilibrado de carga, service mesh, observabilidad, cifrado. La interfaz gráfica **Hubble** permite visualizar los flujos de Cilium.

  <img src={cillium} alt="Visualización de los flujos de red en Hubble" />

  El CNI gestiona el tráfico entre pods. Cuando los pods se encuentran en nodos diferentes, Cilium encapsula este tráfico para transportarlo sobre la red de los nodos.

- **Gateway API**. Las CRD Gateway API (≥ v1.6.1) se instalan antes que Cilium. Son necesarias para utilizar Gateway API con Cilium ≥ 1.20.

- **MetalLB** y **nginx** : para la exposición de aplicaciones web, se integran tres *ingress-class* **nginx** :
  - *nginx-external-secured* : exposición en una IP pública, filtrada en el cortafuegos para autorizar únicamente IPs conocidas (utilizada para las interfaces gráficas de los distintos productos y para la API de Kubernetes) ;
  - *nginx-external* : exposición en una segunda IP pública no filtrada (o con un filtrado propio del cliente) ;
  - *nginx-internal* : exposición en una IP interna únicamente.

  Para los servicios « no web », el equilibrador de carga **MetalLB** expone servicios en interno o en IPs públicas, lo que permite desplegar otros ingress, por ejemplo un WAF.

> Nota : la versión open source de nginx utilizada es la *mantenida por F5 Networks*, y no la versión original, deprecada.

### Almacenamiento

- **Almacenamiento distribuido Rook-Ceph** : almacenamiento **Ceph** open source para los volúmenes persistentes (PV). Proporciona las *storage-classes* *ceph-block* (bloque, replicado multi-zona) y *ceph-filesystem* (archivo, replicado multi-zona). El almacenamiento utilizado ofrece **7 500 IOPS**.
- **Almacenamiento local TopoLVM** : la *storage-class* *topolvm-ssd* almacena localmente datos *en los Worker nodes*. Es la clase a utilizar para un almacenamiento no replicado. Es útil para las aplicaciones que replican ellas mismas sus datos (Kafka, MongoDB, PostgreSQL…) y se benefician de un almacenamiento ultrarrápido, de baja latencia. Sirve generalmente para dedicar *Worker nodes* a una carga de trabajo específica.

### Observabilidad

La pila open source **Prometheus** se entrega en estándar :

- **Prometheus**, para la recopilación de métricas ;
- **Grafana**, con numerosos paneles de control ;
- **Alloy**, para la recopilación de registros y métricas, en sustitución de Promtail ;
- **Loki** : los registros de la plataforma se exportan al Almacenamiento de Objetos de Cloud Temple e integran en Grafana ;
- **Pyroscope** : plataforma de perfilado continuo, cuyos flamegraphs se muestran en Grafana.

<img src={grafana} alt="Panel de control de Grafana" />

Los registros de los contenedores y el registro de auditoría de sus acciones también pueden enviarse a un pozo de registros de su elección (SIEM, Kafka en mTLS), además de Loki. El envío está supervisado : se desencadena una alerta si el envío falla durante 15 minutos. Su implementación para un pozo dado es un servicio de proyecto.

### Gobernanza y seguridad

- **Protección de la plataforma** : dispone de un acceso de administrador al clúster, y todas sus acciones están auditadas. Los namespaces de la plataforma y del sistema, incluidos `kube-system`, están protegidos por un control de admisión nativo (`ValidatingAdmissionPolicy`), evaluado directamente por el servidor de API de Kubernetes, sin webhook. Este control reserva también las clases de prioridad `system-cluster-critical` y `system-node-critical` a los componentes de la plataforma. Solo se aplica a sus identidades. Bajo demanda, puede pasar a modo de auditoría (las acciones que serían rechazadas se registran sin ser bloqueadas) o conceder excepciones nombradas para recursos específicos.
- **Capsule** ([https://projectcapsule.dev/](https://projectcapsule.dev/)) : cuotas de recursos y gestión de permisos con la noción de *tenant*, que centraliza y delega derechos sobre varios namespaces. Puede utilizarlo para restringir los derechos de sus equipos o proveedores a ciertos namespaces, por ejemplo con los roles `view` o `edit`.
- **Kyverno** ([https://kyverno.io/](https://kyverno.io/)) : motor de políticas instalado y mantenido por Cloud Temple. Ya no soporta la protección de la plataforma.
- **Cert-Manager** : gestor de certificados open source integrado nativamente.
- **Autenticación SSO** (incluido, desactivable) : integración con un proveedor de identidad externo OIDC (Microsoft Entra, FranceConnect, Okta, AWS IAM, Google, Salesforce…).

### Despliegue y automatización

- **ArgoCD** (desactivado por defecto, activado bajo demanda) : despliegues automatizados en GitOps, dentro de una cadena **CI/CD**.
- **Harbor** (incluido, desactivable) : **registro de contenedores** que almacena las imágenes de sus contenedores y sus charts Helm directamente en el clúster. Realiza **escaneos de vulnerabilidades** en sus imágenes y se sincroniza con otros registros ([https://goharbor.io/](https://goharbor.io/)).
- **KEDA** (desactivado por defecto, activado bajo demanda) : escalado automático de pods a partir de métricas avanzadas, por ejemplo un número de conexiones HTTP.
- **OpenCost** (incluido, desactivable, [https://github.com/opencost/opencost](https://github.com/opencost/opencost)) : seguimiento FinOps del consumo de recursos de Kubernetes y refacturación por proyecto o namespace.

### Copia de seguridad

**Veeam Kasten** (también llamado K10) realiza copias de seguridad de un despliegue completo (manifiestos, volúmenes…) hacia el Almacenamiento de Objetos de Cloud Temple. Se apoya en **Kanister** para copias de seguridad aplicativas coherentes, por ejemplo para las bases de datos ([https://docs.kasten.io/latest/usage/blueprints/](https://docs.kasten.io/latest/usage/blueprints/)).

## Arquitectura

### Producción (multi-zona)

<img src={archi_overview} />

El clúster de producción está distribuido en tres zonas de disponibilidad :

- **Control Plane** : tres nodos, uno por zona ;
- **nodos de almacenamiento** : tres nodos Rook-Ceph dedicados, uno por zona ;
- **nodos Worker** : al menos tres, uno por zona, ajustables según sus necesidades ;
- **nodos Worker Bare Metal** (opcional) : servidores físicos, con o sin GPU, añadidos por grupos de tres ;
- **Git Runner** : un nodo para los pipelines CI/CD ;
- **cortafuegos gestionado** : un par de cortafuegos en alta disponibilidad (activo-pasivo), un miembro por zona, que filtra las IPs públicas de la API de Kubernetes y de los ingress seguros. Si el miembro activo cae, el otro asume sus direcciones, sus sesiones y su enrutamiento en pocos segundos. Un cortafuegos existente del cliente puede reutilizarse.

Más allá del pool de workers estándar, un clúster puede albergar varios **pools de nodos dedicados**, cada uno con su número de nodos, su dimensionamiento y sus labels y taints de Kubernetes : por ejemplo un pool de memoria para bases de datos y un pool de cómputo para procesos por lotes. Los pools se declaran en el pedido y son modificables durante el ciclo de vida ; cada uno está distribuido en las tres zonas.

#### Preproducción

Un entorno de **preproducción equivalente a la producción** es **obligatorio** en Managed Kubernetes : misma topología, misma configuración y misma política de seguridad. Permite validar cada actualización de la base y de sus aplicaciones antes de la producción. Una oferta Managed Kubernetes de producción incluye por lo tanto dos clústeres de 9 nodos. En Managed Core Kubernetes, la preproducción es fuertemente recomendada, sin ser obligatoria.

#### Diagramas de arquitectura

<img src={arch_hld} alt="Vista general de la arquitectura Managed Kubernetes" />

<img src={arch_lld} alt="Vista detallada de la arquitectura Managed Kubernetes" />

### Integraciones

- **Almacenamiento de Objetos Cloud Temple** : registros (Loki) y copias de seguridad (Kasten).
- **Proveedores de identidad** : integración vía OIDC, incluida y desactivable.
- **IaaS Cloud Temple** : interconexión de clústeres con recursos virtualizados, como bases de datos o componentes middleware.

## Regiones y zonas de disponibilidad

Managed Kubernetes está disponible en la región FR1. Cada clúster está distribuido en tres zonas de disponibilidad. Los datos se alojan en Francia.

<a id="noeuds-kubernetes"></a>

## Características técnicas

### Nodos de un clúster de producción

| **AZ** | **Máquina**         | **vCores** | **RAM** | **Almacenamiento local**                    |
| ------ | ------------------- | ---------- | ------- | ------------------------------------- |
| AZ07   | Git Runner          | 4          | 8 GB    | SO: 30 GB                             |
| AZ05   | Control Plane 1     | 8          | 12 GB   | SO: 128 GB                             |
| AZ06   | Control Plane 2     | 8          | 12 GB   | SO: 128 GB                             |
| AZ07   | Control Plane 3     | 8          | 12 GB   | SO: 128 GB                             |
| AZ05   | Storage Node 1 (**) | 12         | 24 GB   | SO: 128 GB + Ceph 500 GB mínimo (***) |
| AZ06   | Storage Node 2 (**) | 12         | 24 GB   | SO: 128 GB + Ceph 500 GB mínimo (***) |
| AZ07   | Storage Node 3 (**) | 12         | 24 GB   | SO: 128 GB + Ceph 500 GB mínimo (***) |
| AZ05   | Worker Node 1 (*)   | 12         | 24 GB   | SO: 128 GB + datos 100 GB (TopoLVM)  |
| AZ06   | Worker Node 2 (*)   | 12         | 24 GB   | SO: 128 GB + datos 100 GB (TopoLVM)  |
| AZ07   | Worker Node 3 (*)   | 12         | 24 GB   | SO: 128 GB + datos 100 GB (TopoLVM)  |

(*) : el tamaño y el número de Worker Nodes se adaptan a su necesidad de capacidad de cómputo. Se recomienda aumentar su número por lotes de 3 para mantener una distribución multizona coherente, y tener Worker Nodes de tamaño idéntico, como lo aconseja la CNCF.

(**) : el tamaño de los Storage Nodes puede aumentarse en función del tamaño del almacenamiento Ceph asociado (por ejemplo 24 núcleos y 128 GB de RAM para 10 To de Ceph).

(***) : cada nodo de almacenamiento se entrega con un mínimo de 500 GB de espacio en disco, para un almacenamiento útil Ceph distribuido de 500 GB (los datos se replican en cada zona, por lo tanto tres veces). El espacio libre disponible para el cliente es de aproximadamente 350 GB. Este tamaño inicial puede aumentarse en la construcción o más tarde. Se aplican cuotas en Ceph, con una distribución bloque / archivo.

### Plantilla mínima

Por debajo de la plantilla por defecto, un clúster puede descender hasta 9 nodos para un total de 42 vCPU y 96 GB de RAM :

| Rol | Cantidad | Tamaño mínimo |
| --- | --- | --- |
| Control Plane | 3 | 4 vCPU, 8 GB de RAM |
| Nodo Ceph (un disco de datos) | 3 | 6 vCPU, 16 GB de RAM |
| Worker Node | 3 | 4 vCPU, 8 GB de RAM |

La plataforma ocupa aproximadamente 1 vCPU y 2,5 GB de RAM por Worker Node. En la plantilla mínima, las actualizaciones y las reconstrucciones Ceph son más lentas, sin bloquear el clúster.

### Límites

| Parámetro                          | Valor                             |
|------------------------------------|------------------------------------|
| Número de Worker Nodes             | 3 mínimo (1 por zona), 100 máximo recomendado |
| Tamaño máximo de un Worker Node   | Tamaño del hipervisor, hasta 112 núcleos y 1 536 GB de RAM (láminas Performance 3) |
| Pods por Worker Node               | 110 por defecto                     |

### Clases de almacenamiento y cuotas

La plataforma ocupa aproximadamente 180 Gi en el clúster Ceph.

La tabla detalla los usos de las clases de almacenamiento. Para un almacenamiento no replicado, utilice `topolvm-ssd`. El [tutorial sobre volúmenes persistentes](./tutorials/usingstorage.md) da ejemplos para cada clase.

| StorageClass | Backend | Modo de acceso | Uso típico |
| --- | --- | --- | --- |
| `ceph-block` | Ceph RBD (bloque distribuido) | ReadWriteOnce | Bases de datos, cargas mono-pod |
| `ceph-filesystem` | CephFS (sistema de archivos distribuido) | ReadWriteMany | Volúmenes compartidos entre pods |
| `topolvm-ssd` | TopoLVM (LVM local al nodo) | ReadWriteOnce | Almacenamiento local de baja latencia, no replicado, respaldado por Kasten **en modo blueprint** únicamente (ver [Copia de seguridad y continuidad](#copia-de-seguridad-y-continuidad)) |

Las siguientes cuotas se aplican por defecto. Son ajustables por clúster al momento del pedido y durante su ciclo de vida.

| Alcance | RBD (bloque) | CephFS |
| --- | --- | --- |
| Tope del pool, todos los tenants incluidos | 300 Gi | 125 Gi |
| Tope del tenant por defecto, aplicado por Capsule | 115 Gi | 100 Gi |

Con el dimensionamiento de producción por defecto, tres nodos Ceph de 500 GB proporcionan 1 500 GB brutos, es decir 500 GB útiles tras la replicación en tres nodos.

### Paquetes Helm gestionados (al 11/2026)

Las tablas indican las versiones del modelo de despliegue de referencia. Los componentes opcionales o desactivables se identifican en la tabla comparativa de las ofertas. Un clúster en servicio puede utilizar versiones anteriores entre dos ventanas de mantenimiento.

#### Componentes del núcleo

| **Componente** | **Versión** | **Repositorio** | **Rol principal** |
| --- | --- | --- | --- |
| **Cilium** | 1.20.4 | https://helm.cilium.io/ | CNI avanzada, políticas de red y observabilidad (Hubble), API Gateway |
| **Gateway API** | v1.6.1 | https://gateway-api.sigs.k8s.io/ | CRDs Gateway API, instaladas antes de Cilium (Cilium ≥ 1.20 exige ≥ v1.6.1) |
| **MetalLB** | 0.16.1 | https://metallb.github.io/metallb | LoadBalancer BGP (BFD) que expone dos rangos, interno y externo, en TCP/UDP |
| **Rook-Ceph** | 1.20.1 | https://charts.rook.io/release | Almacenamiento distribuido de alta disponibilidad (bloque RBD + CephFS) |
| **TopoLVM** | 17.3.0 | https://github.com/topolvm/topolvm | Almacenamiento LVM local al nodo para cargas de trabajo de baja latencia |
| **Metrics Server** | 3.13.1 | https://github.com/kubernetes-sigs/metrics-server | API de métricas de recursos (`kubectl top`, HPA) |
| **kubelet-cert-approver** | v0.12.0 | https://github.com/alex1989hu/kubelet-serving-cert-approver | Aprobación automática de certificados kubelet |

#### Servicios de la plataforma gestionada

| **Componente** | **Versión** | **Repositorio** | **Rol principal** |
| --- | --- | --- | --- |
| **Cert-Manager** | v1.21.3 | https://charts.jetstack.io | Gestión automatizada de certificados TLS (ZeroSSL integrado) |
| **NGINX Ingress** | 2.8.0 | https://helm.nginx.com/stable | Controladores Ingress : interno, externo y externo-seguro (con filtrado IP) |
| **Kyverno** | 3.9.2 | https://kyverno.github.io/kyverno/ | Aplicación de políticas de seguridad |
| **Capsule** | 0.13.11 | https://projectcapsule.github.io/charts/ | Multi-tenancy y aislamiento de namespaces con políticas de seguridad |
| **ArgoCD** | 10.11.6 | https://argoproj.github.io/argo-helm | GitOps / despliegue continuo |
| **Prometheus Stack** | 87.21.0 | https://prometheus-community.github.io/helm-charts | Supervisión y alertas |
| **Alloy** | 1.11.0 | https://grafana.github.io/helm-charts | Agente de recopilación de logs/métricas (reemplaza a Promtail) |
| **Loki** | 18.7.0 | https://grafana.github.io/helm-charts | Centralización de logs (logs almacenados en S3 Cloud Temple) |
| **Pyroscope** | 2.1.0 | https://grafana.github.io/helm-charts | Perfilado continuo y análisis de rendimiento (flamegraphs en Grafana) |
| **Harbor** | 1.19.4 | https://helm.goharbor.io | Registro de imágenes (imágenes almacenadas en S3 Cloud Temple) |
| **Kasten K10** | 9.0.9 | https://charts.kasten.io/ | Copia de seguridad y restauración (respaldos exportados en S3 Cloud Temple) |
| **OpenCost** | 2.5.28 | https://opencost.github.io/opencost-helm-chart/ | Observabilidad y seguimiento de costos |
| **KEDA** | 2.21.0 | https://kedacore.github.io/charts | Autoscaling por eventos (Beta) |

## Seguridad y cumplimiento

Managed Kubernetes está certificado HDS e ISO 27001, y disponible sobre servicios cualificados SecNumCloud y conformes C5.

- **SO inmutable** : sin shell ni acceso SSH, gestionado únicamente por API.
- **Cifrado** : datos cifrados en reposo y en tránsito, cifrado físico de los enlaces entre zonas de disponibilidad.
- **Cifrado del tráfico entre nodos** : el plano de control y etcd siempre están protegidos por TLS. El tráfico entre pods de nodos diferentes, incluido hacia los OSD Ceph, puede además cifrarse con WireGuard, soportado por Cilium. Esta opción está desactivada por defecto y se activa por clúster, bajo solicitud. Puede extenderse al tráfico entre nodos fuera de pods, o pasar a modo estricto, que rechaza todo tráfico no cifrado entre pods.
- **Gobernanza** : protección de la plataforma mediante control de admisión nativo, aislamiento y cuotas por tenant con Capsule, registro de auditoría completo.
- **Residencia de los datos** : Francia (FR1), en formatos Kubernetes estándar.

## Copia de seguridad y continuidad

- **Copia de seguridad de los workloads** : Veeam Kasten respalda sus despliegues (manifiestos y volúmenes) hacia el Almacenamiento de Objetos Cloud Temple, con copias de seguridad aplicativas coherentes.
- **Replicación del almacenamiento** : en producción, los volúmenes Ceph replicados se copian en las tres zonas de disponibilidad.
- **Alta disponibilidad** : en producción, el Control Plane y los nodos de almacenamiento se distribuyen en tres zonas.

### Copia de seguridad de la infraestructura (perímetro gestionado)

- **Copia de seguridad del clúster vía Kasten K10** (parte Disaster Recovery e Infraestructura), con pruebas de recuperación ante desastres.
- **Perímetro núcleo** : namespaces y PVC (Ceph RBD), objetos CRD críticos de infraestructura, observabilidad, operadores estándar.
- **etcd (estado del clúster)** : snapshot diario tomado por Cloud Temple fuera de Kasten, con la configuración de los nodos Talos ; sirve para reconstruir el plano de control. Los snapshots se conservan 2 días fuera del clúster, en una máquina que a su vez se respalda cada día con 35 días de retención.
- **Frecuencia** : diaria (retención 7 d) y semanal (retención 4 sem).
- **Compromisos** : el RPO es de 24 h máximo y el RTO de 4 h máximo. La reconstrucción del clúster y la restauración de los componentes vía Kasten están automatizadas.
- **Destino** : S3 Cloud Temple (FR), cifrado en el servidor.

### Copia de seguridad de las cargas de trabajo del cliente

Los labels permiten inscribir sus cargas de trabajo en una política de copia de seguridad.

- **Mecanismo** : inscribir recursos (namespaces, PVCs, etc.) en una política de copia de seguridad mediante labels específicos.
- **Políticas disponibles** : 24 políticas horarias, cubriendo cada hora del día (00 a 23 UTC).
- **Formato del label** : `kasten-dailyHH-r7d: "true"` (donde `HH` es la hora en formato 24 h, por ej. `00`, `14`, `23`).
- **Frecuencia** : diaria a la hora especificada (UTC). **Retención** : 7 días en S3.
- **Ejemplo** : para respaldar un namespace todos los días a las 14:00 UTC, añadir el label `kasten-daily14-r7d: "true"` al namespace.
- **Volúmenes TopoLVM** : `topolvm-ssd` no gestiona snapshots ; sin precaución, un namespace respaldado que contenga un volumen TopoLVM verá **toda** su copia de seguridad fallar, incluidos los volúmenes Ceph. Estos volúmenes se respaldan con Kasten **en modo blueprint** (Kanister) : Kasten ejecuta una copia de seguridad aplicativa (dump de base, exportación de datos) enviada a S3, y la restauración reproduce la operación inversa. El blueprint es propio de cada aplicación y se establece **bajo estudio**, a solicitud del cliente.
- **Perímetro aplicativo** : RPO y RTO definidos por el cliente.

<a id="politique-de-versions--cycle-de-vie"></a>

## Versiones y ciclo de vida

### Versiones de referencia (noviembre 2026)

- **Kubernetes** v1.36.6
- **Talos** v1.14.6

Las versiones exactas desplegadas figuran en el dossier de arquitectura técnica (DAT) de cada clúster. Las versiones de referencia evolucionan con las actualizaciones del núcleo.

### Política de soporte

- **Kubernetes soportado :** N-2 (tres releases mayores por año, aproximadamente cada cuatro meses). Cada release está soportada oficialmente 12 meses, es decir una ventana de soporte de aproximadamente 16 meses máximo por versión.
- **Talos OS :** alineado con las versiones estables de Kubernetes.
  - Cada rama se mantiene aproximadamente 12 meses, incluidos los parches de seguridad.
  - Ritmo de upgrade recomendado : tres veces por año, en coherencia con los upgrades de Kubernetes.
  - Los parches críticos (CVE, kernel) se aplican en rolling upgrade (ver [Mantenimiento](#responsabilidades)).
- **Actualizaciones :**
  - **mayores** (Kubernetes N+1, Talos X+1) : planificadas tres veces por año, en rolling upgrade ;
  - **menores** : aplicadas automáticamente en un plazo de 30 a 60 días.
- **Depreciación :** la versión N-3 llega a fin de soporte 90 días después del lanzamiento de la versión N.

<a id="sla--information-sur-le-support"></a>

## Disponibilidad del servicio

| Elemento                     | Objetivo de disponibilidad, medido sobre un mes |
|-----------------------------|-----------------------------------------------|
| Clúster de producción (API Kubernetes) | 99,95 %                            |
| Almacenamiento de producción (volúmenes Ceph)  | 99,90 %                            |

### Plazos de soporte

| Nivel | Definición | Toma en carga | Restablecimiento objetivo |
| --- | --- | --- | --- |
| **P1** | Producción indisponible | Inmediata (24 h/24, 7 d/7) | ≤ 4 h |
| **P2** | Degradación mayor | ≤ 1 h (24 h/24, 7 d/7) | ≤ 8 h |
| **P3** | Degradación menor | ≤ 4 h (horas laborables) | ≤ 2 d laborables |
| **P4** | Pregunta / mejora | ≤ 1 d laborable | A planificar |

<a id="raci"></a>

## Responsabilidades

La distribución de las responsabilidades entre el cliente y Cloud Temple se detalla en la [matriz de responsabilidades (RACI) Managed Kubernetes](../contractual/kubernetes/raci.md). En síntesis :

- **Cloud Temple** es responsable del núcleo Kubernetes y de los servicios gestionados : seguridad, copia de seguridad del clúster, supervisión, actualizaciones y operadores incluidos.
- **El cliente** es responsable de sus proyectos aplicativos, de sus operadores de negocio, de sus pipelines CI/CD y de las copias de seguridad de sus aplicaciones.
- **Soporte** : niveles 1, 2 y 3 incluidos para el núcleo (infraestructura y operadores estándar). Los plazos dependen de la [severidad del incidente](#plazos-de-soporte).
- **Mantenimiento** : parcheo regular de Talos, de Kubernetes y de los operadores estándar, en rolling upgrade, nodo por nodo. Las aplicaciones desplegadas con varios réplicas no sufren interrupción ; una aplicación con una sola réplica se interrumpe unos minutos en cada reinicio de su nodo. El registro Harbor está indisponible unos minutos durante su propia actualización.

## Reversibilidad

Los clústeres se basan en estándares open source y formatos Kubernetes estándar, lo que garantiza la portabilidad de sus aplicaciones.

| Operación                | Entregable                    | Plazo       | Costo       |
|--------------------------|-----------------------------|-------------|------------|
| Exportación de aplicaciones  | Manifiestos YAML Kubernetes  | 15 días    | Sin cargo |
| Copia de seguridad de volúmenes   | Respaldos Veeam Kasten    | En continuo  | Incluido     |
| Asistencia a la migración | Soporte técnico          | Bajo solicitud | Bajo presupuesto  |

**Veeam Kasten** funciona también con otros clústeres Kubernetes (OpenShift, hyperscalers…). Puede por tanto servir para escenarios de reversibilidad o de migración, gestionando las adaptaciones necesarias mediante *transformaciones* (por ejemplo un cambio de ingress-class), pero también de « refresh », como la restauración planificada de un entorno de producción en pre-producción.

## Tarificación

El servicio gestionado se factura mensualmente, por clúster ; la infraestructura IaaS subyacente (cómputo, almacenamiento, red) se factura como complemento, según el dimensionamiento. Los tarifas se publican en la página de producto del sitio Cloud Temple :
[Managed Kubernetes — tarifas](https://www.cloud-temple.com/produits/managed-kubernetes/).
