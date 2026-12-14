---
title: Konzepte
---
import cillium from '@site/docs/managed_kubernetes/images/cillium.png'
import grafana from '@site/docs/managed_kubernetes/images/grafana.png'
import archi_overview from '@site/docs/managed_kubernetes/images/archi_overview.png'
import arch_hld from '@site/docs/managed_kubernetes/images/archmk-prod.png'
import arch_lld from '@site/docs/managed_kubernetes/images/archmck-prod-LLD-FR.png'

:::info[Verwalteter Service, außerhalb der Konsole]

Managed Kubernetes wird über die Cloud-Temple-Teams abonniert. Er kann nicht über die Cloud-Temple-Konsole bestellt werden, die für diesen Service weder eine Ansicht noch eine API bereitstellt.

:::

<a id="nos-offres-managed-kubernetes"></a>

## Vorstellung

Managed Kubernetes ist eine vollständig verwaltete Container-Orchestrierungsplattform, die auf Open-Source-Standards basiert, die von der CNCF validiert wurden. Jeder Cluster wird in einer dedizierten Kundenumgebung bereitgestellt und auf drei Verfügbarkeitszonen verteilt. Die Plattform wird einsatzbereit geliefert, mit einem vollständigen Stack für Netzwerk, Sicherheit, Speicherung, kontinuierliche Bereitstellung, Observability, Backup und Kostenmanagement.

Für Teams, die ihre eigene Plattform auf einer minimalen Basis aufbauen möchten, bietet das Angebot [Managed Core Kubernetes](../managed_core_kubernetes/concepts.md) ausschließlich die Basiskomponenten.

### Vergleichstabelle der Angebote

| Komponente                        | Managed Core Kubernetes | Managed Kubernetes          |
| -------------------------------- | ----------------------- | --------------------------- |
| **OS**                           | ✅Talos                 | ✅Talos                     |
| **CNI**                          | ✅Cilium                | ✅Cilium                    |
| **Load Balancer**                | ✅MetalLB               | ✅MetalLB                   |
| **Verteilte Speicherung**        | ⚙️Rook-Ceph (optional)  | ✅Rook-Ceph                 |
| **Lokale Speicherung**           | ⚙️TopoLVM               | ✅TopoLVM                   |
| **CNI-Observability**            | ❌                      | ✅Hubble                    |
| **Ingress**                      | ❌                      | ✅Ingress Nginx             |
| **Observability**                | ❌                      | ✅Prometheus, Grafana, Loki |
| **Backup und Migration**         | ❌                      | ✅Veeam Kasten              |
| **Governance und Sicherheit**    | ❌                      | ✅Natives Admission Control, Capsule |
| **Zertifikatsverwaltung**        | ❌                      | ✅Cert-Manager              |
| **Kontinuierliche Bereitstellung (GitOps)** | ❌              | 🔵ArgoCD                    |
| **Container-Registry**           | ❌                      | ✅Harbor (deaktivierbar)    |
| **SSO-Authentifizierung**        | ❌                      | ✅OIDC-Integration (deaktivierbar) |
| **Pod-Autoscaling**              | ❌                      | 🔵Keda                      |
| **Kostenmanagement (FinOps)**    | ❌                      | ✅OpenCost (deaktivierbar)  |
| **Observability (Profiling)**    | ❌                      | ✅Pyroscope                 |

✅ : enthalten und von Cloud Temple verwaltet
⚙️ : bei der Lieferung installiert, anschließend vom Kunden betrieben
🔵 : standardmäßig deaktiviert, auf Anfrage aktiviert
❌ : nicht enthalten

Die mit ✅ markierten Komponenten sind im Angebot enthalten. Die als „deaktivierbar" gekennzeichneten (Harbor, OpenCost und SSO-Authentifizierung) können deaktiviert werden.

### Zielgruppen und Anwendungsfälle

Managed Kubernetes richtet sich an DevOps-Teams, Cloud-Native-Entwickler, Architekten, die auf containerisierte Architekturen migrieren, sowie an öffentliche oder regulierte Organisationen. Typische Anwendungsfälle:

- **Cloud-Native-Anwendungen** : Microservice-Architekturen.
- **Migration zu Containern** : schrittweise Modernisierung bestehender Anwendungen.
- **Erweitertes CI/CD** : automatisierte Bereitstellungspipelines in GitOps.
- **Mehrere Umgebungen** : Trennung von Entwicklung, Test und Produktion.
- **Kritische Anwendungen** : hohe Verfügbarkeit über drei Verfügbarkeitszonen.
- **Regulatorische Konformität** : Bereitstellungen, die Souveränitätsanforderungen unterliegen.

