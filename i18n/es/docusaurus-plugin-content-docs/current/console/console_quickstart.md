---
title: Visita de la Consola
---
import shivaProfil_006 from '@site/docs/console/images/shiva_profil_006.png'
import shivaSupport from '@site/docs/console/images/console_support_acces.jpg'
import shivaSupport_01 from '@site/docs/console/images/shiva_support_01.png'
import shivaSupport_02 from '@site/docs/console/images/shiva_support_02.png'
import shivaSupport_03 from '@site/docs/console/images/shiva_support_03.png'
import consoleNavigation from '@site/docs/console/images/console_navigation.jpg'
import shivaLogs from '@site/docs/console/images/shiva_logs.png'
import shivaLogsDetail from '@site/docs/console/images/shiva_logs_detail.png'
import consoleNouveautes from '@site/docs/console/images/console_nouveautes.jpg'
import shivaSupportCriticities from '@site/docs/console/images/shiva_incident_criticities.png'
import imgSelector from '@site/docs/console/images/shiva_org_selector.png'
import imgDashboard from '@site/docs/console/images/shiva_org_dashboard.png'
import imgTenants from '@site/docs/console/images/shiva_org_tenants.png'
import imgUsers from '@site/docs/console/images/shiva_org_users.png'
import imgCostsOverview from '@site/docs/console/images/shiva_org_costs_overview.png'
import imgCostsConsumption from '@site/docs/console/images/shiva_org_costs_consumption.png'

Esta página recorre la interfaz de la Consola Cloud Temple: dónde encontrar cada función y qué permite.

:::tip[¿Estás empezando?]
La creación de su organización, la conexión, el doble factor, las direcciones IP autorizadas, la creación de un tenant, la invitación de sus colaboradores, la activación de los productos y el acceso a la API se describen, en orden, en [Onboarding](./onboarding.md).
:::

## Prerrequisitos

