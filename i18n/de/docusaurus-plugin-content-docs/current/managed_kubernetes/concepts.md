---
title: Concepts
---
import cillium from '@site/docs/managed_kubernetes/images/cillium.png'
import grafana from '@site/docs/managed_kubernetes/images/grafana.png'
import archi_overview from '@site/docs/managed_kubernetes/images/archi_overview.png'
import archi_overview_1az from '@site/docs/managed_kubernetes/images/archi_overview_1az.png'
import arch_hld from '@site/docs/managed_kubernetes/images/archmk-prod.png'
import arch_lld from '@site/docs/managed_kubernetes/images/archmck-prod-LLD-FR.png'

:::info[Gedienter Service, außerhalb der Konsole]

Managed Kubernetes wird über die Cloud Temple-Teams abonniert. Es kann nicht über die Cloud Temple-Konsole bestellt werden, die für diesen Service weder eine Ansicht noch eine API bereitstellt.

:::

<a id="nos-offres-managed-kubernetes"></a>

## Überblick

Managed Kubernetes ist eine vollständig verwaltete Container-Orchestrierungsplattform, basierend auf Open-Source-Standards, die von der CNCF validiert wurden. Jeder Cluster wird in einer dem Kunden dedizierten Umgebung deployed, auf einer einzigen Verfügbarkeitszone oder auf drei. Die Plattform wird sofort einsatzbereit geliefert, mit einem vollständigen Stack für Netzwerk, Sicherheit, Speicherung, kontinuierliche Bereitstellung, Observability, Backup und Kostenmanagement.

Für Teams, die ihre eigene Plattform auf einer minimalen Basis aufbauen möchten, bietet das Angebot [Managed Core Kubernetes](../managed_core_kubernetes/concepts.md) ausschließlich die Basis-Komponenten.

### Vergleichstabelle der Angebote

| Komponente                        | Managed Core Kubernetes | Managed Kubernetes          |
| -------------------------------- | ----------------------- | --------------------------- |
| **OS**                           | ✅Talos                 | ✅Talos                     |
| **CNI**                          | ✅Cilium                | ✅Cilium                    |
| **Load Balancer**                | ✅MetalLB               | ✅MetalLB                   |
| **Verteilte Speicherung**        | ✅Rook-Ceph             | ✅Rook-Ceph                 |
| **Lokale Speicherung**           | 🔵TopoLVM               | 🔵TopoLVM                   |
| **CNI-Observability**            | ❌                      | ✅Hubble                    |
| **Ingress**                      | ❌                      | ✅Ingress Nginx             |
| **Observability**                | ❌                      | ✅Prometheus, Grafana, Loki |
| **Backup und Migration**         | ❌                      | ✅Veeam Kasten              |
| **Governance und Sicherheit**    | ❌                      | ✅Kyverno, Capsule          |
| **Zertifikatsverwaltung**        | ❌                      | ✅Cert-Manager              |
| **Kontinuierliche Bereitstellung (GitOps)** | ❌              | ✅ArgoCD (deaktivierbar)    |
| **Container Registry**           | ❌                      | ✅Harbor (deaktivierbar)    |
| **SSO-Authentifizierung**        | ❌                      | ✅OIDC-Integration (deaktivierbar) |
| **Pod-Autoscaling**              | ❌                      | 🔵Keda                      |
| **Kostenmanagement (FinOps)**    | ❌                      | ✅OpenCost (deaktivierbar)  |
| **Observability (Profiling)**    | ❌                      | 🔵Pyroscope + LLM           |

✅ : enthalten
🔵 : optional
❌ : nicht enthalten

Die mit ✅ markierten Komponenten sind im Angebot enthalten. Die als « deaktivierbar » gekennzeichneten (ArgoCD, Harbor, OpenCost und SSO-Authentifizierung) können deaktiviert werden.

### Zielgruppen und Anwendungsfälle

Managed Kubernetes richtet sich an DevOps-Teams, an Entwickler cloud-nativer Anwendungen, an Architekten, die zu containerisierten Architekturen migrieren, und an öffentliche oder regulierte Organisationen. Typische Anwendungsfälle:

