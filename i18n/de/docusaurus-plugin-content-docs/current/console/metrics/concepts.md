---
title: Konzepte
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

## Vorstellung

Die Mehrheit der __Cloud Temple__-Kunden verfügt über Visualisierungs-, Monitoring- und Metrikwerkzeuge zur Überwachung ihrer Operationen.

Die Philosophie der Console besteht darin, den Zugriff auf die Daten zu ermöglichen, um sich über einen integrierten Prometheus-Proxy in dieses Werkzeug einzugliedern.

Dieser Proxy ermöglicht es Ihnen, Daten aus einem Visualisierungstool wie [Grafana](https://grafana.com) abzufragen und zu manipulieren.

Es ist jedoch möglich, bestimmte Leistungsdaten Ihrer Cloud-Ressourcen in der Web-Oberfläche der Console anzuzeigen.

*__Hinweis:__ Die Philosophie von __Cloud Temple__ besteht nicht nur darin, Grafiken in die Web-Oberfläche zu integrieren, sondern auch die maximale Anzahl an Informationen über die API zugänglich zu machen.*

Der Service umfasst auch die Sichtbarkeit auf geplante Operationen und Vorfälle (Eingriffe, Wartungen, Vorfallberichte) über die Console, mit E-Mail-Benachrichtigungen.

## Vorteile

| Vorteil                     | Beschreibung                                                                                       |
|------------------------------|---------------------------------------------------------------------------------------------------|
| Offener Standard              | Die Metriken werden im Prometheus-Format bereitgestellt und per PromQL abgefragt, ohne proprietäre Sprache. |
| API-first                    | Jede in der Web-Oberfläche sichtbare Metrik ist auch über die API zugänglich.                     |
| Sofortige Sichtbarkeit         | Dashboards sind für IaaS VMware und OpenIaaS in der Console integriert.                    |
| Grafana sofort einsatzbereit      | Die Console wird als Prometheus-Datasource in Grafana hinzugefügt, mit Open-Source-Dashboards.      |
| Umweltmetriken  | CO₂-Emissionen und Energieverbrauch sind nativ verfügbar.                             |

## Funktionen

| Funktion                  | Beschreibung                                                                          |
|---------------------------------|--------------------------------------------------------------------------------------|
| Prometheus-Proxy                | PromQL-kompatible API, abrufbar aus Grafana oder jedem kompatiblen Tool.          |
| Integrierte Dashboards       | IaaS-VMware- und OpenIaaS-Metriken in der Web-Oberfläche der Console.                |
| Umweltmetriken     | CO₂ und Energieverbrauch (kWh) pro Ressource.                                 |
| Operationen und Vorfälle         | Geplante Eingriffe und Vorfälle in der Console sichtbar, E-Mail-Benachrichtigungen. |

### Integrierte Dashboards in der Web-Oberfläche

*__Hinweis:__ Um auf diese Dashboards zuzugreifen, ist das Recht __'metric_read'__ erforderlich.*

#### Gesamtansicht

Das [Tenant-Dashboard](../dashboard.md) bietet anpassbare Karten. Für eine Zusammenfassung der Metriken klicken Sie auf **Anpassen** und fügen Sie die Karte **Infrastrukturbelegung** hinzu. Wählen Sie in deren Einstellungen **VMware**, **OpenIaaS** oder beides, je nach Ihren Zugriffsrechten.

Diese Karte zeigt die Belegungsquoten für CPU, RAM und Speicher auf Basis der letzten verfügbaren Messwerte, gemittelt über die betroffenen Infrastrukturen. Diese Quoten unterscheiden sich von den in der Karte **Quotas** angezeigten Grenzen. Um Historien zu untersuchen, verwenden Sie die Seiten **Metriken** jedes Produkts, die unten beschrieben sind.

<img src={dashboardOccupation} alt="Paramètres de la carte Occupation de l'infrastructure, avec sélection de VMware et OpenIaaS" style={{maxWidth: 380}} />

Die Karte **Meine Alerts** ergänzt diese Zusammenfassung. Sie ermöglicht die Auswahl der überwachten Alerts und des Mindestniveaus, sowie den Zugriff auf die Seiten der betroffenen Ressourcen. Ihre [Einstellungen und Filter](../dashboard.md#alerts-lesen) sind unabhängig von denen der Metriken.

#### VMware-Metriken - Gesamtansicht

Im Menü __'VMware'__ ist ein spezifisches Dashboard im Untermenü __'Metriken'__ verfügbar. Es gruppiert 4 Tabs:

##### Übersicht

Dieser Tab zeigt eine Zusammenfassung der VMware-Metriken. Die Karte **Infrastrukturbelegung** des Tenant-Dashboards bietet eine synthetische Ansicht, je nach ausgewählten Produkten.

<img src={shivaMetric_000} />

##### Berechnung

In diesem Tab finden Sie die Anzahl der __AZ__, der __Clusters__, der __ESXs__, die __Kohlenstoffemission__, die __Verbrauchsschätzung__ sowie 7 Diagramme, die einen sehr visuellen Überblick über Ihre VMware-Umgebung geben. Die Verbrauchsschätzung in kw/h wird auf Basis des Durchschnitts der Messwerte berechnet, die den gewählten Zeitraum abdecken, bezogen auf eine Stunde.

Sie können das abgedeckte Datumsintervall sowie den Typ der Datengruppierung wählen (standardmäßig werden die Daten für Ihren gesamten Bereich gruppiert). Bei Auswahl von __Host__ z. B.:

<img src={shivaMetric_001} />

<img src={shivaMetric_002} />

Beim Überfahren der Diagramme mit der Maus werden die Details der Ressourcennamen und deren Werte angezeigt. Beim Klick auf dieselben Diagramme öffnet sich ein kleines Tooltip, das es Ihnen ermöglicht, die Details zum geklickten Datum leichter einzusehen:
<img src={shivaMetric_014} />

##### Speicher

Auf dieselbe Weise wie im Tab "Berechnung" finden Sie verschiedene Informationen: die Anzahl der __AZ__, der __Datastore-Clusters__, der __Datastores__ sowie 2 Diagramme. Das gleiche Filterprinzip gilt, aber hier können wir nach __Cluster SDRS__ und __Datastore__ gruppieren.

<img src={shivaMetric_004} />

##### Virtuelle Maschinen

Hier finden Sie eine Gesamtansicht des Zustands der virtuellen Maschinen.

Diese Zusammenfassung zeigt, für den gewählten Zeitraum:

- die Anzahl der CPU und den __Durchschnitt der CPU-Auslastung__,
- die Anzahl der GB Speicher und den __Durchschnitt der Speichernutzung__,
- die Durchschnittswerte der __Speicherzugriffslatenz__ beim Lesen und Schreiben,
- den durchschnittlichen __'CPU Ready'__-Wert der virtuellen Maschine (was der durchschnittlichen Wartezeit auf die Verfügbarkeit eines physischen Cores durch die virtuelle Maschine entspricht).

<img src={shivaMetric_006} />

Für jede VM können Sie auf die Historie ihrer Leistungsdaten zugreifen, indem Sie auf das grüne Icon __'Historique'__ der virtuellen Maschine in der Spalte Aktion klicken:

<img src={shivaMetric_003} />

Sie gelangen dann auf die Seite zur grafischen Visualisierung der historischen Daten, einschließlich einer Ansicht der __umweltbezogenen Leistung__ :

<img src={shivaMetric_007} />

#### VMware-Metriken - Ansicht pro Ressource

Es ist auch möglich, einen Teil der mit VMware verbundenen Metriken einzusehen, diesmal jedoch spezifischer für einen bestimmten __Host__ oder einen bestimmten __Datastore__.

##### Host

In der Ansicht eines Hosts können Sie für einen bestimmten Zeitraum den __Energieverbrauch__ sowie die Schätzung der __Kohlenstoffemissionen__ einsehen.

<img src={shivaMetric_008} />

##### Datastore

In der Ansicht eines Datastores können Sie für einen bestimmten Zeitraum die __IOPS__ einsehen.

<img src={shivaMetric_009} />

#### OpenIaaS-Metriken

Im Menü __'OpenIaaS'__ ist ein spezifisches Dashboard im Untermenü __'Metriken'__ verfügbar. Es gruppiert 3 Tabs:

##### Übersicht

Dieser Tab zeigt eine Zusammenfassung der OpenIaaS-Metriken. Die Karte **Infrastrukturbelegung** des Tenant-Dashboards bietet eine synthetische Ansicht, je nach ausgewählten Produkten.

<img src={shivaMetric_010} />

##### Berechnung

In diesem Tab finden Sie die Anzahl der __AZ__, der __Clusters__, der __Hosts__ sowie 5 Diagramme, die einen sehr visuellen Überblick über Ihre OpenIaaS-Umgebung geben.

Sie können das abgedeckte Datumsintervall sowie den Typ der Datengruppierung wählen (standardmäßig werden die Daten für Ihren gesamten Bereich gruppiert). Bei Auswahl von __Host__ z. B.:

<img src={shivaMetric_011} />

<img src={shivaMetric_012} />

##### Speicher

Auf dieselbe Weise wie im Tab "Berechnung" finden Sie verschiedene Informationen: die Anzahl der __AZ__, der __Clusters__, der __Datastores__ sowie ein Diagramm. Das gleiche Filterprinzip gilt, aber hier können wir nach __Block Storage__ gruppieren.

<img src={shivaMetric_013} />

### Verwendung mit __Grafana__

Integration der Console mit Grafana

Die Cloud Temple Console kann als Datasource für Ihre [Grafana](https://grafana.com/)-Infrastruktur verwendet werden.

Die Console ist Prometheus-kompatibel, was es ermöglicht, sie in Grafana als Prometheus-Datasource hinzuzufügen. Sie können dann:

- Alle Ihre Metriken visualisieren.
- Eigene benutzerdefinierte Dashboards erstellen, die an Ihre Bedürfnisse angepasst sind.

Cloud Temple stellt außerdem eine [Sammlung von Dashboards](https://github.com/Cloud-Temple/console-grafana-iaas) bereit, die sofort einsatzbereit sind und als Grundlage dienen oder an Ihre Anwendungsfälle angepasst werden können.

<img src={grafanaDashboards_003} />

<img src={grafanaDashboards_004} />

<img src={grafanaDashboards_002} />

Um Ihre Grafana-Instanz mit der Console zu verbinden, folgen Sie dem [Einstiegsleitfaden](quickstart.md).

#### VM-Instanz-Metriken in Prometheus

Der Prometheus-Proxy der Console stellt die Serien bereit, die vom [Tab Zustand jeder VM](../../public_cloud/vm_instances/quickstart.md#registerkarte-gesundheit) verwendet werden.

| Messung | Einheit | Bereich | Prometheus-Serie |
| --- | --- | --- | --- |
| CPU-Auslastung | % | VM | `pubcloud_tenant_vm_cpu_usage_percent_gauge` |
| Speicherauslastung | % | VM | `pubcloud_tenant_vm_memory_percent_gauge` |
| Lesedurchsatz | Bytes/s | Datenträger | `pubcloud_tenant_vm_disk_xvd_read_bytes_gauge` |
| Schreibdurchsatz | Bytes/s | Datenträger | `pubcloud_tenant_vm_disk_xvd_write_bytes_gauge` |
| Lese-IOPS | Operationen/s | Alle Datenträger der VM | `pubcloud_tenant_vm_iops_read_gauge` |
| Schreib-IOPS | Operationen/s | Alle Datenträger der VM | `pubcloud_tenant_vm_iops_write_gauge` |

Verwenden Sie in Ihren PromQL-Abfragen das Label `vm_uuid` mit der UUID, die im Tab **Informationen** der VM angegeben ist. Fügen Sie den Filter `stat="avg"` hinzu, um die Durchschnittsserien auszuwählen, die in der Console verwendet werden.

## Architektur

Ein in die Console integrierter Prometheus-Proxy stellt die Metriken Ihrer Ressourcen bereit. Ihr Visualisierungstool (z. B. Grafana) fragt diesen Proxy als Prometheus-Datasource mit Ihren Console-Anmeldedaten ab.

## Regionen und Verfügbarkeitszonen

Der Service ist in die Cloud Temple Console integriert: Die Metriken umfassen die Ressourcen Ihrer Tenants, unabhängig von deren Verfügbarkeitszone.

## Technische Merkmale

| Parameter                          | Wert                                    |
|------------------------------------|-------------------------------------------|
| Metrikformat               | Prometheus, PromQL-Abfragen               |
| Bereich der Dashboards     | IaaS VMware, OpenIaaS                     |
| Historie der Operationen und Vorfälle | 60 Tage                              |

## Sicherheit und Konformität

Observability ist HDS- und ISO 27001-zertifiziert. Es ist in die SecNumCloud-qualifizierten und C5-konformen Dienste eingeschlossen.

## Reversibilität

| Operation                         | Mittel                                              | Kosten   |
|-----------------------------------|----------------------------------------------------|--------|
| Export der Metriken              | Prometheus-Sammlung in Ihren Tools, im Selbstbedienungsbetrieb | Enthalten |
| Export der Aktivitätsprotokolle    | Activity-API der Console                         | Enthalten |

## Preisgestaltung

Observability ist ohne Aufpreis in jede Cloud Temple-Abonnement enthalten. Siehe die Produktseite der Cloud Temple-Website:
[Observability](https://www.cloud-temple.com/produits/observability/).
