---
title: Conceptos (Core) de Managed Kubernetes
sidebar_label: Conceptos (Core)
---
import archi_overview from '@site/docs/managed_kubernetes/images/archi_overview.png'

:::info[Servicio gestionado, fuera de la Consola]

Managed Core Kubernetes se suscribe a través de los equipos de Cloud Temple. No se solicita desde la Consola de Cloud Temple, que no ofrece para este servicio ni vista ni API.

:::

## Presentación

Managed Core Kubernetes es una base de orquestación de contenedores gestionada, basada en estándares open source validados por la CNCF. Cada clúster se despliega en un entorno dedicado al cliente y distribuido en tres zonas de disponibilidad. Cloud Temple gestiona los fundamentos de Kubernetes (SO, plano de control, red, balanceador de carga) y le deja libre para construir su plataforma con sus propias herramientas de despliegue continuo, observabilidad, copia de seguridad o seguridad.

Para una plataforma entregada lista para usar, con estas herramientas ya integradas, ver la oferta [Managed Kubernetes](../managed_kubernetes/concepts.md), que también compara ambas ofertas componente por componente.

### Públicos y casos de uso

Managed Core Kubernetes se dirige a equipos que dominan Kubernetes y el ecosistema cloud-native: equipos de plataforma, arquitectos cloud, organizaciones con una pila técnica propia y empresas reguladas. Casos de uso típicos:

- **Plataformas internas (IDP)**: construcción de una plataforma a medida para los desarrolladores.
- **Aplicaciones cloud-native**: arquitecturas de microservicios con una pila personalizada.
- **Entornos múltiples**: separación de desarrollo, prueba y producción.
- **Cumplimiento normativo**: despliegues sobre una base soberana y controlada.

## Ventajas

| Ventaja               | Descripción                                                                                                        |
|------------------------|--------------------------------------------------------------------------------------------------------------------|
| Fundamentos gestionados    | La infraestructura, el SO y los componentes de la base están gestionados para usted.                                            |
| Libertad de construcción | Instala y configura su propia pila (observabilidad, CI/CD, seguridad…).                                |
| Alta disponibilidad    | El clúster está distribuido en tres zonas de disponibilidad.                                                           |
| Seguridad por diseño     | SO minimalista e inmutable, gestionado únicamente por API, sin shell ni acceso SSH.                                      |
| Compatible CNCF        | Los estándares open source evitan la dependencia tecnológica y garantizan la portabilidad de sus aplicaciones. |

## Funcionalidades

