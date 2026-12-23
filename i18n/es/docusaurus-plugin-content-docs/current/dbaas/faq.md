---
title: Preguntas frecuentes
description: Resuelva los problemas habituales de creación, conexión, permisos SQL y restauración de DBaaS PostgreSQL.
---

# Preguntas frecuentes sobre DBaaS PostgreSQL

## No puedo crear una instancia. ¿Qué debo comprobar?

Compruebe el tenant seleccionado en la Console. Si no aparece la sección o solo puede consultar las instancias, pida a su administrador que compruebe la activación de DBaaS y sus [permisos](../console/iam/concepts.md). La consulta requiere `dbaas_read` y la creación requiere `dbaas_write`. Una modalidad deshabilitada en el formulario no está disponible para su contratación.

## ¿Cómo elegir entre Solo y Duo?

Elija **Solo** si su aplicación puede permanecer parada mientras dura una restauración, por ejemplo en desarrollo o en pruebas de aceptación. Elija **Duo** si debe reanudarse sin esperar a esa restauración. La modalidad no se puede modificar después de la creación. [Comparar las modalidades](./concepts.md#offres).

En ambos casos, exporte los datos que deba conservar más de siete días. El segundo servidor de una Duo no sustituye a una copia de seguridad: también reproduce las eliminaciones.

## ¿Qué ocurre si elijo «Automática» como zona de disponibilidad?

El servicio selecciona una zona para Solo, o dos zonas distintas para Duo. Estas zonas no cambian después de crear la instancia.

En una Duo, esta elección es independiente del [modo de conmutación](./concepts.md#bascule), que puede ser automático o manual.

## ¿Por qué no está disponible un tamaño?

La disponibilidad depende de su organización y de la capacidad disponible. Consulte las opciones que ofrece el formulario. Si la creación se rechaza por falta de capacidad, no se crea ninguna instancia. Pruebe con un tamaño o un volumen menor. Si persiste el rechazo, contacte con el [soporte](../console/console_quickstart.md#acceso-al-soporte-técnico).

Si el resultado está **en verificación**, consulte primero la lista de instancias y la actividad. Una nueva solicitud podría crear una segunda instancia.

## La actividad sigue en curso. ¿Debo repetir la solicitud? {/* #suivi */}

Actualice la lista de instancias y abra la ficha del recurso correspondiente. Después de una creación o una restauración, busque el nombre solicitado. Si la instancia está en funcionamiento, [pruebe la conexión](./tutorials/postgresql/quickstart.md#connexion) y compruebe los datos esperados. Para una base o una cuenta, consulte la lista correspondiente en la instancia.

Mientras el resultado sea incierto, evite repetir la solicitud. Si persiste la discrepancia, indique al soporte el tenant, el nombre de la instancia, la acción, la hora con su zona horaria y el identificador de la actividad si tiene acceso a él. No incluya contraseñas ni tokens.

## ¿Por qué el formulario rechaza 32 GiB?

El catálogo no ofrece el volumen de 32 GiB, sea cual sea el tamaño de la instancia. Si necesita al menos 32 GiB, elija 33 GiB.

## ¿Puedo cambiar de modalidad, de tamaño o de almacenamiento después de la creación? {/* #capacite */}

La modalidad, el tamaño y el almacenamiento de una instancia existente no se pueden modificar. Por tanto, no puede transformar una Solo en una Duo. Desde la creación, prevea espacio para los datos, los índices y su crecimiento. Si el volumen se acerca a su límite, añadir una base a la misma instancia no libera espacio.

Para cambiar de configuración, [cree una instancia](./tutorials/postgresql/quickstart.md) con los recursos necesarios. Planifique la transferencia de cada base, la creación de las cuentas SQL y la reanudación de las escrituras. La restauración a un instante concreto conserva la modalidad, el tamaño y el volumen del origen. Para elegir otra configuración, [transfiera sus bases desde la instancia activa](./tutorials/postgresql/restauration.md#transfert).

## ¿Cómo conecto una aplicación alojada en una red privada?

La conexión a PostgreSQL se realiza por Internet mediante TLS. La instancia no dispone de un punto de acceso privado. Si su aplicación utiliza una puerta de enlace NAT, añada la dirección IPv4 pública de salida de esa puerta de enlace a los **Orígenes permitidos**.

## ¿Por qué se agota el tiempo de conexión si la instancia está lista?

El estado de la instancia no garantiza que su red permita la conexión. Compruebe la dirección pública de salida desde el equipo que abre la sesión SQL, los **Orígenes permitidos** y las reglas de salida de su cortafuegos. Utilice el puerto que aparece en la ficha de la instancia, que puede diferir del puerto habitual de PostgreSQL.

## ¿Por qué mi cliente rechaza el certificado?

Conserve el host exactamente como se indica en **Conexión**. Un alias u otra dirección puede no coincidir con el certificado. Compruebe después que el cliente utiliza la [autoridad de certificación correcta](./tutorials/postgresql/quickstart.md#connexion). Si el cliente interpreta `system` como un nombre de archivo, compruebe su versión y configure el almacén de confianza que admite su controlador. Conserve el modo de verificación que indica la Console para su instancia.

## ¿Puedo volver a ver una contraseña?

La contraseña se muestra una sola vez. Si cerró la ventana sin guardarla, renueve la de la cuenta correspondiente y, después, actualice las aplicaciones que la utilizan.

## ¿Por qué mi cuenta de lectura/escritura no puede crear una tabla?

El perfil **Lectura/escritura** se aplica a los datos. Utilice `app_owner` para crear las tablas y los esquemas en la base deseada. Compruebe también que ha seleccionado la base correcta en su cliente SQL.

## ¿Qué ocurre en caso de fallo o de mantenimiento?

**Solo** — Si se pierde el servidor, Cloud Temple restablece el servicio a partir de las copias de seguridad. Ninguna base de la instancia está disponible durante esta intervención. El mantenimiento del motor también puede interrumpir las conexiones. Prevea la reconexión de sus aplicaciones.

Pueden perderse las escrituras posteriores al último instante recuperable. Antes de reanudar las escrituras, compruebe los parámetros de conexión en la Console y las últimas transacciones de la aplicación.

**Duo** — Si se pierde el servidor principal y el segundo está al día, el segundo toma el relevo, automáticamente o por orden suya según el modo elegido. Las conexiones se cortan durante la conmutación. Si el segundo está retrasado, o si su estado no puede confirmarse, la decisión le corresponde a usted. Consulte el [detalle de las situaciones](./concepts.md#bascule).

## ¿Cómo reanudo las escrituras después de una conmutación de Duo? {/* #duo */}

:::danger[Si ha aceptado una pérdida de datos]
No reanude las escrituras de inmediato. En el nuevo servidor principal pueden faltar transacciones ya confirmadas a su aplicación, por ejemplo un pedido o un pago. El retorno del antiguo servidor no las reincorpora.

1. Suspenda los procesos que escriben en sus bases.
2. Compare los datos presentes con los registros de su aplicación y con sus otros sistemas. Parta del último retraso conocido, si se muestra: es una indicación con fecha, no un límite garantizado.
3. Corrija las diferencias y, después, reanude los procesos.
:::

Sus parámetros de conexión no cambian. Abra sesiones nuevas y renueve las conexiones de los grupos de conexiones si su aplicación no lo hace por sí misma.

Si una conexión se cortó durante una confirmación, la escritura puede haberse registrado o no. Compruebe si está presente antes de repetirla, para evitar un duplicado.

## Mis escrituras están en espera en una instancia Duo. ¿Es un fallo?

Si el segundo servidor deja de estar disponible, las escrituras quedan en espera durante un breve momento, sin error, antes de reanudarse únicamente en el servidor principal. Ajuste los tiempos de espera de su aplicación para que tolere esta pausa. Si interrumpe una escritura en espera, compruebe el resultado antes de repetirla.

Si la espera se prolonga, busque un bloqueo o una transacción larga y, después, contacte con el [soporte](../console/console_quickstart.md#acceso-al-soporte-técnico).

## ¿Qué crea la restauración de una instancia Duo?

Crea una nueva instancia Duo con el mismo tamaño y el mismo volumen. El servicio elige dos zonas distintas. El origen permanece intacto. Al igual que con una Solo, la nueva instancia tiene sus propios parámetros de conexión y no puede restaurarse a su vez. Compruebe su modo de conmutación antes de conectar a ella sus aplicaciones.

## ¿Puedo iniciar una copia de seguridad bajo demanda o ampliar la retención?

No. Las copias de seguridad son automáticas y su retención está configurada en siete días. Para conservar una copia de una base durante más tiempo o antes de un cambio, expórtela directamente desde la instancia activa con `pg_dump`, adaptando el [ejemplo de comando](./tutorials/postgresql/restauration.md#pg-dump). Compruebe que puede importar ese archivo en una base de prueba vacía. Esta exportación no amplía el periodo de restauración en la Console.

## Una copia de seguridad se ha completado correctamente. ¿Por qué no está disponible la restauración?

Después de crear una instancia, la copia de seguridad inicial puede estar ya verificada cuando el inventario de copias aún no está disponible. Espere a que aparezca el periodo de restauración antes de elegir un instante.

La última copia de seguridad indica que se ha realizado una copia. Para ofrecer un instante de restauración, el servicio también debe disponer del registro de transacciones necesario. Compruebe el **Periodo de restauración** y las alertas de archivado WAL. Si el periodo sigue sin estar disponible, contacte con el [soporte](../console/console_quickstart.md#acceso-al-soporte-técnico).

Una instancia creada por restauración no ofrece periodo de restauración, aunque sus copias de seguridad se completen correctamente. Para volver a un instante anterior a su creación, utilice la instancia original si todavía existe y si su periodo incluye ese instante. Consulte [Reconectar una aplicación a la copia](./tutorials/postgresql/restauration.md#reconnexion).

## ¿Puedo volver exactamente una semana atrás?

Solo si el instante buscado figura en el periodo mostrado. Una instancia creada hace menos de siete días ofrece un historial más corto. El periodo también puede no aparecer si falla el archivado del registro de transacciones o si la instancia se creó por restauración.

## ¿Cómo restauro una base sin afectar a las demás?

La restauración crea una copia de toda la instancia. Después puede [extraer solo la base necesaria](./tutorials/postgresql/restauration.md#une-base) e importarla por separado. Las aplicaciones siguen conectadas al origen mientras no modifique su configuración.

## ¿Por qué se rechaza la eliminación de una base o de una cuenta?

Cierre las sesiones correspondientes y compruebe que la operación anterior ha terminado. Para una base, retire los permisos concedidos a las cuentas secundarias. Para una cuenta, compruebe los objetos que le pertenecen y sus dependencias. La Console protege la base inicial y la cuenta principal frente a la eliminación individual.
