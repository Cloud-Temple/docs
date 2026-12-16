---
title: Preguntas frecuentes sobre VM Instances
sidebar_position: 4
---

# Preguntas frecuentes sobre VM Instances

## ¿Qué son las cuotas de VM Instances?

Las **cuotas** definen la cantidad máxima de recursos que su tenant
puede utilizar para sus VM Instances. Se establecen tres límites:

| Cuota | Recurso contabilizado |
|---|---|
| **vCPU** | Número total de procesadores virtuales asignados a las instancias del tenant. |
| **RAM** | Cantidad total de memoria asignada a las instancias del tenant. |
| **Almacenamiento** | Capacidad total aprovisionada para los discos de sistema y los discos adicionales. |

Estos límites se comparten entre las instancias del tenant. Se refieren a los
recursos configurados: una VM con **4 vCPU** cuenta como 4 vCPU en el
cálculo, incluso si sus aplicaciones utilizan poco procesador. El almacenamiento
se contabiliza según la capacidad aprovisionada de los discos, independientemente
del espacio realmente ocupado por los archivos.

Cada cuota es independiente: disponer de vCPU disponibles no permite
superar el límite de RAM o de almacenamiento.

Por ejemplo, con una cuota de **20 vCPU**, si sus instancias ya contabilizan
**16**, puede solicitar **4 vCPU adicionales**, sujeto a las
cuotas de memoria y almacenamiento y a la capacidad disponible.

Cuando una operación provocaría el excedente de una cuota, se deniega.
Esto es particularmente el caso durante la creación de una VM, el aumento de sus
recursos o la adición de almacenamiento.

Puede consultar sus límites y su utilización en la **Consola
Cloud Temple**. Una cuota fija un límite de consumo. La creación o el
reinicio de una instancia sigue sujeto a la capacidad disponible.

## ¿Cómo aumentar sus cuotas?

Para aumentar sus cuotas de VM Instances, abra una **solicitud de soporte
Cloud Temple** especificando el tenant concernido, los nuevos límites deseados
en vCPU, RAM y almacenamiento, así como su necesidad.

## ¿Cuál es la relación entre cuotas y facturación?

Las cuotas definen sus **límites autorizados**. La facturación depende de los
recursos utilizados y de los servicios contratados: el límite de cuota no
corresponde a la cantidad de recursos facturados.

Para una VM por uso, las **vCPU y la RAM configuradas se facturan cuando la
VM está encendida**, independientemente de la carga real de sus aplicaciones. La
facturación del compute es por hora, **siendo debida toda hora iniciada**.

| Recurso | VM encendida | VM apagada |
|---|---|---|
| **vCPU y RAM configuradas** | Facturadas por hora. | Facturación suspendida. |
| **Disco de sistema y discos adicionales** | Facturados por Go asignado. | Siempre facturados mientras se conserven. |
| **Almacenamiento de copia de seguridad** | Facturado según el almacenamiento consumido. | Sigue siendo facturado si las copias de seguridad se conservan. |
| **Red, tenant y soporte** | Según los servicios y suscripciones contratadas. | Según los servicios y suscripciones contratadas. |

## ¿Qué sigue siendo facturado cuando la VM está apagada?

El apagado de la VM **suspende la facturación de las vCPU y de la RAM**. No
elimina ni la VM ni sus volúmenes persistentes: el SO, los software y los
datos almacenados en estos volúmenes se conservan.

Los otros recursos y suscripciones conservados siguen siendo facturados según sus
reglas: en particular el disco de sistema, los volúmenes adicionales, el almacenamiento
de copia de seguridad conservado, los servicios de red contratados, el tenant y el soporte.
La suspensión de la facturación del compute no describe el mecanismo técnico
de liberación o de reserva de los recursos físicos.

## ¿Está garantizada la capacidad al reinicio o a la creación?

El reinicio después de un apagado y la creación de una nueva VM están sujetos a
la capacidad disponible. No hay
compromiso de recuperar un tamaño dado, incluso si ese tamaño había sido
utilizado en una campaña anterior. Destruir y luego recrear la VM no
constituye una reserva de capacidad.

