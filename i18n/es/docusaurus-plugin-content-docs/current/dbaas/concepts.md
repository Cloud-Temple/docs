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
| Zona de disponibilidad | Instancia | Una zona para Solo, dos zonas distintas para Duo |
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

## Regiones y zonas de disponibilidad

Para Solo, el servicio elige una zona. Para Duo, selecciona dos zonas distintas. Si elige las zonas de Duo manualmente, seleccione dos zonas diferentes del catálogo. La ubicación automática determina dónde se crean los servidores. Durante el piloto de Duo, la conmutación sigue siendo manual.

## Especificaciones técnicas

### Tamaños de PostgreSQL Solo y Duo {/* #gabarits */}

El tamaño determina los recursos de cada servidor. Una instancia Duo M tiene dos servidores con 2 vCPU y 4 GiB cada uno. Las consultas de la aplicación se ejecutan en el servidor principal.

| Solo | Duo (piloto) | vCPU por servidor | Memoria por servidor |
| --- | --- | --- | --- |
| Solo S | — | 1 | 2 GiB |
| Solo M | Duo M | 2 | 4 GiB |
| Solo L | Duo L | 2 | 8 GiB |
| Solo XL | Duo XL | 4 | 16 GiB |
| Solo 2XL | Duo 2XL | 8 | 32 GiB |
| Solo 4XL | Duo 4XL | 16 | 64 GiB |
| Solo 8XL | Duo 8XL | 32 | 128 GiB |

El volumen se elige independientemente del tamaño. En una instancia Duo de 100 GiB, cada servidor conserva una copia de los mismos datos. Dispone de 100 GiB para sus bases de datos. Consulte las ofertas disponibles para su organización en el catálogo.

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
2. **Conexión cifrada.** Utilice el host, el puerto, la autoridad de certificación y el modo TLS indicados para la instancia.
3. **Cuenta SQL.** La cuenta debe estar activa y tener los permisos necesarios en la base de datos.

Los <Link to="/console/iam/concepts">permisos de la Console</Link> permiten administrar el servicio. Para conectarse a PostgreSQL, utilice una cuenta SQL de la instancia.

### Cuenta principal y cuentas de aplicación (PostgreSQL)

La base inicial se llama `app`. La cuenta principal `app_owner` permite crear esquemas, tablas e índices en las bases gestionadas de la instancia. Carece de privilegios de superusuario de PostgreSQL.

Cree una cuenta por aplicación y otorgue solo los permisos necesarios en cada base. **Lectura** permite consultar datos. **Lectura/escritura** también permite insertar, modificar y eliminar datos. Ningún perfil permite crear tablas.

Los permisos también se aplican a las tablas que `app_owner` cree posteriormente en esa base, tanto en `public` como en los esquemas creados por `app_owner`. El perfil **Lectura/escritura** también permite usar las secuencias creadas por esta cuenta, por ejemplo para generar un identificador al insertar una fila.

## Responsabilidades

Cloud Temple se encarga del mantenimiento del servidor y del motor PostgreSQL, de las copias automáticas y del restablecimiento del servicio en caso de pérdida del servidor.

Usted gestiona los orígenes permitidos, las cuentas SQL y sus permisos, los esquemas, las tablas y los datos. Supervise el espacio disponible en el volumen que comparten sus bases de datos.
