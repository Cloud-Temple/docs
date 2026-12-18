---
title: Conceptos
---
import metricsHypervisorsCo2 from '@site/docs/console/metrics/images/metrics_hypervisors_co2.png'
import dashboardOccupation from '@site/docs/console/images/dashboard_occupation_options.jpg'
import shivaMetric_000 from '@site/docs/console/metrics/images/shiva_metric_000.png'
import shivaMetric_001 from '@site/docs/console/metrics/images/shiva_metric_001.png'
import shivaMetric_002 from '@site/docs/console/metrics/images/shiva_metric_002.png'
import shivaMetric_003 from '@site/docs/console/metrics/images/shiva_metric_003.png'
import shivaMetric_004 from '@site/docs/console/metrics/images/shiva_metric_004.png'
import shivaMetric_006 from '@site/docs/console/metrics/images/shiva_metric_006.png'
import shivaMetric_007 from '@site/docs/console/metrics/images/shiva_metric_007.png'
import shivaMetric_008 from '@site/docs/console/metrics/images/shiva_metric_008.png'
import shivaMetric_009 from '@site/docs/console/metrics/images/shiva_metric_009.png'
import shivaMetric_010 from '@site/docs/console/metrics/images/shiva_metric_010.png'
import shivaMetric_011 from '@site/docs/console/metrics/images/shiva_metric_011.png'
import shivaMetric_012 from '@site/docs/console/metrics/images/shiva_metric_012.png'
import shivaMetric_013 from '@site/docs/console/metrics/images/shiva_metric_013.png'
import shivaMetric_014 from '@site/docs/console/metrics/images/shiva_metric_014.png'
import grafanaDashboards_003 from '@site/docs/console/metrics/images/grafana_dashboards_003.png'
import grafanaDashboards_004 from '@site/docs/console/metrics/images/grafana_dashboards_004.png'
import grafanaDashboards_002 from '@site/docs/console/metrics/images/grafana_dashboards_002.png'

## Presentación

La mayoría de los clientes __Cloud Temple__ disponen de herramientas de visualización, monitorización y metrología para el seguimiento de sus operaciones.

La filosofía de la Consola es permitir el acceso a los datos para integrarse en este conjunto de herramientas mediante un proxy Prometheus integrado.