Para obtener un compromiso de capacidad, es necesario suscribirse a una **instancia
reservada**, dentro del alcance y según las condiciones de la reserva.
La tarificación horaria y el carácter dedicado de las vCPU Performance no
constituyen, por sí solos, una reserva.

## ¿Es necesario suscribirse a una activación de zona de disponibilidad para VMI?

No. La suscripción a una activación AZ facturada concierne la oferta **IaaS**;
no es necesaria para utilizar **VM Instances**. Sin embargo, elige
la AZ de alojamiento durante el despliegue de la VM.

El tenant es una suscripción recurrente. La activación AZ de la oferta IaaS es
también recurrente; la elección de una AZ para una VMI no desencadena esta
suscripción IaaS.

## ¿Qué soporte se necesita para un cliente directo o acompañado por un partner?

Un **cliente directo** debe suscribirse al **Soporte Standard como mínimo**,
aunque administre él mismo el SO y las aplicaciones.

El **Soporte Basic** está destinado a los clientes acompañados por un **partner
formado**. No constituye una alternativa al Soporte Standard para un
cliente directo. El alcance del partner y las condiciones del soporte son
a definir en la suscripción. Ver los [niveaux de support](https://www.cloud-temple.com/produits/niveaux-de-support/) para los horarios y los plazos de toma en carga.

## ¿Se puede administrar una instancia en SSH sin Bastion?

Sí. Una instancia expuesta en una **IP pública** puede ser alcanzada en SSH si
el servicio SSH está configurado en el SO y si las reglas de red autorizan
el flujo. El cliente es responsable del filtrado, en particular de la restricción
a las IP de origen autorizadas, y de la configuración del acceso SSH.

El Bastion no es un prerrequisito sistemático de VM Instances. Proporciona
otra vía de administración desde la consola, sin exposición directa
de la VM a Internet. Ver los [concepts réseau](./concepts#red) y los
[concepts Bastion](../../bastion/concepts).

## ¿Cómo realizar una prueba antes de elegir la configuración?

Puede probar una configuración de VM Instances en **auto-servicio**, sobre
sus propios software y conjuntos de datos, antes de elegir su dimensionamiento.

El **compute se factura por hora, sin compromiso mensual**. Esta
flexibilidad facilita las pruebas cortas: para una prueba de unas pocas horas, la
parte compute se calcula sobre esas horas, al tarifario habitual del servicio. Toda hora de compute iniciada es debida. A
configuración idéntica, adapta así el presupuesto de cálculo a la duración de
su prueba, de unas pocas horas a varios días.

Los otros recursos y suscripciones necesarios para la prueba, en particular el almacenamiento,
la red, el tenant y el soporte, siguen sujetos a sus propias condiciones
tarifarias. El coste total de la prueba no se limita, por tanto, al compute.

Compare el tiempo de cálculo y el pico de RAM sobre su conjunto de datos, luego
apague la VM al final de la prueba para suspender la facturación CPU/RAM. Los
volúmenes persistentes permiten conservar su entorno para lo que sigue.

## ¿Una lámina PERF3 suscrita al mes es una VMI?

No. Una lámina PERF3 dedicada de la oferta **IaaS Open Source** relève de una
suscripción IaaS distinta de VM Instances. El compromiso de un mes de esta
referencia no debe confundirse con el consumo horario de VMI.
Consulte los [concepts IaaS Open Source](../../iaas_opensource/concepts)
y el catálogo tarifario aplicable antes de comparar las ofertas.

## ¿Qué es un flavor custom?

Un **flavor custom** es una plantilla de recursos personalizada para una VM. Permite
definir el número de **vCPU** y la cantidad de **RAM** según las
necesidades de la carga de trabajo.

Los límites y combinaciones realmente disponibles son los expuestos en
la Consola Cloud Temple.

Para más detalles, consulte la página [Concepts](./concepts).

## ¿Cuál es la diferencia entre un template y un flavor?

El **template** corresponde a la imagen utilizada para desplegar el sistema
operativo o la appliance. El **flavor** corresponde a los recursos asignados
a la VM, en particular el número de vCPU y la cantidad de RAM.

Durante el despliegue, el template y el flavor se seleccionan por separado.

## ¿Se pueden modificar los recursos de una VM existente?

La documentación confirma que los parámetros **CPU** y **RAM** pueden ser
modificados cuando la VM está apagada.

Las condiciones exactas aplicables al paso de un flavor predefinido a un flavor
custom, así como al cambio de familia de instancia, deben ser verificadas
en la Consola Cloud Temple antes de cualquier compromiso.

Ver la [guía de inicio](./quickstart).

## ¿Se puede migrar una VM con un SO que no está disponible en la Marketplace?

Sí, una migración puede ser estudiada mediante restauración **Veeam en modo Bare Metal Recovery**. Este procedimiento permite en particular tratar un SO que no está propuesto en el catálogo estándar.

Para una VM restaurada desde un entorno de cliente, el soporte se refiere a la infraestructura VM. El buen funcionamiento del SO invitado, de las aplicaciones y de los agentes necesarios no está garantizado si estos no están instalados o configurados correctamente. El soporte del SO invitado está entonces limitado.

## ¿Se puede importar un disco VHD o VMDK en VM Instances?

Sí. Puede importar un disco de datos **VHD** o **VMDK** desde el servicio de Almacenamiento de Objetos de su tenant y seguir la progresión de la importación en la Consola. Esta operación añade un disco de datos a una VM Instance. La migración de una VM completa, incluyendo su sistema operativo, requiere un procedimiento de migración distinto. Una exportación VMDK de una instancia Amazon EC2 no es, por tanto, suficiente para recrear esta instancia en VM Instances.

El tutorial [Importer un disque depuis le stockage objet](tutorials/import_disks.md) detalla los formatos aceptados, las autorizaciones del bucket y las etapas en la Consola.

## ¿Está incluido gratuitamente el disco de sistema?

No. Un disco de sistema se crea automáticamente con cada VM para alojar el SO, pero se trata de un recurso de almacenamiento facturado por **Go** según el [catálogo tarifario oficial Cloud Temple](https://www.cloud-temple.com/nos-tarifs-publics/). Los recursos vCPU, RAM y almacenamiento se facturan por separado. Los volúmenes adicionales y las copias de seguridad activadas también se facturan según el catálogo aplicable.

## ¿Stormshield y FortiVM son compatibles con VM Instances?

Sí, las appliances virtuales Stormshield y FortiVM son compatibles con la **familia Enterprise**, sujeto al cumplimiento de los prerrequisitos técnicos y del alcance de soporte aplicable.

## ¿Se puede aumentar la frecuencia de las copias de seguridad automáticas?

La frecuencia es fija. Cuando la copia de seguridad automática está activada, se ejecuta una vez al día. Las políticas disponibles están descritas en la sección **Copia de seguridad y continuidad** de la [página Concepts](./concepts.md).

## ¿Cómo se calcula la retención de las copias de seguridad?

En **Development (DEV)** y **General Purpose (GP)**, la retención se expresa en número de puntos de restauración. Con una política de 30 puntos, si se realizan 30 copias de seguridad el mismo día, los 30 puntos conservados corresponden a ese único día. En **Enterprise**, la retención se expresa en días.

## ¿Son inmutables las copias de seguridad de VM Instances?

La inmutabilidad mediante S3 Object Lock no está disponible para las copias de seguridad de VM Instances.

## ¿Se puede restaurar un archivo desde una copia de seguridad?

La restauración archivo por archivo no está disponible para las copias de seguridad de VM Instances.

## ¿Dónde se almacenan las copias de seguridad?

Las copias de seguridad se almacenan en buckets dedicados del servicio S3 de Cloud Temple. Los clientes no tienen acceso directo a estos buckets.

## ¿Está incluida la replicación automática de una VM entre zonas de disponibilidad?

No. La replicación de VM no está incluida por defecto en VM Instances.

La elección de una zona de disponibilidad durante el despliegue no constituye, por tanto, una
replicación automática de la VM.