- **Cloud-native Anwendungen** : Microservice-Architekturen.
- **Migration zu Containern** : schrittweise Modernisierung bestehender Anwendungen.
- **Erweitertes CI/CD** : automatisierte Deployment-Pipelines in GitOps.
- **Mehrere Umgebungen** : Trennung von Entwicklung, Test und Produktion.
- **Kritische Anwendungen** : hohe Verfügbarkeit über drei Verfügbarkeitszonen.
- **Regulatorische Konformität** : Deployments mit Souveränitätsanforderungen.

## Vorteile

| Vorteil                      | Beschreibung                                                                                                        |
|-------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Vollständig verwaltet            | Konfiguration, Deployment und Lebenszyklus des Clusters werden übernommen.                                         |
| Hohe Verfügbarkeit           | In Produktion ist der Cluster auf drei Verfügbarkeitszonen verteilt.                                            |
| Sicherheit by Design            | Minimalistisches und immutables Betriebssystem, ausschließlich per API verwaltet, ohne Shell oder SSH-Zugriff.                                      |
| Sofort einsatzbereite Plattform   | Netzwerk, Observability, Backup, Governance und Zertifikate sind ab Lieferung integriert.                      |
| CNCF-kompatibel               | Open-Source-Standards vermeiden technologische Abhängigkeiten und gewährleisten die Portabilität Ihrer Anwendungen. |

<a id="présentation-des-produits-managed-core-kubernetes"></a>

## Funktionen

