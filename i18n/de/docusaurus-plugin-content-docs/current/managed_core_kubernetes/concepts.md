---
title: Konzepte (Core) von Managed Kubernetes
sidebar_label: Konzepte (Core)
---
import archi_overview from '@site/docs/managed_kubernetes/images/archi_overview.png'

:::info[Verwalteter Service, außerhalb der Konsole]

Managed Core Kubernetes wird über die Teams von Cloud Temple abonniert. Er kann nicht über die Cloud Temple Konsole bestellt werden, die für diesen Service weder eine Ansicht noch eine API bereitstellt.

:::

## Übersicht

Managed Core Kubernetes ist eine verwaltete Container-Orchestrierungsplattform, basierend auf Open-Source-Standards, die von der CNCF validiert wurden. Jeder Cluster wird in einer dedizierten Umgebung für den Kunden bereitgestellt und auf drei Verfügbarkeitszonen verteilt. Cloud Temple verwaltet die Grundlagen von Kubernetes (OS, Control Plane, Netzwerk, Load Balancer) und lässt Ihnen die Freiheit, Ihre Plattform mit Ihren eigenen Tools für Continuous Deployment, Observability, Backup oder Sicherheit aufzubauen.

Für eine sofort einsatzbereite Plattform, bei der diese Tools bereits integriert sind, siehe das Angebot [Managed Kubernetes](../managed_kubernetes/concepts.md), das auch die beiden Angebote Komponente für Komponente vergleicht.

### Zielgruppen und Anwendungsfälle

Managed Core Kubernetes richtet sich an Teams, die Kubernetes und das Cloud-Native-Ökosystem beherrschen: Plattformteams, Cloud-Architekten, Organisationen mit einem eigenen technischen Stack und regulierte Unternehmen. Typische Anwendungsfälle:

- **Interne Plattformen (IDP)**: Aufbau einer maßgeschneiderten Plattform für Entwickler.
- **Cloud-Native-Anwendungen**: Microservices-Architekturen mit einem individuellen Stack.
- **Mehrere Umgebungen**: Trennung von Entwicklung, Test und Produktion.
- **Regulatorische Konformität**: Bereitstellungen auf einer souveränen und kontrollierten Basis.

## Vorteile

| Vorteil               | Beschreibung                                                                                                        |
|------------------------|--------------------------------------------------------------------------------------------------------------------|
| Verwaltete Grundlagen    | Die Infrastruktur, das OS und die Komponenten der Basis werden für Sie verwaltet.                                            |
| Freiheit bei der Gestaltung | Sie installieren und konfigurieren Ihren eigenen Stack (Observability, CI/CD, Sicherheit…).                                |
| Hohe Verfügbarkeit    | Der Cluster ist auf drei Verfügbarkeitszonen verteilt.                                                           |
| Sicherheit by Design     | Minimalistisches und immutables OS, ausschließlich per API verwaltet, ohne Shell oder SSH-Zugang.                                      |
| CNCF-kompatibel        | Open-Source-Standards vermeiden technologische Abhängigkeiten und garantieren die Portierbarkeit Ihrer Anwendungen. |

## Funktionen