Los clústeres se basan en Talos Linux ([https://www.talos.dev/](https://www.talos.dev/)), un sistema operativo dedicado a Kubernetes, ligero y seguro. Es inmutable, sin shell ni acceso SSH, y configurado únicamente de manera declarativa a través de una API gRPC.

| Componente                   | Descripción                                                                                                   |
|-----------------------------|---------------------------------------------------------------------------------------------------------------|
| CNI Cilium                  | Conectividad de red de contenedores y políticas de red.                                                           |
| MetalLB                     | Balanceador de carga para exponer servicios en interno o en IPs públicas.                                   |
| Almacenamiento distribuido Rook-Ceph (opcional) | Instalado en la entrega, y luego operado por usted (ciclo de vida, mantenimiento, ampliación de capacidad). Volúmenes persistentes replicados, bloque y archivo. |
| Almacenamiento local TopoLVM | Instalado en la entrega, y luego operado por usted. Almacenamiento local en los Worker Nodes, no replicado, para las aplicaciones que replican ellas mismas sus datos. Sin Ceph, es el único almacenamiento persistente del clúster. |

Los componentes de aplicación (ingress, observabilidad, copia de seguridad, gestión de certificados, gobernanza) no están incluidos: usted los elige y los opera.

## Arquitectura

### Producción (multi-zonal)

<img src={archi_overview} />

El clúster de producción está distribuido en tres zonas de disponibilidad:

- **Control Plane**: tres nodos, uno por zona;
- **nodos de almacenamiento** (si se elige Ceph): tres nodos Rook-Ceph dedicados, uno por zona, con datos replicados en las tres zonas;
- **nodos Worker**: al menos tres, uno por zona, ajustables según sus necesidades;
- **nodos Worker Bare Metal** (opcional): servidores físicos, con o sin GPU, añadidos por grupos de tres;
- **Git Runner**: un nodo para los pipelines CI/CD;
- **firewall gestionado**: un par de firewalls en alta disponibilidad (activo-pasivo), un miembro por zona, que filtra las IPs públicas de la API de Kubernetes. Si el miembro activo cae, el otro asume sus direcciones, sus sesiones y su enrutamiento en pocos segundos. Un firewall existente del cliente puede ser reutilizado.

Un clúster también puede tener varios **pools de nodos dedicados**, cada uno con su dimensionamiento y sus labels y taints de Kubernetes. Dado que los nodos son aprovisionados por Cloud Temple, toda evolución de los pools pasa por una solicitud.

Se recomienda encarecidamente, sin ser obligatorio, un entorno de **preproducción** equivalente a la producción: permite validar cada actualización de la base (Talos, Kubernetes, Cilium, MetalLB) antes de la producción.

### Integraciones

- **Proveedores de identidad**: integración opcional vía OIDC.
- **IaaS Cloud Temple**: interconexión de clústeres con recursos virtualizados, como bases de datos o componentes middleware.

## Regiones y zonas de disponibilidad

Managed Core Kubernetes está disponible en la región FR1. Cada clúster está distribuido en tres zonas de disponibilidad. Los datos se alojan en Francia.

## Características técnicas

### Nodos de un clúster de producción

| **Máquina**         | **Cantidad**  | **vCores** | **RAM** | **Almacenamiento local**                                 |
| ------------------- | ----------- | ---------- | ------- | -------------------------------------------------- |
| Git Runner          | 1           | 4          | 8 Go    | SO: 30 Go                                          |
| Control Plane       | 3 (1 por AZ) | 8         | 12 Go   | SO: 128 Go                                         |
| Storage Node (si Ceph) | 3 (1 por AZ) | 12     | 24 Go   | SO: 128 Go + Ceph 500 Go mínimo                   |
| Worker Node         | 3 o más (1 por AZ mínimo) | 12 o más | 24 Go o más | SO: 128 Go + datos 100 Go (TopoLVM) |

### Plantillas mínimas

Por debajo de la plantilla por defecto, un clúster puede descender hasta una de estas dos plantillas:

| Rol | Cantidad | Tamaño mínimo |
| --- | --- | --- |
| Control Plane | 3 | 4 vCPU, 8 Go de RAM |
| Nodo Ceph (si Ceph) | 3 | 6 vCPU, 16 Go de RAM |
| Worker Node | 3 | 4 vCPU, 8 Go de RAM |

Con Ceph, el total es de 9 nodos, 42 vCPU y 96 Go de RAM; sin Ceph, de 6 nodos, 24 vCPU y 48 Go de RAM. La plataforma ocupa menos de 1 vCPU y 2 Go de RAM por Worker Node.

### Límites

| Parámetro                        | Valor                              |
|----------------------------------|-------------------------------------|
| Número de Worker Nodes           | 3 mínimo (1 por zona), 100 máximo recomendado |
| Pods por Worker Node             | 110 por defecto                      |

## Seguridad y cumplimiento

Managed Core Kubernetes está certificado HDS e ISO 27001, y disponible en servicios cualificados SecNumCloud y conformes C5.

- **SO inmutable**: sin shell ni acceso SSH, gestionado únicamente por API.
- **Cifrado**: datos cifrados en reposo y en tránsito, cifrado físico de los enlaces entre zonas de disponibilidad.
- **Acceso**: dispone de un acceso de administrador completo (`cluster-admin`) en todos sus entornos. Ninguna política es impuesta por Cloud Temple; usted es responsable de los errores de configuración que comprometerían la estabilidad del clúster, por ejemplo un webhook defectuoso que bloquea la API.
- **Cifrado del tráfico entre nodos**: el plano de control y etcd siempre están protegidos por TLS. El tráfico entre pods de nodos diferentes puede además ser cifrado por WireGuard, soportado por Cilium. Esta opción está desactivada por defecto y se activa por clúster, a solicitud de Cloud Temple.
- **Trazabilidad**: registro de auditoría completo.
- **Residencia de datos**: Francia (FR1), en formatos estándar de Kubernetes.

## Versiones y ciclo de vida

Versiones de referencia (noviembre 2026): **Kubernetes** v1.36.6, **Talos** v1.14.6. Las versiones exactas desplegadas figuran en el dossier de arquitectura técnica (DAT) de cada clúster.

- **Kubernetes soportado:** N-2, con una nueva release soportada aproximadamente cada cuatro meses.
- **Actualizaciones:** Cloud Temple gestiona el parcheo de Talos y las actualizaciones de versión de Kubernetes. Estas operaciones se planifican en coordinación con usted, para limitar su impacto en sus operaciones.
  - **mayores** (Kubernetes, Talos OS): planificadas tres veces al año, en rolling upgrade;
  - **menores y parches de seguridad**: aplicados automáticamente en un plazo de 30 a 60 días.
- **Depreciación:** la versión N-3 se deprecia 90 días después del lanzamiento de la versión N.

## Disponibilidad del servicio

El objetivo de disponibilidad de un clúster de producción (API de Kubernetes) es del 99,95 %, medido sobre un mes.

## Responsabilidades

La distribución de responsabilidades está detallada en la [matriz de responsabilidades (RACI) Managed Kubernetes](../contractual/kubernetes/raci.md). Para la oferta Core:

- **Cloud Temple** es responsable de la base: infraestructura, SO Talos, plano de control de Kubernetes y copia de seguridad de etcd, Cilium y MetalLB, y sus actualizaciones. Una modificación de la configuración de Cilium o de MetalLB pasa por una solicitud a Cloud Temple. El soporte de niveles 1, 2 y 3 está incluido para este ámbito; los plazos de atención dependen de la severidad del incidente (P1 a P4).
- **El cliente** es completamente autónomo y responsable de lo que despliega sobre la base: aplicaciones, operadores, ingress, herramientas de supervisión, de copia de seguridad y de seguridad. También asegura el ciclo de vida de Rook-Ceph y de TopoLVM después de su instalación, incluida la recuperación de un OSD Ceph después del reemplazo de un disco por Cloud Temple.

## Reversibilidad

Los clústeres se basan en estándares open source y formatos estándar de Kubernetes, lo que garantiza la portabilidad de sus aplicaciones.

| Operación                 | Entregable                   | Plazo       | Coste       |
|---------------------------|----------------------------|-------------|------------|
| Exportación de aplicaciones   | Manifiestos YAML de Kubernetes | 15 días    | Sin coste |
| Asistencia a la migración | Soporte técnico          | Bajo demanda | Bajo presupuesto  |

## Tarificación

El servicio gestionado se factura mensualmente, por clúster; la infraestructura IaaS subyacente (compute, almacenamiento, red) se factura como complemento, según el dimensionamiento. Los tarifas están publicadas en la página de producto del sitio Cloud Temple:
[Managed Kubernetes — tarifas](https://www.cloud-temple.com/produits/managed-kubernetes/).
