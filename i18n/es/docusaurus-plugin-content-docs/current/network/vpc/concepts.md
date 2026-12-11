---
title: Conceptos
---

<a id="concepts-vpc"></a>
<a id="définition-et-positionnement"></a>

## Presentación

El **VPC (Virtual Private Cloud)** es un servicio de red gestionado que permite crear redes privadas aisladas, seguras y administrables desde la consola Cloud Temple. Ofrece una experiencia cloud-native: la configuración de la red y de la seguridad está automatizada, sin equipos de red que instalar ni gestionar.

Las redes privadas del VPC interconectan los servicios **IaaS OpenSource**, **IaaS VMware** y **VM Instances**.

### VPC vs Private Backbone

Se proponen dos modos de consumo de red:

* **Private Backbone (oferta histórica)**:
  * ideal para expertos que buscan la máxima autonomía y configuraciones de red específicas (L2 extendido);
  * requiere la instalación y la gestión manual de equipos de seguridad (cortafuegos, routers);
  * gestión manual del plan de direccionamiento.

* **VPC**:
  * diseñado para una experiencia cloud-native y automatizada;
  * seguridad integrada (pasarela, filtrado, NAT) sin gestión de equipos de terceros;
  * servicio gestionado, en alta disponibilidad;
  * ideal para proyectos modernos, DevOps y el alojamiento de aplicaciones web.

<a id="cas-dusage"></a>

### Destinatarios y casos de uso

* **Alojamiento de aplicaciones críticas** que requieren un aislamiento fuerte.
* **Segmentación multiproyecto** (producción, preproducción, desarrollo).
* **Entornos de prueba** efímeros y aislados.
* **Bases de red soberanas** para datos sensibles.

## Ventajas

| Ventaja                     | Descripción                                                                                 |
|-----------------------------|---------------------------------------------------------------------------------------------|
| Alta disponibilidad         | El plano de datos está diseñado para una disponibilidad del 99,99 %.                        |
| Multizona sin reconfiguración | Un mismo plan de direccionamiento se extiende sobre varias zonas de disponibilidad, sin reconfiguración IP. |
| Seguridad integrada         | Pasarela, filtrado y NAT incluidos, sin equipos de red que gestionar.                       |
| Gestión unificada           | Gestión desde la consola o mediante API.                                                    |
| Soberanía                   | Servicio cualificado SecNumCloud.                                                           |

<a id="fonctionnalités-principales"></a>

## Funcionalidades

