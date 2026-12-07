---
title: Cortafuegos
---
import vpcFirewallMap from '@site/docs/network/vpc/images/vpc_firewall_map.png'

## Presentación

El cortafuegos del VPC filtra los flujos que atraviesan el router del VPC: entre sus redes privadas, y entre el VPC e Internet. Una vez activado, rechaza todo flujo que ninguna política autorice. Se configura por VPC, en la Consola Cloud Temple o mediante la API.

## Principio de funcionamiento

* **Todo se rechaza, salvo lo que una política autoriza.** Una política autoriza la apertura de conexiones desde sus orígenes hacia sus destinos, para sus servicios. Las respuestas a una conexión autorizada pasan sin regla adicional.
* **El cortafuegos filtra el tráfico enrutado.** El tráfico entre dos máquinas de una misma red privada no pasa por el router: nunca se filtra. Para separar dos máquinas, colóquelas en redes privadas distintas.
* **Los servicios del router siguen siendo accesibles.** DHCP, DNS, NTP y el ping de la pasarela responden a las máquinas sea cual sea el estado del cortafuegos.

## Objetos del cortafuegos

| Objeto        | Alcance | Función |
|---------------|---------|---------|
| **Servicio**  | Tenant  | Un protocolo y, para TCP y UDP, puertos. Un servicio se reutiliza en todos los VPC del tenant. |
| **Grupo**     | VPC     | Un conjunto de direcciones IP estáticas del VPC, que pueden pertenecer a varias redes privadas. |
| **Política**  | VPC     | Una autorización: grupos de origen hacia grupos de destino, para uno o varios servicios. |

### Servicios

* El protocolo es una palabra clave IANA en minúsculas (`tcp`, `udp`, `icmp`, `gre`, `esp`…) o `tcp_udp`, que cubre TCP y UDP. La palabra clave no siempre corresponde al nombre habitual: OSPF se escribe `ospfigp`. La Consola propone la lista de los protocolos aceptados.
* Los puertos solo se indican para `tcp`, `udp` y `tcp_udp`: un puerto (`443`), un rango (`8000-8100`) o una lista de ambos (`443,8000-8100`), de 16 elementos como máximo, sin solapamiento. Sin puerto, el servicio cubre todos los puertos del protocolo.
* Un servicio se puede modificar en cualquier momento: la modificación se aplica a todos los VPC cuyas políticas lo utilizan. Un servicio utilizado por una política no se puede eliminar.

Los servicios se gestionan en la pestaña **Firewall** de la lista de los VPC, ya que son comunes a todos los VPC del tenant. El asistente de creación de una política también permite crear uno.

### Grupos

* Un miembro de grupo es una dirección IP estática de una red privada del VPC: una máquina forma parte de él por la dirección IP reservada para su interfaz de red.
* Un grupo utilizado por una política no se puede eliminar. Retirar un miembro siempre es posible: solo puede reducir los flujos autorizados.

Cada VPC dispone de dos grupos proporcionados por la plataforma, que no se modifican ni se eliminan:

| Grupo | Designa |
|---|---|
| **Internet** | Todo lo que está fuera del VPC. |
| **Entire VPC** | Todas las direcciones IP estáticas del VPC, incluidas las creadas después de la política. |

### Políticas

Una política autoriza cada uno de sus servicios, desde cada uno de sus orígenes hacia cada uno de sus destinos. Puede desactivarse sin eliminarse: entonces ya no autoriza nada y conserva su configuración.

Reglas de composición:

* **Internet** y **Entire VPC** no admiten ningún otro grupo en su lado de la política.
* **Entire VPC** solo se combina con **Internet** o consigo mismo:
  * **Entire VPC** hacia **Internet**: salida hacia Internet de todas las máquinas del VPC;
  * **Internet** hacia **Entire VPC**: entrada hacia todas las máquinas del VPC que tienen una IP pública;
  * **Entire VPC** hacia **Entire VPC**: flujos entre todas las redes privadas del VPC.
* Un mismo grupo no puede ser a la vez origen y destino, salvo **Entire VPC**.
* Un origen y un destino no pueden tener miembros en una misma red privada: ese tráfico no pasa por el router, la regla nunca se aplicaría. Este control también se aplica al añadir un miembro a un grupo ya utilizado por una política.

## Flujos con Internet

* **Entrante**: una política cuyo origen es **Internet** solo alcanza a los miembros de destino que tienen una IP pública (IP flotante). Los demás no son accesibles desde Internet: la Consola lo indica al crear la política, y los grupos afectados llevan la mención **Open to the internet**.
* **Saliente**: una vez activado el cortafuegos, la salida hacia Internet también requiere una política, cuyo destino es **Internet**. Por ejemplo, **Entire VPC** hacia **Internet** para `https` permite a todas las máquinas descargar sus actualizaciones.

