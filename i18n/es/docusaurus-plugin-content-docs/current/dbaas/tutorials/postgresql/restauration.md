---
slug: /dbaas/tutorials/restauration
title: Restaurar una instancia de PostgreSQL
sidebar_label: Restauración
description: Elegir la fecha y la hora
---

import fiche from '@site/docs/dbaas/images/dbaas_fiche_001.png';
import restauration from '@site/docs/dbaas/images/dbaas_restauration_001.png';

# Restaurar PostgreSQL al instante elegido

La restauración crea una **nueva instancia** con todas las bases en el estado en que se encontraban en el instante elegido. La instancia de origen sigue disponible y continúa recibiendo las escrituras de sus aplicaciones.

Los identificadores, las direcciones y los parámetros de conexión visibles en las capturas son ficticios. Utilice los de sus instancias.

Una importación sobrescribió su catálogo de productos a las 16:59 UTC. Quiere recuperar los precios anteriores sin interrumpir las ventas. Solo necesita una instancia existente con un periodo de restauración que incluya el instante deseado. Elija un instante posterior al último cambio que deba conservar y anterior a la importación.

:::warning[Antes de confirmar]
La nueva instancia conserva la modalidad, el tamaño y el volumen del origen: restaurar una Duo crea otra Duo. Se factura por separado hasta su eliminación. Si solo desea recuperar una base, prevea una exportación desde esta nueva instancia.

