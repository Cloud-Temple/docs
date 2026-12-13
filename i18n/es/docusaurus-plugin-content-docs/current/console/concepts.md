---
title: Conceptos de la Consola
---

## Presentación

La **Consola Cloud Temple** es el punto de entrada a los productos Cloud Temple que integra: cómputo, almacenamiento, red, seguridad, IA y otros. Algunos servicios gestionados (Kubernetes gestionado, bases de datos gestionadas, AIOps) se suscriben a través de los equipos de Cloud Temple y no se administran desde la Consola. En ella solicita y gestiona sus recursos en libre servicio, gestiona las identidades y los accesos, sigue sus operaciones y abre sus solicitudes de soporte.

Está diseñada *API-first*: la interfaz web se apoya en la API pública, que puede utilizar directamente, con el provider Terraform o con el servidor MCP.

Está dirigida a los equipos informáticos que administran su plataforma, a los equipos DevOps que la automatizan, a los equipos de seguridad y cumplimiento que controlan los accesos y la trazabilidad, y a los equipos de producción que siguen las operaciones.

El modelo sobre el que se basa la Consola (organización, tenants, usuarios y permisos) se describe en la sección Arquitectura; su documentación de referencia es el módulo [IAM](./iam/concepts.md).

## Ventajas

| Ventaja | Descripción |
|---|---|
| Punto de entrada único | Los recursos de los productos integrados en la Consola en un mismo portal, con un único conjunto de credenciales. |
| Libre servicio | Crea, configura y elimina sus recursos en cualquier momento, sin intervención de Cloud Temple. |
| Automatización | La plataforma se administra por API o con Terraform, con configuraciones versionables e integrables en sus cadenas CI/CD. |
| Seguridad y trazabilidad | Accesos filtrados por dirección IP, doble factor, permisos por tenant y registro de acciones. |

## Funcionalidades

