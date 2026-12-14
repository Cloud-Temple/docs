---
title: Guía de inicio
---
Bienvenido a la guía de inicio de **Managed Kubernetes** de Cloud Temple.

El objetivo de esta sección es orientarle hacia los recursos necesarios para tomar el control de su clúster.

---

## Antes de comenzar

Para interactuar con su clúster, varios elementos son indispensables:

1. **El archivo `kubeconfig`**: Este archivo, que le es proporcionado por los equipos de Cloud Temple en la entrega del servicio, contiene toda la información para conectarse de manera segura.
2. **La herramienta `kubectl`**: Se trata de la interfaz de línea de comandos estándar para gestionar un clúster Kubernetes.
3. **La herramienta `kubelogin`** (si se utiliza OIDC): Si su clúster está configurado para autenticarse a través de un proveedor de identidad OIDC (como Entra ID/Azure AD), debe instalar la herramienta `kubelogin` para gestionar el flujo de autenticación. Siga la [guía de instalación de kubelogin](https://github.com/int128/kubelogin).

:::tip[Herramientas gráficas recomendadas]

Para una experiencia más visual y una gestión simplificada de sus recursos, le recomendamos **Lens**. Esta herramienta permite explorar su clúster, gestionar sus aplicaciones y visualizar su estado de manera gráfica. Algunos tutoriales la utilizan para ilustrar las operaciones. Puede descargarla en [https://k8slens.dev/](https://k8slens.dev/).

:::

---

## Acceder a su clúster

Su clúster está identificado por un código corto. Este código se utiliza para construir las URL de las diferentes interfaces. En los tutoriales, utilizamos **"ctodev"**.

La API de Kubernetes, utilizada en el archivo `kubeconfig`, es accesible en la siguiente dirección:

- **Managed Kubernetes**: `<identificador>.mk.ms-cloud-temple.com:6443`, por lo tanto en nuestro ejemplo `https://ctodev.mk.ms-cloud-temple.com:6443`;
- **Managed Core Kubernetes**: `<identificador>.mck.ms-cloud-temple.com:6443`.

En Managed Kubernetes, las interfaces de los servicios gestionados se publican en las siguientes URL:

- k10.external-secured.**identificador**.mk.ms-cloud-temple.com
- grafana.external-secured.**identificador**.mk.ms-cloud-temple.com
- harbor.external-secured.**identificador**.mk.ms-cloud-temple.com
- opencost.external-secured.**identificador**.mk.ms-cloud-temple.com
- opencost-mcp.external-secured.**identificador**.mk.ms-cloud-temple.com

:::info[URL seguras]

Las URL anteriores solo son accesibles desde IP públicas conocidas, configuradas en el cortafuegos de la solución. Para agregar una IP pública, realice una solicitud de soporte.

:::

:::info[URL internas]

Las siguientes URL no están expuestas en Internet. Solo son accesibles desde la red interna del clúster:

- ceph.internal.**identificador**.mk.ms-cloud-temple.com
- argocd.internal.**identificador**.mk.ms-cloud-temple.com
- hubble.internal.**identificador**.mk.ms-cloud-temple.com

:::

---

## Sus permisos

### Managed Kubernetes

Dispone de un **acceso de administrador** al clúster. Todas sus acciones están **auditadas**, para garantizar la trazabilidad y el cumplimiento.

Los componentes gestionados por Cloud Temple permanecen protegidos por un control de admisión nativo (`ValidatingAdmissionPolicy`), evaluado directamente por el servidor de API de Kubernetes:

- los namespaces de la plataforma y del sistema, incluidos `kube-system`, no pueden ser modificados por sus identidades;
- las clases de prioridad `system-cluster-critical` y `system-node-critical` están reservadas para los componentes de la plataforma;
- sigue siendo libre de gestionar los webhooks de admisión de sus propios operadores, excepto aquellos que llaman a un servicio de un namespace de la plataforma o del sistema.

Si una acción legítima está bloqueada, Cloud Temple puede conceder, a su solicitud, una excepción nombrada para un recurso específico de un namespace protegido.

La cuenta de servicio que se le ha confiado es también **propietaria de un primer *tenant* de Capsule**. Los namespaces que cree se asocian a este, y Capsule aplica las cuotas de recursos en él. Puede utilizar Capsule para restringir los derechos de sus equipos o proveedores, por ejemplo con los roles `view` o `edit` en ciertos namespaces. Las cuentas externas (OIDC) son miembros de este tenant. Consulte el tutorial [Gestionar los permisos con Capsule](./tutorials/usingcapsule.md).

Puede instalar las CRD de sus propios operadores y aplicaciones, por ejemplo con el chart Helm de un operador. Según su contrato de gestión, Cloud Temple también puede asumirlas.

Las herramientas gestionadas por Cloud Temple permanecen sujetas a las siguientes limitaciones de uso:

| Herramienta o namespace | Lo que puede hacer |
| --- | --- |
| Capsule | Gestionar los derechos y el aislamiento de sus equipos, crear grupos y nuevos tenants. |
| ArgoCD | Utilizarlo para sus despliegues aplicativos, una vez instalado. |
| cert-manager | Agregar `ClusterIssuer` y gestionar sus certificados, sin modificar la herramienta en sí. |
| Harbor | Almacenar sus imágenes o utilizarlo como caché. |
| Kasten | Agregar etiquetas a sus objetos para gestionar sus copias de seguridad aplicativos, sin modificar la configuración de Kasten. |
| Kyverno | Sin adición directa de políticas: toda solicitud se dirige a Cloud Temple. |
| Supervisión | Consultar en solo lectura la supervisión y el conjunto de los registros del clúster. |
| OpenCost | Consultar los costos, sin derecho de modificación. |
| Rook-Ceph | Sin acceso al backend de almacenamiento. |
| Namespaces del sistema (`owner=cloud-temple`) | Solo lectura; toda modificación (por ejemplo de CoreDNS) pasa por una solicitud a Cloud Temple. |

### Managed Core Kubernetes

Dispone de un acceso de administrador completo (`cluster-admin`) en todos sus entornos. Ninguna política es impuesta por Cloud Temple: es completamente libre, pero responsable de los errores de configuración que comprometerían la estabilidad del clúster, por ejemplo un webhook defectuoso que bloquea la API.

---

<div class="row">
  <div class="col col--4">
    <div className="card">
      <div className="card__header">
        <h3>Tutorial: Desplegar su primera aplicación</h3>
      </div>
      <div className="card__body">
        <p>Siga una guía detallada para conectarse, desplegar una aplicación "Hello World" y exponerla en Internet.</p>
      </div>
      <div className="card__footer">
        <a href="./tutorials/firstdeploy" className="button button--primary button--block">Comenzar el tutorial →</a>
      </div>
    </div>
  </div>
  <div class="col col--4">
    <div className="card">
      <div className="card__header">
        <h3>Tutorial: Comprender la red</h3>
      </div>
      <div className="card__body">
        <p>Descubra el plan de direccionamiento, los Ingress Controllers y cómo exponer sus servicios de manera segura.</p>
      </div>
      <div className="card__footer">
        <a href="./tutorials/networking" className="button button--primary button--block">Ver el tutorial de red →</a>
      </div>
    </div>
  </div>
  <div class="col col--4">
    <div className="card">
      <div className="card__header">
        <h3>Tutorial: Gestionar los permisos con Capsule</h3>
      </div>
      <div className="card__body">
        <p>Aprenda a utilizar Capsule para crear tenants y delegar permisos a sus equipos.</p>
      </div>
      <div className="card__footer">
        <a href="./tutorials/usingcapsule" className="button button--primary button--block">Descubrir Capsule →</a>
      </div>
    </div>
  </div>
</div>