Una instancia creada por restauración no ofrece periodo de restauración: no puede restaurarla a su vez. Si tiene previsto trasladar a ella sus aplicaciones, lea primero [Reconectar una aplicación a la copia](#reconnexion).
:::

## Elegir la fecha de recuperación

En la instancia de origen, abra **Información → Copia de seguridad**. Compruebe el **Periodo de restauración** y la zona horaria que se muestra.

<img src={fiche} alt="Periodo de restauración y botón Restaurar en la ficha del origen" loading="lazy" />

Haga clic en **Restaurar**. Seleccione una fecha y una hora dentro del periodo ofrecido. Si sus registros están en UTC, convierta la hora del incidente a la zona horaria del navegador.

En este ejemplo, restauramos `commandes-exemple` a las 16:58 UTC, es decir, a las 17:58 en París, el 16 de diciembre. Elija un nombre no utilizado para la copia, por ejemplo `commandes-copie`. Compruebe los orígenes permitidos propuestos, en particular si reserva la restauración a un equipo de recuperación.

<img src={restauration} alt="Restauración a las 17:58 de París en una nueva instancia commandes-copie" loading="lazy" />

Revise la fecha, la hora y la zona horaria en el resumen. Confirme y siga la actividad de restauración.

Cuando la nueva instancia muestre **En funcionamiento**, abra su ficha. Utilice sus propios parámetros de conexión y obtenga la contraseña de su cuenta principal desde **Cuentas**.

En **la nueva instancia**, renueve la contraseña de cada cuenta SQL secundaria antes de volver a utilizarla. Compruebe los datos esperados antes de modificar la configuración de sus aplicaciones.

Si el servicio confirma que el instante elegido no se puede restaurar, elimina automáticamente la nueva instancia. Su nombre queda reservado. Si el resultado sigue en verificación, consulte la actividad y la lista de instancias antes de repetir una solicitud. Si la situación persiste, contacte con el soporte.

## Comprobar la copia

Abra una conexión de lectura en la copia con los [parámetros TLS de esa instancia](./quickstart.md#connexion). En `psql`, utilice `\conninfo` para comprobar el host, el puerto y la base antes de cualquier operación.

En nuestro ejemplo, compare el precio de un producto modificado por la importación en el origen y en la copia. La copia debe mostrar el precio anterior. Compruebe también que está presente un cambio anterior al instante elegido.

Si solo quiere corregir los precios, exporte las referencias y los precios desde la copia. Compruebe los cambios realizados desde la importación antes de aplicar la corrección en el origen.

## Reconectar una aplicación a la copia {/* #reconnexion */}

Si recupera [una sola base](#une-base), pase directamente a la sección siguiente. Para utilizar la copia en lugar de la instancia original, compruebe primero todas las bases afectadas. Las escrituras realizadas en el origen después del instante elegido no se transfieren automáticamente.

:::warning[La copia no permite volver a un instante elegido]
La copia tiene copias de seguridad automáticas, pero no puede restaurarla a un instante anterior. Por tanto, un error cometido después de trasladar las aplicaciones no se puede deshacer mediante una restauración.

Para conservar esta posibilidad, importe los datos recuperados en la instancia original o en una nueva instancia creada desde el formulario. Para la instancia original, siga [Recuperar una sola base](#une-base) para cada base. Para una nueva instancia, siga [Transferir datos recuperados](#transfert-copie).

Si utiliza la copia, exporte periódicamente sus bases con `pg_dump`. Una exportación contiene únicamente los datos presentes en el momento en que se realiza.
:::

1. Compruebe los orígenes permitidos y los permisos de la cuenta de aplicación en la copia. Desde la red de la aplicación, abra una nueva conexión con el host, el puerto, los parámetros TLS y la contraseña de la copia. Verifique los datos con esa cuenta. Para una instancia Duo, compruebe también el [modo de conmutación](../../concepts.md#bascule) de la copia y modifíquelo si es necesario.
2. Suspenda las escrituras en el origen y trate los cambios que deba conservar desde el instante elegido. Actualice la configuración de cada aplicación y renueve las conexiones de sus grupos de conexiones. Antes de reanudar las escrituras, compruebe que ninguna aplicación siga escribiendo en el origen.

## Recuperar una sola base {/* #une-base */}

Supongamos que la instancia aloja `commandes` y `facturation`. Solo la base `commandes` debe volver a un estado anterior.

:::warning
Antes de la importación, compruebe en **Métricas** el espacio disponible en el volumen de destino. Prevea espacio para los datos, los índices y los archivos temporales. El tamaño del archivo comprimido no basta para estimar esta necesidad. Si el espacio es insuficiente, utilice otra instancia para evitar saturar el volumen compartido con `facturation`.
:::

1. Restaure la instancia al instante deseado y compruebe el contenido de `commandes` en la copia.
2. Exporte únicamente esta base con [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) en formato personalizado.
3. En la instancia de destino, cree una base vacía con otro nombre, por ejemplo `commandes_recuperees`. Importe en ella el archivo con [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) utilizando la cuenta principal. Si faltan los roles originales, utilice las opciones `--no-owner` y `--no-acl` y, después, asigne los permisos desde la Console.
4. Compruebe los datos y los permisos. Antes de trasladar las aplicaciones, suspenda las escrituras en la base afectada e incorpore los cambios que deba conservar desde el instante restaurado.
5. Actualice la configuración de las aplicaciones y renueve sus conexiones. Compruebe que utilizan la nueva base antes de reanudar las escrituras.

La base `facturation` original sigue al día.

### Ejemplo con pg_dump y pg_restore {/* #pg-dump */}

En este ejemplo, exporta `commandes` desde **la copia restaurada**. A continuación, importa el archivo en `commandes_recuperees`, una base vacía creada en la Console en **la instancia original**. Las dos bases existentes se mantienen.

Utilice las herramientas cliente de la misma versión principal que el servidor. En un directorio privado, sustituya los valores entre signos angulares por los [parámetros de conexión](./quickstart.md#connexion) de cada instancia, incluido el modo SSL: puede diferir entre una Solo y una Duo. Introduzca la contraseña de su cuenta principal cuando se le solicite.

```bash
umask 077
pg_dump --format=custom --file=commandes.dump \
  --dbname="host=<copy-host> port=<copy-port> dbname=commandes user=app_owner sslmode=<copy-sslmode> sslrootcert=<copy-ca> channel_binding=require"

pg_restore --single-transaction --no-owner --no-acl \
  --dbname="host=<original-host> port=<original-port> dbname=commandes_recuperees user=app_owner sslmode=<original-sslmode> sslrootcert=<original-ca> channel_binding=require" \
  commandes.dump
```

La importación se ejecuta en una sola transacción. Los objetos pertenecen a `app_owner` y los permisos originales no se conservan. Compruebe que `commandes_recuperees` contiene los valores anteriores al incidente y que `facturation` conserva sus escrituras más recientes. Vuelva a asignar los permisos necesarios antes de conectar la aplicación. Proteja el archivo, que contiene los datos de la base.

Si una columna utiliza una secuencia, compruebe que una nueva inserción genera un identificador único. Después de una restauración, la secuencia puede haber avanzado más allá del último identificador presente en la tabla. Un salto en la numeración no basta para concluir que se han perdido filas.

## Transferir las bases a otra instancia {/* #transfert */}

Siga este procedimiento para cambiar de modalidad, de tamaño o de volumen, o para pasar de PostgreSQL 17 a PostgreSQL 18. La exportación parte de **la instancia activa**, sin restauración previa: una copia restaurada no contiene las escrituras realizadas después del instante elegido.

1. Cree la instancia de destino con la configuración deseada. La base `app` ya está presente en ella. Cree las demás bases y, después, las cuentas SQL y sus permisos.
2. Haga una primera prueba de exportación e importación sin interrumpir sus aplicaciones. Importe en bases temporales, con otros nombres, para dejar vacías las bases definitivas. Compruebe así los parámetros de conexión de las dos instancias. Mida la duración, compruebe los datos y, después, elimine esas bases temporales.
3. Suspenda las escrituras de todas las aplicaciones en la instancia activa. Compruebe que ninguna sesión siga escribiendo.
4. Exporte cada base desde la instancia activa e impórtela en la base vacía correspondiente, con los comandos del [ejemplo anterior](#pg-dump). Para pasar de PostgreSQL 17 a 18, utilice `pg_dump` y `pg_restore` en versión 18. No se garantiza la compatibilidad de una exportación de PostgreSQL 18 con PostgreSQL 17.
5. Compruebe los datos y pruebe una conexión con cada cuenta de aplicación. Actualice la configuración de las aplicaciones, renueve sus conexiones y, después, reanude las escrituras en el destino.

Conserve la instancia antigua hasta que terminen sus comprobaciones. Se sigue facturando hasta su eliminación.

### Transferir datos recuperados {/* #transfert-copie */}

Si parte de una copia restaurada, prepare el destino y haga la prueba como en los pasos 1 y 2, exportando desde la copia. A continuación, proceda en este orden:

1. Suspenda las escrituras en la instancia que utilizan sus aplicaciones, ya sea la instancia original o la copia. Compruebe que ninguna sesión siga escribiendo.
2. Exporte las bases desde la copia e impórtelas en las bases vacías del destino.
3. Si sus aplicaciones todavía utilizan la instancia original, identifique las escrituras que deba conservar desde el instante elegido e incorpórelas al destino. La copia no las contiene.
4. Compruebe los datos y los permisos. Espere a que aparezca el periodo de restauración en el destino.
5. Actualice la configuración de las aplicaciones, renueve sus conexiones y, después, reanude las escrituras en el destino.

## Después de la recuperación

Si necesita volver a un instante anterior a la creación de la copia, conserve el origen y vigile su periodo de restauración. Los instantes más antiguos van quedando fuera de él progresivamente. El origen no contiene las escrituras realizadas en la copia. Al eliminar el origen también se elimina su historial de restauración. Una exportación solo permite recuperar los datos que contiene.

Si la copia solo servía para extraer datos, [elimine la copia temporal](./administration.md#suppression) después de validar la importación. Si sus aplicaciones ya utilizan la copia, consérvela y exporte periódicamente sus bases. Compruebe el nombre de la instancia y las conexiones de cada aplicación antes de cualquier eliminación.
