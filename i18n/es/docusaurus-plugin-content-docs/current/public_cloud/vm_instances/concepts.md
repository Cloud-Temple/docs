---
title: Conceptos
---

## Presentación

El servicio **VM Instances** es un producto de cómputo compartido que permite desplegar máquinas virtuales bajo demanda, sin gestionar la infraestructura subyacente. Ofrece varias clases de servicio, desde el desarrollo con costes controlados hasta la producción crítica, y se integra nativamente con las redes Cloud Temple. Puede comenzar con una sola VM y escalar su uso sin mínimo.

### Públicos y casos de uso

- **Equipos de desarrollo** : entornos de prueba y de aceptación con costes controlados.
- **Producción web y de aplicaciones** : alojamiento de aplicaciones de negocio y sitios web.
- **Aplicaciones intensivas en datos** : bases de datos, procesamiento de datos.
- **Empresas y sector público** : alojamiento de datos en un entorno soberano.

## Ventajas

| Ventaja               | Descripción                                                                                         |
|------------------------|-----------------------------------------------------------------------------------------------------|
| Flexibilidad y elección   | Varias clases de servicio y plantillas para adaptar el coste a cada uso.                       |
| Simplicidad de gestión  | La infraestructura está completamente gestionada; las VM se despliegan desde la Marketplace en pocos minutos. |
| Soberanía           | Datos alojados en Francia, en un servicio calificado SecNumCloud.                                   |
| Integración completa   | Compatible con VPC y Private Backbone, gestionable por API y por Terraform.                  |
| Escalabilidad            | Sin mínimo: comienza con una sola VM.                                                   |

## Funcionalidades

| Funcionalidad             | Descripción                                                                                       |
|----------------------------|---------------------------------------------------------------------------------------------------|
| Clases de servicio         | Development, General Purpose y Performance (vCPU dedicados).                                        |
| Plantillas predefinidas y personalizadas | Plantillas listas para usar, o número de vCPU y cantidad de RAM elegidos libremente.             |
| Despliegue Marketplace    | Creación de VM desde las imágenes oficiales de la Marketplace Cloud Temple.                      |
| Cloud-init                 | Preconfiguración automática de las instancias al inicio.                                         |
| Elección de zona           | Selección de la zona de disponibilidad en el momento del despliegue.                                             |
| Snapshots                  | Creación y gestión de snapshots desde la Consola.                                               |
| Almacenamiento persistente        | Disco sistema y volúmenes adicionales Flash, en clase Standard o Enterprise.                   |
| Red                     | Hasta 7 tarjetas de red, VPC con IP flotante, Private Backbone.                                 |
| Copia de seguridad (opcional)   | Copia de seguridad automática diaria con una retención según la familia de VM.                    |

### Despliegue e imágenes

