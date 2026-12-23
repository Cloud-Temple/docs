---
title: Conceptos
description: Arquitectura, tamaños, límites, copias de seguridad y seguridad de DBaaS PostgreSQL, modalidades Solo y Duo.
---

import Link from '@docusaurus/Link';

## Presentación

**DBaaS** (*Database as a Service*) proporciona instancias de PostgreSQL que usted crea y administra desde la Console de Cloud Temple. Cloud Temple se ocupa de la operación del servidor, del motor y de las copias de seguridad. Usted gestiona sus bases de datos, sus datos y el acceso de sus aplicaciones.

El servicio está dirigido a los equipos que utilizan PostgreSQL y no desean encargarse de su operación. La modalidad **Solo** es adecuada, en particular, para el desarrollo, las pruebas de aceptación y las aplicaciones que toleran una interrupción. La modalidad **Duo** está dirigida a las aplicaciones que no pueden esperar a una restauración si se pierde un servidor.

Una **instancia** es el recurso que crea, configura y elimina en la Console. Puede alojar varias bases de datos. La **modalidad** determina el número de servidores de la instancia y su distribución entre las zonas de disponibilidad.

## Ventajas

| Ventaja | Descripción |
| --- | --- |
| Operación a cargo del servicio | El servicio se encarga del mantenimiento del servidor y del motor PostgreSQL |
| Dimensionamiento en dos decisiones | Al crear la instancia, elige el tamaño y el volumen de almacenamiento de forma independiente |
| Continuidad a su elección | Elige Solo o Duo para cada instancia, según la criticidad de la aplicación |
| Vuelta a un instante concreto | Recupera los datos tal como estaban en el instante elegido, incluso entre dos copias de seguridad diarias |
| Accesos controlados | Elige las direcciones autorizadas a conectarse y los permisos de cada cuenta en cada base |
| Herramientas estándar | Sus clientes, controladores y herramientas habituales de PostgreSQL se conectan sin componentes propietarios |

## Funcionalidades

El motor disponible es **PostgreSQL**. Desde la Console, puede:

- crear y eliminar una instancia, sus bases y sus cuentas SQL;
- conceder un perfil de **Lectura** o de **Lectura/escritura** a una cuenta, base por base;
- modificar las direcciones autorizadas a conectarse;
- restaurar una instancia a un instante concreto, en una instancia nueva;
- elegir el modo de conmutación de una instancia Duo;
- consultar las métricas y las actividades de la instancia.

Cada ajuste se aplica a toda la instancia o a una base:

| Ajuste | Ámbito | Ejemplo |
| --- | --- | --- |
| Zona de disponibilidad | Instancia | Elegir una zona para Solo, dos zonas distintas para Duo, o dejar que elija el servicio |
| Tamaño y almacenamiento | Todas las bases | Dos bases comparten el volumen elegido al crear la instancia |
| Orígenes permitidos | Todas las conexiones a la instancia | Autorizar la salida a Internet de su aplicación |
| Permisos SQL | Cuenta y base | Conceder lectura en una base y lectura/escritura en otra |
| Restauración | Instancia completa | Recuperar todas las bases en el mismo instante en una instancia nueva |

## Arquitectura

Una instancia Solo se basa en un servidor, ubicado en una zona de disponibilidad. Una instancia Duo se basa en dos servidores, ubicados en dos zonas distintas. El **tamaño** determina el número de procesadores virtuales y la memoria de cada servidor. El **almacenamiento** determina el espacio disponible para el conjunto de las bases. Añadir una base a una instancia existente no le reserva ni memoria ni un volumen independiente.

Sus aplicaciones se conectan por Internet, mediante TLS, con el host y el puerto propios de la instancia. Solo las direcciones que usted autorice pueden abrir una conexión.

### Modalidades Solo y Duo {/* #offres */}

| | Solo | Duo |
| --- | --- | --- |
| Servidores | Un servidor, en una zona | Dos servidores, en dos zonas |
| Copias de los datos | Una copia | Dos copias, con replicación síncrona |
| Pérdida del servidor principal | Restablecimiento del servicio a partir de las copias de seguridad | Conmutación al segundo servidor, según su estado y el modo elegido |
| Tamaños | De S a 8XL | De M a 8XL |
| Copias de seguridad automáticas y restauración a un instante concreto | Sí | Sí |

