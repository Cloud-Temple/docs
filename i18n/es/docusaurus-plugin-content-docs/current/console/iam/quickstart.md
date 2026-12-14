---
title: Preguntas frecuentes sobre IAM
---
import shivaOnboard_001 from '@site/docs/console/iam/images/shiva_onboard_001.png'

# Preguntas frecuentes sobre IAM

Las preguntas habituales sobre las cuentas, los permisos y el acceso a la Consola. Los procedimientos paso a paso están en [Onboarding](../onboarding.md); la referencia completa está en los [conceptos IAM](concepts.md).

<a id="tenant"></a>
<a id="création-dun-tenant"></a>
<a id="selection-dun-tenant"></a>

## ¿Cómo crear o elegir un tenant?

La creación de un tenant se realiza __en autoservicio__ desde la Consola, sin solicitud de servicio previa: __'Administración > Tenants'__, botón __'Nuevo tenant'__. El tenant de trabajo se selecciona desde el __selector de tenant__ de la barra superior.

Ver [Elegir o crear un entorno](../onboarding.md#etapa-3-elegir-o-crear-un-entorno).

*__Nota:__ Los recursos de un tenant le son propios y no se comparten con otros tenants.*

La supresión de un tenant elimina automáticamente los permisos asignados sobre dicho tenant y elimina los tokens de acceso personal (PAT) que le están asociados. Las cuentas de usuario y sus permisos sobre otros tenants se conservan.

<a id="comptes-daccès-à-la-console"></a>
<a id="création-dun-compte-utilisateur-dans-votre-organisation"></a>

## ¿Cómo añadir un usuario?

Por invitación, desde __'Administración > Usuarios'__, botón __'Nuevo usuario'__. Las credenciales son globales para su [organización](concepts.md#organizaciones), independientemente del directorio de autenticación.

*__Nota__ : Para añadir un usuario, debe poseer el permiso __'iam_write'__.*

Ver [Invitar a sus colaboradores](../onboarding.md#etapa-4-invitar-a-sus-colaboradores) y la [referencia](concepts.md#creación-de-una-cuenta-de-usuario-en-su-organización).

<a id="affectation-des-permissions-à-un-utilisateur"></a>

## ¿Cómo añadir un permiso?

Por defecto, un usuario no tiene ningún derecho. Desde la página de usuarios, abra el menú __'Acciones'__ del usuario y elija __'Modificar'__. Los permisos se otorgan __tenant por tenant__: no existe una asignación global a nivel de la organización.

Ver la [asignación de permisos en un tenant](concepts.md#asignación-de-permisos-en-un-tenant).

Los permisos asignados a un usuario no tienen fecha de expiración configurable. Los [PAT](../api.md#crear-una-clave-api) tienen una fecha de expiración obligatoria y una validez máxima de 12 meses.

## ¿Por qué no puedo añadir un permiso?

Para añadir un permiso, necesita poseer el permiso __'iam_write'__ así como el __permiso que desea añadir__.

<a id="permissions"></a>

## ¿Cuáles son los permisos disponibles para las cuentas de usuario de la Consola?

Ver la lista de [permisos disponibles](concepts.md#permisos-disponibles-para-los-usuarios-de-su-organización) y su definición.

## ¿Cómo auditar los accesos/permisos de los usuarios?

Vaya a la página __'Usuarios'__ y haga clic en el botón __'Exportar CSV'__: obtendrá la lista de usuarios y de sus accesos.

## ¿Cómo suprimir un usuario?

En el menú __'Administración'__ en la barra verde a la izquierda de la pantalla, en el submenú __'Usuarios'__, haga clic en el icono __'Acciones'__ del usuario objetivo y elija __'Suprimir'__.

La supresión de la cuenta elimina automáticamente sus permisos en todos los tenants de la organización y elimina sus tokens de acceso personal (PAT) asociados.

*__Nota__ :*

- *No puede suprimirse a sí mismo, ni suprimir un usuario __'Propietario'__.*
- *Si se trata de un usuario federado, __asegúrese de que el usuario haya sido suprimido también desde el directorio de identidad__.*

## ¿Por qué algunos usuarios aparecen en gris?

Los usuarios en gris son aquellos que no han validado su cuenta. Durante la creación de la cuenta, el usuario recibió un correo de verificación.

<img src={shivaOnboard_001} />

La cuenta aparece en gris hasta que la verificación no haya sido finalizada. Si el enlace ha expirado, utilice la acción __'Reinscripción'__: ver la [reinscripción de un usuario](concepts.md#reinscripción-de-un-usuario).

## ¿Cómo restablecer su contraseña?

Es posible restablecer su contraseña desde la página de inicio de sesión de la Consola haciendo clic en __'¿Contraseña olvidada?'__.

## ¿Qué es el MFA y es obligatorio?

El MFA (autenticación multifactor) es un concepto de verificación de la identidad de un usuario en dos pasos, llamado __autenticación de doble factor__.

El usuario debe proporcionar dos pruebas de identidad distintas. En el caso de la Consola, la autenticación de doble factor es obligatoria y requiere introducir un código de un solo uso una vez que el usuario ha introducido la contraseña de su cuenta.

## ¿Qué es un Personal Access Token (PAT)?

La generación de una clave API, también llamada __Personal Access Token (PAT)__, es una forma segura de conectarse a las API de la Consola sin pasar por una interfaz gráfica. Ver la [documentación de la API](../api.md).

<a id="gestion-des-accès-et-authentification"></a>
<a id="autorisation-daccès-à-la-console--ip-autorisées"></a>

## ¿Cómo autorizar una nueva dirección IP para acceder a la Consola?

Dado que la Consola está alojada en una infraestructura calificada SecNumCloud, su acceso está limitado a las direcciones IP públicas autorizadas. La lista es la de la __organización__: se consulta y se enriquece desde __'Administración > Accesos'__, con los permisos `console_public_access_read` y `console_public_access_write`. La supresión de una dirección se realiza mediante una solicitud de soporte en la Consola.

Ver [Añadir una dirección IP](../onboarding.md#añadir-una-dirección-ip).

## ¿Cómo federar la autenticación con nuestro directorio?

La federación de identidad se configura a nivel de la organización: ver los [mecanismos de autenticación](concepts.md#mecanismos-de-autenticación) y los [tutoriales de federación de identidad](/console/iam/tutorials).

<a id="changer-la-langue-dun-utilisateur"></a>

## ¿Cómo cambiar el idioma de un usuario?

En su __'Perfil'__, en la parte superior derecha de la pantalla, en los __'Parámetros de usuario'__. Ver [Cambiar el idioma de un usuario](concepts.md#cambiar-el-idioma-de-un-usuario).

<a id="abonnement-aux-notifications-thématiques"></a>

## ¿Cómo recibir las notificaciones por correo electrónico?

En el perfil de usuario, pestaña __'Mis suscripciones'__, active las temáticas deseadas. Ver la [suscripción a notificaciones temáticas](concepts.md#suscripción-a-notificaciones-temáticas).