- Tener acceso a la Consola: ver [Onboarding](./onboarding.md).
- Conectarse desde una dirección IP pública autorizada: ver [Añadir una dirección IP](./onboarding.md#añadir-una-dirección-ip).

<a id="connexion-à-votre-tenant-cloud-temple"></a>

## Vista de organización

:::info
La **vista de organización** está reservada a los **propietarios de la organización**.
:::

La **vista de organización** agrupa las funciones de gestión de su entidad en la Consola Cloud Temple: gestión de tenants, de usuarios y de sus permisos, control de accesos y seguimiento del consumo. Una organización federiza uno o varios **tenants** (entornos cloud aislados) y los permisos de los usuarios están sujetos a una **segregación por tenant**.

:::info
Esta sección describe la **interfaz**. Los procedimientos están en [Onboarding](./onboarding.md); la documentación de **referencia** del modelo organización / tenant y de los permisos se encuentra en el módulo [IAM](iam/concepts.md).
:::

### Banda superior y selección del tenant de trabajo

En la parte superior de la Consola, el **selector de tenant** muestra su organización y, cuando trabaja en un tenant, ese tenant. Su menú presenta la organización y, debajo, la lista de sus **tenants**, desde donde elige su tenant de trabajo: ver [Elegir su tenant de trabajo](./onboarding.md#elegir-su-tenant-de-trabajo).

<img src={imgSelector} />

### Panel de control

El **Panel de control** es la página de inicio de la organización. Presenta una síntesis transversal:

- el estado de los **expedientes de soporte** (abiertos, respuestas requeridas, validación de cliente, incidentes);
- el **número de tenants** de la organización;
- una **visión general de los costes** (coste del mes en curso, distribución por tenant y por servicio).

<img src={imgDashboard} />

### Administración de la organización

El panel **Administración** de la navegación izquierda agrupa las páginas de gobernanza de la organización.

| Página | Rol | Para actuar |
|---|---|---|
| **Tenants** | Crear y evolucionar los tenants | [Crear un entorno](./onboarding.md#crear-un-nuevo-entorno), [activar un producto](./onboarding.md#activar-un-producto) |
| **Usuarios** | Gestionar las cuentas y sus permisos | [Invitar a sus colaboradores](./onboarding.md#etapa-4-invitar-a-sus-colaboradores) |
| **Accesos** | Lista de IPs públicas autorizadas | [Añadir una dirección IP](./onboarding.md#añadir-una-dirección-ip) |
| **Registros** | Diario de actividades (trazabilidad) | [Registro](#registro---seguimiento-de-las-actividades) |
| **Soporte** | Tickets de la organización | [Soporte técnico](#acceso-al-soporte-técnico) |

El **Gestor de costes** (fuera del panel Administración) proporciona el seguimiento del consumo.

### Tenants

La página **Tenants** lista el conjunto de los tenants de la organización. Una barra de búsqueda y la paginación facilitan la navegación cuando hay muchos tenants. El botón **« Nuevo tenant »** crea un entorno: ver [Crear un nuevo entorno](./onboarding.md#crear-un-nuevo-entorno).

#### Acciones sobre un tenant

El menú de acciones de cada fila ofrece:

- **Conectarse al tenant** — define este tenant como tenant de trabajo;
- **Modificar los productos** — activa o desactiva productos en el tenant, para hacer evolucionar su alcance;
- **Copiar UUID** — copia el identificador técnico del tenant (útil para la API o un ticket de soporte).

Cada tenant tiene al menos un propietario. Las reglas (número recomendado, plazo de propagación, retiro a solicitud de soporte, permisos de un propietario) se detallan en el módulo [IAM](iam/concepts.md#gestión-de-propietarios-en-un-tenant).

:::info
Las operaciones sobre los tenants se registran en la página **Registros** (por ejemplo « *Creating tenant…* » o « *Updating features on tenant…* »).
:::

<img src={imgTenants} />

### Usuarios y permisos

La página **Usuarios** lista las cuentas de la organización. Las credenciales son **globales a la organización**; los permisos, en cambio, se definen **por tenant**. El botón **« Nuevo usuario »** invita a un colaborador: ver [Invitar a sus colaboradores](./onboarding.md#etapa-4-invitar-a-sus-colaboradores).

Para cada cuenta se muestran el **nombre**, el **correo electrónico**, el **tipo** de cuenta — **Cuenta federada** (directorio de identidad externo) o **Cuenta local** — y referencias visuales: **Propietario de la organización**, **Yo**, o **Correo no verificado** (cuenta no finalizada).

#### Herramientas de la página

- **Filtros**: por **Propietarios de la organización**, **Tipo**, **Origen** y **Estado**.
- **Exportar CSV**: exportación de la lista de usuarios y de sus accesos, útil para la auditoría.

#### Acciones sobre una cuenta

El menú de acciones ofrece, según el estado de la cuenta:

- **Añadir como propietario de organización**;
- **Reinscripción** — reenvía la invitación a una cuenta no finalizada;
- **Copiar UUID**;
- **Eliminar**.

:::note
No puede eliminarse a sí mismo.
:::

#### Propietario de organización y propietario de tenant

Son dos nociones distintas:

- el **propietario de la organización** se añade desde la página **Usuarios** (acción « Añadir como propietario de organización »); su **retiro se realiza a solicitud de soporte**;
- el **propietario de tenant** pertenece al alcance de un tenant; sus reglas se describen en el módulo [IAM](iam/concepts.md#gestión-de-propietarios-en-un-tenant).

:::info
Como **propietario de la organización**, es por defecto **propietario de todos los tenants** de la organización. En calidad de tal, dispone del conjunto de los permisos sobre cada uno de estos tenants. Por el contrario, si se le retira este rol, **no pierde** estos permisos: permanecen adquiridos sobre los tenants concernidos.
:::

<img src={imgUsers} />

<a id="accès--whitelist-ip"></a>

### Informe de consumo — Gestor de costes

El **Gestor de costes** ofrece una visión del consumo de la organización, desglosada por tenant. Propone dos pestañas.

#### Pestaña « Visión general »

Vista sintética del mes en curso:

- indicadores clave: **coste del mes en curso**, **coste del año en curso**, **número de productos activos**;
- **Coste por tenant** — distribución de los costes entre los tenants;
- **Coste actual por servicio** y **Coste actual por producto** — principales partidas de consumo.

#### Pestaña « Consumo »

Informe detallado e historizado:

- selección del **período** (mes de inicio y de fin) y del eje **« Mostrar por »**;
- vistas **Consumo mensual**, **Total**, **Pronóstico** y **Tendencia**;
- tabla desplegable por **Mes / Tenant / Servicio / Producto / Importe**, con la **tendencia** respecto al mes anterior.

:::info
El importe del mes en curso es **previsional**: se estima a partir de los días ya consumidos.
:::

<img src={imgCostsOverview} />

<img src={imgCostsConsumption} />

### Registro y soporte

- **Registros** — la página **Actividades** recoge las operaciones de lectura y escritura de la organización (pestañas **Recientes** / **Archivados**, filtros, exportación CSV) a efectos de trazabilidad. Ver la sección [Registro — Seguimiento de las Actividades](#registro---seguimiento-de-las-actividades) a continuación.
- **Soporte** — la página **Soporte** centraliza los **tickets de la organización** (indicadores, creación de ticket, filtros, exportación). La creación y el seguimiento de las solicitudes se describen en la sección [Acceso al soporte técnico](#acceso-al-soporte-técnico) a continuación.

## Panel de control del tenant

Después de haber elegido su tenant, el **Panel de control** reúne las informaciones accesibles a su usuario en forma de tarjetas. La disposición inicial presenta las alertas, el consumo, los pedidos y las actividades recientes, según sus derechos.

El botón **Personalizar** permite añadir y ajustar las tarjetas, moverlas, cambiar su anchura y distribuirlas en pestañas. La disposición se guarda para su usuario y el tenant seleccionado.

Consulte [Personalizar el panel de control](./dashboard.md) para descubrir las tarjetas, sus ajustes y el funcionamiento de la guardado.

## Acceso a las funcionalidades de usuario a través de la interfaz web

Las funcionalidades accesibles a su usuario están agrupadas en la navegación a la izquierda de la pantalla. Las entradas propuestas dependen de los productos activados y de sus permisos. Dan acceso, entre otras cosas, a:

- El __inventario__ de sus recursos,
- El __seguimiento de las operaciones__,
- La __gestión de los recursos IaaS__ (Cómputo, almacenamiento, red, ...)
- La __gestión de los recursos OpenIaaS__ (Cómputo, almacenamiento, red, ...)
- El acceso a los __servicios complementarios__ (Bastión, monitorización, ...)
- La __administración de su organización__ (Gestión de tenants, de derechos, ...)

<img src={consoleNavigation} alt="Navegación de la Consola: panel de control, gestor de costes, marketplace y productos" style={{maxWidth: 270}} />

- **Panel de control**: reúne las [tarjetas personalizables](./dashboard.md) del tenant.
- **Gestor de costes**: permite seguir el consumo.
- **Marketplace**: da acceso al catálogo y al seguimiento de los pedidos.
- **Productos**: agrupa los servicios accesibles, en particular VM Instances, VMware, OpenIaaS, OpenShift, Bare Metal, Bastión, Almacenamiento, Bases de datos, Red, IA y Colocación.
- **Administración**, más abajo en la navegación: agrupa, entre otras cosas, Soporte, Usuarios, Registros y Accesos.

## Gestión del idioma

La consola está disponible en __francés__, __inglés__. Puede cambiar el idioma de funcionamiento gracias al icono __idioma__ situado en la parte superior derecha de la pantalla.

El cambio de idioma de un usuario debe realizarse en su __'Perfil'__, en la parte superior derecha de la pantalla, en los __'Ajustes de usuario'__.

<img src={shivaProfil_006} />

La configuración se realiza para cada tenant [tenant](iam/concepts.md#tenant).

## Acceso al soporte técnico

En cualquier momento, puede contactar con __el equipo de soporte Cloud Temple__ a través del __icono 'boya'__ situado en la parte superior derecha de la pantalla. La página **Soporte** también es accesible en la sección **Administración** de la navegación.

<img src={shivaSupport} alt="Icono de boya que da acceso al soporte" />

Será guiado durante todo el proceso de solicitud de soporte.

El primer paso es la identificación del tipo de solicitud de soporte:

- Solicitar un consejo sobre el uso de un producto (fuera de incidente),
- Solicitar una asistencia en relación con su cuenta de cliente,
- Declarar un incidente o solicitar un soporte técnico.
- Solicitar la asistencia de un servicio profesional (puesta a disposición de un ingeniero Cloud Temple sobre un problema).

<img src={shivaSupport_01} />

A continuación, tiene la posibilidad de dar precisiones e incluir archivos (imagen o registros, por ejemplo).

El solicitante también puede precisar un nivel de criticidad (P1 a P5) en la descripción del ticket, en caso de un incidente de seguridad, tal como:

<img src={shivaSupportCriticities} />

__CRÍTICO (P1)__:

- Sospecha de fuga de datos sensibles
- Detección de un acceso no autorizado a sus datos
- Compromiso de sus credenciales de administración
- Indisponibilidad total de sus servicios críticos
- Comportamientos anómalos sobre datos sensibles
- Violación de datos de carácter personal

__ALTO (P2)__:

- Disfunción de los accesos de usuarios
- Anomalía en el cifrado de sus datos
- Pérdida de acceso a ciertas funcionalidades críticas
- Incoherencia en los datos
- Lentitudes mayores que impactan la actividad

__MEDIO (P3)__:

- Problema de rendimiento localizado
- Incidente sobre una función no crítica
- Error de configuración con impacto limitado
- Dificultad de acceso puntual

__BAJO (P4)__:

- Solicitud de investigación
- Anomalía sin impacto directo
- Pregunta de conformidad
- Necesidad de aclaración técnica

__SERVICIO OPERATIVO (P5)__:

- Servicio operativo sin riesgo inmediato

<img src={shivaSupport_02} />

Una vez realizada su solicitud, es posible recuperar sus solicitudes a través del __icono 'boya'__ situado en la parte superior derecha de la pantalla:

<img src={shivaSupport_03} />

## Registro - Seguimiento de las Actividades

La página de actividades está destinada a proporcionar una visibilidad completa sobre todas las operaciones de lectura y escritura realizadas dentro de la consola, garantizando así una trazabilidad y una seguridad aumentadas. Destaca las dos pestañas principales: Recientes y Archivados.

<img src={shivaLogs} />

Es posible abrir el detalle de un registro desplegando su fila.

<img src={shivaLogsDetail} />

### __Estructura de la Página__

#### __Pestañas__

- __Recientes__

- Operaciones recientes
- Seguimiento en tiempo real

- __Archivados__

- Operaciones sobre un período más largo
- Operaciones archivadas para trazabilidad y conformidad

#### __Informaciones Mostradas__

- Fecha y Hora

- Tipo de operación
  - El estado
- Usuario
- Descripción de la operación

#### __Funcionalidad__

- Búsqueda/Filtrado para operaciones específicas

### __Uso__

- __Acceso:__ permiso `activity_read`
- __Navegación:__
  - Seleccione la pestaña "Recientes" para las operaciones en tiempo real.
  - Elija "Archivados" para consultar el historial.
  - Utilice las funcionalidades de búsqueda y filtrado para localizar operaciones específicas.

#### __Nota de Conformidad__

Una vez terminada la operación, una actividad pasa a la pestaña "Archivados" entre 24 y 30 horas después de su creación. Las actividades archivadas se conservan __558 días__ (aproximadamente 18 meses), más allá del mínimo de 6 meses asociado a la calificación SecNumCloud de la Consola. Ver [Actividades](./concepts.md#actividades).

## Consulta de las últimas actualizaciones

Haga clic en **Novedades**, en la parte inferior izquierda de la navegación. Tendrá el detalle de las modificaciones para cada versión de la Consola Cloud Temple.

<img src={consoleNouveautes} alt="Botón Novedades situado en la parte inferior de la navegación" />

<a id="accès-aux-fonctionnalités-utilisateur-via-lapi"></a>
<a id="provider-terraform"></a>

## Automatizar

La API de la Consola y el provider Terraform se presentan en [Onboarding](./onboarding.md#paso-6-automatizar), y se detallan en la [documentación de la API](./api.md) y en [Terraform Provider](/terraform).
