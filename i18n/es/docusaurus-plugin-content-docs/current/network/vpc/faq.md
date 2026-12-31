---
title: Preguntas frecuentes
---

## ¿Cuál es la diferencia entre los tipos Dedicated y Mutualized?

El tipo designa la infraestructura que aloja las instancias del VPC (routers, pasarela). Con el tipo **Dedicated**, se despliegan en su infraestructura IaaS OpenSource: este tipo requiere una suscripción a la oferta IaaS OpenSource y al menos una zona de disponibilidad OpenIaaS. Con el tipo **Mutualized**, se alojan en la infraestructura compartida de Cloud Temple. En ambos casos, un VPC pertenece a un solo tenant. Consulte [Modos de despliegue](./concepts.md#modos-de-despliegue).

## ¿Cuántos VPC y redes privadas puedo crear?

8 VPC por tenant y 16 redes privadas por VPC. Consulte [Límites](./concepts.md#límites).

## ¿Qué rangos de direcciones puedo usar para una red privada?

Un rango IPv4 privado, dentro de los rangos RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), de tamaño `/24` o mayor. Las redes privadas de un mismo VPC no deben solaparse.

## ¿Por qué las direcciones de mis máquinas empiezan en .10?

En cada red privada, las direcciones asignables a las máquinas comienzan en la dirección de red + 10 (`192.168.1.10` para `192.168.1.0/24`). Las direcciones anteriores están reservadas al VPC: la pasarela utiliza la primera (`192.168.1.1`).

## ¿Qué máquinas puedo conectar a una red privada del VPC?

Las máquinas virtuales IaaS OpenSource, IaaS VMware y VM Instances. Para una máquina virtual IaaS OpenSource o IaaS VMware, consulte el tutorial [Configuración de Red de la VM](./tutorials/vm_configuration.md).

## Mi máquina no obtiene la dirección IP reservada: ¿qué debo comprobar?

Dos puntos:

- la interfaz de red del sistema operativo de la máquina debe estar configurada en **DHCP**: el servicio DHCP del VPC le asigna la dirección reservada;
- la dirección IP reservada debe estar asociada a la dirección MAC de esa interfaz de red.

## ¿Pueden comunicarse las máquinas de dos redes privadas de un mismo VPC?

Sí. El VPC enruta el tráfico entre sus redes privadas, sin configuración. Con el cortafuegos del VPC activado, solo pasan los flujos autorizados por sus políticas.

## ¿Cómo acceden mis máquinas a Internet?

Por la pasarela del VPC, una vez activada: su activación se describe en la [guía de inicio](./quickstart.md). La dirección que ve el servicio remoto depende de la máquina:

- sin IP flotante, es la dirección IP pública del VPC;
- con una IP flotante asociada a su dirección IP privada, es esa IP flotante.

Esta es la dirección que debe autorizar un socio que filtre las conexiones entrantes.

## ¿Cómo expongo una máquina en Internet?

Active la pasarela del VPC y, a continuación, asocie una IP pública (IP flotante) a la dirección IP privada de la máquina: la traducción de direcciones es automática. Una IP pública se asocia a una sola dirección IP privada a la vez. Mientras el cortafuegos del VPC esté desactivado, todas las conexiones entrantes hacia la IP pública llegan a la máquina, sea cual sea el puerto: antes de la asociación, limítelas a los servicios que desea publicar, con el [cortafuegos del VPC](./firewall.md) o el de la máquina. Consulte el tutorial [Configuración de Red de la VM](./tutorials/vm_configuration.md).

## ¿Cómo se define el DNS inverso (PTR) de una IP pública?

En la pestaña **Public IPs** del VPC, elija **Edit** en el menú de acciones de la IP y, a continuación, rellene el campo **PTR record**. Una IP pública no asociada se encuentra en la lista **Public IPs** en la raíz del menú VPC. Cloud Temple no comprueba que este nombre apunte a la dirección: cree también el registro A correspondiente en su zona DNS. La publicación del PTR puede tardar hasta una hora: compruébela con `dig -x <IP pública>`. Consulte [Registro PTR de una IP pública](./tutorials/vm_configuration.md#3-registro-ptr-de-una-ip-pública-opcional).

## ¿Cómo se libera un pool que aloja un nodo del VPC?

Con el tipo **Dedicated**, los nodos del VPC (sus routers y su pasarela) se despliegan en sus pools IaaS OpenSource. Algunas operaciones en un pool, como el reinicio de su host maestro o la puesta en mantenimiento de su último Block Storage disponible, fallan mientras aloje uno: migre primero el nodo a otro pool. Consulte [Migrar un nodo del VPC](./tutorials/node_migration.md).

## ¿Cómo se configura el cortafuegos del VPC?

En la pestaña **Firewall** del VPC, en la Consola, o mediante la API: en ambos casos se definen grupos de direcciones IP, servicios y las políticas que autorizan los flujos entre esos grupos. Consulte [Cortafuegos](./firewall.md) y el tutorial [Filtrar los flujos con el cortafuegos](./tutorials/firewall_configuration.md).

## Mis máquinas ya no acceden a Internet desde la activación del cortafuegos: ¿por qué?

Una vez activado, el cortafuegos también rechaza los flujos salientes. Cree una política cuyo destino sea el grupo **Internet**, para los servicios necesarios: por ejemplo, **Entire VPC** hacia **Internet** para `https`. Consulte [Flujos con Internet](./firewall.md#flujos-con-internet).

## ¿Filtra el cortafuegos los flujos dentro de una red privada?

No entre direcciones privadas: esos flujos no pasan por el cortafuegos. En cambio, una conexión hacia la IP pública de una máquina de la misma red privada pasa por la pasarela del VPC: una vez activado, el cortafuegos la bloquea por defecto. Dentro de una red privada, utilice por tanto la dirección privada. Una segmentación más fina es responsabilidad del cliente (cortafuegos de las máquinas o equipo de seguridad dedicado). Consulte la [matriz de responsabilidades (RACI) VPC](../../contractual/network/raci_vpc.md).

## ¿Ofrece el VPC peering entre VPC, VPN, IPv6 o rutas estáticas?

Por el momento, no. Siga la evolución del producto en la [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3AVPC).
