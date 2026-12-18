---
title: Restaurar una instancia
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

Conéctese en lectura con los [parámetros TLS de la copia](../quickstart.md#connexion). En `psql` compruebe primero host, puerto y base con `\conninfo`.

Compare un producto afectado en ambas instancias. La copia debe mostrar el precio anterior. Verifique también un cambio previo al instante elegido.

Para corregir solo precios, exporte referencias y precios de la copia. Revise los cambios posteriores a la importación antes de corregir el origen. [Elimine la copia](../tutorials.md#suppression) tras verificarlo.

## Recuperar una sola base {/* #une-base */}

Su instancia aloja `commandes` y `facturation`. Solo necesita recuperar `commandes`.

1. Restaure la instancia al momento elegido y revise `commandes` en la copia.
2. Exporte solo esta base con [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) en formato personalizado.
3. Cree una base vacía con otro nombre, como `commandes_recuperees`, en el destino. Importe con [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) y la cuenta principal. Si faltan los roles originales, use `--no-owner` y `--no-acl` y asigne permisos en la consola.
4. Verifique datos y permisos. Decida cómo tratar las escrituras posteriores antes de redirigir la aplicación.

La base original `facturation` sigue al día. Elimine la copia temporal al terminar.
