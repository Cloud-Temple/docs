---
slug: /dbaas/tutorials
title: Administrar una instancia PostgreSQL Solo
description: Gestione cuentas SQL y red, consulte métricas y restaure PostgreSQL Solo a un instante concreto.
---

import base from '@site/docs/dbaas/images/dbaas_base_001.png';
import bases from '@site/docs/dbaas/images/dbaas_bases_001.png';
import compte from '@site/docs/dbaas/images/dbaas_compte_001.png';
import comptes from '@site/docs/dbaas/images/dbaas_comptes_001.png';
import rotation from '@site/docs/dbaas/images/dbaas_rotation_001.png';
import metriques from '@site/docs/dbaas/images/dbaas_metriques_001.png';

# Administrar una instancia PostgreSQL Solo

En **Bases de datos → Instancias**, abra una instancia **En funcionamiento**. Espere a que termine cada operación antes de iniciar otra en la misma instancia. Con los permisos adecuados, consulte **Actividades de la Console** en **Información**.

- [Desplegar una instancia y conectarse](./quickstart.md)
- [Probar el acceso con psql y Sequelize](./connexion.md)
- [Restaurar una instancia a un momento concreto](./restauration.md)

## Crear una base y una cuenta de aplicación {/* #compte */}

La aplicación lee y modifica `commandes` con `service_commandes`. Reserve la cuenta principal para crear objetos SQL.

### Añadir una base

En **Bases**, pulse **Nueva base**, escriba `commandes` y confirme. Revise la lista al finalizar la actividad.

<img src={base} alt="Creación de la base commandes" loading="lazy" />

Compruebe el estado **Lista**. Use `app_owner` en `commandes` para crear esquemas y tablas.

<img src={bases} alt="app y commandes listas en la misma instancia" loading="lazy" />

### Conceder acceso

En **Cuentas**, pulse **Nueva cuenta** e introduzca `service_commandes`. Elija `commandes` y **Lectura/escritura**. Para consultas elija **Lectura**. Pulse **Crear**.

<img src={compte} alt="Lectura y escritura para service_commandes en commandes" loading="lazy" />

Compruebe que la cuenta esté **Activada** y solo acceda a la base prevista.

<img src={comptes} alt="Permisos de las cuentas principal y de aplicación" loading="lazy" />

En **Acciones** de `service_commandes`, elija **Renovar contraseña**. Guárdela al aparecer.

<img src={rotation} alt="Menú de renovación de contraseña" loading="lazy" />

Use el host, puerto y [ajustes TLS](./quickstart.md#connexion) de la instancia. Sustituya `app` por `commandes` y `app_owner` por `service_commandes` en la aplicación. Compruebe el acceso con el [tutorial de psql y Sequelize](./connexion.md).

Los nombres de bases y cuentas empiezan por minúscula. Use minúsculas, dígitos o `_` hasta 63 caracteres.

### Modificar o retirar el acceso

En **Cuentas**, seleccione **Editar permisos**. Añada una base, cambie su perfil o retírela. Revise todos los permisos antes de guardar. La lista sustituye a la anterior.

**Desactivar** bloquea conexiones nuevas. Las sesiones abiertas continúan. Pulse **Reactivar** para permitir nuevas conexiones.

### Renovar una contraseña

1. Identifique las aplicaciones afectadas y prepare la actualización de sus secretos.
2. En **Cuentas**, elija **Renovar contraseña** para esa cuenta.
3. Confirme y guarde la contraseña en el gestor de secretos antes de cerrar la ventana.
4. Actualice las aplicaciones y pruebe una **nueva conexión**. Las sesiones anteriores pueden seguir funcionando.

:::warning
Si sospecha que una cuenta se ha visto comprometida, desactívela si la opción está disponible. Desactivar la cuenta o cambiar la contraseña no cierra las sesiones abiertas. Cierre las conexiones bajo su control y contacte inmediatamente con el soporte si hay sesiones sospechosas. Antes de reactivar la cuenta, cambie la contraseña y revise los permisos.
:::

## Modificar los orígenes permitidos

Cambie de puerta de enlace sin interrumpir las reconexiones.

1. En **Información → Orígenes permitidos**, elija **Editar orígenes permitidos**.
2. Conserve los orígenes necesarios y añada la IPv4 pública de salida de la nueva puerta de enlace en CIDR. Guarde y espere a que termine la actividad.
3. Pruebe una conexión SQL por la nueva puerta de enlace.
4. Retire la dirección antigua cuando deje de usarse. Mantenga al menos un origen.

Al guardar se sustituye la lista. Retirar un origen mantiene abiertas las sesiones existentes.

## Supervisar el uso

Abra **Métricas** y revise la fecha. En instancias nuevas los gráficos pueden estar vacíos hasta las primeras mediciones. La falta de datos no implica consumo cero.

<img src={metriques} alt="Periodo y primeras métricas" loading="lazy" />

| Observación | Qué comprobar |
| --- | --- |
| Volumen casi lleno | Identifique las bases, tablas e índices más grandes. Todas las bases comparten el volumen. |
| Conexiones cerca del límite | Compare las sesiones activas con el tamaño de los grupos de conexiones. |
| Sesiones esperando bloqueos | Busque transacciones largas y operaciones simultáneas. |
| Error de archivado WAL | Revise el periodo de restauración en **Información**. Si persiste la alerta, contacte con soporte. |

## Eliminar una instancia {/* #suppression */}

:::danger[Eliminación definitiva]
Tras eliminarla no podrá restaurarla desde la Console. Exporte los datos necesarios y compruebe que pueda leerlos.
:::

Verifique el nombre, especialmente si hay una copia. Detenga las aplicaciones y espere a que terminen las operaciones. Pulse **Eliminar instancia**, confirme y compruebe que la actividad finaliza y la instancia desaparece de la lista.
