---
title: Conceptos
---
import shivaOnboard_003 from '@site/docs/console/iam/images/shiva_onboard_003.png'
import shivaOnboard_004 from '@site/docs/console/iam/images/shiva_onboard_004.png'
import shivaOnboard_001 from '@site/docs/console/iam/images/shiva_onboard_001.png'
import shivaOnboard_005 from '@site/docs/console/iam/images/shiva_onboard_005.png'
import shivaProfil_012 from '@site/docs/console/iam/images/shiva_profil_012.png'
import shivaProfil_014 from '@site/docs/console/iam/images/shiva_profil_014.png'
import shivaProfil_015 from '@site/docs/console/iam/images/shiva_profil_015.png'
import shivaProfil_016 from '@site/docs/console/iam/images/shiva_profil_016.png'
import shivaProfil_013 from '@site/docs/console/iam/images/shiva_profil_013.png'
import shivaProfil_010 from '@site/docs/console/iam/images/shiva_profil_010.png'
import shivaProfil_009 from '@site/docs/console/iam/images/shiva_profil_009.png'
import shivaProfil_011 from '@site/docs/console/iam/images/shiva_profil_011.png'
import shivaProfil_006 from '@site/docs/console/iam/images/shiva_profil_006.png'
import shivaProfil_007 from '@site/docs/console/iam/images/shiva_profil_007.png'
import shivaTenantRessources_01 from '@site/docs/console/iam/images/shiva_tenant_ressources_01.png'

## Modelo de gestión de accesos

La gestión de accesos en la Consola se basa en dos niveles anidados:

- la __[organización](#organizaciones)__: la entidad contractual. Contiene las cuentas de usuario, la configuración de autenticación y el conjunto de sus tenants;
- el __[tenant](#tenant)__: un agrupamiento de recursos dentro de la organización. Contiene los recursos técnicos y los permisos de los usuarios.

Entre ambos se sitúa un __perímetro común__: la identidad del usuario. Una cuenta se crea una sola vez en la organización y luego se utiliza en todos los tenants a los que tiene acceso.

### Quién gestiona qué

| Objeto gestionado                                     | Organización                                  | Tenant                                             |
| ----------------------------------------------------- | --------------------------------------------- | -------------------------------------------------- |
| Contrato y facturación                                | Sí                                            | Informe de consumo por tenant                      |
| Mecanismo de autenticación (local, SSO)               | Sí                                            | No (heredado de la organización)                   |
| Ciclo de vida de las cuentas (invitación, eliminación) | Sí                                           | No (las cuentas son globales para la organización) |
| __Permisos de los usuarios__                          | __No__                                        | __Sí, tenant por tenant__                          |
| __Designación de un propietario__                     | __Sí__ (propietario de la organización)       | __Sí__ (propietario del tenant)                    |
| Recursos técnicos (cómputo, almacenamiento, red)      | No                                            | Sí                                                 |
| Direcciones IP autorizadas                            | Sí (lista única de la organización)           | Gestionable desde un tenant, pero la lista modificada es la de la organización |

:::info[A tener en cuenta]
Los permisos __nunca__ se configuran a nivel de la organización: se definen tenant por tenant. En cambio, el nivel de organización permite designar a un usuario como __propietario de la organización__.
:::

## Perímetro común: la cuenta de usuario

Las cuentas de acceso a la Consola se crean por invitación de la cuenta maestra del patrocinador (independientemente del repositorio de autenticación).
Las credenciales son globales para su [Organización](#organizaciones): un usuario dispone de una única cuenta, independientemente del número de tenants en los que interviene.

*__Nota :__ [La federación de identidades se gestiona a nivel de organización](#mecanismos-de-autenticación)*

Las acciones descritas a continuación corresponden a la cuenta en sí, independientemente del tenant al que esté conectado.

### Actualizar su perfil

Esta acción solo está disponible para una cuenta local (no SSO).

Seleccione en su __'Perfil'__, en la esquina superior derecha de la pantalla, luego __'Configuración de usuario'__ y seleccione la acción __'Actualizar su perfil'__.

A continuación, acceda a su bandeja de correo electrónico y haga clic en el enlace generado por la Consola. Simplemente siga los pasos para actualizar su perfil.

__Advertencia__: Asegúrese de que la solicitud de actualización del perfil haya sido iniciada por usted. Notifique cualquier solicitud que no provenga de usted mediante un ticket de soporte.

<img src={shivaProfil_014} />

### Restablecimiento de la contraseña

Esta acción solo está disponible para una cuenta local (no SSO).

Seleccione en su __'Perfil'__, en la parte superior derecha de la pantalla, luego __'Configuración de usuario'__ y seleccione la acción __'Restablecer contraseña'__.

A continuación, diríjase a su buzón de correo y haga clic en el enlace generado por la Consola. Simplemente siga los pasos para actualizar su contraseña.

__Advertencia__: Asegúrese de que la solicitud de restablecimiento de su contraseña la haya iniciado usted mismo. Notifique cualquier solicitud que no provenga de usted mediante un ticket de soporte.

<img src={shivaProfil_015} />

### Restablecimiento de la autenticación de doble factor

Esta acción solo está disponible para una cuenta local (no SSO).

Seleccione en su __'Perfil'__, en la parte superior derecha de la pantalla, luego __'Configuración de usuario'__ y seleccione la acción __'Restablecer MFA'__.

A continuación, diríjase a su buzón de correo y haga clic en el enlace generado por la Consola. Simplemente siga los pasos para actualizar su autenticación de doble factor.

__Advertencia__: Asegúrese de ser el originador de la solicitud de restablecimiento de su autenticación de doble factor. Informe de cualquier solicitud que no provenga de usted a través de un ticket de soporte.

<img src={shivaProfil_016} />

### Cambiar el idioma de un usuario

El cambio de idioma de un usuario debe realizarse en su __'Perfil'__, en la parte superior derecha de la pantalla, en los __'Ajustes de usuario'__.

<img src={shivaProfil_006} />

La configuración se aplica a cada tenant [Tenant](#tenant).

### Suscripción a notificaciones temáticas

La gestión de suscripciones permite recibir correos electrónicos relacionados con las temáticas activadas, que se enviarán automáticamente cuando se produzcan los eventos correspondientes.

Se accede desde el perfil de usuario, en la pestaña "Mis suscripciones":

<img src={shivaProfil_007} />

 Por ejemplo, en caso de incidente, se generarán notificaciones por correo electrónico específicas para esta temática.

La lista de temáticas disponibles puede evolucionar y enriquecerse progresivamente para adaptarse a las necesidades y cambios en nuestro entorno operativo.

### Cerrar sesión

La desconexión de un usuario debe realizarse en su __'Perfil'__, en la esquina superior derecha de la pantalla, y luego en __'Cerrar sesión'__.

<img src={shivaProfil_009} />
<img src={shivaProfil_011} />

Se realiza una desconexión automática al expirar el token de sesión (JWT Token).

## Organizaciones

La organización está vinculada a su __cuenta patrocinadora__ y al __contrato de Cloud Temple asociado__. Representa su entidad (empresa, departamento, equipo, ...) que mantiene la relación contractual entre Cloud Temple y usted.

### Principio de una organización

La organización tiene cuatro grandes roles:

- Representa __la entidad contractual__ para los aspectos de seguimiento y facturación,
- Define __la configuración global del mecanismo de autenticación__: la autenticación puede ser local a nivel de la Consola o remota a través de un servicio de federación de identidades,
- Gestiona la totalidad de las __cuentas de usuario__,
- __Federar los tenants__ (Producción, Preproducción, Dev, Aplicación 1, Aplicación 2, ...) que defina para las necesidades de su arquitectura Cloud.

Los roles (derechos/permisos) de los usuarios son configurables para cada tenant definido en su organización. Por ejemplo, una cuenta puede estar autorizada a solicitar recursos en un tenant, pero no en otro.

### Lo que se gestiona a nivel de la organización

El perímetro de la organización abarca:

- el __mecanismo de autenticación__ común a todas las cuentas,
- el __ciclo de vida de las cuentas de usuario__: invitación, reinscripción, eliminación,
- la __designación de los propietarios de la organización__,
- la __lista de tenants__ de su arquitectura,
- las __direcciones IP autorizadas__ para acceder a la Consola, una lista única válida para todos los tenants.

:::warning[Los permisos no se gestionan aquí]
La página __'Usuarios'__ de la organización permite crear una cuenta, designarla como propietaria y eliminarla. __No__ permite asignar permisos: estos son propios de cada tenant y se configuran desde el tenant correspondiente (consulte [Asignación de permisos en un tenant](#asignación-de-permisos-en-un-tenant)).
:::

### Mecanismos de autenticación

La Consola permite, a nivel de organización, __la configuración del mecanismo de autenticación__. Puede
utilizar el repositorio local de autenticación de la Consola o bien conectar su organización con uno
de sus repositorios de autenticación.

Se admiten los siguientes repositorios externos:

- Repositorios compatibles con __OpenID Connect__,
- Repositorios compatibles con __SAML__,
- __Microsoft ADFS__
- __Microsoft EntraID__ (Microsoft Azure Active Directory)
- Amazon AWS Cognito
- Okta
- Auth0
- KeyCloak

:::info[Importante]
Se requiere una dirección de correo electrónico para todas las cuentas procedentes de una federación de identidades. Las cuentas creadas sin dirección de correo electrónico no podrán iniciar sesión y podrían eliminarse automáticamente.
:::

### Creación de una cuenta de usuario en su organización

La creación de una cuenta de usuario en su organización se realiza mediante invitación. Para invitar a un usuario a una [Organización](#organizaciones), vaya al menú __'Administración'__ en la barra verde a la izquierda de su pantalla y luego al submenú __'Usuarios'__.

Haga clic en el botón __'Nuevo Usuario'__ desde la página de usuarios.

<img src={shivaOnboard_003} />

A continuación, indique la dirección de correo electrónico del usuario

<img src={shivaOnboard_004} />

El usuario recibirá entonces un correo de verificación.

<img src={shivaOnboard_001} />

Una vez completada la verificación, el usuario podrá iniciar sesión en la consola.

Por defecto, __un usuario recién creado no tiene ningún derecho__. Por lo tanto, es necesario otorgarle a continuación los permisos necesarios para su actividad, __en cada tenant__ en el que deba intervenir.

### Gestión de los propietarios de la organización

El __propietario de la organización__ es el único rol asignable a nivel de la organización. Es distinto del [propietario de un tenant](#gestión-de-propietarios-en-un-tenant).

- La designación se realiza desde la página __'Usuarios'__ del panel de Administración, mediante el menú de acciones de la fila del usuario.
- Este rol da acceso a la __vista de organización__: seguimiento contractual, lista de tenants, gestión de las cuentas.
- No se trata de un permiso granular: no hay ningún permiso de tipo `read` / `write` que asignar a nivel de la organización.
- Un usuario __'Propietario'__ no puede ser eliminado.

### Reinscripción de un usuario

Cuando un usuario ha sido provisionado pero no ha validado su inscripción dentro del plazo de expiración del correo electrónico enviado por la Consola, ya no puede confirmar su inscripción. En ese caso, es posible reenviarle un enlace para que renueve su primera inscripción.

La reinscripción de un usuario debe realizarse en la pestaña __'Usuario'__ del panel de Administración, en la parte inferior izquierda de la pantalla.

Seleccione el usuario que desea reinscribir y haga clic en el botón de acción al final de la fila, luego __'Reinscripción'__.

__Advertencia__: Asegúrese de ser el originador de la solicitud de reinscripción de su cuenta de usuario. Por favor, notifique cualquier solicitud que no provenga de usted a través de un ticket de soporte.

<img src={shivaProfil_012} />

### Eliminación de un usuario

La eliminación de un usuario debe realizarse en la pestaña __'Usuario'__ del panel de Administración, en la parte inferior izquierda de la pantalla.

Seleccione el usuario que desea eliminar y haga clic en el botón de acción al final de la fila, luego en __'Eliminar'__.

<img src={shivaProfil_013} />
<img src={shivaProfil_010} />

Nota: No puede eliminarse a sí mismo y no puede eliminar a un usuario __'Propietario'__.

## Tenant

El tenant es un __agrupamiento de recursos dentro de una organización__. Una [Organización](#organizaciones) tiene al menos un tenant (llamado __tenant por defecto__, que puede ser renombrado). Por lo general, se utilizan varios tenants para segmentar responsabilidades o perímetros técnicos.

Por ejemplo:

- Un tenant __Producción__
- Un tenant __Preproducción__
- Un tenant __Pruebas__
- Un tenant __Validación__

Pero también es posible organizar las cosas con una __vista de aplicación__ o por __criticidad__:

- Un tenant __Aplicación 1__ o __Criticidad 1__
- Un tenant __Aplicación 2__ o __Criticidad 2__
- ...

Los recursos técnicos solicitados se asignan a un tenant específico y no se comparten con otros tenants. Por ejemplo, un clúster de hipervisor y las redes L2 asociadas solo están disponibles en 1 tenant.
En cuanto a las redes, es posible solicitar redes __'cross tenant'__ para garantizar la continuidad de red entre los tenants.

Es posible evolucionar la arquitectura añadiendo o eliminando tenants.

Ningún producto se activa de forma predeterminada. Usted elige los productos del tenant __ya en el formulario de creación__, y modifica este perímetro en cualquier momento mediante __'Modificar los productos'__.

Los productos de infraestructura históricos (IaaS) siguen solicitándose por referencia:

| Referencia de pedido                                       | Unidad   | SKU                     |
|------------------------------------------------------------|----------|-------------------------|
| TENANT - *(REGION)* - Activación de un tenant              | 1 tenant | csp:tenant:v1           |
| TENANT - *(REGION)* - Activación de una zona de disponibilidad | 1 tenant | csp:(region):iaas:az:v1 |

### Lo que se gestiona a nivel del tenant

El perímetro del tenant abarca:

- los __recursos técnicos__ solicitados y desplegados,
- los __permisos de los usuarios__ sobre esos recursos,
- la __designación de los propietarios del tenant__,
- la __gestión de las direcciones IP autorizadas__, cuyo alcance es la organización,
- el __seguimiento del consumo__ de los recursos.

Los permisos de los usuarios deben definirse en cada tenant. Así, una cuenta puede estar autorizada a solicitar recursos en un tenant, pero no en otro. Por lo tanto, cada organización debe reflexionar cuidadosamente sobre los tenants deseados: este punto suele tratarse en el taller de inicialización, durante la creación de la organización.

### Asignación de permisos en un tenant

La gestión de los derechos de un usuario se realiza desde la página de usuarios, __tenant por tenant__.

<img src={shivaOnboard_003} />

Por defecto, un usuario no tiene derechos. Por lo tanto, es necesario que el administrador que realizó la invitación le otorgue los derechos necesarios para su actividad. Basta con hacer clic en el menú __'Acciones'__ del usuario y elegir la opción __'Modificar'__.

Aparece entonces el menú de activación de derechos:

<img src={shivaOnboard_005} />

La configuración de los permisos debe repetirse para cada [Tenant](#tenant) de la [Organización](#organizaciones) en el que el usuario deba intervenir: no existe una asignación global a nivel de la organización.

La lista de permisos y su definición está disponible [aquí](#permisos).

### Gestión de propietarios en un tenant

Cada tenant cuenta con al menos un propietario, garantizando así una responsabilidad clara y una gestión eficiente de los recursos asociados. Además, es posible declarar varios propietarios en un mismo tenant, lo que permite una colaboración y una toma de decisiones compartida. A continuación, encontrará información importante a tener en cuenta durante la gestión de estos propietarios.

El propietario de un tenant es un rol distinto del [propietario de la organización](#gestión-de-los-propietarios-de-la-organización): asume la responsabilidad de un perímetro de recursos, no de la relación contractual.

#### Información importante sobre la gestión de propietarios

#### 1. Número de propietarios

- No existe ningún límite técnico respecto al número de propietarios que se pueden definir en el inquilino.

- La interfaz de gestión (IHM) muestra una advertencia cuando hay más de 3 propietarios, con el fin de recomendar limitar el número de propietarios por motivos de seguridad y una gestión óptima de los accesos.

#### 2. Adición de un nuevo propietario

- Al añadir un nuevo propietario, la actualización de sus permisos puede tardar hasta 60 minutos.

- Este tiempo de propagación es normal y permite asegurar que los permisos de acceso se apliquen correctamente a todos los servicios y recursos asociados.

#### 3. Permisos de un propietario

- Al propietario se le asignarán todos los permisos relacionados con los productos activados en su tenant.

- No es posible modificar los permisos de un propietario.

#### 4. Retiro de un propietario

- Para retirar a un propietario del tenant, el usuario debe enviar una solicitud al soporte.

- Este procedimiento garantiza que las modificaciones de los permisos de acceso se realicen de manera segura y conforme a las buenas prácticas de gestión de accesos.

### Autorización de acceso a la Consola: IP autorizadas

El acceso a la consola de gestión cloud está estrictamente limitado a las direcciones IP previamente autorizadas, en cumplimiento con los requisitos de la certificación SecNumCloud. Esta restricción garantiza un nivel de seguridad reforzado al permitir el acceso únicamente a usuarios procedentes de rangos de IP especificados, minimizando así los riesgos de acceso no autorizado y protegiendo la infraestructura cloud según los estándares de seguridad más elevados.

Nota: *La eliminación de una IP autorizada se realiza mediante una solicitud de soporte en la consola Cloud Temple.*

### Consumo de recursos en un inquilino

Es posible visualizar los recursos cloud consumidos dentro de un inquilino, lo que ofrece una vista detallada del uso de los distintos servicios desplegados. Esta funcionalidad permite a los usuarios seguir en tiempo real el consumo de sus recursos, identificar los servicios más utilizados y optimizar su uso según las necesidades.

En el menú **Gestor de costos**, abra la pestaña "Informe de consumo" y seleccione el período de tiempo deseado. De esta forma, podrá visualizar en detalle el consumo de recursos cloud en el período definido, lo que le permitirá analizar el uso de los servicios y optimizar su gestión en consecuencia:

<img src={shivaTenantRessources_01} />

## Permisos

La Consola permite una gestión granular de los derechos de los usuarios de una organización, con una __segregación por tenant__.
Inicialmente, es la cuenta principal del cliente la que permite la configuración inicial de las cuentas y los permisos asociados.
Posteriormente, el permiso `iam_write` permite a una cuenta administrar los permisos de otros usuarios, en el tenant en el que se le haya concedido.

### Permisos disponibles para los usuarios de su organización

Cuando se crea un usuario, no tiene ningún permiso. Los permisos se asignan uno por uno, para cada usuario y para cada tenant de su organización.

Se aplican de forma conjunta: para realizar una acción, un usuario debe disponer de todos los permisos que esta requiere. Cada permiso cubre sus propias acciones, sin superposición con los demás, salvo excepción indicada. Por ejemplo, las acciones sobre los snapshots de una máquina virtual las habilitan tanto el permiso de tipo `snapshot` como el permiso de tipo `management` de la misma oferta.

__Estos son permisos, no roles.__ Para modificar una configuración, se necesitan por tanto a la vez el permiso de tipo `read` y el permiso de tipo `write` correspondientes.

Los principales tipos de permiso se reconocen por el sufijo de su nombre:

| Tipo                    | Lo que autoriza el permiso                                                                                                                                          |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `read`                  | Consulta de los recursos, sin posibilidad de modificación                                                                                                           |
| `write`                 | Modificación de las configuraciones                                                                                                                                 |
| `management`            | Gestión avanzada de los recursos                                                                                                                                    |
| `console_access`        | Conexión a la consola de los recursos (acceso de tipo PMAD)                                                                                                         |
| `virtual_machine_power` | Gestión de la alimentación de una máquina virtual                                                                                                                   |
| `snapshot`              | Creación, eliminación y restauración de los snapshots de una máquina virtual, y modificación de su nombre y de su descripción en las ofertas IaaS VMware y OpenIaaS |

Un permiso de tipo `snapshot` no otorga ningún derecho sobre la propia máquina virtual. La consulta de los snapshots corresponde al permiso de tipo `read`.

:::warning[Restauración de un snapshot]
Restaurar un snapshot devuelve la máquina virtual al estado del snapshot: los datos escritos desde entonces se pierden. Por lo tanto, un permiso de tipo `snapshot` sigue siendo un derecho sensible.
:::

Última actualización el: 01/12/2026

| Nombre del permiso                            | Descripción del permiso                                                                                                                |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| activity_read                                 | Consulta de los registros y de las actividades                                                                                         |
| activity_write                                | Gestión de los registros y de las actividades                                                                                          |
| backup_iaas_opensource_read                   | Oferta OpenIaaS - Consulta de los recursos de copia de seguridad                                                                       |
| backup_iaas_opensource_write                  | Oferta OpenIaaS - Modificación de los recursos de copia de seguridad                                                                   |
| backup_iaas_spp_read                          | Oferta VMware - Consulta de los recursos de copia de seguridad                                                                         |
| backup_iaas_spp_write                         | Oferta VMware - Modificación de los recursos de copia de seguridad                                                                     |
| baremetal_console_access                      | Oferta Bare Metal - Apertura de la consola de un servidor Bare Metal                                                                   |
| baremetal_management                          | Oferta Bare Metal - Gestión de los servidores Bare Metal                                                                               |
| baremetal_read                                | Oferta Bare Metal - Consulta de los servidores Bare Metal                                                                              |
| bastion_console_access                        | Oferta Bastion - Acceso a la consola (SSH, RDP) de un recurso protegido por una appliance Bastion                                      |
| bastion_read                                  | Oferta Bastion - Consulta de los recursos Bastion                                                                                      |
| bastion_write                                 | Oferta Bastion - Gestión de los recursos Bastion (appliances, sesiones, etc.)                                                          |
| billing_read                                  | Consulta de los paneles de consumo                                                                                                     |
| compute_iaas_opensource_console_access        | Oferta OpenIaaS - Apertura de la consola de una máquina virtual                                                                        |
| compute_iaas_opensource_infrastructure_read   | Oferta OpenIaaS - Consulta de los datos avanzados de los recursos de Xen Orchestra                                                     |
| compute_iaas_opensource_infrastructure_write  | Oferta OpenIaaS - Gestión avanzada de los recursos de Xen Orchestra                                                                    |
| compute_iaas_opensource_management            | Oferta OpenIaaS - Gestión de las máquinas virtuales, incluidos sus snapshots                                                           |
| compute_iaas_opensource_read                  | Oferta OpenIaaS - Consulta de las máquinas virtuales                                                                                   |
| compute_iaas_opensource_replication_recover   | Oferta OpenIaaS - Gestión de la replicación                                                                                            |
| compute_iaas_opensource_snapshot              | Oferta OpenIaaS - Creación, modificación, eliminación y restauración de los snapshots de una máquina virtual                           |
| compute_iaas_opensource_virtual_machine_power | Oferta OpenIaaS - Gestión de la alimentación de una máquina virtual                                                                    |
| compute_iaas_vmware_console_access            | Oferta VMware - Apertura de la consola de una máquina virtual                                                                          |
| compute_iaas_vmware_infrastructure_read       | Oferta VMware - Consulta de los datos avanzados de los recursos VMware (reglas de afinidad y de antiafinidad, configuración DRS, etc.) |
| compute_iaas_vmware_infrastructure_write      | Oferta VMware - Gestión avanzada de los recursos VMware                                                                                |
| compute_iaas_vmware_management                | Oferta VMware - Gestión de las máquinas virtuales, incluidos sus snapshots y su cifrado                                                |
| compute_iaas_vmware_read                      | Oferta VMware - Consulta de las máquinas virtuales                                                                                     |
| compute_iaas_vmware_snapshot                  | Oferta VMware - Creación, modificación, eliminación y restauración de los snapshots de una máquina virtual                             |
| compute_iaas_vmware_virtual_machine_power     | Oferta VMware - Gestión de la alimentación de una máquina virtual                                                                      |
| console_public_access_read                    | Consulta de las direcciones IP autorizadas para acceder a la Consola                                                                   |
| console_public_access_write                   | Adición de direcciones IP autorizadas para acceder a la Consola                                                                        |
| dbaas_read                                    | DBaaS - Consulta del catálogo, las instancias, las bases de datos, las cuentas SQL y las métricas |
| dbaas_write                                   | DBaaS - Gestión de instancias, bases de datos, accesos de red y cuentas SQL, incluida la recuperación de contraseñas |
| documentation_read                            | Consulta de la documentación alojada en Confluence                                                                                     |
| housing_read                                  | Consulta de los recursos de colocation                                                                                                 |
| iam_offline_access                            | Creación y eliminación de los tokens de acceso personales (PAT)                                                                        |
| iam_read                                      | Consulta de los derechos de los usuarios                                                                                               |
| iam_write                                     | Gestión de los derechos de los usuarios                                                                                                |
| incident_management                           | Gestión de los incidentes                                                                                                              |
| incident_read                                 | Consulta de los incidentes                                                                                                             |
| intervention_read                             | Consulta de los cambios y de las puestas en producción previstos en la plataforma                                                      |
| inventory_read                                | Consulta del inventario                                                                                                                |
| inventory_write                               | Gestión del inventario                                                                                                                 |
| metric_read                                   | Consulta de los datos de estado de las máquinas virtuales y de los hosts                                                               |
| monitoring_read                               | Consulta del monitoring                                                                                                                |
| monitoring_write                              | Gestión del monitoring                                                                                                                 |
| network_read                                  | Consulta de los recursos de red                                                                                                        |
| network_write                                 | Gestión de los recursos de red                                                                                                         |
| object-storage_iam_management                 | Oferta Object Storage - Gestión de las cuentas de almacenamiento S3                                                                    |
| object-storage_read                           | Oferta Object Storage - Consulta de los buckets y de su configuración                                                                  |
| object-storage_write                          | Oferta Object Storage - Modificación de los buckets y de su configuración                                                              |
| openshift_management                          | Oferta OpenShift - Conexión a las plataformas OpenShift del tenant                                                                     |
| order_read                                    | Consulta de los pedidos de infraestructura                                                                                             |
| order_write                                   | Creación de pedidos de infraestructura                                                                                                 |
| public_cloud_vm_instances_console_access      | Oferta VM Instances - Apertura de la consola de una máquina virtual                                                                    |
| public_cloud_vm_instances_management          | Oferta VM Instances - Gestión de las máquinas virtuales, incluidos sus snapshots                                                       |
| public_cloud_vm_instances_read                | Oferta VM Instances - Consulta de las máquinas virtuales                                                                               |
| public_cloud_vm_instances_snapshot            | Oferta VM Instances - Creación, eliminación y restauración de los snapshots de una máquina virtual                                     |
| support_management                            | Consulta de todos los tickets de soporte del tenant                                                                                    |
| support_read                                  | Consulta de sus propios tickets de soporte en el tenant                                                                                |
| support_write                                 | Creación de un ticket de soporte en el tenant                                                                                          |
| tag_read                                      | Consulta de las etiquetas, excepto las etiquetas RTMS                                                                                  |
| tag_write                                     | Gestión de las etiquetas, excepto las etiquetas RTMS                                                                                   |
| ticket_comment_read                           | Consulta de los comentarios de los tickets                                                                                             |
| ticket_comment_write                          | Gestión de los comentarios de los tickets                                                                                              |
| ticket_read                                   | Consulta de los tickets                                                                                                                |
| ticket_write                                  | Gestión de los tickets                                                                                                                 |
| vpc_read                                      | Oferta VPC - Consulta de los recursos de red VPC                                                                                       |
| vpc_write                                     | Oferta VPC - Gestión de los recursos de red VPC                                                                                        |