Las VM Instances se despliegan desde las **imágenes oficiales de la Marketplace Cloud Temple**. Las plantillas disponibles son las de la [Marketplace filtrada para OpenIaaS](https://www.cloud-temple.com/marketplace/?m_deployment%5B%5D=openiaas&post_type=marketplace). Este catálogo de imágenes seleccionadas garantiza entornos probados, mantenidos y listos para usar para cada sistema operativo soportado.

El servicio soporta **Cloud-init** para la preconfiguración automática de las instancias al inicio (inyección de claves SSH, configuración de red, scripts de inicialización, etc.).

### Migración de un SO fuera de la Marketplace

Un sistema operativo que no está disponible en la Marketplace puede ser objeto de una migración mediante restauración **Veeam en modo Bare Metal Recovery**, sujeto a validación técnica. El funcionamiento de la infraestructura VM queda garantizado, pero no el del SO invitado, de sus aplicaciones o de los agentes necesarios cuando estos no están instalados o configurados correctamente. El soporte del SO invitado queda entonces limitado.

### Automatización

El servicio es completamente gestionable mediante:

- **Consola Cloud Temple** : interfaz gráfica para la gestión diaria y la visualización de métricas (CPU, RAM, disco);
- **API REST Cloud Temple** : control programático del ciclo de vida de las VM;
- **Provider Terraform Cloud Temple** : Infrastructure as Code.

## Arquitectura

Las VM Instances se ejecutan sobre una infraestructura compartida, con un aislamiento lógico estricto entre los clientes. Todos los volúmenes son **volúmenes Flash persistentes montados en red** (*network-attached*): no existe almacenamiento local efímero, y sus datos se conservan independientemente del estado de la máquina virtual.

Cada VM se conecta al **VPC** o al **Private Backbone** a través de sus tarjetas de red, y puede desplegarse desde la Marketplace en la zona de disponibilidad de su elección.

## Regiones y zonas de disponibilidad

El servicio VM Instances está desplegado en la región **FR1**. Al crear una máquina virtual, puede elegir la **zona de disponibilidad (AZ)** en la que será alojada. Esta elección no requiere la activación de zona de disponibilidad de la oferta IaaS.

Para saber más sobre las zonas de disponibilidad y las regiones Cloud Temple, consulte:

- [Conceptos de las zonas de disponibilidad](../../additional_content/concepts_regional.md#zonas-de-disponibilidad)
- [Conceptos de las regiones](../../additional_content/concepts_regional.md)

## Características técnicas

### Clases de servicio

El servicio ofrece tres clases de servicio adaptadas a diferentes tipos de cargas de trabajo:

| Clase | Descripción | Recursos |
|--------|-------------|------------|
| **Development** | Coste optimizado, para entornos de prueba, integración y aceptación. Adecuado para cargas no críticas con uso variable. | Compartidos |
| **General Purpose** | Equilibrio óptimo vCPU/RAM para cargas de trabajo estándar (aplicaciones web, microservicios, bases de datos de tamaño moderado). | Compartidos |
| **Performance** | Diseñado para cargas de trabajo intensivas que requieren un alto rendimiento de CPU. **Los vCPU son dedicados** para garantizar un rendimiento constante. | vCPU dedicados |

### Plantillas (Flavors)

Se ofrecen plantillas predefinidas para cada clase de servicio. También es posible crear **plantillas personalizadas** eligiendo libremente el número de vCPU y la cantidad de RAM.

#### Development

Optimizado para entornos de prueba, integración y aceptación con un coste controlado.

| Flavor | vCPU | RAM | Uso típico |
|--------|------|-----|------------|
| dev.small | 1 | 2 Go | Prueba unitaria, CI ligera |
| dev.medium | 2 | 4 Go | Integración, herramientas internas |
| dev.large | 4 | 8 Go | Entorno de aceptación |

#### General Purpose

Adecuado para aplicaciones web, microservicios y bases de datos de tamaño moderado.

| Flavor | vCPU | RAM | Uso típico |
|--------|------|-----|------------|
| gp.small | 1 | 4 Go | Microservicio, prueba funcional |
| gp.medium | 2 | 8 Go | Servidor web, aplicación ligera |
| gp.large | 4 | 16 Go | Aplicación estándar |
| gp.xlarge | 8 | 32 Go | Base de datos media |
| gp.2xlarge | 16 | 64 Go | Aplicación crítica |

#### Performance

Los **vCPU son dedicados** para garantizar un rendimiento constante, incluso bajo carga elevada.

| Flavor | vCPU | RAM | Uso típico |
|--------|------|-----|------------|
| perf.medium | 2 | 4 Go | Cálculo ligero, CI/CD |
| perf.large | 4 | 8 Go | Procesamiento por lotes, codificación |
| perf.xlarge | 8 | 16 Go | Cálculo intensivo |
| perf.2xlarge | 16 | 32 Go | Simulación, analítica |

#### Plantillas personalizadas

Es posible crear una plantilla personalizada seleccionando libremente:

- El número de vCPU
- La cantidad de RAM

Esta flexibilidad permite adaptar precisamente el dimensionamiento a las necesidades de las aplicaciones optimizando al mismo tiempo los costes.

Los siguientes límites se aplican por VM, según la familia seleccionada y sujeto a la cuota y la capacidad disponible.

| Familia | vCPU máximo | RAM máxima |
| --- | ---: | ---: |
| Development | 16 | 24 Gio |
| General Purpose | 32 | 128 Gio |
| Enterprise (beta) | 32 | 128 Gio |

:::note
Las especificaciones de las plantillas pueden evolucionar. Consulte la consola Cloud Temple para la lista actualizada.
:::

### Almacenamiento

Todos los volúmenes del servicio VM Instances son **volúmenes Flash persistentes montados en red** (*network-attached*). No existe almacenamiento local efímero: sus datos se conservan independientemente del estado de la máquina virtual.

#### Disco sistema

Cada máquina virtual dispone automáticamente de un **disco sistema Flash** para alojar el sistema operativo. Este disco es un recurso de almacenamiento del servicio y no es gratuito; su tamaño depende del sistema operativo elegido:

- Tamaño: entre **15 y 100 Go** según el SO seleccionado.

El disco sistema se factura por **Go**. Su creación automática con la VM significa que es necesario para el despliegue del SO, y no que está incluido gratuitamente.

#### Volúmenes adicionales

Es posible añadir volúmenes de almacenamiento adicionales a cada máquina virtual:

- **Tamaño** : de **1 a 2 048 Go** por volumen
- **Número máximo** : 16 volúmenes por VM
- **Límite por familia** : **2 To por VM** en Development y General Purpose; **16 To por VM** en Enterprise
- **Granularidad** : asignación por Go
- **Facturación** : por Go asignado, con elección de la clase de almacenamiento

#### Clases de almacenamiento

Dos clases de almacenamiento en bloque están disponibles para los volúmenes adicionales:

| Clase | Uso | Rendimiento | Tamaño mínimo | Tamaño máximo |
| --- | --- | --- | --- | --- |
| **Enterprise** | Almacenamiento en bloque de alto rendimiento para cargas de trabajo sensibles a la latencia. | **7 500 IOPS/To** | **1 Go** | **2 048 Go** |
| **Standard** | Almacenamiento en bloque estándar adecuado para la mayoría de las cargas de trabajo. | **1 500 IOPS/To** | **1 Go** | **2 048 Go** |

Estas clases se basan en el [almacenamiento en bloque](../../storage/block/block_storage.md) de Cloud Temple, cuya página describe la tecnología y la arquitectura.

### Red

#### Interfaz de red

Cada VM instance puede disponer de **1 a 7 tarjetas de red**. Cada tarjeta de red está asociada a **una sola red**.

#### Compatibilidad de red

Esta interfaz puede conectarse a dos tipos de redes Cloud Temple:

- **Red privada de backbone** : red privada compartida con aislamiento lógico estricto entre los tenants. Ideal para interconectar sus recursos Cloud Temple en un entorno controlado. [Más información](../../network/private_network/private_network.md)
- **VPC (Virtual Private Cloud)** : red privada completamente gestionada que permite una segmentación avanzada y una configuración de red detallada de sus entornos. [Más información](../../network/vpc/vpc.md)

#### IP flotante (Floating IP)

En una red **VPC**, es posible asociar una **IP flotante** a una VM instance. Una IP flotante es una dirección IP pública que puede adjuntar o desadjuntar libremente de una instancia, independientemente de su ciclo de vida.

#### Appliances virtuales

Las appliances virtuales **Stormshield** y **FortiVM** son compatibles con la **familia Enterprise**, sujeto al cumplimiento de los requisitos técnicos y al alcance de soporte aplicable.

### Límites

- **Volúmenes** : 16 volúmenes adicionales por VM, de 1 a 2 048 Go cada uno.
- **Tarjetas de red** : 7 por VM, con una sola red por tarjeta.
- **Capacidad disponible** : la creación y el reinicio de una VM están sujetos a la capacidad disponible.

## Seguridad y conformidad

VM Instances está certificado HDS e ISO 27001, y calificado SecNumCloud.

- **Aislamiento** : entorno compartido con aislamiento lógico estricto entre los clientes.
- **Cifrado** : el cifrado en reposo de la infraestructura de almacenamiento subyacente está garantizado por el servicio. VM Instances no permite configurar una clave de cliente mediante un HSM-KMS para cifrar sus volúmenes. El cifrado a nivel de aplicación de los datos (sistema de archivos, base de datos) queda a su cargo.
- **Residencia de los datos** : datos alojados en Francia.

<a id="protection-des-données"></a>

## Copia de seguridad y continuidad

### Copia de seguridad (opcional)

La copia de seguridad automática es una opción facturada adicionalmente. Cuando está activada, se ejecuta una vez al día, entre las **20 h y las 22 h**. La frecuencia automática es fija. La política `No Backup` desactiva la copia de seguridad automática.

| Familia de VM | Políticas de retención |
| --- | --- |
| **Development (DEV)** y **General Purpose (GP)** | 7, 30 o 90 puntos de restauración. |
| **Enterprise** | 7, 30 o 90 días. |

En **DEV** y **GP**, varias copias de seguridad realizadas el mismo día cuentan cada una como un punto de restauración. Por ejemplo, con una política de **30 puntos de restauración**, si se realizan 30 copias de seguridad el mismo día, los 30 puntos conservados corresponden a ese único día.

Las copias de seguridad se almacenan en buckets dedicados del servicio S3 de Cloud Temple. Estos buckets no son directamente accesibles por los clientes. Las copias de seguridad de VM Instances no admiten la inmutabilidad mediante S3 Object Lock ni la restauración archivo por archivo.

:::info
La replicación de VM no está incluida.
:::

<a id="sla-et-disponibilité"></a>

## Disponibilidad del servicio

El objetivo de disponibilidad es del **99,9 % por VM Instance**, medido sobre un mes. Cubre los recursos de cómputo (CPU, RAM); la conectividad de red y el almacenamiento persistente tienen sus propios compromisos. La garantía de recursos depende de la clase de servicio elegida.

Las herramientas VM, preinstaladas en las imágenes de la Marketplace, son necesarias para la medición de disponibilidad: se recomienda no desactivarlas ni eliminarlas.

## Responsabilidades

La distribución de las responsabilidades entre el cliente y Cloud Temple se detalla en la [matriz de responsabilidades (RACI) VM Instances](../../contractual/vm-instances/raci.md).

El acceso al servicio para un **cliente directo** requiere como mínimo el **Soporte Standard**, incluso si el cliente administra él mismo el SO y las aplicaciones. El **Soporte Basic** está destinado a los clientes acompañados por un partner formado.

## Reversibilidad

| Operación                 | Entregable                              | Plazo       | Coste       |
|---------------------------|---------------------------------------|-------------|------------|
| Exportación de datos        | Imágenes de discos, en formatos estándar | 30 días | Sin coste |
| Asistencia a la migración | Soporte técnico                     | Bajo demanda | Bajo presupuesto  |
| Purga segura           | Certificado de destrucción             | 7 días     | Incluido     |

## Tarificación

El cómputo se factura por hora, sin compromiso mensual; toda hora iniciada se debe. El apagado de una VM suspende la facturación de los vCPU y de la RAM, pero no la del almacenamiento. El detalle de las reglas de facturación y de las cuotas se describe en la [FAQ VM Instances](./faq.md). Los precios se publican en la página de producto del sitio Cloud Temple:
[VM Instances — tarifas](https://www.cloud-temple.com/produits/vm-instances/).
