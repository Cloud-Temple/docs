---
title: Übersicht von Managed Kubernetes
---

import archiOverview from '@site/docs/managed_kubernetes/images/archi_overview.png'

# Übersicht von Managed Kubernetes

**Managed Kubernetes** von Cloud Temple ist eine Container-Orchestrierungslösung, die auf Open-Source-Standards (CNCF) basiert. Sie ist so konzipiert, dass sie ein hohes Maß an Sicherheit, Resilienz und Automatisierung bietet, und ist auf SecNumCloud-zertifizierten Diensten verfügbar. Jeder Cluster wird in einer vollständig dem Kunden dedizierten IaaS-Umgebung von Cloud-Temple bereitgestellt.

Um den Anforderungen Ihrer Teams bestmöglich gerecht zu werden, bieten wir zwei Varianten dieses Produkts an: **Managed Core Kubernetes** (eine minimalistische Basis) und **Managed Kubernetes** (eine vollständige Plattform „sofort einsatzbereit").

---

## Zwei Ansätze für Ihre Cluster

### 1. Managed Core Kubernetes (Die minimalistische Basis)
Dieses Angebot ist für Teams konzipiert, die über eine **ausgeprägte Beherrschung von Kubernetes** und Cloud-Native-Tools verfügen und ihre eigene Plattform auf einer minimalistischen und robusten Grundlage aufbauen möchten. Es richtet sich an Open-Source-Enthusiasten, die eine schlanke, portable Lösung ohne Hersteller-Overlay auf einem minimalistischen und unveränderlichen Betriebssystem suchen, das für Automatisierung und Sicherheit konzipiert ist.

- **Von Cloud Temple verwaltet**: Talos OS, Kubernetes Control Plane und etcd-Backup, Cilium (CNI), MetalLB (Load Balancer).
- **Bei Lieferung installiert, anschließend von Ihren Teams betrieben**: Rook-Ceph (verteiltes Storage, optional) und TopoLVM (lokales Storage).
- **Philosophie**: Auf der Grundlage dieser leistungsstarken und standardisierten Basis sind Sie frei, Ihre eigenen Tools für Continuous Deployment, Observability, Backup oder Sicherheit zu integrieren.
- **Mehr erfahren**: [Concepts Managed Core Kubernetes](../managed_core_kubernetes/concepts.md).

### 2. Managed Kubernetes (Die vollständige Plattform)
Dieses schlüsselfertige Angebot ist für Teams konzipiert, die eine **native, sofort einsatzbereite und All-in-One-Lösung** wünschen, die die besten Open-Source-Standards integriert, um alle Anforderungen des Anwendungslifecycles abzudecken, ohne die Komponenten selbst zusammenstellen und warten zu müssen.

Zusätzlich zur Basis (Talos, Cilium, MetalLB), bei der das verteilte Storage Rook-Ceph hier obligatorisch und von Cloud Temple verwaltet ist, integriert sie nativ:
- **Netzwerk und Sicherheit**: Hubble, Ingress Nginx, Cert-Manager, Plattformschutz durch natives Admission Control, Isolation und Quotas pro Tenant mit Capsule.
- **Continuous Deployment (GitOps)**: Container-Registry Harbor; ArgoCD und KEDA, standardmäßig deaktiviert und auf Anfrage aktivierbar.
- **Observability**: Vollständiger Stack (Prometheus, Grafana, Loki, Pyroscope).
- **Kostenmanagement (FinOps)**: OpenCost.
- **Backup und Reversibilität**: Veeam Kasten.
- **Identität**: SSO-Authentifizierung mit externem OIDC Identity Provider (Microsoft Entra, FranceConnect, Okta, AWS IAM, Google, Salesforce, ...).

---

## Gemeinsame Kernvorteile

Unabhängig vom gewählten Angebot teilen unsere Kubernetes-Cluster diese grundlegenden Vorteile:

- **Souveränität und Reversibilität**: Die Lösung basiert auf Open-Source-Standards, um jede technologische Abhängigkeit (*Vendor Lock-in*) zu vermeiden und die vollständige Portabilität Ihrer Anwendungen zu gewährleisten. (Mit Veeam Kasten in der Vollversion enthalten, um Cloud-Migrationen zu erleichtern).
- **Sicherheit „Zero-Trust" by design**: Die Architektur basiert auf **Talos OS**, einem unveränderlichen und ephemeren Linux-Betriebssystem, das speziell für Kubernetes entwickelt wurde. Es verfügt über keinen direkten Zugriff (weder Shell noch SSH), was die Angriffsfläche drastisch reduziert.
- **Kostenkontrolle**: Das Geschäftsmodell ist transparent: Der Managed Service wird pro Cluster abgerechnet, ergänzend zu den zugrunde liegenden IaaS-Ressourcen, ohne zusätzliche Lizenzkosten für den Orchestrierer.

---

## Bereitstellungsarchitekturen

Beide Angebote basieren auf derselben Produktionsarchitektur, die auf drei Verfügbarkeitszonen verteilt ist.

### Produktionsarchitektur (Multi-AZ)

Für die Produktion und kritische Anwendungen konzipiert, verteilt diese Architektur die Ressourcen auf drei Verfügbarkeitszonen (AZ), um eine hohe Verfügbarkeit und maximale Resilienz zu gewährleisten.

- **Anwendungsfälle**: Produktionsanwendungen, kritische Dienste, Plattformen, die ein SLA erfordern.
- **Schlüsselpunkte**:
  - **Hohe Verfügbarkeit**: 3 Control-Plane-Knoten auf 3 AZ verteilt.
  - **Dediziertes Storage**: 3 dedizierte Storage-Knoten, verteilt für Performance und Resilienz.
  - **Verteilte Worker**: Mindestens 3 Worker-Knoten, einer pro AZ.
  - **Bare-Metal-Knoten (optional)**: Mögliche Integration von Worker-Knoten vom Typ **„Bare Metal"** für spezifische Performance-Anforderungen, insbesondere die **GPU-Unterstützung**.
  - **SLA von 99,95 %**, monatlich gemessen.

<img src={archiOverview} alt="Architecture Multi-AZ" />

---

<div class="card-grid">
  <div class="card">
    <h3>Konzepte</h3>
    <p>Entdecken Sie die Grundlagen und wesentlichen Prinzipien, um unsere Infrastruktur zu verstehen und zu beherrschen.</p>
    <a href="./managed_kubernetes/concepts" class="card-link">Konzepte erkunden &rarr;</a>
  </div>
  <div class="card">
    <h3>Quickstart-Guide</h3>
    <p>Starten Sie schnell mit unseren Ressourcen, indem Sie klare und einfache Anweisungen befolgen.</p>
    <a href="./managed_kubernetes/quickstart" class="card-link">Quickstart-Guide öffnen &rarr;</a>
  </div>
  <div class="card">
    <h3>Tutorials</h3>
    <p>Lernen Sie Schritt für Schritt, unsere Dienste zu konfigurieren und zu nutzen, mit detaillierten Anleitungen.</p>
    <a href="./managed_kubernetes/tutorials" class="card-link">Tutorials entdecken &rarr;</a>
  </div>
  <div class="card">
    <h3>Häufige Fragen</h3>
    <p>Finden Sie Antworten auf die häufigsten Fragen zu diesem Produkt.</p>
    <a href="./managed_kubernetes/faq" class="card-link">FAQ konsultieren &rarr;</a>
  </div>
</div>
