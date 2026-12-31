---
title: Cortafuegos
---
import vpcFirewallMap from '@site/docs/network/vpc/images/vpc_firewall_map.png'

## Presentación

El cortafuegos del VPC controla las comunicaciones entre sus redes privadas, y entre sus máquinas e Internet. Usted describe los flujos que necesitan sus aplicaciones: una vez activado el cortafuegos, todo lo demás queda bloqueado.

Se configura para cada VPC, en la pestaña **Firewall** de la Consola o mediante la API, con los permisos `vpc_firewall_read` para la consulta y `vpc_firewall_write` para las modificaciones.

Para una puesta en marcha paso a paso, siga el tutorial [Filtrar los flujos con el cortafuegos](./tutorials/firewall_configuration.md).

## Principio de funcionamiento

* **Todo está bloqueado, salvo lo que usted autorice.** Una autorización, llamada política, permite que unas máquinas abran conexiones hacia otras máquinas, para servicios determinados. Las respuestas pasan automáticamente.
* **Las máquinas de una misma red privada siempre se comunican entre sí por sus direcciones privadas.** El cortafuegos controla las comunicaciones entre redes privadas y con Internet. También filtra una conexión hacia la IP pública de una máquina de la misma red privada: utilice en su lugar su dirección privada. Para separar dos máquinas, colóquelas en redes privadas distintas.
* **Los servicios de la pasarela siguen disponibles**, sea cual sea el estado del cortafuegos: asignación de direcciones (DHCP), resolución de nombres (DNS) a través de la pasarela y ping de la pasarela. Una vez activado el cortafuegos, una máquina que utiliza un servidor DNS externo necesita una política hacia **Internet** para ese servicio: DNS (TCP y UDP, puerto 53).

## Servicios, grupos y políticas

| Objeto        | Responde a la pregunta | Ejemplo |
|---------------|------------------------|---------|
| **Servicio**  | ¿Qué tráfico?          | `https`: TCP, puerto 443 |
| **Grupo**     | ¿Qué máquinas?         | `web-frontend`: los servidores web |
| **Política**  | ¿Quién puede alcanzar a quién, y para qué tráfico? | `web-frontend` hacia `app-backend`, para `app-api` |

### Servicios

Un servicio designa un protocolo (TCP, UDP, ICMP…) y, para TCP y UDP, un puerto, un rango de puertos o todos los puertos.

Los servicios son comunes a todos los VPC del tenant: un servicio se crea una vez y se reutiliza en todas partes. Cualquier modificación de un servicio se aplica a todas las políticas que lo utilizan. Los servicios se gestionan en la pestaña **Firewall** de la lista de los VPC, o directamente desde el asistente de creación de una política.

### Grupos

Un grupo reúne máquinas que desempeñan la misma función, a través de la dirección IP estática reservada para su interfaz de red. Un grupo puede incluir máquinas de varias redes privadas, y una máquina puede pertenecer a varios grupos. Solo las direcciones IP estáticas del VPC pueden formar parte de él: un grupo nunca designa una dirección o un rango exterior al VPC.

Cada VPC dispone además de dos grupos proporcionados por la plataforma:

| Grupo | Designa |
|---|---|
| **Internet** | Todo lo que está fuera del VPC. |
| **Entire VPC** | Todas las máquinas que tienen una dirección IP estática reservada en el VPC, incluidas las que se añadan más adelante. |

Una máquina sin dirección IP estática reservada no pertenece a ningún grupo, ni siquiera a **Entire VPC**: una vez activado el cortafuegos, solo se comunica con las máquinas de su red privada y con los servicios de la pasarela.

### Políticas

Una política autoriza a grupos de origen a abrir conexiones hacia grupos de destino, para uno o varios servicios. El sentido importa: una política de `app-backend` hacia `database` no permite que la base de datos abra una conexión hacia los servidores de aplicación.

Algunas necesidades habituales:

| Necesidad | Origen | Destino |
|---|---|---|
| Dar acceso a Internet a todas las máquinas | **Entire VPC** | **Internet** |
| Publicar un sitio en Internet | **Internet** | El grupo de los servidores web |
| Abrir un flujo entre dos niveles de una aplicación | El grupo que llama | El grupo llamado |
| Permitir que todas las redes privadas del VPC se comuniquen | **Entire VPC** | **Entire VPC** |