| Funcionalidad                 | Descripción                                                                 |
|-------------------------------|-----------------------------------------------------------------------------|
| **Redes privadas regionales** | Despliegue multi-AZ y propagación L2 transparente.                          |
| **Private Networks**          | Redes segmentadas a las que se conectan las máquinas IaaS OpenSource, IaaS VMware y VM Instances. |
| **Enrutamiento nativo**       | Enrutamiento entre las redes privadas de un mismo VPC, sin configuración. Con el cortafuegos activado, solo pasan los flujos autorizados. |
| **IPAM & DHCP**               | Reserva de las direcciones IP privadas por dirección MAC, asignadas a las máquinas por DHCP. |
| **Acceso a Internet**         | Salida hacia Internet una vez activada la pasarela: por la IP flotante de la máquina si tiene una; si no, por la dirección IP pública del VPC. |
| **IP flotantes**              | Dirección IP pública asociada a una dirección IP privada, para exponer una máquina en Internet (traducción de direcciones 1:1). |
| **DNS inverso (PTR)**         | Registro PTR personalizable para cada IP flotante, en la Consola y mediante la API: consulte [Configuración de Red de la VM](./tutorials/vm_configuration.md#3-registro-ptr-de-una-ip-pública-opcional). |
| **Cortafuegos**               | Filtrado de los flujos entre las redes privadas y con Internet, por grupos de direcciones y servicios. Configurable en la Consola y mediante la API: consulte [Cortafuegos](./firewall.md). |

### Modos de despliegue

El tipo del VPC se elige al crearlo. Designa la infraestructura que aloja las instancias del VPC (routers, pasarela): en ambos casos, un VPC pertenece a un solo tenant.

* **Dedicated**: las instancias del VPC se despliegan en su infraestructura IaaS OpenSource. Este tipo requiere una suscripción a la oferta IaaS OpenSource y al menos una zona de disponibilidad OpenIaaS.
* **Mutualized**: las instancias del VPC se alojan en la infraestructura compartida de Cloud Temple. Este tipo no requiere ninguna infraestructura previa, para necesidades puntuales o entornos cloud-native.

## Arquitectura

El VPC se basa en una arquitectura redundante y de alta disponibilidad, que se apoya en el backbone inter-AZ de baja latencia de Cloud Temple.

### Componentes clave

* **Router VPC**: en el núcleo de cada VPC, enruta el tráfico entre los distintos Private Networks (tráfico este-oeste) y aloja el servicio DHCP y el cortafuegos.
* **Private Networks (VLANs)**: segmentos de red de nivel 2 que conectan sus máquinas virtuales. Se extienden de forma nativa sobre varias zonas de disponibilidad sin reconfiguración IP.
* **Pasarela externa (External Gateway)**: punto de entrada y salida opcional para el tráfico de Internet (norte-sur). Asegura la traducción de direcciones: salida por la IP flotante de la máquina o, en su defecto, por la dirección IP pública del VPC; exposición de las máquinas por IP flotante.

## Regiones y zonas de disponibilidad

El VPC está disponible en la región FR1. Sus redes privadas se extienden sobre varias zonas de disponibilidad, con un plan de direccionamiento único.

## Especificaciones técnicas

| Parámetro                 | Valor                           |
|---------------------------|---------------------------------|
| VPC por tenant            | 8                               |
| Redes privadas por VPC    | 16                              |
| Direccionamiento IP       | IPv4 privado (RFC 1918)         |
| Tamaño de una red privada | `/24` como mínimo               |
| Tráfico inter-AZ          | Incluido                        |
| Tráfico entrante          | Incluido                        |

### Límites

* 8 VPC por tenant y 16 redes privadas por VPC.
* Las redes privadas son IPv4, en los rangos RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), de tamaño `/24` o mayor, sin solapamiento dentro de un mismo VPC.
* En cada red privada, las direcciones asignables a las máquinas comienzan en la dirección de red + 10 (por ejemplo `192.168.1.10` para `192.168.1.0/24`). Las direcciones anteriores están reservadas: la pasarela utiliza la primera (`192.168.1.1`).

## Seguridad y cumplimiento

El VPC está certificado HDS e ISO 27001, y cualificado SecNumCloud.

<a id="isolation-et-sécurité"></a>

### Aislamiento y seguridad

El VPC garantiza un aislamiento estricto:

* cada VPC es una entidad de red independiente, aislada lógicamente de los demás tenants;
* con el tipo Dedicated, las instancias del VPC se despliegan en sus propios recursos IaaS OpenSource;
* todas las operaciones de configuración son trazables mediante la consola.

## Disponibilidad del servicio

| Elemento                                                     | Objetivo de disponibilidad, medido sobre un mes |
|--------------------------------------------------------------|-----------------------------------------------|
| Plano de datos (enrutamiento entre redes, NAT, DNAT)         | 99,99 %                                       |
| Plano de control (API, consola)                              | 99,9 %                                        |

## Responsabilidades

El reparto de responsabilidades entre el cliente y Cloud Temple se detalla en la [matriz de responsabilidades (RACI) VPC](../../contractual/network/raci_vpc.md).

## Reversibilidad

La configuración del VPC (redes privadas, direcciones IP, IP públicas, cortafuegos) se puede leer mediante la API: puede exportarla antes de la finalización del servicio.

## Próximas evoluciones

Siga la evolución del producto en la [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3AVPC).

## Precios

Los precios del VPC se publican en la página del producto en el sitio web de Cloud Temple:
[VPC — precios](https://www.cloud-temple.com/produits/virtual-private-cloud-souverain/).
