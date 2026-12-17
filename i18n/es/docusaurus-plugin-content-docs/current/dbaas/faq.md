---
title: Preguntas frecuentes
description: Resuelva problemas de creación, conexión, permisos SQL y restauración en PostgreSQL Solo.
---

# Preguntas frecuentes sobre DBaaS PostgreSQL

## ¿Qué ocurre si elijo «Automática» como zona de disponibilidad?

El servicio elige una zona al crear la instancia. Puede consultarla en **Información**. Solo permanece en una zona. La opción **Automática** no activa la replicación entre zonas.

## ¿Por qué no está disponible un tamaño?

Las opciones del formulario dependen de la organización, la versión de PostgreSQL y la zona. Si se rechaza por falta de capacidad, no se crea la instancia. Pruebe otra zona o tamaño.

Si el resultado está **en verificación**, revise primero la lista de instancias y la actividad. Otra solicitud podría crear una segunda instancia.

## ¿Por qué se rechazan 32 GiB?

El catálogo puede excluir valores como 32 GiB dentro del intervalo de 5 a 1024 GiB. Si necesita al menos 32 GiB, elija 33 GiB si está disponible.

## ¿Por qué se agota el tiempo de conexión si la instancia está lista?

Revise la IP pública de salida del cliente SQL, los **Orígenes permitidos** y las reglas de salida del cortafuegos. Use el puerto de la ficha, que puede diferir del habitual de PostgreSQL.

## ¿Por qué se rechaza el certificado?

Use el nombre DNS de **Conexión**. Una IP o un alias puede no coincidir con el certificado. Revise la [autoridad de certificación](./quickstart.md#connexion). Si el cliente interpreta `system` como archivo, compruebe su versión y configure un almacén de confianza compatible con el controlador. Mantenga `verify-full` activo.

## ¿Puedo volver a ver una contraseña?

La contraseña se muestra una sola vez. Si cerró la ventana sin guardarla, renuévela y actualice las aplicaciones que la usan.

## ¿Por qué una cuenta de lectura y escritura no puede crear tablas?

**Lectura/escritura** se aplica a los datos. Compruebe la base seleccionada en el cliente SQL y use `app_owner` para crear tablas y esquemas.

## ¿Por qué no puedo restaurar si la copia se completó?

La copia confirma que se guardaron los datos. También hace falta el registro de transacciones. Revise el **Periodo de restauración** y las alertas de archivado WAL. Si sigue sin aparecer el periodo, contacte con soporte.

## ¿Puedo volver exactamente una semana atrás?

Solo si el instante está dentro del periodo. Siete días de retención no garantizan siete días completos. El inicio depende de la creación de la instancia y de las copias conservadas.

## ¿Cómo restauro una sola base?

Restaure una copia de toda la instancia, [exporte la base que necesita](./tutorials/restauration.md#une-base) e impórtela por separado. Las aplicaciones siguen conectadas al origen hasta que las reconfigure.

## ¿Por qué no puedo eliminar una base o cuenta?

Cierre las sesiones y espere a que terminen las operaciones. Para una base, retire los permisos de las cuentas secundarias. Para una cuenta, revise sus objetos y dependencias. La base inicial y la cuenta principal no se pueden eliminar por separado.
