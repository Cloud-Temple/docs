---
title: Visión general de Managed Kubernetes
---

import archiOverview from '@site/docs/managed_kubernetes/images/archi_overview.png'

# Visión general de Managed Kubernetes

**Managed Kubernetes** de Cloud Temple es una solución de orquestación de contenedores basada en estándares open source (CNCF). Está diseñada para ofrecer un alto nivel de seguridad, resiliencia y automatización, y está disponible en servicios calificados SecNumCloud. Cada clúster se despliega en un entorno IaaS Cloud-Temple totalmente dedicado al cliente.

Para responder de la mejor manera a las necesidades de sus equipos, ofrecemos dos variantes de este producto: **Managed Core Kubernetes** (una base minimalista) y **Managed Kubernetes** (una plataforma completa "lista para usar").

---

## Dos enfoques para sus clústeres

### 1. Managed Core Kubernetes (La base minimalista)
Esta oferta está diseñada para equipos con un **dominio excelente de Kubernetes** y de las herramientas Cloud Native, que desean construir su propia plataforma sobre fundaciones minimalistas y robustas. Se dirige a los entusiastas del open source que buscan una solución depurada, portable, sin capa adicional del fabricante, sobre un SO minimalista e inmutable diseñado para la automatización y la seguridad.

- **Gestionado por Cloud Temple** : Talos OS, plano de control de Kubernetes y copia de seguridad de etcd, Cilium (CNI), MetalLB (Load Balancer).
- **Instalados en la entrega y luego operados por sus equipos** : Rook-Ceph (almacenamiento distribuido, opcional) y TopoLVM (almacenamiento local).
- **Filosofía** : A partir de esta base de alto rendimiento y estandarizada, son libres de integrar sus propias herramientas de despliegue continuo, observabilidad, copia de seguridad o seguridad.
- **Más información** : [Concepts Managed Core Kubernetes](../managed_core_kubernetes/concepts.md).

### 2. Managed Kubernetes (La plataforma completa)
Esta oferta llave en mano está diseñada para equipos que desean una solución **nativa, lista para usar y todo en uno**, que integra los mejores estándares open source para cubrir todas las necesidades del ciclo de vida de la aplicación sin tener que ensamblar y mantener los componentes por su cuenta.

Además de la base (Talos, Cilium, MetalLB), cuyo almacenamiento distribuido Rook-Ceph es aquí obligatorio y gestionado por Cloud Temple, integra nativamente:
- **Red y Seguridad** : Hubble, Ingress Nginx, Cert-Manager, protección de la plataforma mediante control de admisión nativo, aislamiento y cuotas por inquilino con Capsule.
- **Despliegue Continuo (GitOps)** : registro de contenedores Harbor ; ArgoCD y KEDA, desactivados por defecto y activados bajo demanda.
- **Observabilidad** : Stack completo (Prometheus, Grafana, Loki, Pyroscope).
- **Gestión de Costes (FinOps)** : OpenCost.
- **Copia de seguridad y Reversibilidad** : Veeam Kasten.
- **Identidad** : Autenticación SSO con un Identity Provider Externo OIDC (Microsoft Entra, FranceConnect, Okta, AWS IAM, Google, Salesforce, ...).

---

## Beneficios Clave Comunes

Sea cual sea la oferta elegida, nuestros clústeres Kubernetes comparten estos beneficios fundamentales:

- **Soberanía y Reversibilidad** : La solución se apoya en estándares open source para evitar cualquier dependencia tecnológica (*vendor lock-in*) y garantizar la portabilidad total de sus aplicaciones. (Con Veeam Kasten incluido en la versión completa para facilitar las migraciones inter-cloud).
- **Seguridad "Zero-Trust" por diseño** : La arquitectura se basa en **Talos OS**, un sistema operativo Linux inmutable y efímero diseñado específicamente para Kubernetes. No dispone de ningún acceso directo (ni shell, ni SSH), lo que reduce drásticamente la superficie de ataque.
- **Control de Costes** : El modelo económico es transparente: el servicio gestionado se factura por clúster, en complemento de los recursos IaaS subyacentes, sin coste de licencia adicional para el orquestador.

---

## Arquitecturas de Despliegue

Ambas ofertas se basan en la misma arquitectura de producción, distribuida en tres zonas de disponibilidad.

### Arquitectura de Producción (Multi-AZ)

Diseñada para producción y aplicaciones críticas, esta arquitectura distribuye los recursos en tres zonas de disponibilidad (AZ) para garantizar una alta disponibilidad y una resiliencia máxima.

- **Casos de uso** : Aplicaciones de producción, servicios críticos, plataformas que requieren un SLA.
- **Puntos clave** :
  - **Alta Disponibilidad** : 3 nodos Control Plane distribuidos en 3 AZ.
  - **Almacenamiento Dedicado** : 3 nodos de almacenamiento dedicados y distribuidos para el rendimiento y la resiliencia.
  - **Workers Distribuidos** : Al menos 3 nodos workers, uno por AZ.
  - **Nodos Bare Metal (Opcional)** : Integración posible de nodos workers de tipo **"Bare Metal"** para necesidades de rendimiento específicas, en particular el **soporte de GPU**.
  - **SLA del 99,95 %**, medido mensualmente.

<img src={archiOverview} alt="Arquitectura Multi-AZ" />

---

<div class="card-grid">
  <div class="card">
    <h3>Conceptos</h3>
    <p>Descubra las bases y principios esenciales para comprender y dominar nuestra infraestructura.</p>
    <a href="./managed_kubernetes/concepts" class="card-link">Explorar los conceptos &rarr;</a>
  </div>
  <div class="card">
    <h3>Guía de inicio</h3>
    <p>Comience rápidamente con nuestros recursos siguiendo instrucciones claras y sencillas.</p>
    <a href="./managed_kubernetes/quickstart" class="card-link">Abrir la guía de inicio &rarr;</a>
  </div>
  <div class="card">
    <h3>Tutoriales</h3>
    <p>Aprenda paso a paso a configurar y utilizar nuestros servicios con guías detalladas.</p>
    <a href="./managed_kubernetes/tutorials" class="card-link">Descubrir los tutoriales &rarr;</a>
  </div>
  <div class="card">
    <h3>Preguntas frecuentes</h3>
    <p>Encuentre las respuestas a las preguntas más comunes sobre este producto.</p>
    <a href="./managed_kubernetes/faq" class="card-link">Consultar la FAQ &rarr;</a>
  </div>
</div>