## Vorteile

| Vorteil                      | Beschreibung                                                                                                        |
|-------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Vollständig verwaltet            | Konfiguration, Bereitstellung und Lebenszyklus des Clusters werden übernommen.                                         |
| Hohe Verfügbarkeit           | Der Cluster ist auf drei Verfügbarkeitszonen verteilt.                                                           |
| Sicherheit by Design            | Minimalistisches und unveränderliches OS, ausschließlich per API verwaltet, ohne Shell oder SSH-Zugriff.                                      |
| Einsatzbereite Plattform   | Netzwerk, Observability, Backup, Governance und Zertifikate sind ab der Lieferung integriert.                      |
| CNCF-kompatibel               | Open-Source-Standards vermeiden technologische Abhängigkeiten und gewährleisten die Portabilität Ihrer Anwendungen. |

<a id="présentation-des-produits-managed-core-kubernetes"></a>

## Funktionen

Die Cluster basieren auf Talos Linux ([https://www.talos.dev/](https://www.talos.dev/)), einem auf Kubernetes spezialisierten, leichten und sicheren Betriebssystem. Es ist unveränderlich, ohne Shell oder SSH-Zugriff und wird ausschließlich deklarativ über eine gRPC-API konfiguriert. Die standardisierte Installation umfasst einen Satz von Komponenten, überwiegend Open Source und von der CNCF validiert.

### Netzwerk und Service-Exposition

- **CNI Cilium**, mit der Observability-Schnittstelle **Hubble** : Cilium verwaltet die Container-Vernetzung (*Container Network Interface*) : Sicherheit, Load Balancing, Service Mesh, Observability, Verschlüsselung. Die grafische Oberfläche **Hubble** ermöglicht die Visualisierung der Cilium-Flows.

  <img src={cillium} alt="Visualisierung der Netzwerkflows in Hubble" />

  Das CNI verwaltet den Traffic zwischen Pods. Wenn sich Pods auf verschiedenen Nodes befinden, kapselt Cilium diesen Traffic, um ihn über das Node-Netzwerk zu transportieren.

- **Gateway API**. Die CRDs Gateway API (≥ v1.6.1) werden vor Cilium installiert. Sie sind erforderlich, um Gateway API mit Cilium ≥ 1.20 zu verwenden.

- **MetalLB** und **nginx** : Für die Exposition von Webanwendungen sind drei *ingress-class* **nginx** integriert:
  - *nginx-external-secured* : Exposition über eine öffentliche IP, am Firewall-Filter eingeschränkt auf bekannte IPs (verwendet für die grafischen Oberflächen der verschiedenen Produkte und für die Kubernetes-API) ;
  - *nginx-external* : Exposition über eine zweite öffentliche IP ohne Filterung (oder mit kundenspezifischer Filterung) ;
  - *nginx-internal* : Exposition ausschließlich über eine interne IP.

  Für „nicht-Web"-Services stellt der Load-Balancer **MetalLB** Services intern oder über öffentliche IPs bereit, was es ermöglicht, andere Ingresses bereitzustellen, beispielsweise einen WAF.

> Hinweis: Die verwendete Open-Source-Version von nginx ist die *von F5 Networks gewartete* Version und nicht die ursprüngliche, veraltete Version.

### Speicherung

- **Verteilte Speicherung Rook-Ceph** : Open-Source-**Ceph**-Speicherung für persistente Volumes (PV). Sie stellt die *storage-classes* *ceph-block* (Block, multi-zonal repliziert) und *ceph-filesystem* (Datei, multi-zonal repliziert) bereit. Die verwendete Speicherung bietet **7.500 IOPS**.
- **Lokale Speicherung TopoLVM** : Die *storage-class* *topolvm-ssd* speichert Daten lokal *auf den Worker Nodes*. Dies ist die zu verwendende Klasse für nicht replizierte Speicherung. Sie ist nützlich für Anwendungen, die ihre Daten selbst replizieren (Kafka, MongoDB, PostgreSQL…) und von einer ultraschnellen, latenzarmen Speicherung profitieren. Sie dient in der Regel dazu, *Worker Nodes* für eine spezifische Workload zu dedizieren.

### Observability

Der Open-Source-Stack **Prometheus** wird standardmäßig geliefert:

- **Prometheus**, für die Metrik-Erfassung ;
- **Grafana**, mit zahlreichen Dashboards ;
- **Alloy**, für die Erfassung von Logs und Metriken, als Ersatz für Promtail ;
- **Loki** : Die Logs der Plattform werden in den Cloud-Temple-Objektspeicher exportiert und in Grafana integriert ;
- **Pyroscope** : Plattform für kontinuierliches Profiling, deren Flamegraphs in Grafana angezeigt werden.

<img src={grafana} alt="Grafana-Dashboard" />

Die Container-Logs und das Audit-Log Ihrer Aktionen können zusätzlich zu Loki auch an einen Log-Sink Ihrer Wahl (SIEM, Kafka mit mTLS) gesendet werden. Die Übertragung wird überwacht: Wenn der Versand 15 Minuten lang fehlschlägt, wird eine Warnung ausgelöst. Die Einrichtung für einen bestimmten Sink ist eine Projektleistung.

### Governance und Sicherheit

- **Plattformschutz** : Sie verfügen über einen Administratorzugriff auf den Cluster, und alle Ihre Aktionen werden protokolliert. Die Namespaces der Plattform und des Systems, einschließlich `kube-system`, werden durch ein natives Admission Control (`ValidatingAdmissionPolicy`) geschützt, das direkt vom Kubernetes-API-Server ausgewertet wird, ohne Webhook. Diese Kontrolle reserviert auch die Prioritätsklassen `system-cluster-critical` und `system-node-critical` für die Plattformkomponenten. Sie gilt nur für Ihre Identitäten. Auf Anfrage kann sie in den Audit-Modus wechseln (abgelehnte Aktionen werden protokolliert, aber nicht blockiert) oder benannte Ausnahmen für bestimmte Ressourcen gewähren.
- **Capsule** ([https://projectcapsule.dev/](https://projectcapsule.dev/)) : Ressourcenquoten und Berechtigungsverwaltung mit dem Konzept des *Tenant*, das Rechte über mehrere Namespaces zentralisiert und delegiert. Sie können es verwenden, um die Rechte Ihrer Teams oder Dienstleister auf bestimmte Namespaces einzuschränken, beispielsweise mit den Rollen `view` oder `edit`.
- **Kyverno** ([https://kyverno.io/](https://kyverno.io/)) : Von Cloud Temple installierter und gewarteter Policy-Engine. Er trägt nicht mehr den Plattenschutz.
- **Cert-Manager** : Nativ integrierter Open-Source-Zertifikatsverwalter.
- **SSO-Authentifizierung** (enthalten, deaktivierbar) : Integration mit einem externen OIDC-Identitätsanbieter (Microsoft Entra, FranceConnect, Okta, AWS IAM, Google, Salesforce…).

### Bereitstellung und Automatisierung

- **ArgoCD** (standardmäßig deaktiviert, auf Anfrage aktiviert) : Automatisierte Bereitstellungen in GitOps, innerhalb einer **CI/CD**-Kette.
- **Harbor** (enthalten, deaktivierbar) : **Container-Registry**, die die Images Ihrer Container und Ihre Helm-Charts direkt im Cluster speichert. Sie führt **Vulnerability-Scans** auf Ihren Images durch und synchronisiert sich mit anderen Registries ([https://goharbor.io/](https://goharbor.io/)).
- **KEDA** (standardmäßig deaktiviert, auf Anfrage aktiviert) : Pod-Autoscaling auf Basis erweiterter Metriken, beispielsweise einer Anzahl von HTTP-Verbindungen.
- **OpenCost** (enthalten, deaktivierbar, [https://github.com/opencost/opencost](https://github.com/opencost/opencost)) : FinOps-Tracking der Kubernetes-Ressourcenverbrauch und Abrechnung nach Projekt oder Namespace.

### Backup

**Veeam Kasten** (auch K10 genannt) sichert eine vollständige Bereitstellung (Manifeste, Volumes…) in den Cloud-Temple-Objektspeicher. Er stützt sich auf **Kanister** für konsistente anwendungsspezifische Backups, beispielsweise für Datenbanken ([https://docs.kasten.io/latest/usage/blueprints/](https://docs.kasten.io/latest/usage/blueprints/)).

## Architektur

### Produktion (multi-zonal)

<img src={archi_overview} />

Der Produktionscluster ist auf drei Verfügbarkeitszonen verteilt:

- **Control Plane** : drei Nodes, einer pro Zone ;
- **Speicher-Nodes** : drei dedizierte Rook-Ceph-Nodes, einer pro Zone ;
- **Worker-Nodes** : mindestens drei, einer pro Zone, anpassbar nach Bedarf ;
- **Worker-Nodes Bare Metal** (optional) : physische Server, mit oder ohne GPU, in Gruppen von drei hinzugefügt ;
- **Git Runner** : ein Node für CI/CD-Pipelines ;
- **Verwaltete Firewall** : ein Paar Firewalls in hoher Verfügbarkeit (Aktiv-Passiv), ein Mitglied pro Zone, die die öffentlichen IPs der Kubernetes-API und der gesicherten Ingresses filtert. Wenn das aktive Mitglied ausfällt, übernimmt das andere seine Adressen, Sessions und sein Routing innerhalb weniger Sekunden. Eine bestehende Firewall des Kunden kann wiederverwendet werden.

Über den Standard-Worker-Pool hinaus kann ein Cluster mehrere **dedizierte Node-Pools** tragen, jeweils mit eigener Node-Anzahl, Dimensionierung und eigenen Kubernetes-Labels und Taints: beispielsweise ein Speicher-Pool für Datenbanken und ein Compute-Pool für Batch-Verarbeitung. Die Pools werden bei der Bestellung deklariert und sind während der Lebensdauer änderbar; jeder ist auf die drei Zonen verteilt.

#### Pre-Production

Eine **Produktion äquivalente Pre-Production** ist in Managed Kubernetes **Pflicht** : gleiche Topologie, gleiche Konfiguration und gleiche Sicherheitsrichtlinie. Sie ermöglicht die Validierung jedes Updates der Basis und Ihrer Anwendungen vor der Produktion. Ein Managed-Kubernetes-Produktionsangebot umfasst daher zwei Cluster mit 9 Nodes. In Managed Core Kubernetes wird die Pre-Production dringend empfohlen, ist aber nicht obligatorisch.

#### Architekturdiagramme

<img src={arch_hld} alt="Übersicht der Managed-Kubernetes-Architektur" />

<img src={arch_lld} alt="Detaillierte Ansicht der Managed-Kubernetes-Architektur" />

### Integrationen

- **Cloud-Temple-Objektspeicher** : Logs (Loki) und Backups (Kasten).
- **Identitätsanbieter** : Integration über OIDC, enthalten und deaktivierbar.
- **Cloud-Temple-IaaS** : Interkonnektion der Cluster mit virtualisierten Ressourcen, wie Datenbanken oder Middleware-Komponenten.

## Regionen und Verfügbarkeitszonen

Managed Kubernetes ist in der Region FR1 verfügbar. Jeder Cluster ist auf drei Verfügbarkeitszonen verteilt. Die Daten werden in Frankreich gehostet.

<a id="noeuds-kubernetes"></a>

## Technische Merkmale

### Knoten eines Produktionsclusters

| **AZ** | **Maschine**         | **vCores** | **RAM** | **Lokaler Speicher**                    |
| ------ | ------------------- | ---------- | ------- | ------------------------------------- |
| AZ07   | Git Runner          | 4          | 8 GB    | OS: 30 GB                             |
| AZ05   | Control Plane 1     | 8          | 12 GB   | OS: 128 GB                             |
| AZ06   | Control Plane 2     | 8          | 12 GB   | OS: 128 GB                             |
| AZ07   | Control Plane 3     | 8          | 12 GB   | OS: 128 GB                             |
| AZ05   | Storage Node 1 (**) | 12         | 24 GB   | OS: 128 GB + Ceph 500 GB minimum (***) |
| AZ06   | Storage Node 2 (**) | 12         | 24 GB   | OS: 128 GB + Ceph 500 GB minimum (***) |
| AZ07   | Storage Node 3 (**) | 12         | 24 GB   | OS: 128 GB + Ceph 500 GB minimum (***) |
| AZ05   | Worker Node 1 (*)   | 12         | 24 GB   | OS: 128 GB + Daten 100 GB (TopoLVM)  |
| AZ06   | Worker Node 2 (*)   | 12         | 24 GB   | OS: 128 GB + Daten 100 GB (TopoLVM)  |
| AZ07   | Worker Node 3 (*)   | 12         | 24 GB   | OS: 128 GB + Daten 100 GB (TopoLVM)  |

(*) : Größe und Anzahl der Worker Nodes passen sich Ihrem Rechenleistungsbedarf an. Es wird empfohlen, ihre Anzahl in Schritten von 3 zu erhöhen, um eine konsistente Multi-Zone-Verteilung beizubehalten, und Worker Nodes gleicher Größe zu verwenden, wie von der CNCF empfohlen.

(**) : Die Größe der Storage Nodes kann je nach Größe des zugehörigen Ceph-Speichers erhöht werden (z. B. 24 Kerne und 128 GB RAM für 10 TB Ceph).

(***) : Jeder Storage Node wird mit mindestens 500 GB Plattenplatz geliefert, was einem nutzbaren verteilten Ceph-Speicher von 500 GB entspricht (die Daten werden auf jede Zone repliziert, also dreifach). Der für den Kunden verfügbare freie Speicher beträgt etwa 350 GB. Diese anfängliche Größe kann bei der Erstellung oder später erhöht werden. Auf Ceph werden Kontingente angewendet, mit einer Aufteilung Block / Datei.

### Minimales Template

Unterhalb des Standard-Templates kann ein Cluster auf 9 Knoten mit insgesamt 42 vCPU und 96 GB RAM reduziert werden:

| Rolle | Anzahl | Minimale Größe |
| --- | --- | --- |
| Control Plane | 3 | 4 vCPU, 8 GB RAM |
| Ceph-Knoten (ein Datenträger) | 3 | 6 vCPU, 16 GB RAM |
| Worker Node | 3 | 4 vCPU, 8 GB RAM |

Die Plattform belegt etwa 1 vCPU und 2,5 GB RAM pro Worker Node. Beim minimalen Template sind Updates und Ceph-Rekonstruktionen langsamer, ohne den Cluster zu blockieren.

### Grenzen

| Parameter                          | Wert                             |
|------------------------------------|------------------------------------|
| Anzahl der Worker Nodes             | 3 minimum (1 pro Zone), 100 maximum empfohlen |
| Maximale Größe eines Worker Nodes   | Größe des Hypervisors, bis zu 112 Kerne und 1 536 GB RAM (Performance-Blades 3) |
| Pods pro Worker Node               | 110 standardmäßig                     |

### Speicherklassen und Kontingente

Die Plattform belegt etwa 180 Gi auf dem Ceph-Cluster.

Die Tabelle beschreibt die Verwendungen der Speicherklassen. Für nicht replizierten Speicher verwenden Sie `topolvm-ssd`. Das [Tutorial zu persistenten Volumes](./tutorials/usingstorage.md) gibt Beispiele für jede Klasse.

| StorageClass | Backend | Zugriffsmodus | Typische Verwendung |
| --- | --- | --- | --- |
| `ceph-block` | Ceph RBD (verteilter Block) | ReadWriteOnce | Datenbanken, Single-Pod-Workloads |
| `ceph-filesystem` | CephFS (verteiles Dateisystem) | ReadWriteMany | Zwischen Pods geteilte Volumes |
| `topolvm-ssd` | TopoLVM (lokales LVM am Knoten) | ReadWriteOnce | Lokaler Speicher mit niedriger Latenz, nicht repliziert, durch Kasten gesichert **nur im Blueprint-Modus** (siehe [Sicherung und Kontinuität](#sicherung-und-kontinuität)) |

Die folgenden Kontingente gelten standardmäßig. Sie sind pro Cluster bei der Bestellung und während der Laufzeit anpassbar.

| Geltungsbereich | RBD (Block) | CephFS |
| --- | --- | --- |
| Pool-Obergrenze, alle Tenant zusammen | 300 Gi | 125 Gi |
| Obergrenze des Standard-Tenants, durch Capsule angewendet | 115 Gi | 100 Gi |

Mit der Standard-Produktionsdimensionierung liefern drei Ceph-Knoten mit 500 GB insgesamt 1 500 GB Rohdaten, was nach Replikation auf drei Knoten 500 GB nutzbaren Speicher ergibt.

### Verwaltete Helm-Pakete (Stand 11/2026)

Die Tabellen zeigen die Versionen des Referenz-Deployment-Modells. Optionale oder deaktivierbare Komponenten sind in der Vergleichstabelle der Angebote identifiziert. Ein produktiver Cluster kann zwischen zwei Wartungsfenstern ältere Versionen verwenden.

#### Komponenten der Basis

| **Komponente** | **Version** | **Repository** | **Hauptrolle** |
| --- | --- | --- | --- |
| **Cilium** | 1.20.4 | https://helm.cilium.io/ | Erweitertes CNI, Netzwerkrichtlinien und Observability (Hubble), API Gateway |
| **Gateway API** | v1.6.1 | https://gateway-api.sigs.k8s.io/ | Gateway-API-CRDs, vor Cilium installiert (Cilium ≥ 1.20 erfordert ≥ v1.6.1) |
| **MetalLB** | 0.16.1 | https://metallb.github.io/metallb | BGP-LoadBalancer (BFD) mit zwei Adressbereichen, intern und extern, in TCP/UDP |
| **Rook-Ceph** | 1.20.1 | https://charts.rook.io/release | Verteilter Hochverfügbarkeits-Speicher (Block RBD + CephFS) |
| **TopoLVM** | 17.3.0 | https://github.com/topolvm/topolvm | Lokaler LVM-Speicher am Knoten für Workloads mit niedriger Latenz |
| **Metrics Server** | 3.13.1 | https://github.com/kubernetes-sigs/metrics-server | Ressourcen-Metriken-API (`kubectl top`, HPA) |
| **kubelet-cert-approver** | v0.12.0 | https://github.com/alex1989hu/kubelet-serving-cert-approver | Automatische Genehmigung von kubelet-Zertifikaten |

#### Dienste der verwalteten Plattform

| **Komponente** | **Version** | **Repository** | **Hauptrolle** |
| --- | --- | --- | --- |
| **Cert-Manager** | v1.21.3 | https://charts.jetstack.io | Automatisiertes TLS-Zertifikatsmanagement (ZeroSSL integriert) |
| **NGINX Ingress** | 2.8.0 | https://helm.nginx.com/stable | Ingress-Controller: intern, extern und extern-gesichert (mit IP-Filterung) |
| **Kyverno** | 3.9.2 | https://kyverno.github.io/kyverno/ | Anwendung von Sicherheitsrichtlinien |
| **Capsule** | 0.13.11 | https://projectcapsule.github.io/charts/ | Multi-Tenancy und Namespace-Isolation mit Sicherheitsrichtlinien |
| **ArgoCD** | 10.11.6 | https://argoproj.github.io/argo-helm | GitOps / kontinuierliche Bereitstellung |
| **Prometheus Stack** | 87.21.0 | https://prometheus-community.github.io/helm-charts | Monitoring & Alerting |
| **Alloy** | 1.11.0 | https://grafana.github.io/helm-charts | Agent für Log-/Metrik-Erfassung (ersetzt Promtail) |
| **Loki** | 18.7.0 | https://grafana.github.io/helm-charts | Log-Zentralisierung (Logs auf S3 Cloud Temple gespeichert) |
| **Pyroscope** | 2.1.0 | https://grafana.github.io/helm-charts | Kontinuierliches Profiling & Performance-Analyse (Flamegraphs in Grafana) |
| **Harbor** | 1.19.4 | https://helm.goharbor.io | Image-Registry (Images auf S3 Cloud Temple gespeichert) |
| **Kasten K10** | 9.0.9 | https://charts.kasten.io/ | Backup & Restore (Backups auf S3 Cloud Temple exportiert) |
| **OpenCost** | 2.5.28 | https://opencost.github.io/opencost-helm-chart/ | Observability und Kostenverfolgung |
| **KEDA** | 2.21.0 | https://kedacore.github.io/charts | Ereignisgesteuertes Autoscaling (Beta) |

## Sicherheit und Konformität

Managed Kubernetes ist HDS- und ISO 27001-zertifiziert und auf SecNumCloud-qualifizierten und C5-konformen Diensten verfügbar.

- **Immutable OS** : ohne Shell oder SSH-Zugriff, ausschließlich über API verwaltet.
- **Verschlüsselung** : Daten im Ruhezustand und während der Übertragung verschlüsselt, physische Verschlüsselung der Verbindungen zwischen Verfügbarkeitszonen.
- **Verschlüsselung des Verkehrs zwischen Knoten** : Control Plane und etcd sind immer durch TLS geschützt. Der Verkehr zwischen Pods auf verschiedenen Knoten, einschließlich zu Ceph-OSDs, kann zusätzlich durch WireGuard verschlüsselt werden, getragen von Cilium. Diese Option ist standardmäßig deaktiviert und wird pro Cluster auf Anfrage aktiviert. Sie kann auf den Verkehr zwischen Knoten außerhalb von Pods erweitert oder in den strikten Modus umgestellt werden, der jeden nicht verschlüsselten Verkehr zwischen Pods ablehnt.
- **Governance** : Plattformschutz durch nativen Admission Control, Isolation und Kontingente pro Tenant mit Capsule, vollständiges Audit-Log.
- **Datenresidenz** : Frankreich (FR1), in standardisierten Kubernetes-Formaten.

## Sicherung und Kontinuität

- **Sicherung der Workloads** : Veeam Kasten sichert Ihre Deployments (Manifeste und Volumes) in den Cloud Temple Object Storage, mit konsistenten anwendungsspezifischen Backups.
- **Speicherreplikation** : in Produktion werden replizierte Ceph-Volumes auf die drei Verfügbarkeitszonen kopiert.
- **Hochverfügbarkeit** : in Produktion sind Control Plane und Storage Nodes auf drei Zonen verteilt.

### Sicherung der Infrastruktur (verwalteter Bereich)

- **Cluster-Sicherung über Kasten K10** (Bereich Disaster Recovery und Infrastruktur), mit Disaster-Recovery-Tests.
- **Basis-Bereich** : Namespaces & PVCs (Ceph RBD), kritische Infrastruktur-CRD-Objekte, Observability, Standard-Operatoren.
- **etcd (Cluster-Zustand)** : tägliches Snapshot, außerhalb von Kasten durch Cloud Temple erstellt, mit der Talos-Knotenkonfiguration; dient zur Rekonstruktion des Control Planes. Die Snapshots werden 2 Tage außerhalb des Clusters auf einer Maschine aufbewahrt, die selbst täglich mit 35 Tagen Retention gesichert wird.
- **Häufigkeit** : täglich (Retention 7 Tage) und wöchentlich (Retention 4 Wochen).
- **Verpflichtungen** : das RPO beträgt maximal 24 h und das RTO maximal 4 h. Die Cluster-Rekonstruktion und die Wiederherstellung der Komponenten über Kasten sind automatisiert.
- **Ziel** : S3 Cloud Temple (FR), serverseitige Verschlüsselung.

### Sicherung der Kunden-Workloads

Labels ermöglichen es, Ihre Workloads einer Backup-Richtlinie zuzuordnen.

- **Mechanismus** : Ressourcen (Namespaces, PVCs usw.) über spezifische Labels einer Backup-Richtlinie zuordnen.
- **Verfügbare Richtlinien** : 24 stündliche Richtlinien, die jede Stunde des Tages abdecken (00 bis 23 UTC).
- **Label-Format** : `kasten-dailyHH-r7d: "true"` (wobei `HH` die Stunde im 24-h-Format ist, z. B. `00`, `14`, `23`).
- **Häufigkeit** : täglich zur angegebenen Uhrzeit (UTC). **Retention** : 7 Tage auf S3.
- **Beispiel** : um einen Namespace täglich um 14:00 UTC zu sichern, dem Namespace das Label `kasten-daily14-r7d: "true"` hinzufügen.
- **TopoLVM-Volumes** : `topolvm-ssd` unterstützt keine Snapshots; ohne Vorsichtsmaßnahme schlägt bei einem gesicherten Namespace, der ein TopoLVM-Volumen enthält, **das gesamte** Backup fehl, einschließlich der Ceph-Volumes. Diese Volumes werden mit Kasten **im Blueprint-Modus** (Kanister) gesichert: Kasten führt ein anwendungsspezifisches Backup aus (Datenbank-Dump, Datenexport), das auf S3 gesendet wird, und die Wiederherstellung spielt die umgekehrte Operation ab. Das Blueprint ist anwendungsspezifisch und wird **nach Prüfung** auf Kundenwunsch eingerichtet.
- **Anwendungsbereich** : RPO und RTO werden vom Kunden definiert.

<a id="politique-de-versions--cycle-de-vie"></a>

## Versionen und Lebenszyklus

### Referenzversionen (November 2026)

- **Kubernetes** v1.36.6
- **Talos** v1.14.6

Die exakt deployten Versionen sind im technischen Architektur-Dokument (DAT) jedes Clusters aufgeführt. Die Referenzversionen entwickeln sich im Zuge der Basis-Updates weiter.

### Support-Politik

- **Unterstütztes Kubernetes :** N-2 (drei Major-Releases pro Jahr, etwa alle vier Monate). Jedes Release wird offiziell 12 Monate unterstützt, was ein Support-Fenster von maximal etwa 16 Monaten pro Version ergibt.
- **Talos OS :** an die stabilen Kubernetes-Versionen ausgerichtet.
  - Jeder Branch wird etwa 12 Monate gewartet, einschließlich Sicherheits-Patches.
  - Empfohlener Upgrade-Rhythmus: dreimal pro Jahr, in Übereinstimmung mit den Kubernetes-Updates.
  - Kritische Patches (CVE, Kernel) werden per Rolling Upgrade angewendet (siehe [Wartung](#verantwortlichkeiten)).
- **Updates :**
  - **Major** (Kubernetes N+1, Talos X+1) : dreimal pro Jahr geplant, per Rolling Upgrade;
  - **Minor** : automatisch innerhalb von 30 bis 60 Tagen angewendet.
- **Ausschreibung :** Version N-3 erreicht das Ende des Supports 90 Tage nach der Veröffentlichung der Version N.

<a id="sla--information-sur-le-support"></a>

## Serviceverfügbarkeit

| Element                     | Verfügbarkeitsziel, gemessen über einen Monat |
|-----------------------------|-----------------------------------------------|
| Produktionscluster (Kubernetes-API) | 99,95 %                            |
| Produktionsspeicher (Ceph-Volumes)  | 99,90 %                            |

### Support-Fristen

| Level | Definition | Übernahme | Zielwiederherstellung |
| --- | --- | --- | --- |
| **P1** | Produktion nicht verfügbar | Sofort (24/7, 7 Tage/Woche) | ≤ 4 h |
| **P2** | Schwere Degradation | ≤ 1 h (24/7, 7 Tage/Woche) | ≤ 8 h |
| **P3** | Leichte Degradation | ≤ 4 h (Arbeitszeiten) | ≤ 2 Werktage |
| **P4** | Frage / Verbesserung | ≤ 1 Werktag | Zu planen |

<a id="raci"></a>

## Verantwortlichkeiten

Die Aufteilung der Verantwortlichkeiten zwischen Kunde und Cloud Temple ist in der [Verantwortungsmatrix (RACI) Managed Kubernetes](../contractual/kubernetes/raci.md) detailliert. In der Zusammenfassung:

- **Cloud Temple** ist für die Kubernetes-Basis und die verwalteten Dienste verantwortlich: Sicherheit, Cluster-Sicherung, Monitoring, Updates und enthaltene Operatoren.
- **Der Kunde** ist für seine Anwendungsvorhaben, seine Business-Operatoren, seine CI/CD-Pipelines und die Sicherung seiner Anwendungen verantwortlich.
- **Support** : Level 1, 2 und 3 für die Basis (Infrastruktur und Standard-Operatoren) enthalten. Die Fristen hängen von der [Schwere des Vorfalls](#support-fristen) ab.
- **Wartung** : regelmäßiges Patching von Talos, Kubernetes und Standard-Operatoren, per Rolling Upgrade, Knoten für Knoten. Anwendungen, die mit mehreren Replikaten deployed sind, erleiden keinen Ausfall; eine Anwendung mit nur einer Replik wird bei jedem Neustart ihres Knotens für wenige Minuten unterbrochen. Die Harbor-Registry ist während ihres eigenen Updates für wenige Minuten nicht verfügbar.

## Reversibilität

Die Cluster basieren auf Open-Source-Standards und standardisierten Kubernetes-Formaten, was die Portabilität Ihrer Anwendungen gewährleistet.

| Operation                | Deliverable                    | Frist       | Kosten       |
|--------------------------|-----------------------------|-------------|------------|
| Export der Anwendungen  | Kubernetes-YAML-Manifeste  | 15 Tage    | Kostenlos |
| Sicherung der Volumes   | Veeam Kasten Backups    | Kontinuierlich  | Enthalten     |
| Migrationsunterstützung | Technischer Support          | Auf Anfrage | Auf Angebot  |

**Veeam Kasten** funktioniert auch mit anderen Kubernetes-Clustern (OpenShift, Hyperscaler…). Es kann daher für Reversibilitäts- oder Migrationszenarien verwendet werden, indem die notwendigen Anpassungen über *Transformations* verwaltet werden (z. B. eine Änderung der ingress-class), aber auch für „Refresh"-Szenarien, wie die geplante Wiederherstellung einer Produktionsumgebung in der Pre-Production.

## Preisgestaltung

Der Managed Service wird monatlich pro Cluster abgerechnet; die zugrunde liegende IaaS-Infrastruktur (Compute, Speicher, Netzwerk) wird ergänzend abgerechnet, je nach Dimensionierung. Die Preise sind auf der Produktseite der Cloud Temple-Website veröffentlicht:
[Managed Kubernetes — Preise](https://www.cloud-temple.com/produits/managed-kubernetes/).
