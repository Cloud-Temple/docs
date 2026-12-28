---
slug: /dbaas/tutorials
title: Administrar una instancia de PostgreSQL
sidebar_label: Administración
description: Gestionar los accesos
---

import base from '@site/docs/dbaas/images/dbaas_base_001.png';
import bases from '@site/docs/dbaas/images/dbaas_bases_001.png';
import compte from '@site/docs/dbaas/images/dbaas_compte_001.png';
import comptes from '@site/docs/dbaas/images/dbaas_comptes_001.png';
import rotation from '@site/docs/dbaas/images/dbaas_rotation_001.png';
import metriques from '@site/docs/dbaas/images/dbaas_metriques_001.png';

# Administrar una instancia de PostgreSQL

En **Bases de datos → Instancias**, abra una instancia cuyo estado sea **En funcionamiento**. En una misma instancia, espere a que termine cada operación antes de iniciar la siguiente. La pestaña **Información** permite consultar las **Actividades de la Console** si dispone de los permisos correspondientes.

- [Desplegar una instancia y conectarse](./quickstart.md)
- [Probar el acceso con psql y Sequelize](./connexion.md)
- [Restaurar una instancia al instante elegido](./restauration.md)

## Crear una base y una cuenta de aplicación {/* #compte */}

Una aplicación debe leer y modificar los datos de la base `commandes`. Utiliza la cuenta `service_commandes`. La cuenta principal queda reservada para la creación de los objetos SQL.

### Añadir una base

En **Bases**, haga clic en **Nueva base**, introduzca `commandes` y confirme. Espere a que termine la actividad y compruebe que la base aparece en la lista.

<img src={base} alt="Creación de la base commandes" loading="lazy" />

Compruebe que la base muestra **Lista**. Conéctese a `commandes` con `app_owner` para crear los esquemas y las tablas que necesita su aplicación.

<img src={bases} alt="Bases app y commandes listas en la misma instancia" loading="lazy" />

### Conceder acceso a la base

En **Cuentas**, haga clic en **Nueva cuenta** e introduzca `service_commandes`. Seleccione la base `commandes` y el perfil **Lectura/escritura**. Para una herramienta de consulta, elija **Lectura**. Haga clic en **Crear**.

<img src={compte} alt="Asignación del perfil Lectura/escritura a la cuenta service_commandes en la base commandes" loading="lazy" />

Compruebe que la cuenta está **Activada** y que en sus permisos solo aparece la base deseada.

<img src={comptes} alt="Cuenta principal y cuenta de aplicación con sus permisos respectivos" loading="lazy" />

En el menú **Acciones**, seleccione **Renovar contraseña** en la fila de `service_commandes`. Guarde la contraseña en cuanto aparezca.

<img src={rotation} alt="Menú Acciones de la cuenta de aplicación y opción de renovación de la contraseña" loading="lazy" />