La dirección IP que ve un servicio remoto se describe en las [preguntas frecuentes](./faq.md#cómo-acceden-mis-máquinas-a-internet).

## Activación

El cortafuegos se activa y se desactiva por VPC. Las políticas pueden prepararse antes de la activación: mientras el cortafuegos está desactivado, no filtran nada, y la vista **Map** de la Consola muestra los flujos que se autorizarán una vez activado el cortafuegos.

<img src={vpcFirewallMap} />

Antes de confirmar la activación, la Consola indica las máquinas que quedarían aisladas en su red privada, las IP públicas que dejarían de ser accesibles desde Internet y las políticas sin efecto.

:::warning[Preparar las políticas antes de activar]
Activado sin política, el cortafuegos rechaza todos los flujos enrutados, incluida la salida hacia Internet. Cree primero las políticas que necesitan sus aplicaciones.
:::

La activación y la desactivación se aplican a todas las instancias del VPC:

* durante la activación, el VPC ya filtra como si estuviera activado;
* durante la desactivación, el filtrado puede seguir aplicándose;
* si la operación no se completa en todas las instancias, el VPC permanece en ese estado intermedio: relance la operación para terminarla, o la operación inversa para renunciar a ella.

## Estados

### Estado de una política

| Estado | Significado |
|---|---|
| **Enabled** | La política se aplica. |
| **Paused** | La política está activada, pero el cortafuegos del VPC está desactivado: se aplicará cuando este se active. |
| **Disabled** | La política no autoriza nada. |
| **Ineffective** | Se muestra junto al estado: la política no produce ninguna regla, por ejemplo porque uno de sus grupos está vacío. El motivo se muestra al pasar el cursor. |

### Estado de una máquina

Cuando el cortafuegos está activado, una columna **Firewall** indica si cada dirección IP estática está **Allowed** o **Blocked**: en los adaptadores de red de las máquinas virtuales y en la lista de direcciones IP de una red privada. Una máquina bloqueada queda aislada en su red privada. El detalle del estado indica la causa de un bloqueo, los flujos posibles con Internet y con las demás redes privadas, y propone una acción para remediarlo, como añadir la dirección a un grupo.

La API proporciona este estado para cada dirección IP estática, con la primera causa de un rechazo:

| Causa | Significado |
|---|---|
| `not_a_group_member` | La dirección no pertenece a ningún grupo. Como toda dirección es miembro de **Entire VPC**, esta causa indica una anomalía: contacte con el soporte. |
| `groups_have_no_policy` | Ninguna política utiliza los grupos de esta dirección. |
| `policies_disabled` | Todas las políticas que utilizan sus grupos están desactivadas. |
| `floating_ip_missing` | La dirección es el destino de una política cuyo origen es **Internet**, pero no tiene IP pública. |
| `policies_have_no_effect` | Las políticas que utilizan sus grupos no producen ninguna regla, por ejemplo porque el grupo del otro lado está vacío. |

Este estado describe lo que prevé la configuración, no el tráfico realmente observado.

## A tener en cuenta

* **Las conexiones establecidas sobreviven a la revocación.** Eliminar o desactivar una política rechaza las nuevas conexiones, pero una conexión ya abierta continúa mientras transporte tráfico.
* **Modificaciones concurrentes mediante la API.** La modificación de una política no está protegida contra las escrituras concurrentes: prevalece la última. Vuelva a leer la política justo antes de modificarla.

## Configurar el cortafuegos mediante la API

Las operaciones del cortafuegos se describen en el [portal API](../../console/api.md#acceso-al-portal-api) de la Consola. Requieren los permisos `vpc_firewall_read` para la lectura y `vpc_firewall_write` para las modificaciones, activación incluida. Las rutas siguientes forman parte del módulo `vpc`: `https://shiva.cloud-temple.com/api/vpc/v1/firewall/services`, por ejemplo.

| Recurso | Ruta |
|---|---|
| Servicios del tenant | `/v1/firewall/services` |
| Protocolos aceptados | `/v1/firewall/protocols` |
| Grupos y miembros | `/v1/vpc/{vpcId}/firewall/groups` |
| Políticas | `/v1/vpc/{vpcId}/firewall/policies` |
| Activación | `/v1/vpc/{vpcId}/firewall/secure_mode` |
| Estado de las direcciones IP | `/v1/vpc/{vpcId}/firewall/static_ips` |

En la API, los grupos proporcionados por la plataforma se llaman `INTERNET` y `VPC`. Las modificaciones son asíncronas: devuelven una [actividad](../../console/api.md#las-actividades), cuyo estado final indica el resultado o la causa de un rechazo.

## Responsabilidades

La definición de las políticas corresponde al cliente. El reparto de responsabilidades se detalla en la [matriz de responsabilidades (RACI) VPC](../../contractual/network/raci_vpc.md).
