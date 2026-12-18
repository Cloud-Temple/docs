---
title: Concetti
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

## Presentazione

La maggior parte dei clienti __Cloud Temple__ dispone di strumenti di visualizzazione, monitoring e metrologia per il monitoraggio delle proprie operazioni.

La filosofia della Console è consentire l'accesso ai dati al fine di integrarsi in questo ecosistema di strumenti tramite un proxy Prometheus integrato.

Questo proxy consente di interrogare e manipolare i dati da uno strumento di visualizzazione come [Grafana](https://grafana.com).

Tuttavia, è possibile visualizzare alcune metriche di prestazioni delle proprie risorse Cloud nell'interfaccia web della Console.

*__Nota :__ La filosofia __Cloud Temple__ non è quella di integrare esclusivamente grafici nell'interfaccia web, ma anche di offrire il massimo delle informazioni accessibili tramite l'API*

Il servizio include anche la visibilità sulle operazioni pianificate e sugli incidenti (interventi, manutenzioni, rapporti sugli incidenti) dalla Console, con notifiche via e-mail.

## Vantaggi

| Vantaggio                     | Descrizione                                                                                       |
|------------------------------|---------------------------------------------------------------------------------------------------|
| Standard aperto              | Le metriche sono esposte in formato Prometheus e si interrogano in PromQL, senza linguaggio proprietario. |
| API-first                    | Ogni metrica visibile nell'interfaccia web è anche accessibile tramite l'API.                     |
| Visibilità immediata         | Dashboard integrati nella Console per IaaS VMware e OpenIaaS.                    |
| Grafana pronto all'uso      | La Console si aggiunge come datasource Prometheus in Grafana, con dashboard open source.      |
| Metriche ambientali  | Emissioni di CO₂ e consumo energetico disponibili nativamente.                             |

## Funzionalità

| Funzionalità                  | Descrizione                                                                          |
|---------------------------------|--------------------------------------------------------------------------------------|
| Proxy Prometheus                | API compatibile PromQL, consultabile da Grafana o da qualsiasi strumento compatibile.          |
| Dashboard integrati       | Metriche IaaS VMware e OpenIaaS nell'interfaccia web della Console.                |
| Metriche ambientali     | CO₂ e consumo energetico (kWh) per risorsa.                                 |
| Operazioni e incidenti         | Interventi pianificati e incidenti visibili nella Console, notifiche e-mail. |

### Dashboard integrati nell'interfaccia web

*__Nota :__ Per accedere a questi dashboard, è necessario possedere il diritto __'metric_read'__*

#### Vista globale

Il [dashboard del tenant](../dashboard.md) propone delle card personalizzabili. Per una sintesi delle metriche, cliccare su **Personalizza**, quindi aggiungere la card **Occupazione dell'infrastruttura**. Nei suoi parametri, selezionare **VMware**, **OpenIaaS**, o entrambi, a seconda dei propri accessi.

Questa card mostra i tassi di occupazione CPU, RAM e storage a partire dalle ultime misure disponibili, mediati sulle infrastrutture interessate. Questi tassi si distinguono dai limiti mostrati nella card **Quota**. Per esaminare gli storici, utilizzare le pagine **Metriche** di ciascun prodotto descritte di seguito.

<img src={dashboardOccupation} alt="Paramètres de la carte Occupation de l'infrastructure, avec sélection de VMware et OpenIaaS" style={{maxWidth: 380}} />

La card **Le mie alerte** completa questa sintesi. Consente di scegliere le alerte monitorate e il livello minimo, quindi di accedere alle pagine delle risorse interessate. I suoi [impostazioni e filtri](../dashboard.md#leggere-gli-alert) sono indipendenti da quelli delle metriche.

#### Metriche VMware - Vista globale

Nel menu __'VMware'__, un dashboard specifico è disponibile nel sottomenu __'Metriche'__. Raggruppa 4 schede :

##### Panoramica

Questa scheda presenta una sintesi delle metriche VMware. La card **Occupazione dell'infrastruttura** del dashboard del tenant ne offre una vista sintetica, a seconda dei prodotti selezionati.

<img src={shivaMetric_000} />

##### Calcolo

Su questa scheda, si trovano il numero di __AZ__, di __Cluster__, di __ESXs__, le __emissioni di carbonio__, la __stima del consumo__, nonché 7 grafici
che delineano uno stato molto visivo del proprio ambiente VMware. La stima del consumo in kw/h è calcolata sulla media delle letture che coprono il periodo scelto, rapportata a un'ora.

È possibile scegliere l'intervallo di date da coprire, nonché il tipo di raggruppamento dei dati (per impostazione predefinita, i dati sono raggruppati per l'intero perimetro). Scegliendo ad esempio __Host__:

<img src={shivaMetric_001} />

<img src={shivaMetric_002} />

Al passaggio del mouse su ciascuno dei grafici, i dettagli dei nomi delle risorse e i relativi valori vengono presentati. Al clic sugli stessi grafici, si apre un piccolo tooltip, che consente di consultare più facilmente i dettagli corrispondenti alla data cliccata :
<img src={shivaMetric_014} />

##### Archiviazione

Nello stesso modo della scheda "Calcolo", si trovano diverse informazioni : il numero di __AZ__, di __datastore cluster__, di __datastore__ nonché 2 grafici. Lo stesso principio di filtri si applica, ma qui è possibile raggruppare per __Cluster SDRS__ e __Datastore__.

<img src={shivaMetric_004} />

##### Macchine virtuali

Si trova qui una vista globale dello stato di salute delle macchine virtuali.

Questa sintesi fornisce, sull'intervallo di tempo selezionato :

- il numero di CPU e la __media di utilizzo CPU__,
- il numero di Go di memoria e la __media di utilizzo della memoria__,
- Le medie di __latenza di accesso allo storage__ in lettura e in scrittura,
- Il __'CPU Ready'__ medio della macchina virtuale (che corrisponde al tempo medio di attesa di disponibilità di un core fisico da parte della macchina virtuale).

<img src={shivaMetric_006} />

Per ogni VM, è possibile accedere allo storico delle sue prestazioni cliccando sull'icona verde __'Storico'__ della macchina virtuale nella colonna azione. :

<img src={shivaMetric_003} />

Si accede quindi alla pagina di visualizzazione grafica dei dati storici, inclusa una vista __prestazioni ambientali__ :

<img src={shivaMetric_007} />

#### Metriche VMware - Vista per risorsa

È possibile consultare anche una parte delle metriche legate a VMware, ma questa volta più specificamente per un __Host__ o un __Datastore__ dato.

##### Host

Nella vista di un Host, è possibile consultare per un periodo dato il __consumo energetico__ nonché la stima delle __emissioni di carbonio__.

<img src={shivaMetric_008} />

##### Datastore

Nella vista di un Datastore, è possibile consultare per un periodo dato gli __IOPS__.

<img src={shivaMetric_009} />

#### Metriche OpenIaaS

Nel menu __'OpenIaaS'__, un dashboard specifico è disponibile nel sottomenu __'Metriche'__. Raggruppa 3 schede :

##### Panoramica

Questa scheda presenta una sintesi delle metriche OpenIaaS. La card **Occupazione dell'infrastruttura** del dashboard del tenant ne offre una vista sintetica, a seconda dei prodotti selezionati.

<img src={shivaMetric_010} />

##### Calcolo

Su questa scheda, si trovano il numero di __AZ__, di __Cluster__, di __Hosts__, nonché 5 grafici
che delineano uno stato molto visivo del proprio ambiente OpenIaaS.

È possibile scegliere l'intervallo di date da coprire, nonché il tipo di raggruppamento dei dati (per impostazione predefinita, i dati sono raggruppati per l'intero perimetro). Scegliendo ad esempio __Host__:

<img src={shivaMetric_011} />

<img src={shivaMetric_012} />

##### Archiviazione

Nello stesso modo della scheda "Calcolo", si trovano diverse informazioni : il numero di __AZ__, di __Cluster__, di __Datastore__ nonché un grafico. Lo stesso principio di filtri si applica, ma qui è possibile raggruppare per __Block Storage__.

<img src={shivaMetric_013} />

### Utilizzo con __Grafana__

Integrazione della Console con Grafana

La Console di Cloud Temple può essere utilizzata come datasource per la propria infrastruttura [Grafana](https://grafana.com/).

La Console è compatibile Prometheus, il che consente di aggiungerla in Grafana come datasource di tipo Prometheus. Sarà così possibile :

- Visualizzare l'insieme delle proprie metriche.
- Creare i propri dashboard personalizzati adattati alle proprie esigenze.

Cloud Temple mette inoltre a disposizione una [collezione di dashboard](https://github.com/Cloud-Temple/console-grafana-iaas) pronti all'uso, che si possono utilizzare come base o adattare in base ai propri casi d'uso.

<img src={grafanaDashboards_003} />

<img src={grafanaDashboards_004} />

<img src={grafanaDashboards_002} />

Per connettere la propria istanza Grafana alla Console, seguire la [guida di avvio](quickstart.md).

#### Metriche VM Instances in Prometheus

Il proxy Prometheus della Console espone le serie utilizzate dalla [scheda Salute di ogni VM](../../public_cloud/vm_instances/quickstart.md#scheda-salute).

| Misura | Unità | Perimetro | Serie Prometheus |
| --- | --- | --- | --- |
| Utilizzo del CPU | % | VM | `pubcloud_tenant_vm_cpu_usage_percent_gauge` |
| Utilizzo della memoria | % | VM | `pubcloud_tenant_vm_memory_percent_gauge` |
| Throughput di lettura | Byte/s | Disco | `pubcloud_tenant_vm_disk_xvd_read_bytes_gauge` |
| Throughput di scrittura | Byte/s | Disco | `pubcloud_tenant_vm_disk_xvd_write_bytes_gauge` |
| IOPS di lettura | Operazioni/s | Insieme dei dischi della VM | `pubcloud_tenant_vm_iops_read_gauge` |
| IOPS di scrittura | Operazioni/s | Insieme dei dischi della VM | `pubcloud_tenant_vm_iops_write_gauge` |

Nelle proprie query PromQL, utilizzare il label `vm_uuid` con l'UUID indicato nella scheda **Informazioni** della VM. Aggiungere il filtro `stat="avg"` per selezionare le serie medie utilizzate nella Console.

## Architettura

Un proxy Prometheus integrato nella Console espone le metriche delle proprie risorse. Lo strumento di visualizzazione (Grafana, ad esempio) interroga questo proxy come una datasource Prometheus, con le proprie credenziali della Console.

## Regioni e zone di disponibilità

Il servizio è integrato nella Console Cloud Temple : le metriche coprono le risorse dei propri tenant, indipendentemente dalla loro zona di disponibilità.

## Caratteristiche tecniche

| Parametro                          | Valore                                    |
|------------------------------------|-------------------------------------------|
| Formato delle metriche               | Prometheus, query PromQL               |
| Perimetro dei dashboard     | IaaS VMware, OpenIaaS                     |
| Storico delle operazioni e incidenti | 60 giorni                              |

## Sicurezza e conformità

Observability è certificato HDS e ISO 27001. È incluso nei servizi qualificati SecNumCloud e conformi C5.

## Reversibilità

| Operazione                         | Mezzo                                              | Costo   |
|-----------------------------------|----------------------------------------------------|--------|
| Esportazione delle metriche              | Raccolta Prometheus nei propri strumenti, in self-service | Incluso |
| Esportazione dei log di attività    | API Activity della Console                         | Incluso |

## Tariffazione

Observability è incluso senza costi aggiuntivi in qualsiasi sottoscrizione Cloud Temple. Vedere la pagina prodotto del sito Cloud Temple :
[Observability](https://www.cloud-temple.com/produits/observability/).