En la configuración de la aplicación, utilice el host, el puerto y los [parámetros TLS](./quickstart.md#connexion) de la instancia. Sustituya la base `app` por `commandes` y la cuenta `app_owner` por `service_commandes`. El [tutorial de psql y Sequelize](./connexion.md) muestra cómo comprobar este acceso.

Los nombres de bases y de cuentas deben empezar por una letra minúscula. Utilice después letras minúsculas, cifras o el carácter `_`, con un límite de 63 caracteres. Se rechazan los prefijos `pg_` y `dbaas_`.

### Modificar o retirar un acceso

En **Cuentas**, seleccione **Editar permisos** en la fila de la cuenta. Añada una base, modifique su perfil o retírela de la lista. Compruebe todas las asignaciones antes de confirmar, ya que la lista guardada sustituye a la anterior.

Para suspender las nuevas conexiones de una cuenta, seleccione **Desactivar**. Las sesiones ya abiertas permanecen activas. Seleccione **Reactivar** para permitir nuevas conexiones.

### Renovar una contraseña

1. Identifique las aplicaciones que utilizan la cuenta y prepare la actualización de sus secretos.
2. En **Cuentas**, seleccione **Renovar contraseña** para esa cuenta.
3. Confirme y mantenga la ventana abierta. Copie la contraseña en su gestor de secretos antes de cerrar la ventana.
4. Actualice las aplicaciones correspondientes y pruebe una **nueva conexión**. Una sesión abierta antes de la renovación puede seguir funcionando con su autenticación inicial.

:::warning
Si sospecha que una cuenta se ha visto comprometida, desactívela si esta acción está disponible. La desactivación y la renovación de la contraseña no cierran las sesiones abiertas. Cierre las conexiones que estén bajo su control y contacte inmediatamente con el soporte si hay sesiones sospechosas. Antes de reactivar la cuenta, renueve su contraseña y compruebe los accesos autorizados.
:::

## Modificar los orígenes permitidos

Para trasladar una aplicación a una nueva puerta de enlace sin interrumpir sus reconexiones, proceda en dos fases.

1. En **Información → Orígenes permitidos**, abra **Editar orígenes permitidos**.
2. Conserve los orígenes necesarios y añada la IPv4 pública de salida de la nueva puerta de enlace en formato CIDR. Guarde la lista y espere a que termine la actividad.
3. Pruebe una nueva conexión SQL desde la nueva puerta de enlace.
4. Retire la dirección antigua cuando ya no la utilice ninguna aplicación. Conserve al menos un origen.

La lista guardada sustituye a la lista anterior. La retirada de un origen mantiene abiertas las sesiones establecidas.

## Supervisar el uso de la instancia

Abra **Métricas** y consulte la fecha de la medición. En una instancia reciente, algunas curvas pueden estar vacías a la espera de las primeras mediciones. La ausencia de una medición no significa que el consumo sea nulo.

<img src={metriques} alt="Selección del periodo y primeros indicadores en una instancia nueva" loading="lazy" />

| Observación | Comprobación que debe realizar |
| --- | --- |
| El volumen de PostgreSQL se acerca a su capacidad | Identifique las bases, tablas e índices que ocupan más espacio. Todas las bases comparten el mismo volumen. Si está saturado, las escrituras fallan. |
| El número de conexiones se acerca al límite | Compare el número de sesiones activas con el tamaño de los grupos de conexiones de sus aplicaciones. |
| Hay sesiones a la espera de un bloqueo | Busque las transacciones largas y las operaciones concurrentes en la aplicación. |
| Falla el archivado WAL | Compruebe el periodo de restauración en **Información**. Si persiste la alerta, contacte con el soporte. |

## Cambiar el modo de conmutación de una instancia Duo {/* #mode-bascule */}

El [modo de conmutación](../../concepts.md#bascule) se puede modificar en una instancia existente. Compruebe primero el estado de la instancia. Si espera su orden tras la pérdida del servidor principal, el paso al modo automático desencadena de inmediato la conmutación cuando es posible sin pérdida. En ese caso, se cortan las conexiones en curso.

Después de una conmutación, compruebe también que el modo activo es realmente el que usted eligió.

Si hay riesgo de perder escrituras, el cambio de modo no desencadena nada. Lea [¿Cómo reanudo las escrituras después de una conmutación de Duo?](../../faq.md#duo) antes de dar su consentimiento.

## Eliminar una instancia {/* #suppression */}

:::danger[Eliminación definitiva]
La eliminación destruye la instancia, todas sus bases y sus copias de seguridad. Estos datos ya no se pueden restaurar. Exporte los datos que deba conservar y compruebe que puede leer sus exportaciones.
:::

Compruebe el nombre de la instancia, en particular si existe una copia restaurada. Detenga las aplicaciones que la utilizan y espere a que terminen las operaciones en curso, incluidas las restauraciones iniciadas a partir de esta instancia. Seleccione **Eliminar instancia**, confirme y, después, compruebe que la actividad ha terminado y que la instancia ha desaparecido de la lista.