Este proxy le permite consultar y manipular los datos desde una herramienta de visualización como [Grafana](https://grafana.com).

Sin embargo, es posible visualizar ciertos datos de rendimiento de sus recursos Cloud en la interfaz web de la Consola.

*__Nota :__ La filosofía __Cloud Temple__ no es integrar únicamente gráficos en la interfaz web, sino también ofrecer la máxima cantidad de información accesible mediante la API*

El servicio incluye también la visibilidad de las operaciones planificadas y los incidentes (intervenciones, mantenimientos, informes de incidentes) desde la Consola, con notificaciones por correo electrónico.

## Ventajas

| Ventaja                     | Descripción                                                                                       |
|------------------------------|---------------------------------------------------------------------------------------------------|
| Estándar abierto              | Las métricas se exponen en formato Prometheus y se consultan en PromQL, sin lenguaje propietario. |
| API-first                    | Cada métrica visible en la interfaz web también es accesible mediante la API.                     |
| Visibilidad inmediata         | Se incluyen paneles de control integrados en la Consola para IaaS VMware y OpenIaaS.                    |
| Grafana listo para usar      | La Consola se añade como datasource Prometheus en Grafana, con paneles de control open source.      |
| Métricas ambientales  | Emisiones de CO₂ y consumo energético disponibles de forma nativa.                             |

## Funcionalidades

| Funcionalidad                  | Descripción                                                                          |
|---------------------------------|--------------------------------------------------------------------------------------|
| Proxy Prometheus                | API compatible con PromQL, consultable desde Grafana o cualquier herramienta compatible.          |
| Paneles de control integrados       | Métricas IaaS VMware y OpenIaaS en la interfaz web de la Consola.                |
| Métricas ambientales     | CO₂ y consumo energético (kWh) por recurso.                                 |
| Operaciones e incidentes         | Intervenciones planificadas e incidentes visibles en la Consola, notificaciones por correo electrónico. |

### Paneles de control integrados en la interfaz web

*__Nota :__ Para acceder a estos paneles de control, es necesario poseer el derecho __'metric_read'__*

#### Vista global

El [panel de control del tenant](../dashboard.md) ofrece tarjetas personalizables. Para un resumen de las métricas, haga clic en **Personalizar** y luego añada la tarjeta **Ocupación de la infraestructura**. En sus parámetros, seleccione **VMware**, **OpenIaaS**, o ambos, según sus accesos.

Esta tarjeta muestra las tasas de ocupación de CPU, RAM y almacenamiento a partir de las últimas mediciones disponibles, promediadas sobre las infraestructuras concernidas. Estas tasas se distinguen de los límites mostrados en la tarjeta **Cuotas**. Para examinar los históricos, utilice las páginas **Métricas** de cada producto descritas a continuación.

<img src={dashboardOccupation} alt="Paramètres de la carte Occupation de l'infrastructure, avec sélection de VMware et OpenIaaS" style={{maxWidth: 380}} />

La tarjeta **Mis alertas** complementa este resumen. Permite elegir las alertas supervisadas y el nivel mínimo, y luego acceder a las páginas de los recursos concernidos. Sus [ajustes y filtros](../dashboard.md#leer-las-alertas) son independientes de los de las métricas.

#### Métricas VMware - Vista global

En el menú __'VMware'__, un panel de control específico está disponible en el submenú __'Métricas'__. Agrupa 4 pestañas :

##### Resumen

Esta pestaña presenta un resumen de las métricas VMware. La tarjeta **Ocupación de la infraestructura** del panel de control del tenant ofrece una vista sintética, según los productos seleccionados.

<img src={shivaMetric_000} />

##### Cómputo

En esta pestaña, se encuentra el número de __AZ__, de __Clusters__, de __ESXs__, la __emisión de carbono__, la __estimación del consumo__, así como 7 gráficos
que ofrecen un estado de las cosas muy visual de su entorno VMware. La estimación del consumo en kw/h se calcula sobre la media de las mediciones que cubren el período elegido, referida a una hora.

Puede elegir el intervalo de fechas a cubrir, así como el tipo de agrupación de datos (por defecto, los datos se agrupan para el conjunto de su perímetro). Al elegir __Host__ por ejemplo:

<img src={shivaMetric_001} />

<img src={shivaMetric_002} />

Al pasar el cursor sobre cada uno de los gráficos, se presentan los detalles de los nombres de recursos y sus valores. Al hacer clic en estos mismos gráficos, se abre un pequeño tooltip, y le permite consultar más fácilmente los detalles correspondientes a la fecha clicada :
<img src={shivaMetric_014} />

##### Almacenamiento

De la misma manera que en la pestaña "Cómputo", se encuentran diferentes informaciones : el número de __AZ__, de __datastore clusters__, de __datastores__ así como 2 gráficos. El mismo principio de filtros se aplica, pero aquí, podemos agrupar por __Cluster SDRS__ y __Datastore__.

<img src={shivaMetric_004} />

##### Máquinas virtuales

Se encuentra aquí una vista global de la salud de las máquinas virtuales.

Este resumen ofrece, sobre el intervalo de tiempo seleccionado :

- el número de CPU y la __media de utilización de CPU__,
- el número de Go de memoria y la __media de uso de la memoria__,
- Las medias de __latencia de acceso al almacenamiento__ en lectura y en escritura,
- El __'CPU Ready'__ medio de la máquina virtual (lo que corresponde al tiempo medio de espera de disponibilidad de un core físico por la máquina virtual).

<img src={shivaMetric_006} />

Para cada VM, puede acceder al histórico de sus rendimientos haciendo clic en el icono verde __'Historial'__ de la máquina virtual en la columna acción. :

<img src={shivaMetric_003} />

Accede entonces a la página de visualización gráfica de los datos historizados, incluyendo una vista __rendimiento ambiental__ :

<img src={shivaMetric_007} />

#### Métricas VMware - Vista por recurso

Es posible consultar también una parte de las métricas relacionadas con VMware, pero esta vez más específicamente para un __Host__ o un __Datastore__ dado.

##### Host

En la vista de un Host, se puede consultar para un período dado, el __consumo energético__ así como la estimación de __emisiones de carbono__.

<img src={shivaMetric_008} />

##### Datastore

En la vista de un Datastore, se puede consultar para un período dado los __IOPS__.

<img src={shivaMetric_009} />

#### Métricas OpenIaaS

En el menú __'OpenIaaS'__, un panel de control específico está disponible en el submenú __'Métricas'__. Agrupa 3 pestañas :

##### Resumen

Esta pestaña presenta un resumen de las métricas OpenIaaS. La tarjeta **Ocupación de la infraestructura** del panel de control del tenant ofrece una vista sintética, según los productos seleccionados.

<img src={shivaMetric_010} />

##### Cómputo

En esta pestaña, se encuentra el número de __AZ__, de __Clusters__, de __Hosts__, así como 5 gráficos
que ofrecen un estado de las cosas muy visual de su entorno OpenIaaS.

Puede elegir el intervalo de fechas a cubrir, así como el tipo de agrupación de datos (por defecto, los datos se agrupan para el conjunto de su perímetro). Al elegir __Host__ por ejemplo:

<img src={shivaMetric_011} />

<img src={shivaMetric_012} />

##### Almacenamiento

De la misma manera que en la pestaña "Cómputo", se encuentran diferentes informaciones : el número de __AZ__, de __Clusters__, de __Datastores__ así como un gráfico. El mismo principio de filtros se aplica, pero aquí, podemos agrupar por __Block Storage__.

<img src={shivaMetric_013} />

### Utilización con __Grafana__

Integración de la Consola con Grafana

La Consola de Cloud Temple puede ser utilizada como datasource para su infraestructura [Grafana](https://grafana.com/).

La consola es compatible con Prometheus, lo que permite añadirla en Grafana como datasource de tipo Prometheus. Podrá así :

- Visualizar el conjunto de sus métricas.
- Crear sus propios paneles de control personalizados adaptados a sus necesidades.

Cloud Temple pone también a disposición una [colección de paneles de control](https://github.com/Cloud-Temple/console-grafana-iaas) listos para usar, que puede utilizar como base o adaptar según sus casos de uso.

<img src={grafanaDashboards_003} />

<img src={grafanaDashboards_004} />

<img src={grafanaDashboards_002} />

Para conectar su instancia Grafana a la Consola, siga la [guía de inicio](quickstart.md).

#### Métricas VM Instances en Prometheus

El proxy Prometheus de la Consola expone las series utilizadas por la [pestaña Salud de cada VM](../../public_cloud/vm_instances/quickstart.md#onglet-santé).

| Medida | Unidad | Perímetro | Serie Prometheus |
| --- | --- | --- | --- |
| Utilización de CPU | % | VM | `pubcloud_tenant_vm_cpu_usage_percent_gauge` |
| Utilización de la memoria | % | VM | `pubcloud_tenant_vm_memory_percent_gauge` |
| Tasa de lectura | Octetos/s | Disco | `pubcloud_tenant_vm_disk_xvd_read_bytes_gauge` |
| Tasa de escritura | Octetos/s | Disco | `pubcloud_tenant_vm_disk_xvd_write_bytes_gauge` |
| IOPS de lectura | Operaciones/s | Conjunto de los discos de la VM | `pubcloud_tenant_vm_iops_read_gauge` |
| IOPS de escritura | Operaciones/s | Conjunto de los discos de la VM | `pubcloud_tenant_vm_iops_write_gauge` |

En sus consultas PromQL, utilice la etiqueta `vm_uuid` con el UUID indicado en la pestaña **Información** de la VM. Añada el filtro `stat="avg"` para seleccionar las series medias utilizadas en la Consola.

## Arquitectura

Un proxy Prometheus integrado en la Consola expone las métricas de sus recursos. Su herramienta de visualización (Grafana, por ejemplo) consulta este proxy como una datasource Prometheus, con sus credenciales de la Consola.

## Regiones y zonas de disponibilidad

El servicio está integrado en la Consola Cloud Temple : las métricas cubren los recursos de sus tenants, cualquiera que sea su zona de disponibilidad.

## Características técnicas

| Parámetro                          | Valor                                    |
|------------------------------------|-------------------------------------------|
| Formato de las métricas               | Prometheus, consultas PromQL               |
| Perímetro de los paneles de control     | IaaS VMware, OpenIaaS                     |
| Histórico de operaciones e incidentes | 60 días                              |

## Seguridad y conformidad

Observability está certificado HDS e ISO 27001. Está incluido en los servicios cualificados SecNumCloud y conformes C5.

## Reversibilidad

| Operación                         | Medio                                              | Coste   |
|-----------------------------------|----------------------------------------------------|--------|
| Exportación de las métricas              | Recopilación Prometheus en sus herramientas, en libre servicio | Incluido |
| Exportación de los registros de actividad    | API Activity de la Consola                         | Incluido |

## Tarificación

Observability está incluido sin coste adicional en toda suscripción Cloud Temple. Ver la página de producto del sitio Cloud Temple :
[Observability](https://www.cloud-temple.com/produits/observability/).