Die Cluster basieren auf Talos Linux ([https://www.talos.dev/](https://www.talos.dev/)), einem auf Kubernetes spezialisierten Betriebssystem, das leichtgewichtig und sicher ist. Es ist immutabel, ohne Shell oder SSH-Zugriff und wird ausschließlich deklarativ über eine gRPC-API konfiguriert. Die standardisierte Installation umfasst einen Satz von Komponenten, überwiegend Open Source und von der CNCF validiert.

### Netzwerk und Service-Exposition

- **CNI Cilium**, mit der Observability-Schnittstelle **Hubble** : Cilium verwaltet die Container-Vernetzung (*Container Network Interface*) : Sicherheit, Load Balancing, Service Mesh, Observability, Verschlüsselung. Die grafische Oberfläche **Hubble** ermöglicht die Visualisierung der Cilium-Flows.

  <img src={cillium} alt="Visualisierung der Netzwerk-Flows in Hubble" />

  Das CNI verwaltet den Traffic zwischen Pods. Wenn sich Pods auf verschiedenen Knoten befinden, kapselt Cilium diesen Traffic, um ihn über das Knoten-Netzwerk zu transportieren.

- **Gateway API**. Die CRDs Gateway API (≥ v1.6.1) werden vor Cilium installiert. Sie sind erforderlich, um Gateway API mit Cilium ≥ 1.20 zu verwenden.

- **MetalLB** und **nginx** : für die Exposition von Web-Anwendungen sind drei *ingress-class* **nginx** integriert :
  - *nginx-external-secured* : Exposition über eine öffentliche IP, per Firewall gefiltert, um nur bekannte IPs zuzulassen (verwendet für die grafischen Oberflächen der verschiedenen Produkte und für die Kubernetes-API) ;
  - *nginx-external* : Exposition über eine zweite öffentliche IP ohne Filterung (oder mit kundenspezifischer Filterung) ;
  - *nginx-internal* : Exposition ausschließlich über eine interne IP.

  Für « nicht-Web »-Dienste stellt der Load-Balancer **MetalLB** Dienste intern oder über öffentliche IPs bereit, was es ermöglicht, andere Ingresses zu deployen, beispielsweise einen WAF.

> Hinweis : die verwendete Open-Source-Version von nginx ist die *von F5 Networks gewartete* Version und nicht die ursprüngliche, veraltete Version.

### Speicherung

- **Verteilte Speicherung Rook-Ceph** : Open-Source-**Ceph**-Speicherung für persistente Volumes (PV). Sie stellt die *storage-classes* *ceph-block* (Block, multi-zonal repliziert), *ceph-block-norepl* (Block, nicht repliziert) und *ceph-filesystem* (Datei, multi-zonal repliziert) bereit. Die verwendete Speicherung bietet **7 500 IOPS**.
- **Lokale Speicherung TopoLVM** (optional) : die *storage-class* *topolvm-ssd* speichert Daten lokal *auf den Worker Nodes*. Diese Option ist nützlich für Anwendungen, die ihre Daten selbst replizieren (Kafka, MongoDB, PostgreSQL…) und von einer ultraschnellen, latenzarmen Speicherung profitieren. Sie dient in der Regel dazu, *Worker Nodes* einer spezifischen Workload zu dedizieren.

### Observability

Der Open-Source-Stack **Prometheus** wird standardmäßig geliefert :

- **Prometheus**, für die Metrik-Erfassung ;
- **Grafana**, mit zahlreichen Dashboards ;
- **Alloy**, für die Erfassung von Logs und Metriken, als Ersatz für Promtail ;
- **Loki** : die Logs der Plattform werden in den Cloud Temple Object Storage exportiert und in Grafana integriert ;
- **Pyroscope** (optional) : Plattform für kontinuierliches Profiling, abfragbar über ein LLM.

<img src={grafana} />

### Governance und Sicherheit

- **Kyverno** ([https://kyverno.io/](https://kyverno.io/)) : Admission-Controller, der Sicherheits- und Governance-Strategien anwendet.
- **Capsule** ([https://projectcapsule.dev/](https://projectcapsule.dev/)) : Berechtigungsverwaltung mit dem Konzept des *Tenant*, das Rechte über mehrere Namespaces zentralisiert und delegiert. Die Plattformnutzer verfügen somit über auf ihre eigenen Namespaces beschränkte Rechte.
- **Cert-Manager** : nativ integrierter Open-Source-Zertifikatsverwalter.
- **SSO-Authentifizierung** (enthalten, deaktivierbar) : Integration mit einem externen OIDC-Identitätsanbieter (Microsoft Entra, FranceConnect, Okta, AWS IAM, Google, Salesforce…).

### Bereitstellung und Automatisierung

- **ArgoCD** (enthalten, deaktivierbar) : automatisierte Deployments in GitOps, innerhalb einer **CI/CD**-Kette.
- **Harbor** (enthalten, deaktivierbar) : **Container-Registry**, die die Images Ihrer Container und Ihre Helm-Charts direkt im Cluster speichert. Sie führt **Vulnerability-Scans** auf Ihren Images durch und synchronisiert sich mit anderen Registries ([https://goharbor.io/](https://goharbor.io/)).
- **Keda** (optional) : Pod-Autoscaling auf Basis erweiterter Metriken, beispielsweise einer Anzahl von HTTP-Verbindungen.
- **OpenCost** (enthalten, deaktivierbar, [https://github.com/opencost/opencost](https://github.com/opencost/opencost)) : FinOps-Tracking des Ressourcenverbrauchs von Kubernetes und Abrechnung nach Projekt oder Namespace.

### Backup

**Veeam Kasten** (auch K10 genannt) sichert eine vollständige Deployment (Manifeste, Volumes…) in den Cloud Temple Object Storage. Es stützt sich auf **Kanister** für konsistente anwendungsnahe Backups, beispielsweise für Datenbanken ([https://docs.kasten.io/latest/usage/blueprints/](https://docs.kasten.io/latest/usage/blueprints/)).

## Architektur

### Produktion (multi-zonal)

<img src={archi_overview} />

Der Produktionscluster ist auf drei Verfügbarkeitszonen verteilt :

- **Control Plane** : drei Knoten, einer pro Zone ;
- **Speicher-Knoten** : drei dedizierte Rook-Ceph-Knoten, einer pro Zone ;
- **Worker-Knoten** : mindestens drei, einer pro Zone, anpassbar nach Bedarf ;
- **Worker-Knoten Bare Metal** (optional) : für spezifische Performance-Anforderungen, insbesondere GPUs ;
- **Git Runner** : ein Knoten für CI/CD-Pipelines ;
- **verwaltete Firewall** : zwei virtuelle Maschinen, die die öffentlichen IPs der Kubernetes-API und der gesicherten Ingresses filtern.

#### Architekturdiagramme

<img src={arch_hld} alt="Übersicht der Managed Kubernetes-Architektur" />

<img src={arch_lld} alt="Detaillierte Ansicht der Managed Kubernetes-Architektur" />

<a id="devtest-mono-ou-dual-zone"></a>

### Dev/Test (einzige Zone)

<img src={archi_overview_1az} />

Der Entwicklungs- und Testcluster wird auf einer einzigen Verfügbarkeitszone deployed, mit einem Control Plane, mindestens drei Worker-Knoten und einem Git Runner. Die Ceph-Speicherung ist auf den Worker-Knoten gemeinsam genutzt.

### Integrationen

- **Cloud Temple Object Storage** : Logs (Loki) und Backups (Kasten).
- **Identitätsanbieter** : Integration über OIDC, enthalten und deaktivierbar.
- **IaaS Cloud Temple** : Interkonnektion der Cluster mit virtualisierten Ressourcen, wie Datenbanken oder Middleware-Komponenten.

## Regionen und Verfügbarkeitszonen

Managed Kubernetes ist in der Region FR1 verfügbar. Ein Produktionscluster ist auf drei Verfügbarkeitszonen verteilt ; ein Entwicklungs- und Testcluster wird auf einer einzigen Zone deployed. Die Daten werden in Frankreich gehostet.

<a id="noeuds-kubernetes"></a>

## Technische Merkmale

### Knoten eines Produktionsclusters

| **AZ** | **Maschine**         | **vCores** | **RAM** | **Lokale Speicherung**                    |
| ------ | ------------------- | ---------- | ------- | ------------------------------------- |
| AZ07   | Git Runner          | 4          | 8 Go    | OS: 256 Go                            |
| AZ05   | Control Plane 1     | 8          | 12 Go   | OS: 128 Go                             |
| AZ06   | Control Plane 2     | 8          | 12 Go   | OS: 128 Go                             |
| AZ07   | Control Plane 3     | 8          | 12 Go   | OS: 128 Go                             |
| AZ05   | Storage Node 1 (**) | 12         | 24 Go   | OS: 128 Go + Ceph 500 Go minimum (***) |
| AZ06   | Storage Node 2 (**) | 12         | 24 Go   | OS: 128 Go + Ceph 500 Go minimum (***) |
| AZ07   | Storage Node 3 (**) | 12         | 24 Go   | OS: 128 Go + Ceph 500 Go minimum (***) |
| AZ05   | Worker Node 1 (*)   | 12         | 24 Go   | OS: 128 Go                             |
| AZ06   | Worker Node 2 (*)   | 12         | 24 Go   | OS: 128 Go                             |
| AZ07   | Worker Node 3 (*)   | 12         | 24 Go   | OS: 128 Go                             |

(*) : Größe und Anzahl der Worker Nodes passen sich Ihrem Rechenkapazitätsbedarf an. Es wird empfohlen, ihre Anzahl in Schritten von 3 zu erhöhen, um eine konsistente multi-zonale Verteilung beizubehalten, und Worker Nodes gleicher Größe zu verwenden, wie von der CNCF empfohlen.

(**) : Die Größe der Storage Nodes kann je nach Größe des zugehörigen Ceph-Speichers erhöht werden (beispielsweise 24 Kerne und 128 Go RAM für 10 To Ceph).

(***) : Jeder Speicher-Knoten wird mit mindestens 500 Go Plattenraum geliefert, für einen nutzbaren verteilten Ceph-Speicher von 500 Go (die Daten werden auf jeder Zone repliziert, also dreifach). Der dem Kunden verfügbare freie Speicher beträgt etwa 350 Go. Diese anfängliche Größe kann bei der Erstellung oder später erhöht werden. Auf Ceph werden Quotas angewendet, mit einer Aufteilung Block / Datei.

### Knoten eines Entwicklungs- und Testclusters

| **AZ** | **Maschine**       | **vCores** | **RAM** | **Lokale Speicherung**                   |
| ------ | ----------------- | ---------- | ------- | ------------------------------------ |
| AZ0n   | Git Runner        | 4          | 8 Go    | OS: 256 Go                           |
| AZ0n   | Control Plane     | 8          | 12 Go   | OS: 128 Go                            |
| AZ0n   | Worker Node 1 (*) | 12         | 24 Go   | OS: 128 Go + Ceph 300 Go minimum (**) |
| AZ0n   | Worker Node 2 (*) | 12         | 24 Go   | OS: 128 Go + Ceph 300 Go minimum (**) |
| AZ0n   | Worker Node 3 (*) | 12         | 24 Go   | OS: 128 Go + Ceph 300 Go minimum (**) |

(*) : Größe und Anzahl der Worker Nodes passen sich Ihrem Bedarf an. Das Minimum von drei Worker Nodes wird durch die Speicherreplikation vorgegeben.

(**) : Drei Worker Nodes dienen als Speicher-Knoten und werden mit mindestens 300 Go Plattenraum geliefert, für einen nutzbaren verteilten Speicher von 300 Go (die Daten werden dreifach repliziert). Der dem Kunden verfügbare freie Speicher beträgt etwa 150 Go. Diese anfängliche Größe kann bei der Erstellung oder später erhöht werden.

### Grenzen

| Parameter                          | Produktion                         | Entwicklung und Test              |
|------------------------------------|------------------------------------|------------------------------------|
| Anzahl der Worker Nodes             | 3 Minimum (1 pro Zone), 100 Maximum | 3 Minimum, 100 Maximum            |
| Minimale Größe eines Worker Node    | 12 Kerne, 24 GB RAM                | 12 Kerne, 24 GB RAM                |
| Maximale Größe eines Worker Node    | Größe des Hypervisors, bis zu 112 Kerne und 1 536 GB RAM (Performance-Blades 3) | Gleich |
| Pods pro Worker Node               | 110                                | 110                                |

### Speicherklassen und Kontingente

Die Plattform belegt etwa 180 Gi auf dem Ceph-Cluster, sowohl in Produktion als auch in der Abnahmetestumgebung.

Die Tabelle beschreibt die Nutzung der replizierten Speicherklassen und des lokalen Speichers. Das [Tutorial zu persistenten Volumes](./tutorials/usingstorage.md) beschreibt ebenfalls den nicht replizierten Blockspeicher.

| StorageClass | Backend | Zugriffsmodus | Typische Verwendung |
| --- | --- | --- | --- |
| `ceph-block` | Ceph RBD (verteilter Blockspeicher) | ReadWriteOnce | Datenbanken, Single-Pod-Workloads |
| `ceph-filesystem` | CephFS (verteiles Dateisystem) | ReadWriteMany | Geteilte Volumes zwischen Pods |
| `topolvm-ssd` | TopoLVM (lokale LVM auf dem Knoten) | ReadWriteOnce | Lokaler Speicher mit niedriger Latenz, nicht repliziert, durch Kasten gesichert **nur im Blueprint-Modus** (siehe [Backup und Kontinuität](#backup-und-kontinuität)) |

Die folgenden Kontingente gelten standardmäßig. Sie sind pro Cluster auf Anweisung und während der Laufzeit anpassbar.

| Geltungsbereich | RBD (Block) | CephFS |
| --- | --- | --- |
| Pool-Obergrenze, alle Tenant zusammen | 300 Gi | 125 Gi |
| Obergrenze des Standard-Tenants, durch Capsule angewendet | 115 Gi | 100 Gi |

Mit der Standard-Produktionsdimensionierung liefern drei Ceph-Knoten mit je 500 GB insgesamt 1 500 GB Rohkapazität, was nach Replikation auf drei Knoten 500 GB nutzbare Kapazität entspricht.

### Verwaltete Helm-Pakete (Stand 11/2026)

Die Tabellen zeigen die Versionen des Referenz-Deployment-Modells. Optionale oder deaktivierbare Komponenten werden in der Vergleichstabelle der Angebote identifiziert. Ein produktiv eingesetzter Cluster kann zwischen zwei Wartungsfenstern ältere Versionen verwenden.

#### Komponenten der Basisplattform

| **Komponente** | **Version** | **Repository** | **Hauptfunktion** |
| --- | --- | --- | --- |
| **Cilium** | 1.20.4 | https://helm.cilium.io/ | Erweitertes CNI, Netzwerkrichtlinien und Observability (Hubble), API Gateway |
| **Gateway API** | v1.6.1 | https://gateway-api.sigs.k8s.io/ | Gateway-API-CRDs, vor Cilium installiert (Cilium ≥ 1.20 erfordert ≥ v1.6.1) |
| **MetalLB** | 0.16.1 | https://metallb.github.io/metallb | BGP-LoadBalancer (BFD) mit zwei Adressbereichen, intern und extern, in TCP/UDP |
| **Rook-Ceph** | 1.20.1 | https://charts.rook.io/release | Verteilter Hochverfügbarkeits-Speicher (Block RBD + CephFS) |
| **TopoLVM** | 17.3.0 | https://github.com/topolvm/topolvm | Lokaler LVM-Speicher auf dem Knoten für Workloads mit niedriger Latenz |
| **Metrics Server** | 3.13.1 | https://github.com/kubernetes-sigs/metrics-server | Ressourcen-Metriken-API (`kubectl top`, HPA) |
| **kubelet-cert-approver** | v0.12.0 | https://github.com/alex1989hu/kubelet-serving-cert-approver | Automatische Genehmigung von kubelet-Zertifikaten |

#### Dienste der verwalteten Plattform

| **Komponente** | **Version** | **Repository** | **Hauptfunktion** |
| --- | --- | --- | --- |
| **Cert-Manager** | v1.21.3 | https://charts.jetstack.io | Automatisiertes TLS-Zertifikatsmanagement (ZeroSSL integriert) |
| **NGINX Ingress** | 2.8.0 | https://helm.nginx.com/stable | Ingress-Controller: intern, extern und extern-gesichert (mit IP-Filterung) |
| **Kyverno** | 3.9.2 | https://kyverno.github.io/kyverno/ | Anwendung von Sicherheitsrichtlinien |
| **Capsule** | 0.13.11 | https://projectcapsule.github.io/charts/ | Multi-Tenancy und Namespace-Isolation mit Sicherheitsrichtlinien |
| **ArgoCD** | 10.11.6 | https://argoproj.github.io/argo-helm | GitOps / kontinuierliche Bereitstellung |
| **Prometheus Stack** | 87.21.0 | https://prometheus-community.github.io/helm-charts | Monitoring & Alerting |
| **Alloy** | 1.11.0 | https://grafana.github.io/helm-charts | Agent für Log-/Metrik-Erfassung (ersetzt Promtail) |
| **Loki** | 18.7.0 | https://grafana.github.io/helm-charts | Zentralisierung der Logs (Logs auf S3 Cloud Temple gespeichert) |
| **Pyroscope** | 2.1.0 | https://grafana.github.io/helm-charts | Kontinuierliches Profiling & Performance-Analyse (Flamegraphs in Grafana) |
| **Harbor** | 1.19.4 | https://helm.goharbor.io | Image-Registry (Images auf S3 Cloud Temple gespeichert) |
| **Kasten K10** | 9.0.9 | https://charts.kasten.io/ | Backup & Restore (Backups auf S3 Cloud Temple exportiert) |
| **OpenCost** | 2.5.28 | https://opencost.github.io/opencost-helm-chart/ | Observability und Kostenverfolgung |
| **KEDA** | 2.21.0 | https://kedacore.github.io/charts | Ereignisgesteuertes Autoscaling (Beta) |

## Sicherheit und Konformität

Managed Kubernetes ist HDS- und ISO 27001-zertifiziert und auf SecNumCloud-qualifizierten und C5-konformen Diensten verfügbar.

- **Immutable OS**: ohne Shell und ohne SSH-Zugriff, ausschließlich über API verwaltet.
- **Verschlüsselung**: Daten verschlüsselt im Ruhezustand und während der Übertragung, physische Verschlüsselung der Verbindungen zwischen Verfügbarkeitszonen.
- **Governance**: Kyverno-Richtlinien, Berechtigungen pro Tenant mit Capsule, vollständiges Audit-Log.
- **Datenresidenz**: Frankreich (FR1), in standardisierten Kubernetes-Formaten.

## Backup und Kontinuität

- **Backup der Workloads**: Veeam Kasten sichert Ihre Deployments (Manifeste und Volumes) auf dem Cloud Temple Object Storage, mit konsistenten anwendungsspezifischen Backups.
- **Speicherreplikation**: In Produktion werden replizierte Ceph-Volumes auf die drei Verfügbarkeitszonen kopiert.
- **Hochverfügbarkeit**: In Produktion sind Control Plane und Storage-Knoten auf drei Zonen verteilt.

### Backup der Infrastruktur (verwalteter Bereich)

- **Cluster-Backup über Kasten K10** (Bereich Disaster Recovery und Infrastruktur), mit Disaster-Recovery-Tests.
- **Basisplattform-Bereich**: Namespaces & PVCs (Ceph RBD), kritische Infrastruktur-CRDs, Observability, Standard-Operatoren.
- **etcd (Clusterzustand)**: Täglicher Snapshot, außerhalb von Kasten durch Cloud Temple erstellt, einschließlich der Talos-Knotenkonfiguration; dient zur Rekonstruktion der Control Plane. Die Snapshots werden 2 Tage auf der Management-VM aufbewahrt, die selbst auf IaaS-Ebene durch eine tägliche Politik mit 35 Tagen Aufbewahrung gesichert wird.
- **Häufigkeit**: täglich (Aufbewahrung 7 Tage) und wöchentlich (Aufbewahrung 4 Wochen).
- **Verpflichtungen in Produktion auf drei Zonen**. Der RPO beträgt maximal 24 h und der RTO maximal 4 h. Die Cluster-Rekonstruktion und die Wiederherstellung der Komponenten über Kasten sind automatisiert. Single-AZ-Cluster verfügen über Backups ohne RTO-Verpflichtung.
- **Ziel**: S3 Cloud Temple (FR), serverseitige Verschlüsselung.

### Backup der Kunden-Workloads

Labels ermöglichen die Registrierung Ihrer Workloads in einer Backup-Politik.

- **Mechanismus**: Registrierung von Ressourcen (Namespaces, PVCs usw.) in einer Backup-Politik über spezifische Labels.
- **Verfügbare Politiken**: 24 stündliche Politiken, die jede Stunde des Tages abdecken (00 bis 23 UTC).
- **Label-Format**: `kasten-dailyHH-r7d: "true"` (wobei `HH` die Stunde im 24-Stunden-Format ist, z. B. `00`, `14`, `23`).
- **Häufigkeit**: täglich zur angegebenen Uhrzeit (UTC). **Aufbewahrung**: 7 Tage auf S3.
- **Beispiel**: Um einen Namespace täglich um 14:00 UTC zu sichern, dem Namespace das Label `kasten-daily14-r7d: "true"` hinzufügen.
- **TopoLVM-Volumes**: `topolvm-ssd` unterstützt keine Snapshots; ohne Vorsichtsmaßnahme schlägt das Backup eines Namespaces, der ein TopoLVM-Volumen enthält, **vollständig** fehl, einschließlich der Ceph-Volumes. Diese Volumes werden mit Kasten **im Blueprint-Modus** (Kanister) gesichert: Kasten führt ein anwendungsspezifisches Backup aus (Datenbank-Dump, Datenexport), das auf S3 gesendet wird, und die Wiederherstellung spielt die umgekehrte Operation ab. Das Blueprint ist anwendungsspezifisch und wird **nach Prüfung** auf Kundenwunsch eingerichtet.
- **Anwendungsbereich**: RPO und RTO werden vom Kunden definiert.

<a id="politique-de-versions--cycle-de-vie"></a>

## Versionen und Lebenszyklus

### Referenzversionen (November 2026)

- **Kubernetes** v1.36.6
- **Talos** v1.13.12

Die exakt eingesetzten Versionen sind im technischen Architektur-Dokument (DAT) jedes Clusters aufgeführt. Die Referenzversionen entwickeln sich mit den Updates der Basisplattform weiter.

### Support-Politik

- **Unterstütztes Kubernetes:** N-2 (drei Major-Releases pro Jahr, etwa alle vier Monate). Jedes Release wird offiziell 12 Monate unterstützt, was ein Support-Fenster von maximal etwa 16 Monaten pro Version ergibt.
- **Talos OS:** an die stabilen Kubernetes-Versionen ausgerichtet.
  - Jeder Branch wird etwa 12 Monate gewartet, einschließlich Sicherheits-Patches.
  - Empfohlener Upgrade-Rhythmus: dreimal pro Jahr, in Übereinstimmung mit den Kubernetes-Updates.
  - Kritische Patches (CVE, Kernel) werden per Rolling Upgrade angewendet, ohne Dienstunterbrechung.
- **Updates:**
  - **Major** (Kubernetes N+1, Talos X+1): dreimal pro Jahr geplant, als Rolling Update;
  - **Minor**: automatisch innerhalb von 30 bis 60 Tagen angewendet.
- **Ausschreibung**: Die Version N-3 erreicht das Ende des Supports 90 Tage nach der Veröffentlichung der Version N.

<a id="sla--information-sur-le-support"></a>

## Serviceverfügbarkeit

| Element                     | Verfügbarkeitsziel, gemessen über einen Monat |
|-----------------------------|-----------------------------------------------|
| Produktions-Cluster (Kubernetes-API) | 99,95 %                            |
| Produktionsspeicher (Ceph-Volumes)  | 99,90 %                            |

Entwicklungs- und Test-Cluster haben kein Verfügbarkeitsziel.

### Support-Fristen

| Level | Definition | Übernahme | Ziel-Wiederherstellung |
| --- | --- | --- | --- |
| **P1** | Produktion nicht verfügbar | Sofort (24/7, 365 Tage) | ≤ 4 h |
| **P2** | Schwere Degradation | ≤ 1 h (24/7, 365 Tage) | ≤ 8 h |
| **P3** | Leichte Degradation | ≤ 4 h (Arbeitszeiten) | ≤ 2 Werktage |
| **P4** | Frage / Verbesserung | ≤ 1 Werktag | Zu planen |

<a id="raci"></a>

## Verantwortlichkeiten

Die Aufteilung der Verantwortlichkeiten zwischen Kunde und Cloud Temple ist in der [Verantwortungsmatrix (RACI) Managed Kubernetes](../contractual/kubernetes/raci.md) detailliert. In der Zusammenfassung:

- **Cloud Temple** ist verantwortlich für die Kubernetes-Basisplattform und die verwalteten Dienste: Sicherheit, Cluster-Backup, Monitoring, Updates und enthaltene Operatoren.
- **Der Kunde** ist verantwortlich für seine Anwendungsvorhaben, seine Business-Operatoren, seine CI/CD-Pipelines und die Backups seiner Anwendungen.
- **Support**: Level 1, 2 und 3 für die Basisplattform (Infrastruktur und Standard-Operatoren) enthalten. Die Fristen hängen von der [Schwere des Vorfalls](#support-fristen) ab.
- **Wartung**: Regelmäßiges Patching von Talos, Kubernetes und Standard-Operatoren, per Rolling Upgrade, ohne Dienstunterbrechung.

## Reversibilität

Die Cluster basieren auf Open-Source-Standards und standardisierten Kubernetes-Formaten, was die Portabilität Ihrer Anwendungen gewährleistet.

| Operation                | Deliverable                    | Frist       | Kosten       |
|--------------------------|-----------------------------|-------------|------------|
| Export der Anwendungen  | Kubernetes-YAML-Manifeste  | 15 Tage    | Kostenlos |
| Backup der Volumes   | Veeam Kasten-Backups    | Kontinuierlich  | Enthalten     |
| Migrationsunterstützung | Technischer Support          | Auf Anfrage | Auf Angebot  |

**Veeam Kasten** funktioniert auch mit anderen Kubernetes-Clustern (OpenShift, Hyperscaler…). Es kann daher für Reversibilitäts- oder Migrationszenarien verwendet werden, indem die erforderlichen Anpassungen über *Transformations* (z. B. eine Änderung der ingress-class) verwaltet werden, aber auch für „Refresh"-Szenarien, wie die geplante Wiederherstellung einer Produktionsumgebung in der Pre-Production.

## Preisgestaltung

Der verwaltete Service wird monatlich pro Cluster abgerechnet; die zugrunde liegende IaaS-Infrastruktur (Compute, Storage, Netzwerk) wird zusätzlich nach Dimensionierung abgerechnet. Die Preise sind auf der Produktseite der Cloud Temple-Website veröffentlicht:
[Managed Kubernetes — Preise](https://www.cloud-temple.com/produits/managed-kubernetes/).
