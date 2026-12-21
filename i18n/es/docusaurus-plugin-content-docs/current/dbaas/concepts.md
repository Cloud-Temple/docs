---
title: Conceptos
description: Conozca DBaaS, las modalidades Solo y Duo de PostgreSQL y los recursos que comparten las bases de datos de una instancia.
---

import Link from '@docusaurus/Link';

# Cómo funciona una instancia de DBaaS

## Presentación

Una **instancia** es el recurso que crea, configura y elimina en la Console. El **motor** determina cómo acceden sus aplicaciones a los datos. La **modalidad** determina el número de servidores y su distribución entre las zonas de disponibilidad.

## Ventajas

Puede elegir el tamaño de la instancia y el almacenamiento por separado. Las copias automáticas permiten recuperar los datos en un momento concreto, incluso entre dos copias diarias.

## Funcionalidades

Actualmente, el único motor disponible es **PostgreSQL**. Los siguientes ajustes se aplican a la instancia o a cada base de datos.

| Ajuste | Ámbito | Ejemplo |
| --- | --- | --- |
| Zona de disponibilidad | Instancia | Elegir una zona de la lista o la asignación automática (Solo) |
| Tamaño y almacenamiento | Todas las bases | Dos bases comparten el volumen elegido al crear la instancia |
| Orígenes autorizados | Todas las conexiones a la instancia | Autorizar la IP pública de salida de la aplicación |
| Permisos SQL | Cuenta y base de datos | Dar acceso de lectura a una base y de lectura y escritura a otra |
| Restauración | Instancia completa | Recuperar todas las bases en el mismo instante en una instancia nueva |

## Arquitectura

El **tamaño de instancia** determina las CPU virtuales y la memoria. El **almacenamiento** se comparte entre todas las bases. Añadir una base no reserva memoria ni un volumen independiente.

### Modalidades de PostgreSQL {/* #offres */}

**Solo** aloja las bases de datos en un servidor. En caso de fallo, pueden quedar inaccesibles hasta que se restablezca el servicio. Solo es adecuado para desarrollo, pruebas y aplicaciones que toleran interrupciones.

**Duo (piloto)** reúne dos servidores en una misma instancia. El servidor principal recibe las escrituras y las replica en el segundo servidor. Durante el piloto, la conmutación es manual. Si el servidor principal deja de estar disponible, contacte con el soporte de Cloud Temple para evaluar la conmutación con el equipo del piloto. Si el segundo servidor no está al día, pueden perderse las escrituras sin replicar.

Las eliminaciones accidentales también se replican. Para recuperar datos anteriores, utilice la restauración a un momento concreto cuando la Console muestre un periodo de restauración.

El tamaño de una instancia Duo se aplica a cada uno de sus dos servidores. El piloto contempla los tamaños M a 8XL. Consulte el catálogo de su organización para conocer las configuraciones disponibles.

## Regiones y zonas de disponibilidad

Con **Solo**, el servidor se aloja en una zona. Con **Duo**, cada servidor se aloja en una zona distinta. Para Solo, elija una zona al crear la instancia o seleccione **Automática** para que el servicio elija la zona.

## Especificaciones técnicas

### Tamaños de PostgreSQL Solo {/* #gabarits */}

El almacenamiento se elige por separado en los siete tamaños. Consulte en el formulario de creación los tamaños disponibles para su organización en la zona elegida.

| Tamaño | vCPU | Memoria |
| --- | --- | --- |
| Solo S | 1 | 2 GiB |
| Solo M | 2 | 4 GiB |
| Solo L | 2 | 8 GiB |
| Solo XL | 4 | 16 GiB |
| Solo 2XL | 8 | 32 GiB |
| Solo 4XL | 16 | 64 GiB |
| Solo 8XL | 32 | 128 GiB |

Para cada tamaño puede elegir un volumen de 5 a 1024 GiB en incrementos de 1 GiB, excepto 32 GiB.

Si necesita más memoria, al elegir L en lugar de M obtiene el doble de memoria con las mismas vCPU. XL es el primer tamaño con más de dos vCPU.

### Copias de seguridad y periodo de restauración (PostgreSQL Solo)

Se programa una copia automática diaria entre las **03:00 y las 03:30 UTC**. La copia es completa una vez por semana y diferencial los demás días. Las copias se conservan **siete días**.

Entre copias, PostgreSQL registra los cambios en el registro de transacciones (WAL). Para restaurar a un instante concreto (PITR), el servicio recupera una copia y aplica los cambios del registro hasta ese instante.

El **periodo de restauración** de la Console indica qué instantes puede elegir. El inicio depende de las copias conservadas y el final del archivado del WAL. Una instancia reciente puede tener menos de siete días de historial.

:::tip[Ejemplo]
Si confirmó una eliminación accidental a las 14:12 y el periodo incluye las 14:11, puede restaurar a las 14:11 aunque la copia diaria se realizara horas antes. La copia conserva los datos eliminados y excluye todos los cambios posteriores a las 14:11.
:::

Consulte el [tutorial de restauración](./tutorials/postgresql/restauration.md).

## Seguridad y cumplimiento

### Tres requisitos para acceder a los datos

1. **Red.** La IPv4 pública de salida del cliente SQL debe pertenecer a un rango autorizado. Si utiliza una puerta de enlace, indique la dirección tras la traducción de direcciones (NAT).
2. **Conexión cifrada.** El cliente verifica el certificado y el nombre del servidor con los parámetros de la instancia.
3. **Cuenta SQL.** La cuenta debe estar activa y tener los permisos necesarios en la base de datos.

Los <Link to="/console/iam">permisos de la Console</Link> permiten administrar el servicio. Para conectarse a PostgreSQL, utilice una cuenta SQL de la instancia.

### Cuenta principal y cuentas de aplicación (PostgreSQL)

La base inicial se llama `app`. La cuenta principal `app_owner` permite crear esquemas, tablas e índices en las bases gestionadas de la instancia. Carece de privilegios de superusuario de PostgreSQL.

Cree una cuenta por aplicación y otorgue solo los permisos necesarios en cada base. **Lectura** permite consultar datos. **Lectura/escritura** también permite insertar, modificar y eliminar datos. Ningún perfil permite crear tablas.

Los permisos también se aplican a las tablas que `app_owner` cree posteriormente en esa base, tanto en `public` como en los esquemas creados por `app_owner`. El perfil **Lectura/escritura** también permite usar las secuencias creadas por esta cuenta, por ejemplo para generar un identificador al insertar una fila.

## Responsabilidades

Cloud Temple se encarga del mantenimiento del servidor y del motor PostgreSQL, de las copias automáticas y del restablecimiento del servicio en caso de pérdida del servidor.

Usted gestiona los orígenes permitidos, las cuentas SQL y sus permisos, los esquemas, las tablas y los datos. Supervise el espacio disponible en el volumen que comparten sus bases de datos.
