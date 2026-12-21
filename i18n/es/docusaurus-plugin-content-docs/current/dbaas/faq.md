---
title: Preguntas frecuentes
description: Resuelva problemas de creación, conexión, permisos SQL y restauración en PostgreSQL Solo.
---

# Preguntas frecuentes sobre DBaaS PostgreSQL

## No puedo crear una instancia. ¿Qué debo comprobar?

Compruebe el tenant seleccionado en la Console. Si no aparece el menú o solo puede consultar las instancias, pida al administrador que compruebe la activación de DBaaS y sus [permisos](../console/iam/iam.md). La consulta requiere `dbaas_read` y la creación requiere `dbaas_write`. Si una oferta aparece deshabilitada, compruebe su disponibilidad para su organización. El permiso de escritura por sí solo no da acceso a un piloto.

## ¿Qué ocurre si elijo «Automática» como zona de disponibilidad?

El servicio elige una zona al crear la instancia. Puede consultarla en **Información**. Solo permanece en una zona. La opción **Automática** no activa la replicación entre zonas.

## ¿Por qué no está disponible un tamaño?

Las opciones del formulario dependen de la organización, la versión de PostgreSQL y la zona. Si se rechaza por falta de capacidad, no se crea la instancia. Pruebe otra zona o tamaño.

Si el resultado está **en verificación**, revise primero la lista de instancias y la actividad. Otra solicitud podría crear una segunda instancia.

## La actividad sigue en curso. ¿Debo repetir la solicitud? {/* #suivi */}

Actualice la lista de instancias y abra la ficha del recurso. Tras una creación o restauración, busque el nombre solicitado. Si la instancia está en funcionamiento, [pruebe la conexión](./tutorials/postgresql/quickstart.md#connexion) y compruebe los datos esperados. Para una base o una cuenta, consulte la lista correspondiente en la instancia.

Evite repetir la solicitud mientras el resultado sea incierto. Si persiste la discrepancia, indique al soporte el tenant, el nombre de la instancia, la acción, la hora con su zona horaria y el identificador de actividad si está disponible. No incluya contraseñas ni tokens.

## ¿Por qué se rechazan 32 GiB?

El catálogo puede excluir valores como 32 GiB dentro del intervalo de 5 a 1024 GiB. Si necesita al menos 32 GiB, elija 33 GiB si está disponible.

## ¿Puedo ampliar el almacenamiento o cambiar el tamaño de la instancia después de crearla? {/* #capacite */}

La Console aún no permite estos cambios en una instancia existente. En PostgreSQL Solo, reserve espacio para los datos, los índices y su crecimiento. Añadir una base de datos a la misma instancia no libera espacio en el volumen.

Para cambiar la configuración, [cree una instancia](./tutorials/postgresql/quickstart.md) con los recursos necesarios. Planifique la transferencia de cada base y la reanudación de las escrituras. La restauración a un momento concreto conserva el tamaño y el volumen originales. Para cambiar el tamaño, [exporte e importe los datos](./tutorials/postgresql/restauration.md#une-base).

## ¿Cómo conecto una aplicación alojada en una red privada?

La conexión a PostgreSQL se realiza por Internet mediante TLS. La instancia no dispone de un punto de conexión privado. Si su aplicación utiliza una puerta de enlace NAT, añada la dirección IPv4 pública de salida de la puerta de enlace a los orígenes permitidos.

## ¿Por qué se agota el tiempo de conexión si la instancia está lista?

Revise la IP pública de salida del cliente SQL, los **Orígenes permitidos** y las reglas de salida del cortafuegos. Use el puerto de la ficha, que puede diferir del habitual de PostgreSQL.

## ¿Por qué se rechaza el certificado?

Use el nombre DNS de **Conexión**. Una IP o un alias puede no coincidir con el certificado. Revise la [autoridad de certificación](./tutorials/postgresql/quickstart.md#connexion). Si el cliente interpreta `system` como archivo, compruebe su versión y configure un almacén de confianza compatible con el controlador. Mantenga `verify-full` activo.

## ¿Puedo volver a ver una contraseña?

La contraseña se muestra una sola vez. Si cerró la ventana sin guardarla, renuévela y actualice las aplicaciones que la usan.

## ¿Por qué una cuenta de lectura y escritura no puede crear tablas?

**Lectura/escritura** se aplica a los datos. Compruebe la base seleccionada en el cliente SQL y use `app_owner` para crear tablas y esquemas.

## ¿Qué ocurre en caso de fallo o durante el mantenimiento?

Si se pierde el servidor Solo, Cloud Temple restablece el servicio a partir de las copias de seguridad. Todas las bases de datos de la instancia permanecen inaccesibles durante la recuperación. El mantenimiento del motor también puede interrumpir las conexiones. Configure sus aplicaciones para que vuelvan a conectarse.

Si se pierde el servidor, pueden perderse las escrituras posteriores al último instante recuperable. Antes de reanudar las escrituras, compruebe los parámetros de conexión en la Console y las últimas transacciones de la aplicación.

## ¿Puedo iniciar una copia de seguridad bajo demanda o ampliar el periodo de retención?

Las copias de seguridad son automáticas y se conservan durante siete días. Para guardar una copia de una base de datos durante más tiempo o antes de un cambio, [expórtela con `pg_dump`](./tutorials/postgresql/restauration.md#une-base). La exportación no amplía el periodo de restauración en la Console.

## ¿Por qué no puedo restaurar si la copia se completó?

Al crear una instancia, la primera copia de seguridad puede estar verificada antes de que esté disponible el inventario de copias. Espere a que aparezca el periodo de restauración antes de elegir un instante.

La copia confirma que se guardaron los datos. También hace falta el registro de transacciones. Revise el **Periodo de restauración** y las alertas de archivado WAL. Si sigue sin aparecer el periodo, contacte con soporte.

## ¿Puedo volver exactamente una semana atrás?

Solo si el instante está dentro del periodo. Siete días de retención no garantizan siete días completos. El inicio depende de la creación de la instancia y de las copias conservadas.

## ¿Cómo restauro una sola base?

Restaure una copia de toda la instancia, [exporte la base que necesita](./tutorials/postgresql/restauration.md#une-base) e impórtela por separado. Las aplicaciones siguen conectadas al origen hasta que las reconfigure.

## ¿Por qué no puedo eliminar una base o cuenta?

Cierre las sesiones y espere a que terminen las operaciones. Para una base, retire los permisos de las cuentas secundarias. Para una cuenta, revise sus objetos y dependencias. La base inicial y la cuenta principal no se pueden eliminar por separado.