Die Cluster basieren auf Talos Linux ([https://www.talos.dev/](https://www.talos.dev/)), einem auf Kubernetes spezialisierten Betriebssystem, das leichtgewichtig und sicher ist. Es ist immutable, ohne Shell oder SSH-Zugang, und wird ausschließlich deklarativ über eine gRPC-API konfiguriert.

| Komponente                   | Beschreibung                                                                                                   |
|-----------------------------|---------------------------------------------------------------------------------------------------------------|
| CNI Cilium                  | Container-Vernetzung und Netzwerkrichtlinien.                                                           |
| MetalLB                     | Load Balancer zum Exponieren von Diensten intern oder über öffentliche IPs.                                   |
| Verteilte Speicherung Rook-Ceph (optional) | Bei der Lieferung installiert, anschließend von Ihnen betrieben (Lebenszyklus, Wartung, Kapazitätserweiterung). Replizierte persistente Volumes, Block und Datei. |
| Lokale Speicherung TopoLVM | Bei der Lieferung installiert, anschließend von Ihnen betrieben. Lokale Speicherung auf den Worker Nodes, nicht repliziert, für Anwendungen, die ihre Daten selbst replizieren. Ohne Ceph ist dies die einzige persistente Speicherung im Cluster. |

Die anwendungsspezifischen Komponenten (Ingress, Observability, Backup, Zertifikatsverwaltung, Governance) sind nicht enthalten: Sie wählen sie aus und betreiben sie.

## Architektur

### Produktion (mehrzonal)

<img src={archi_overview} />

Der Produktionscluster ist auf drei Verfügbarkeitszonen verteilt:

- **Control Plane**: drei Knoten, einer pro Zone;
- **Speicher-Knoten** (falls Ceph gewählt wird): drei dedizierte Rook-Ceph-Knoten, einer pro Zone, mit auf den drei Zonen replizierten Daten;
- **Worker-Knoten**: mindestens drei, einer pro Zone, anpassbar nach Bedarf;
- **Worker-Knoten Bare Metal** (optional): physische Server, mit oder ohne GPU, in Gruppen von drei hinzugefügt;
- **Git Runner**: ein Knoten für CI/CD-Pipelines;
- **Verwaltete Firewall**: ein Paar Firewalls in hoher Verfügbarkeit (Aktiv-Passiv), ein Mitglied pro Zone, die die öffentlichen IPs der Kubernetes-API filtert. Falls das aktive Mitglied ausfällt, übernimmt das andere seine Adressen, Sessions und sein Routing innerhalb weniger Sekunden. Eine bestehende Firewall des Kunden kann wiederverwendet werden.

Ein Cluster kann auch mehrere **dedizierte Knotenpools** tragen, jeweils mit eigener Dimensionierung und eigenen Kubernetes-Labels und Taints. Da die Knoten von Cloud Temple provisioniert werden, erfolgt jede Änderung der Pools über einen Antrag.

Eine **Pre-Production**-Umgebung, die der Produktion entspricht, wird dringend empfohlen, ist aber nicht obligatorisch: Sie ermöglicht die Validierung jedes Updates der Basis (Talos, Kubernetes, Cilium, MetalLB) vor der Produktion.

### Integrationen

- **Identitätsanbieter**: optionale Integration über OIDC.
- **IaaS Cloud Temple**: Interkonnektion der Cluster mit virtualisierten Ressourcen, wie Datenbanken oder Middleware-Komponenten.

## Regionen und Verfügbarkeitszonen

Managed Core Kubernetes ist in der Region FR1 verfügbar. Jeder Cluster ist auf drei Verfügbarkeitszonen verteilt. Die Daten werden in Frankreich gehostet.

## Technische Merkmale

### Knoten eines Produktionsclusters

| **Maschine**         | **Anzahl**  | **vCores** | **RAM** | **Lokale Speicherung**                                 |
| ------------------- | ----------- | ---------- | ------- | -------------------------------------------------- |
| Git Runner          | 1           | 4          | 8 Go    | OS: 30 Go                                          |
| Control Plane       | 3 (1 pro AZ) | 8         | 12 Go   | OS: 128 Go                                         |
| Storage Node (falls Ceph) | 3 (1 pro AZ) | 12     | 24 Go   | OS: 128 Go + Ceph 500 Go minimum                   |
| Worker Node         | 3 und mehr (1 pro AZ minimum) | 12 und mehr | 24 Go und mehr | OS: 128 Go + Daten 100 Go (TopoLVM) |

### Minimale Konfigurationen

Unterhalb des Standard-Layouts kann ein Cluster bis zu einem dieser beiden Layouts heruntergefahren werden:

| Rolle | Anzahl | Minimale Größe |
| --- | --- | --- |
| Control Plane | 3 | 4 vCPU, 8 Go RAM |
| Ceph-Knoten (falls Ceph) | 3 | 6 vCPU, 16 Go RAM |
| Worker Node | 3 | 4 vCPU, 8 Go RAM |

Mit Ceph beträgt die Gesamtzahl 9 Knoten, 42 vCPU und 96 Go RAM; ohne Ceph 6 Knoten, 24 vCPU und 48 Go RAM. Die Plattform belegt weniger als 1 vCPU und 2 Go RAM pro Worker Node.

### Grenzwerte

| Parameter                        | Wert                              |
|----------------------------------|-------------------------------------|
| Anzahl der Worker Nodes           | 3 minimum (1 pro Zone), 100 maximum empfohlen |
| Pods pro Worker Node             | 110 standardmäßig                      |

## Sicherheit und Konformität

Managed Core Kubernetes ist HDS- und ISO 27001-zertifiziert und auf SecNumCloud-qualifizierten und C5-konformen Diensten verfügbar.

- **Immutable OS**: ohne Shell oder SSH-Zugang, ausschließlich per API verwaltet.
- **Verschlüsselung**: Daten verschlüsselt im Ruhezustand und in der Übertragung, physische Verschlüsselung der Verbindungen zwischen Verfügbarkeitszonen.
- **Zugriff**: Sie verfügen über vollen Administratorzugriff (`cluster-admin`) auf all Ihre Umgebungen. Keine Richtlinie wird von Cloud Temple erzwungen; Sie sind für Konfigurationsfehler verantwortlich, die die Stabilität des Clusters beeinträchtigen könnten, beispielsweise ein fehlerhafter Webhook, der die API blockiert.
- **Verschlüsselung des Datenverkehrs zwischen Knoten**: der Control Plane und etcd sind immer durch TLS geschützt. Der Datenverkehr zwischen Pods auf verschiedenen Knoten kann zusätzlich durch WireGuard verschlüsselt werden, getragen von Cilium. Diese Option ist standardmäßig deaktiviert und wird pro Cluster auf Anfrage bei Cloud Temple aktiviert.
- **Nachverfolgbarkeit**: vollständiges Audit-Log.
- **Datenresidenz**: Frankreich (FR1), in Kubernetes-Standardformaten.

## Versionen und Lebenszyklus

Referenzversionen (November 2026): **Kubernetes** v1.36.6, **Talos** v1.14.6. Die exakt bereitgestellten Versionen sind im technischen Architekturordner (DAT) jedes Clusters aufgeführt.

- **Unterstütztes Kubernetes:** N-2, mit einer neuen unterstützten Release etwa alle vier Monate.
- **Updates:** Cloud Temple verwaltet das Patching von Talos und die Versions-Upgrades von Kubernetes. Diese Operationen werden in Abstimmung mit Ihnen geplant, um ihre Auswirkungen auf Ihre Operationen zu begrenzen.
  - **Major** (Kubernetes, Talos OS): dreimal pro Jahr geplant, als Rolling Upgrade;
  - **Minor und Sicherheits-Patches**: automatisch innerhalb von 30 bis 60 Tagen angewendet.
- **Ausschreibung:** die Version N-3 wird 90 Tage nach der Veröffentlichung der Version N als veraltet markiert.

## Verfügbarkeit des Dienstes

Das Verfügbarkeitsziel eines Produktionsclusters (Kubernetes-API) beträgt 99,95 %, gemessen über einen Monat.

## Verantwortlichkeiten

Die Aufteilung der Verantwortlichkeiten ist in der [Verantwortungsmatrix (RACI) Managed Kubernetes](../contractual/kubernetes/raci.md) detailliert beschrieben. Für das Core-Angebot:

- **Cloud Temple** ist für die Basis verantwortlich: Infrastruktur, Talos OS, Kubernetes Control Plane und etcd-Backup, Cilium und MetalLB, sowie deren Updates. Eine Änderung der Konfiguration von Cilium oder MetalLB erfolgt über einen Antrag bei Cloud Temple. Der Support der Stufen 1, 2 und 3 ist für diesen Bereich enthalten; die Reaktionszeiten hängen von der Schwere des Vorfalls ab (P1 bis P4).
- **Der Kunde** ist vollständig autonom und verantwortlich für das, was er auf der Basis bereitstellt: Anwendungen, Operatoren, Ingress, Überwachungstools, Backup- und Sicherheitstools. Er übernimmt auch den Lebenszyklus von Rook-Ceph und TopoLVM nach deren Installation, einschließlich der Wiederherstellung eines Ceph-OSD nach dem Austausch einer Festplatte durch Cloud Temple.

## Reversibilität

Die Cluster basieren auf Open-Source-Standards und Kubernetes-Standardformaten, was die Portierbarkeit Ihrer Anwendungen garantiert.

| Operation                 | Deliverable                   | Frist       | Kosten       |
|---------------------------|----------------------------|-------------|------------|
| Export der Anwendungen   | Kubernetes-YAML-Manifeste | 15 Tage    | Kostenlos |
| Migrationsunterstützung | Technischer Support          | Auf Anfrage | Auf Angebot  |

## Preisgestaltung

Der verwaltete Service wird monatlich pro Cluster abgerechnet; die zugrunde liegende IaaS-Infrastruktur (Compute, Speicherung, Netzwerk) wird ergänzend nach Dimensionierung abgerechnet. Die Preise sind auf der Produktseite der Cloud Temple Website veröffentlicht:
[Managed Kubernetes — Preise](https://www.cloud-temple.com/produits/managed-kubernetes/).