Algunas combinaciones no son posibles:

* **Internet** y **Entire VPC** se utilizan solos en su lado de la política, y **Entire VPC** solo se combina con **Internet** o consigo mismo.
* Un origen y un destino no pueden tener máquinas en una misma red privada: esas máquinas ya se comunican por sus direcciones privadas, sin pasar por el cortafuegos.

Una política puede desactivarse sin eliminarse: ya no autoriza nada y se reactiva tal como estaba. Desactivar o eliminar una política bloquea las nuevas conexiones; una conexión ya abierta continúa mientras transporte tráfico.

## Flujos con Internet

Los flujos con Internet pasan por la pasarela del VPC, que debe estar activada.

* **Entrante**: solo las máquinas que tienen una IP pública (IP flotante) son accesibles desde Internet. La Consola le advierte de toda política desde **Internet** hacia máquinas sin IP pública, y los grupos accesibles desde Internet llevan la mención **Open to the internet**.
* **Saliente**: una vez activado el cortafuegos, el acceso a Internet también requiere una política hacia **Internet**. Por ejemplo, **Entire VPC** hacia **Internet** para `https` permite a todas las máquinas descargar sus actualizaciones.

La dirección IP que ve un servicio remoto se describe en las [preguntas frecuentes](./faq.md#cómo-acceden-mis-máquinas-a-internet).

## Activación

Prepare sus políticas antes de activar el cortafuegos: mientras esté desactivado, no se bloquea nada, y la vista **Map** de la Consola muestra los flujos que sus políticas autorizarán.

<img src={vpcFirewallMap} alt="Vista Map del cortafuegos: los grupos y los flujos entre ellos" />

Antes de confirmar la activación, la Consola presenta un balance: las máquinas que quedarían aisladas en su red privada, las IP públicas que dejarían de ser accesibles desde Internet y las políticas sin efecto.

:::warning[Preparar las políticas antes de activar]
Si se activa sin ninguna política, el cortafuegos bloquea todas las comunicaciones entre redes privadas y con Internet, incluido el acceso a Internet. Antes de activarlo, cree las políticas que necesitan sus máquinas, en particular para:

* los accesos de administración (SSH, RDP);
* la resolución de nombres, si sus máquinas utilizan servidores DNS externos;
* las actualizaciones y la supervisión;
* los flujos de sus aplicaciones.
:::

El filtrado comienza desde el inicio de la activación y puede continuar hasta el final de la desactivación. Si alguna de las dos no se completa, vuelva a lanzarla para terminarla, o lance la operación inversa para renunciar a ella.

## Estados

### Estado de una política

| Estado | Significado |
|---|---|
| **Enabled** | La política se aplica. |
| **Paused** | La política está activada, pero el cortafuegos del VPC está desactivado: se aplicará cuando este se active. |
| **Disabled** | La política no autoriza nada. |
| **Ineffective** | Se muestra junto al estado: en la práctica, la política no autoriza ningún flujo, por ejemplo porque uno de sus grupos está vacío. El motivo se muestra al pasar el cursor. |

### Estado de una máquina

Cuando el cortafuegos está activado, la columna **Firewall** indica si cada máquina está **Allowed** o **Blocked**, en la lista de direcciones IP de una red privada y en los adaptadores de red de las máquinas virtuales. Una máquina bloqueada ya solo se comunica con las máquinas de su red privada y con los servicios de la pasarela.

El detalle del estado muestra los flujos posibles con Internet y con las demás redes privadas. Para una máquina bloqueada, indica la causa y propone una acción para remediarlo, como añadirla a un grupo. Una máquina está bloqueada cuando:

* ninguna política utiliza sus grupos;
* todas las políticas que utilizan sus grupos están desactivadas;
* solo le afectan flujos desde Internet y no tiene IP pública;
* las políticas que utilizan sus grupos no tienen efecto, por ejemplo porque el grupo del otro lado está vacío.

Este estado describe lo que prevé la configuración, no el tráfico realmente observado.

## Configurar el cortafuegos mediante la API

Las operaciones de la Consola están disponibles mediante la API, descrita en el [portal API](../../console/api.md#acceso-al-portal-api) de la Consola.

## Responsabilidades

La definición de las políticas corresponde al cliente. El reparto de responsabilidades se detalla en la [matriz de responsabilidades (RACI) VPC](../../contractual/network/raci_vpc.md).
