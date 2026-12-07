---
title: Respalde sus aplicaciones con Veeam Kasten
---


import k10dashboard from '@site/docs/managed_kubernetes/tutorials/images/k10dashboard.png'
import k10s3location from '@site/docs/managed_kubernetes/tutorials/images/k10s3location.png'
import k10infrabackups from '@site/docs/managed_kubernetes/tutorials/images/k10infrabackups.png'
import k10policies from '@site/docs/managed_kubernetes/tutorials/images/k10policies.png'

## Introducción

Veeam Kasten K10 es una solución de respaldo y restauración diseñada específicamente para entornos Kubernetes. En el producto Managed Kubernetes de Cloud Temple, Kasten está integrado para permitirle proteger sus aplicaciones, restaurar datos cuando sea necesario y garantizar la continuidad de sus operaciones.

Este tutorial le guiará a través de los pasos básicos para respaldar y restaurar una aplicación utilizando Kasten.

## Prerrequisitos

Antes de comenzar, asegúrese de contar con lo siguiente:

- Un clúster Managed Kubernetes activo.
- El identificador de su clúster (por ejemplo, `ctodev`).
- Una aplicación desplegada en su clúster que desee respaldar.

## 1. Acceder al panel de Kasten

El panel de Kasten es accesible mediante una URL segura, construida a partir del identificador de su clúster.

1. **Construya la URL de acceso** :
   La URL se basa en el siguiente modelo: `https://k10.external-secured.<identifiant>.mk.ms-cloud-temple.com/k10/`
   Reemplace `<identifiant>` por el identificador de su clúster. Por ejemplo, si su identificador es `ctodev`, la URL será: `https://k10.external-secured.ctodev.mk.ms-cloud-temple.com/k10/`.
2. **Acceda a la URL** en su navegador.

   :::info[Nota sobre la seguridad]

   El acceso a esta URL está restringido a las direcciones IP públicas que haya declarado. Si no puede conectarse, asegúrese de que su dirección IP esté autorizada contactando al soporte de Cloud Temple.

   :::

<img src={k10dashboard} alt="Tableau de bord Kasten"/>

:::info[Guía de inicio rápido integrada]

La consola de Kasten incluye una guía de inicio rápido interactiva en su página de inicio. No dude en seguirla para un primer acercamiento directamente desde la interfaz.

:::

## 2. Comprender el almacenamiento de los respaldos

De forma predeterminada, Kasten está preconfigurado para utilizar el servicio de almacenamiento de objetos (S3) de Cloud Temple para almacenar sus respaldos de manera segura y duradera.

No tiene que realizar ninguna configuración. La ubicación de almacenamiento ya está definida en el panel de Kasten, bajo **Settings > Locations**. Esta configuración garantiza que sus datos se almacenen en una infraestructura soberana.

<img src={k10s3location} alt="Kasten S3 configuration"/>

:::info[Modelo de costos]

El servicio Veeam Kasten está incluido en el producto Managed Kubernetes. El almacenamiento de respaldos en nuestro S3 soberano se factura según el uso. Consulte los [tarifas públicas en el sitio Cloud Temple](https://www.cloud-temple.com/nos-tarifs-publics/) para más detalles.

:::

## 3. Crear una política de respaldo

Una política de respaldo (`Policy`) es un conjunto de reglas que definen cuándo y cómo respaldar sus aplicaciones.

:::warning[Política de respaldo existente]

Una política de respaldo denominada `infra-backups` ya está configurada en su instancia de Kasten. Esta política garantiza el respaldo de los componentes esenciales entregados con el clúster.

etcd, que contiene el estado del clúster, no es respaldado por Kasten: Cloud Temple realiza una instantánea diaria, fuera de Kasten, que sirve para reconstruir el plano de control. Los objetivos para la base de la plataforma son un RPO máximo de 24 h y un RTO máximo de 4 h.

:::

<img src={k10infrabackups} alt="Kasten infra backups"/>

**No modifique ni elimine esta política.**

Debe crear sus propias políticas para respaldar las aplicaciones que despliega.

1. En el panel de Kasten, acceda a la sección **Policies** y haga clic en **Create New Policy**.
2. **Nombre su política**: Asigne un nombre descriptivo, por ejemplo `backup-my-app-daily`.
3. **Defina la frecuencia (Action)**:

   - **Action**: `Snapshot` (instantánea).
   - **Frequency**: Elija la frecuencia que le convenga (por ejemplo, `Daily` a `02:00`).
4. **Seleccione los recursos a respaldar**:

   - **Select resources by**: Puede seleccionar aplicaciones por nombre (`Application Name`), por namespace (`Namespace`) o por etiquetas.
   - Para respaldar todas las aplicaciones de un namespace, elija `Namespace` y seleccione el namespace deseado.
5. **Haga clic en `Create Policy`** para guardar.

La política se ejecutará automáticamente a la frecuencia definida. También puede iniciar una ejecución manual haciendo clic en el botón "Play" (▶️) junto a la política.


### Políticas de respaldo rápidas

Para facilitar el inicio con Kasten, Cloud Temple ha entregado *24 políticas de respaldo*, que realizan un backup a hora fija, con una retención de 7 días en S3.

<img src={k10policies} alt="Kasten policies"/>

Estas políticas se aplican a los **namespaces que disponen de una etiqueta que indica qué política(s) aplicar.**

Por ejemplo, un namespace con la etiqueta **kasten-daily05-r7d = true** será respaldado a S3 todos los días a las 05:00 UTC, con 7 días de retención.


## 4. Restaurar una aplicación

Kasten facilita la restauración de una aplicación a su estado anterior a partir de un punto de restauración.

1. En el panel, vaya a la sección **Applications**. Allí verá la lista de sus aplicaciones y su estado de conformidad con respecto a las políticas de respaldo.
2. **Seleccione la aplicación** que desee restaurar.
3. **Elija un punto de restauración**:
   La página de la aplicación muestra una lista de los puntos de restauración disponibles. Elija el que desee utilizar y haga clic en **Restore**.
4. **Configure la restauración**:

   - Puede elegir restaurar en un nuevo namespace o reemplazar la aplicación existente. Para este tutorial, reemplazaremos la aplicación existente.
   - Haga clic en **Restore** para iniciar el proceso.

Kasten restaurará ahora la aplicación al estado capturado en la instantánea. Puede seguir el progreso en el panel.

## 5. Seguridad de los respaldos

La protección de sus datos de respaldo es una prioridad. La integración de Kasten en el producto Managed Kubernetes cumple con los más altos estándares de seguridad.

- **Cifrado**: De conformidad con los requisitos SecNumCloud, todos sus respaldos están cifrados. Los datos se cifran en tránsito hacia el almacenamiento S3 con el protocolo **TLS 1.3** y en reposo en los buckets de almacenamiento con el algoritmo **AES-256**.
- **Gestión de permisos**: El acceso a la interfaz de Kasten y a sus funcionalidades está controlado por un sistema de permisos basado en el RBAC de Kubernetes. Solo los usuarios autorizados pueden crear, modificar o ejecutar políticas de respaldo y restauración, garantizando así una gobernanza estricta de sus operaciones de respaldo.

## Conclusión

Ha aprendido a utilizar Veeam Kasten para realizar operaciones básicas de respaldo y restauración en su clúster Managed Kubernetes. Kasten ofrece numerosas funcionalidades avanzadas, tales como la migración de aplicaciones entre clústeres y políticas de retención granulares, que puede explorar para fortalecer su estrategia de protección de datos.

Para más información, consulte la [documentación oficial de Kasten K10](https://docs.kasten.io/latest/).