| Funcionalidad | Descripción |
|---|---|
| Consola web | Panel de control, inventario de recursos, comandos en libre servicio, acceso a los productos suscritos integrados en la Consola. |
| Gestión de identidades y accesos | Organización, tenants, usuarios y permisos: ver el módulo [IAM](./iam/concepts.md). |
| API REST | API documentada en formato OpenAPI 3.0, consultable desde la Consola: ver la [API de la Consola](./api.md). |
| Provider Terraform | Provider `Cloud-Temple/cloudtemple`, publicado en el Terraform Registry: ver el [provider Terraform](../terraform/terraform.md). |
| Servidor MCP | Conexión de un cliente de IA compatible con MCP (*Model Context Protocol*) a su tenant, para consultar su entorno. |
| Seguimiento de operaciones | [Operaciones planificadas e incidentes](./status.md), [registro de actividades](#actividades). |
| Soporte | Creación y seguimiento de solicitudes de soporte desde la Consola. |

## Arquitectura

### Organización y tenants

Toda la plataforma se basa en dos niveles.

**La organización** representa su entidad: empresa, departamento o equipo. Soporta su contrato y su facturación, y reúne todas las cuentas de usuarios. Define también el mecanismo de autenticación común a estas cuentas: local en la Consola, o federado en su propio directorio.

**El tenant** es un entorno de trabajo dentro de la organización. Una organización cuenta al menos con uno. Los recursos solicitados se asignan a un tenant concreto y no se comparten con los demás tenants.

```
Votre organisation
├── Tenant « production »
├── Tenant « recette »
└── Tenant « lab »
```

La división en tenants le corresponde a usted: por entorno (producción, preproducción), por aplicación o por criticidad. Puede añadir tenants en cualquier momento, y ningún producto se activa de oficio: usted elige los de cada tenant. El detalle está en [Organizaciones](./iam/concepts.md#organizaciones) y [Tenant](./iam/concepts.md#tenant).

Los recursos de un tenant se despliegan en [regiones y zonas de disponibilidad](../additional_content/concepts_regional.md).

### Usuarios y permisos

Las **credenciales** de un usuario son globales a la organización. Sus **permisos**, en cambio, se definen tenant por tenant: una cuenta puede estar autorizada a solicitar recursos en un tenant, pero no en otro.

Hay dos roles que distinguir:

- el **propietario de la organización** gestiona las cuentas, los tenants y las direcciones IP autorizadas. Es por defecto propietario de todos los tenants de la organización;
- el **propietario de un tenant** recibe el conjunto de permisos asociados a los productos activados en ese tenant.

Una misma persona puede ostentar ambos roles. Las reglas completas están en [Asignación de permisos en un tenant](./iam/concepts.md#asignación-de-permisos-en-un-tenant) y la [lista de permisos](./iam/concepts.md#permisos).

### La interfaz y la API

Todo lo que hace en la Consola también es posible a través de su [API](./api.md). Se autentica mediante una **clave de API** (*Personal Access Token*), vinculada a un tenant y al usuario que la creó. El [provider Terraform](../terraform/terraform.md), que administra su plataforma *as code*, se autentifica también con credenciales de API generadas desde la Consola.

### Actividades

Cada operación realizada desde la Consola o por la API genera una **actividad**: las escrituras (creación, modificación, eliminación) como las lecturas. El conjunto de actividades forma el registro de la Consola. Lo consulta en el menú **Logs** con el permiso `activity_read`, o por la [API](./api.md#las-actividades).

El registro anota en particular la eliminación de un usuario y las modificaciones de sus permisos, incluido el retiro de un permiso.

Para una escritura, la actividad sirve también para seguir el avance de la operación: la API devuelve su identificador en cuanto la solicitud es aceptada.

#### Recientes y Archivadas

El registro presenta dos pestañas:

- **Recientes**: las actividades en curso y las más recientes;
- **Archivadas**: el historial. Una vez terminada la operación, con éxito o con fallo, la actividad pasa allí entre 24 y 30 horas después de su creación, o en las 6 horas que siguen al fin de una operación más larga.

Las actividades archivadas se conservan **558 días** (aproximadamente 18 meses) a partir de su archivado. Estas duraciones están fijadas por Cloud Temple, son idénticas para todos los tenants y no son configurables.

#### Contenido de una actividad

| Información | Descripción |
|---|---|
| Identificador | Identificador único (UUID) de la actividad. |
| Tenant | Tenant u organización sobre la que recae la operación. |
| Iniciador | Identificador del usuario origen de la operación. |
| Tipo de operación | Lectura (`read`) o escritura (`write`). |
| Módulo | Producto afectado, por ejemplo `ComputeActivity`, `IAMActivity` o `BackupActivity`. |
| Descripción y etiquetas | Etiqueta de la operación y palabras clave asociadas. |
| Recursos afectados | Identificadores y tipos de los recursos visados por la operación. |
| Fecha de creación | Fecha y hora de la solicitud. |
| Estado | En espera, en curso (con su progreso), terminada (con su resultado, por ejemplo el identificador del recurso creado) o en fallo (con el motivo). Se indican las fechas de inicio y de fin. |

El modelo completo se describe en la [API de la Consola](./api.md#las-actividades).

Las actividades trazan las operaciones realizadas en la Consola y su API. No cubren los eventos de la infraestructura subyacente.

## Regiones y zonas de disponibilidad

La Consola y la API están alojadas en Francia. Administran los recursos de sus tenants, desplegados en las regiones y zonas de disponibilidad propias de cada producto.

## Características técnicas

### Interfaz

La Consola está disponible en francés, inglés, alemán, español e italiano.

### API y provider Terraform

- La API sigue el formato OpenAPI 3.0; su documentación interactiva es accesible desde la Consola. Cada solicitud de escritura genera una [actividad](./api.md) que permite seguir su estado.
- El provider Terraform es compatible con Terraform 1.0 y versiones posteriores, así como con OpenTofu.

### Servidor MCP

El servidor MCP se apoya en la API pública y repite sus controles: autenticación por token de acceso personal, permisos, filtrado por dirección IP y registro de acciones. Un cliente de IA solo actúa dentro del límite de los permisos del token utilizado.

### Límites

- Los límites de caudal de la API están definidos por producto; más allá, la API responde con un error HTTP 429: ver la [API de la Consola](./api.md).

## Seguridad y cumplimiento

### Acceder a la Consola

El acceso a la Consola está protegido en dos niveles:

- **las direcciones IP autorizadas**: solo las direcciones IP públicas declaradas por su organización pueden conectar con la Consola. La lista es única para toda la organización, sea cual sea el tenant desde el que se modifica;
- **el doble factor**: es obligatorio para todas las cuentas de la Consola. Si su organización está federada en su propio directorio, ver los [mecanismos de autenticación](./iam/concepts.md#mecanismos-de-autenticación).

El procedimiento se describe en [Conectarse y asegurar sus accesos](./onboarding.md#etapa-2-conectarse-y-proteger-sus-accesos).

### Trazabilidad

Cada operación, en lectura como en escritura, se registra en forma de [actividad](#actividades): identidad del iniciador, fecha, tipo de operación y estado. Las actividades archivadas se conservan 558 días (aproximadamente 18 meses), más allá del mínimo de 6 meses asociado a la calificación SecNumCloud de la Consola.

### Certificaciones

La Consola está certificada HDS e ISO 27001, e incluida en los servicios calificados SecNumCloud y conformes C5.

## Reversibilidad

La Consola y la API no almacenan sus datos aplicativos: conservan las metadatos de configuración y los registros.

- **Configuraciones Terraform**: sus archivos de configuración y su archivo de estado (*state*) le pertenecen.
- **Registros de actividad**: exportables en formato CSV desde el menú **Logs** de la Consola o recuperables por la [API](./api.md#las-actividades).

**Antes del cierre del servicio**, exporte usted mismo sus registros de actividad si desea conservar una copia. En el menú **Logs**, haga clic en **Exportar CSV** en cada pestaña de la que desee conservar los datos (**Recientes**, **Archivadas**). Los registros del ámbito afectado se eliminan al cierre del servicio y no son recuperables después.

## Tarificación

La Consola, la API, el servidor MCP y el provider Terraform están incluidos sin coste adicional en toda suscripción Cloud Temple. Los recursos que solicita se facturan según el tarifa de cada producto. Ver la página de producto del sitio Cloud Temple:
[Consola – API – Provider Terraform](https://www.cloud-temple.com/produits/console-api-provider-terraform/).
