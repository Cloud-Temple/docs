---
title: Concepts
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

## Overview

The majority of __Cloud Temple__ clients have visualization, monitoring, and metering tools for tracking their operations.

The Console's philosophy is to provide access to data so that it can integrate with this tooling via an integrated Prometheus proxy.

This proxy allows you to query and manipulate data from a visualization tool such as [Grafana](https://grafana.com).

However, it is possible to visualize certain performance data of your Cloud resources in the Console's web interface.

*__Note:__ The __Cloud Temple__ philosophy is not to integrate only charts in the web interface, but also to offer the maximum amount of information accessible via the API*

The service also includes visibility into scheduled operations and incidents (interventions, maintenance, incident reports) from the Console, with email notifications.

## Benefits

| Benefit                     | Description                                                                                       |
|------------------------------|---------------------------------------------------------------------------------------------------|
| Open standard              | Metrics are exposed in Prometheus format and queried in PromQL, with no proprietary language. |
| API-first                    | Every metric visible in the web interface is also accessible via the API.                     |
| Immediate visibility         | Dashboards are integrated into the Console for IaaS VMware and OpenIaaS.                    |
| Ready-to-use Grafana      | The Console can be added as a Prometheus datasource in Grafana, with open source dashboards.      |
| Environmental metrics  | CO₂ emissions and energy consumption available natively.                             |

## Features

| Feature                  | Description                                                                          |
|---------------------------------|--------------------------------------------------------------------------------------|
| Prometheus Proxy                | PromQL-compatible API, queryable from Grafana or any compatible tool.          |
| Integrated dashboards       | IaaS VMware and OpenIaaS metrics in the Console's web interface.                |
| Environmental metrics     | CO₂ and energy consumption (kWh) per resource.                                 |
| Operations and incidents         | Scheduled interventions and incidents visible in the Console, email notifications. |

### Dashboards integrated in the web interface

*__Note:__ To access these dashboards, you must have the __'metric_read'__ permission*

#### Global view

The [tenant dashboard](../dashboard.md) offers customizable cards. For a metrics summary, click **Customize**, then add the **Infrastructure Occupancy** card. In its settings, select **VMware**, **OpenIaaS**, or both, depending on your access.

This card displays CPU, RAM, and storage occupancy rates based on the latest available measurements, averaged across the relevant infrastructures. These rates are distinct from the limits displayed in the **Quotas** card. To review historical data, use the **Metrics** pages of each product described below.

<img src={dashboardOccupation} alt="Infrastructure Occupancy card settings, with VMware and OpenIaaS selection" style={{maxWidth: 380}} />

The **My alerts** card complements this summary. It allows you to choose the monitored alerts and the minimum level, then access the pages of the relevant resources. Its [settings and filters](../dashboard.md#reading-alerts) are independent from those of the metrics.

#### VMware Metrics - Global view

In the __'VMware'__ menu, a specific dashboard is available in the __'Metrics'__ sub-menu. It groups 4 tabs:

##### Overview

This tab presents a summary of VMware metrics. The **Infrastructure Occupancy** card on the tenant dashboard provides a synthetic view, depending on the selected products.

<img src={shivaMetric_000} />

##### Compute

On this tab, you will find the number of __AZs__, __Clusters__, __ESXs__, __carbon emissions__, __consumption estimate__, as well as 7 charts
providing a very visual overview of your VMware environment. The energy consumption estimate in kw/h is calculated based on the average of readings covering the selected period, normalized to one hour.

You can choose the date range to cover, as well as the type of data grouping (by default, data is grouped for your entire scope). By choosing __Host__ for example:

<img src={shivaMetric_001} />

<img src={shivaMetric_002} />

When hovering over each chart, the details of resource names and their values are displayed. When clicking on these same charts, a small tooltip opens, allowing you to more easily review the details corresponding to the clicked date:
<img src={shivaMetric_014} />

##### Storage

In the same way as on the "Compute" tab, you will find various information: the number of __AZs__, __datastore clusters__, __datastores__ as well as 2 charts. The same filtering principle applies, but here, we can group by __Cluster SDRS__ and __Datastore__.

<img src={shivaMetric_004} />

##### Virtual machines

You will find here a global view of virtual machine health.

This summary provides, over the selected time range:

- the number of CPUs and the __average CPU usage__,
- the number of GB of memory and the __average memory usage__,
- The averages of __storage access latency__ for read and write,
- The average __'CPU Ready'__ of the virtual machine (which corresponds to the average waiting time for a physical core to become available to the virtual machine).

<img src={shivaMetric_006} />

For each VM, you can access its performance history by clicking the green __'History'__ icon of the virtual machine in the action column. :

<img src={shivaMetric_003} />

You then access the graphical visualization page of the historical data, including an __environmental performance__ view:

<img src={shivaMetric_007} />

#### VMware Metrics - Per-resource view

It is also possible to view a portion of the metrics related to VMware, but this time more specifically for a given __Host__ or __Datastore__.

##### Host

In the Host view, you can view for a given period the __energy consumption__ as well as the __carbon emissions__ estimate.

<img src={shivaMetric_008} />

##### Datastore

In the Datastore view, you can view for a given period the __IOPS__.

<img src={shivaMetric_009} />

#### OpenIaaS Metrics

In the __'OpenIaaS'__ menu, a specific dashboard is available in the __'Metrics'__ sub-menu. It groups 3 tabs:

##### Overview

This tab presents a summary of OpenIaaS metrics. The **Infrastructure Occupancy** card on the tenant dashboard provides a synthetic view, depending on the selected products.

<img src={shivaMetric_010} />

##### Compute

On this tab, you will find the number of __AZs__, __Clusters__, __Hosts__, as well as 5 charts
providing a very visual overview of your OpenIaaS environment.

You can choose the date range to cover, as well as the type of data grouping (by default, data is grouped for your entire scope). By choosing __Host__ for example:

<img src={shivaMetric_011} />

<img src={shivaMetric_012} />

##### Storage

In the same way as on the "Compute" tab, you will find various information: the number of __AZs__, __Clusters__, __Datastores__ as well as a chart. The same filtering principle applies, but here, we can group by __Block Storage__.

<img src={shivaMetric_013} />

### Usage with __Grafana__

Integration of the Console with Grafana

The Cloud Temple Console can be used as a datasource for your [Grafana](https://grafana.com/) infrastructure.

The Console is Prometheus-compatible, which allows it to be added in Grafana as a Prometheus-type datasource. You will then be able to:

- Visualize all of your metrics.
- Create your own custom dashboards tailored to your needs.

Cloud Temple also provides a [collection of dashboards](https://github.com/Cloud-Temple/console-grafana-iaas) ready to use, which you can use as a base or adapt to your use cases.

<img src={grafanaDashboards_003} />

<img src={grafanaDashboards_004} />

<img src={grafanaDashboards_002} />

To connect your Grafana instance to the Console, follow the [getting started guide](quickstart.md).

#### VM Instance Metrics in Prometheus

The Console's Prometheus proxy exposes the series used by the [Health tab of each VM](../../public_cloud/vm_instances/quickstart.md#health-tab).

| Measure | Unit | Scope | Prometheus Series |
| --- | --- | --- | --- |
| CPU usage | % | VM | `pubcloud_tenant_vm_cpu_usage_percent_gauge` |
| Memory usage | % | VM | `pubcloud_tenant_vm_memory_percent_gauge` |
| Read throughput | Bytes/s | Disk | `pubcloud_tenant_vm_disk_xvd_read_bytes_gauge` |
| Write throughput | Bytes/s | Disk | `pubcloud_tenant_vm_disk_xvd_write_bytes_gauge` |
| Read IOPS | Operations/s | All VM disks | `pubcloud_tenant_vm_iops_read_gauge` |
| Write IOPS | Operations/s | All VM disks | `pubcloud_tenant_vm_iops_write_gauge` |

In your PromQL queries, use the `vm_uuid` label with the UUID indicated in the **Information** tab of the VM. Add the `stat="avg"` filter to select the average series used in the Console.

## Architecture

A Prometheus proxy integrated into the Console exposes the metrics of your resources. Your visualization tool (Grafana, for example) queries this proxy as a Prometheus datasource, using your Console credentials.

## Regions and availability zones

The service is integrated into the Cloud Temple Console: metrics cover the resources of your tenants, regardless of their availability zone.

## Technical specifications

| Parameter                          | Value                                    |
|------------------------------------|-------------------------------------------|
| Metrics format               | Prometheus, PromQL queries               |
| Dashboard scope     | IaaS VMware, OpenIaaS                     |
| Operations and incidents history | 60 days                              |

## Security and compliance

Observability is HDS and ISO 27001 certified. It is included in SecNumCloud-qualified services and C5-compliant.

## Reversibility

| Operation                         | Method                                              | Cost   |
|-----------------------------------|----------------------------------------------------|--------|
| Metrics export              | Prometheus collection in your tools, self-service | Included |
| Activity logs export    | Console Activity API                         | Included |

## Pricing

Observability is included at no extra cost in any Cloud Temple subscription. See the product page on the Cloud Temple website:
[Observability](https://www.cloud-temple.com/produits/observability/).
