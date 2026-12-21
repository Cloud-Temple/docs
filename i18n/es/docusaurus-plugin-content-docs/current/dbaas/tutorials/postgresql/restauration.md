---
slug: /dbaas/tutorials/restauration
title: Restaurar una instancia de PostgreSQL
description: Elija un instante, compare la copia con el origen y recupere los datos necesarios.
---

import fiche from '@site/docs/dbaas/images/dbaas_fiche_001.png';
import restauration from '@site/docs/dbaas/images/dbaas_restauration_001.png';

# Restaurar PostgreSQL a un momento concreto

La restauración crea una **nueva instancia** con todas las bases en el estado del instante elegido. El origen sigue disponible y acepta escrituras.

Los identificadores, direcciones y parámetros de las capturas son ficticios. Use los de sus instancias.

Una importación sobrescribió su catálogo a las 16:59 UTC. Quiere recuperar los precios sin detener las ventas. Use una instancia existente cuyo periodo de restauración cubra el instante deseado. Elija un momento posterior al último cambio que quiera conservar y anterior a la importación.

:::warning[Antes de confirmar]
La nueva instancia conserva el tamaño y volumen del origen. Se factura por separado hasta eliminarla. Para recuperar una sola base, prevea exportarla desde esta instancia.
:::

## Elegir el momento de restauración

En el origen, abra **Información → Copia de seguridad**. Compruebe el **Periodo de restauración** y la zona horaria.

<img src={fiche} alt="Periodo y botón Restaurar en el origen" loading="lazy" />

Pulse **Restaurar**. Elija una fecha y hora del periodo. Convierta las horas UTC de los registros a la zona del navegador.

Restauramos `commandes-exemple` a las 16:58 UTC, las 17:58 en París el 16 de diciembre. Elija un nombre nuevo como `commandes-copie`. Revise los orígenes permitidos, sobre todo si solo debe acceder el equipo de recuperación.

<img src={restauration} alt="Restauración a las 17:58 de París en commandes-copie" loading="lazy" />

Revise fecha, hora y zona horaria en el resumen. Confirme y siga la actividad.

Cuando la nueva instancia esté **En funcionamiento**, abra su ficha. Use sus propios parámetros y obtenga la contraseña principal en **Cuentas**.

En la **nueva instancia**, renueve la contraseña de cada cuenta SQL secundaria antes de usarla. Compruebe los datos antes de reconfigurar las aplicaciones.

Si no se puede restaurar ese instante, el servicio elimina la nueva instancia automáticamente. El nombre queda reservado.

## Comprobar la copia

Conéctese en lectura con los [parámetros TLS de la copia](./quickstart.md#connexion). En `psql` compruebe primero host, puerto y base con `\conninfo`.

Compare un producto afectado en ambas instancias. La copia debe mostrar el precio anterior. Verifique también un cambio previo al instante elegido.

Para corregir solo precios, exporte referencias y precios de la copia. Revise los cambios posteriores a la importación antes de corregir el origen.

## Conectar una aplicación a la copia restaurada {/* #reconnexion */}

Si solo recupera [una base de datos](#une-base), vaya a la sección siguiente. Antes de sustituir la instancia original por la copia, compruebe todas las bases afectadas. Las escrituras posteriores al instante elegido no se transfieren automáticamente.

1. Compruebe los orígenes permitidos y los permisos de la cuenta de aplicación en la copia. Desde la red de la aplicación, abra una conexión nueva con el host, el puerto, los parámetros TLS y la contraseña de la copia. Verifique los datos con esa cuenta.
2. Suspenda las escrituras en el origen e incorpore los cambios posteriores que necesite conservar. Actualice la configuración de cada aplicación y renueve las conexiones de cada aplicación. Antes de reanudar las escrituras, compruebe que ninguna aplicación siga escribiendo en el origen.

## Recuperar una sola base {/* #une-base */}

Su instancia aloja `commandes` y `facturation`. Solo necesita recuperar `commandes`.

:::warning
Antes de importar, compruebe en **Métricas** el espacio disponible en el volumen de destino. Reserve espacio para datos, índices y archivos temporales. El tamaño del archivo comprimido no basta para calcular el espacio necesario. Si falta espacio, use otra instancia para evitar llenar el volumen compartido con `facturation`.
:::

1. Restaure la instancia al momento elegido y revise `commandes` en la copia.
2. Exporte solo esta base con [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) en formato personalizado.
3. Cree una base vacía con otro nombre, como `commandes_recuperees`, en el destino. Importe con [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) y la cuenta principal. Si faltan los roles originales, use `--no-owner` y `--no-acl` y asigne permisos en la Console.
4. Verifique datos y permisos. Decida cómo tratar las escrituras posteriores antes de redirigir la aplicación.

La base original `facturation` sigue al día.

### Ejemplo con pg_dump y pg_restore

En este ejemplo, exporte `commandes` desde **la copia restaurada**. Importe el archivo en `commandes_recuperees`, una base vacía creada en la Console en **la instancia original**. Las dos bases existentes se conservan.

Use herramientas cliente de la misma versión principal que el servidor. En un directorio privado, sustituya los valores entre signos de menor y mayor por los [parámetros de conexión](./quickstart.md#connexion) de cada instancia. Cuando se le solicite, introduzca la contraseña de la cuenta principal de esa instancia.

```bash
umask 077
pg_dump --format=custom --file=commandes.dump \
  --dbname="host=<copy-host> port=<copy-port> dbname=commandes user=app_owner sslmode=verify-full sslrootcert=<copy-ca> channel_binding=require"

pg_restore --single-transaction --no-owner --no-acl \
  --dbname="host=<original-host> port=<original-port> dbname=commandes_recuperees user=app_owner sslmode=verify-full sslrootcert=<original-ca> channel_binding=require" \
  commandes.dump
```

La importación se ejecuta en una sola transacción. Los objetos pertenecen a `app_owner` y los permisos originales no se copian. Compruebe que `commandes_recuperees` contiene los valores anteriores al incidente y que `facturation` conserva los cambios posteriores. Asigne los permisos necesarios antes de conectar la aplicación. Proteja el archivo, que contiene los datos de la base.

Si una columna utiliza una secuencia, compruebe que al insertar una fila se genera un identificador único. Tras la restauración, la secuencia puede haber avanzado más allá del último identificador de la tabla. Un salto en la numeración por sí solo no implica que falten filas.

## Después de la recuperación

Si necesita volver a un instante anterior a la creación de la copia, conserve el origen y vigile su periodo de restauración. Al eliminar el origen se elimina también su historial de restauración. Una exportación solo permite recuperar los datos que contiene.

Si solo utilizó la copia para extraer datos, [elimine la copia temporal](./administration.md#suppression) tras verificar la importación. Si sus aplicaciones ya utilizan la copia, consérvela. Compruebe el nombre de la instancia y las conexiones de cada aplicación antes de eliminar nada.