En una instancia Duo, sus aplicaciones utilizan un único punto de conexión, que conduce al **servidor principal**. El **segundo servidor** conserva una copia de los datos y no admite acceso de lectura. Cuando los dos servidores están sincronizados, cada escritura espera la confirmación del segundo, por lo que es algo más lenta que en una instancia Solo.

Duo protege sus bases frente a la pérdida de un servidor. Las eliminaciones y los errores de introducción de datos también se replican: para volver atrás, utilice la [restauración a un instante concreto](#sauvegardes).

## Regiones y zonas de disponibilidad

DBaaS PostgreSQL está disponible en la región **FR1**. Los datos se alojan en Francia.

Al crear la instancia, elige una zona de disponibilidad para Solo o dos zonas distintas para Duo. También puede dejar **Automática**: en ese caso, el servicio elige por usted. Las zonas de una instancia no cambian después de su creación.

Consulte los [conceptos de regiones y zonas de disponibilidad](../additional_content/concepts_regional.md).

## Especificaciones técnicas

### Tamaños {/* #gabarits */}

| Solo | Duo | vCPU por servidor | Memoria por servidor |
| --- | --- | --- | --- |
| Solo S | — | 1 | 2 GiB |
| Solo M | Duo M | 2 | 4 GiB |
| Solo L | Duo L | 2 | 8 GiB |
| Solo XL | Duo XL | 4 | 16 GiB |
| Solo 2XL | Duo 2XL | 8 | 32 GiB |
| Solo 4XL | Duo 4XL | 16 | 64 GiB |
| Solo 8XL | Duo 8XL | 32 | 128 GiB |

Las consultas de sus aplicaciones se ejecutan en el servidor principal: una instancia Duo M ofrece, por tanto, a sus bases la misma potencia de cálculo que una instancia Solo M.

Si su aplicación necesita más memoria, el tamaño L ofrece el doble de memoria que el M con el mismo número de vCPU. El tamaño XL es el primero con más de dos vCPU.

### Almacenamiento

El volumen se elige independientemente del tamaño. El catálogo ofrece de 5 a 1024 GiB, en incrementos de 1 GiB, excepto 32 GiB. La creación se rechaza si la capacidad disponible es insuficiente en el momento de la solicitud.

En una instancia Duo, cada servidor conserva una copia completa de los datos. Si elige 100 GiB, dispone de 100 GiB para sus bases.

### Límites

| Elemento | Límite |
| --- | --- |
| Modalidad, tamaño, almacenamiento, zonas y versión principal | No modificables después de crear la instancia |
| Orígenes permitidos | De 1 a 16 rangos IPv4 en formato CIDR por instancia. No se aceptan IPv6 ni `0.0.0.0/0` |
| Acceso a la red | Solo por Internet, sin punto de acceso privado |
| Conexiones simultáneas | Número limitado por instancia: limite el tamaño de los grupos de conexiones de sus aplicaciones a lo estrictamente necesario |
| Nombre de una instancia | 128 caracteres como máximo. El nombre de una instancia eliminada queda reservado |
| Nombre de una base o de una cuenta | 63 caracteres como máximo. Se rechazan los prefijos `pg_` y `dbaas_` |
| Permisos de una cuenta secundaria | 16 bases como máximo |
| Copias de seguridad | Solo automáticas, con una retención configurada en siete días |
| Instancia creada por restauración | No puede restaurarse a su vez a un instante concreto |
| Segundo servidor de una instancia Duo | Sin acceso de lectura |
| Tablas `UNLOGGED` en una instancia Duo | Contenido no replicado, que se pierde en una conmutación |
| Privilegios de PostgreSQL | Sin cuenta de superusuario |

Para cambiar de modalidad, de tamaño o de volumen, consulte las [preguntas frecuentes](./faq.md#capacite).

## Seguridad y cumplimiento

DBaaS PostgreSQL se aloja en una infraestructura cualificada SecNumCloud y certificada HDS e ISO 27001. El servicio DBaaS en sí no cuenta con la cualificación SecNumCloud.

### Tres condiciones para acceder a los datos

1. **Red.** La dirección IPv4 pública de salida del cliente SQL debe pertenecer a un rango permitido en la instancia. Si el cliente pasa por una puerta de enlace, la dirección que cuenta es la resultante de la traducción de direcciones (NAT).
2. **Conexión cifrada.** Utilice el host, el puerto, la autoridad de certificación y el modo TLS indicados para su instancia.
3. **Cuenta SQL.** La cuenta debe estar activa y tener los permisos necesarios en la base solicitada.

Los <Link to="/console/iam/concepts">permisos de la Console</Link> permiten administrar el servicio. Para abrir una sesión de PostgreSQL, utilice una cuenta SQL de la instancia.

### Cuenta principal y cuentas de aplicación

La base inicial se llama `app`. La cuenta principal `app_owner` permite crear esquemas, tablas e índices en las bases gestionadas de la instancia. No tiene los privilegios de superusuario de PostgreSQL.

Para el uso habitual, cree una cuenta por aplicación y concédale los permisos necesarios en cada base. **Lectura** permite consultar los datos. **Lectura/escritura** también permite insertarlos, modificarlos y eliminarlos. Ninguno de los dos perfiles permite crear una tabla ni vaciarla con `TRUNCATE`.

Los permisos también se aplican a las tablas que `app_owner` cree posteriormente en la base correspondiente, tanto en `public` como en los esquemas creados por `app_owner`. El perfil **Lectura/escritura** también permite utilizar las secuencias creadas por esta cuenta, por ejemplo para generar un identificador al insertar una fila.

## Copia de seguridad y continuidad

### Copias de seguridad y periodo de restauración {/* #sauvegardes */}

Se programa una copia de seguridad automática cada día entre las **03:00 y las 03:30 UTC**. Si no se realiza a la hora prevista, la copia puede ejecutarse más tarde, fuera de esa franja. Está prevista una copia completa cada semana y copias diferenciales los demás días. La retención está configurada en **siete días**.

Entre dos copias de seguridad, PostgreSQL registra los cambios en su registro de transacciones (WAL). En una restauración a un instante concreto (*Point-in-Time Recovery*, o PITR), el servicio parte de una copia de seguridad y vuelve a aplicar este registro hasta el instante solicitado.

El **periodo de restauración** que muestra la Console indica los instantes que puede seleccionar. Su inicio depende de las copias conservadas y su final, del archivado del registro. Por tanto, una instancia reciente ofrece menos de siete días de historial.

La restauración crea una instancia nueva con la modalidad, el tamaño, el volumen y la versión principal del origen. Esta nueva instancia tiene copias de seguridad automáticas, pero no ofrece periodo de restauración.

:::tip[Ejemplo]
Se confirmó una eliminación accidental a las 14:12. Si el periodo disponible incluye las 14:11, puede restaurar la instancia a las 14:11, aunque la copia de seguridad diaria se haya realizado varias horas antes. La copia conserva los datos eliminados y excluye todos los cambios posteriores a las 14:11.
:::

Consulte el [tutorial de restauración](./tutorials/postgresql/restauration.md).

### Pérdida del servidor o mantenimiento de una instancia Solo {/* #panne-solo */}

Si se pierde el servidor, el servicio se restablece a partir de las copias de seguridad. Ninguna base de la instancia está disponible durante esta intervención y pueden perderse las escrituras posteriores al último instante recuperable. El mantenimiento del motor también puede interrumpir las conexiones: prevea la reconexión automática de sus aplicaciones.

### Conmutación de una instancia Duo {/* #bascule */}

En una **conmutación**, el segundo servidor pasa a ser el servidor principal. Usted elige el modo de conmutación:

- **Automática** (por defecto). Si se pierde el servidor principal y el segundo está al día, el segundo toma el relevo sin intervención.
- **Manual**. Si se pierde el servidor principal, la conmutación espera su orden. Sus bases no están disponibles hasta entonces. No obstante, Cloud Temple puede conmutar la instancia sin pérdida durante un mantenimiento anunciado, o para protegerla si su volumen se acerca a la saturación.

| Situación | Consecuencia |
| --- | --- |
| Se pierde el servidor principal y el segundo está al día | El segundo toma el relevo, automáticamente o por orden suya según el modo elegido. Las escrituras confirmadas se conservan. Si el antiguo servidor principal no vuelve, Cloud Temple lo recrea |
| Se pierde el servidor principal y el segundo está retrasado o su estado no puede confirmarse | No hay conmutación automática, sea cual sea el modo. Usted elige: esperar a que vuelva el servidor principal, o conmutar aceptando la pérdida de escrituras ya confirmadas. Sus bases no están disponibles hasta que usted decida o hasta que vuelva el servidor |
| Se pierde el segundo servidor | Las escrituras se suspenden durante un breve momento y después se reanudan únicamente en el servidor principal. Cloud Temple recrea el segundo servidor |
| Se pierde la zona que proporciona el acceso de red a las bases | Cloud Temple restablece el acceso mediante una intervención manual. Sus bases permanecen inaccesibles hasta entonces. Los datos ya replicados se conservan en la otra zona. Si también se pierde el servidor principal, se aplican las reglas de conmutación anteriores |
| Se pierden los dos servidores | El servicio se restablece a partir de las copias de seguridad, como en una instancia Solo |

Tras la pérdida de un servidor, la instancia funciona con una sola copia de los datos hasta que vuelve el segundo. Un nuevo fallo durante ese periodo no permite la conmutación.

Después de una conmutación o de una intervención, el modo activo puede diferir temporalmente del modo que usted eligió. Si utiliza el modo manual, compruebe que vuelve a estar activo: hasta entonces, un nuevo fallo puede desencadenar una conmutación automática sin pérdida.

Una conmutación corta las conexiones en curso. Sus aplicaciones se vuelven a conectar con los mismos parámetros: prevea una reconexión automática y compruebe las transacciones cuyo resultado haya quedado sin conocerse.

:::warning[Cambiar de modo durante un fallo]
Si su instancia espera su orden y la conmutación es posible sin pérdida, el paso al modo automático la desencadena de inmediato. Si hay riesgo de perder escrituras, cambiar de modo no basta: sigue siendo necesario su consentimiento explícito.
:::

:::warning[Conservar la garantía sobre las escrituras]
Una sesión que establece `synchronous_commit` en `local` u `off` deja de esperar la confirmación del segundo servidor. Sus últimas escrituras pueden perderse en una conmutación, aunque PostgreSQL las haya confirmado. Conserve el ajuste predeterminado para los datos importantes.
:::

Consulte las [preguntas frecuentes](./faq.md#duo) para saber cómo reanudar las escrituras después de una conmutación.

## Versiones y ciclo de vida

La versión principal de PostgreSQL se elige al crear la instancia: **18** o **17**. El formulario muestra las versiones disponibles para la modalidad elegida. La restauración conserva la versión principal del origen. Para pasar de PostgreSQL 17 a PostgreSQL 18, cree una instancia en versión 18 y, después, [transfiera a ella sus bases](./tutorials/postgresql/restauration.md#transfert).

## Disponibilidad del servicio

Cloud Temple se compromete a una disponibilidad del 99,5 % por mes natural, para las modalidades Solo y Duo. Las condiciones de medición y las exclusiones se precisan en sus condiciones contractuales.

## Responsabilidades

Cloud Temple se encarga del mantenimiento del servidor y del motor PostgreSQL, de las copias de seguridad automáticas y del restablecimiento del servicio en caso de pérdida de un servidor. En una instancia Duo, Cloud Temple también recrea el servidor perdido.

Usted elige el modo de conmutación de una instancia Duo y decide si se realiza una conmutación que conlleve una pérdida de escrituras. Usted gestiona los orígenes permitidos, las cuentas SQL y sus permisos, los esquemas, las tablas y los datos. Supervise el espacio disponible en el volumen que comparten sus bases.

## Reversibilidad

Puede exportar sus bases en cualquier momento, de forma autónoma, con las herramientas estándar de PostgreSQL y sin formato propietario. El tutorial [Transferir las bases a otra instancia](./tutorials/postgresql/restauration.md#transfert) describe el procedimiento con `pg_dump` y `pg_restore`. Las cuentas SQL y sus contraseñas no forman parte de la exportación de una base: vuelva a crearlas en la instancia de destino.

La eliminación de una instancia destruye también sus copias de seguridad. Exporte sus datos y verifique las exportaciones antes de solicitarla.

## Precios

El servicio se factura por horas; toda hora iniciada se cobra completa. El almacenamiento de una instancia Duo se contabiliza una sola vez, con sus dos copias incluidas. En ambas modalidades, las copias de seguridad están incluidas hasta el doble del almacenamiento asignado, después de la compresión. El volumen adicional se factura por separado. Las tarifas se publican en la página de producto del sitio web de Cloud Temple:
[DBaaS PostgreSQL — tarifas](https://www.cloud-temple.com/produits/database-as-a-service-postgresql/).
