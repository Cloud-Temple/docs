---
title: Einführung
---
Willkommen beim Getting-Starte-Guide für **Managed Kubernetes** von Cloud Temple.

Das Ziel dieses Abschnitts ist es, Sie zu den Ressourcen zu führen, die Sie benötigen, um Ihr Cluster zu verwalten.

---

## Vor dem Start

Um mit Ihrem Cluster zu interagieren, sind mehrere Elemente unerlässlich:

1. **Die Datei `kubeconfig`**: Diese Datei wird Ihnen von den Teams von Cloud Temple bei der Übergabe des Dienstes bereitgestellt und enthält alle Informationen für eine sichere Verbindung.
2. **Das Tool `kubectl`**: Dies ist die Standard-Befehlszeilenschnittstelle zur Steuerung eines Kubernetes-Clusters.
3. **Das Tool `kubelogin`** (falls OIDC verwendet wird): Wenn Ihr Cluster so konfiguriert ist, dass er sich über einen OIDC-Identitätsanbieter (wie Entra ID/Azure AD) authentifiziert, müssen Sie das Tool `kubelogin` installieren, um den Authentifizierungsablauf zu verwalten. Folgen Sie dem [Installationsguide für kubelogin](https://github.com/int128/kubelogin).

:::tip[Empfohlene grafische Tools]

Für eine visuellere Erfahrung und eine vereinfachte Verwaltung Ihrer Ressourcen empfehlen wir **Lens**. Dieses Tool ermöglicht es, Ihr Cluster zu erkunden, Ihre Anwendungen zu verwalten und deren Status grafisch darzustellen. Einige Tutorials verwenden es, um die Operationen zu veranschaulichen. Sie können es unter [https://k8slens.dev/](https://k8slens.dev/) herunterladen.

:::

---

## Zugriff auf Ihr Cluster

Ihr Cluster wird durch einen kurzen Code identifiziert. Dieser Code dient zum Aufbau der URLs der verschiedenen Schnittstellen. In den Tutorials verwenden wir **"ctodev"**.

Die Kubernetes-API, die in der Datei `kubeconfig` verwendet wird, ist unter folgender Adresse erreichbar:

- **Managed Kubernetes**: `<identifiant>.mk.ms-cloud-temple.com:6443`, in unserem Beispiel also `https://ctodev.mk.ms-cloud-temple.com:6443`;
- **Managed Core Kubernetes**: `<identifiant>.mck.ms-cloud-temple.com:6443`.

Bei Managed Kubernetes werden die Schnittstellen der verwalteten Dienste unter folgenden URLs veröffentlicht:

- k10.external-secured.**identifiant**.mk.ms-cloud-temple.com
- grafana.external-secured.**identifiant**.mk.ms-cloud-temple.com
- harbor.external-secured.**identifiant**.mk.ms-cloud-temple.com
- opencost.external-secured.**identifiant**.mk.ms-cloud-temple.com
- opencost-mcp.external-secured.**identifiant**.mk.ms-cloud-temple.com

:::info[Gesicherte URLs]

Die oben genannten URLs sind nur von bekannten öffentlichen IPs aus erreichbar, die in der Firewall der Lösung konfiguriert sind. Um eine öffentliche IP hinzuzufügen, stellen Sie eine Support-Anfrage.

:::

:::info[Internete URLs]

Die folgenden URLs sind nicht im Internet ausgesetzt. Sie sind nur aus dem internen Netzwerk des Clusters erreichbar:

- ceph.internal.**identifiant**.mk.ms-cloud-temple.com
- argocd.internal.**identifiant**.mk.ms-cloud-temple.com
- hubble.internal.**identifiant**.mk.ms-cloud-temple.com

:::

---

## Ihre Berechtigungen

### Managed Kubernetes

Sie verfügen über einen **Administratorzugriff** auf das Cluster. Alle Ihre Aktionen werden **protokolliert**, um die Nachverfolgbarkeit und Konformität sicherzustellen.

Die von Cloud Temple verwalteten Komponenten bleiben durch eine native Zulassungsprüfung (`ValidatingAdmissionPolicy`) geschützt, die direkt vom Kubernetes-API-Server ausgewertet wird:

- die Namespaces der Plattform und des Systems, einschließlich `kube-system`, können durch Ihre Identitäten nicht geändert werden;
- die Prioritätsklassen `system-cluster-critical` und `system-node-critical` sind den Plattformkomponenten vorbehalten;
- Sie sind frei, die Zulassungs-Webhooks Ihrer eigenen Operatoren zu verwalten, mit Ausnahme derer, die einen Dienst eines Plattform- oder System-Namespace aufrufen.

Wenn eine legitime Aktion blockiert wird, kann Cloud Temple auf Ihre Anfrage hin eine benannte Ausnahme für eine bestimmte Ressource in einem geschützten Namespace gewähren.

Ihnen anvertraute Service-Account ist auch **Eigentümer eines ersten *Tenant* Capsule**. Die Namespaces, die Sie erstellen, werden diesem zugeordnet, und Capsule wendet dort die Ressourcenquoten an. Sie können Capsule verwenden, um die Rechte Ihrer Teams oder Dienstleister einzuschränken, beispielsweise mit den Rollen `view` oder `edit` auf bestimmten Namespaces. Externe Konten (OIDC) sind Mitglieder dieses Tenants. Siehe das Tutorial [Berechtigungen mit Capsule verwalten](./tutorials/usingcapsule.md).

Sie können die CRDs Ihrer eigenen Operatoren und Anwendungen installieren, beispielsweise mit dem Helm-Chart eines Operators. Je nach Ihrem Managed-Service-Vertrag kann Cloud Temple diese auch übernehmen.

Die von Cloud Temple verwalteten Tools unterliegen den folgenden Nutzungsgrenzen:

| Tool oder Namespace | Was Sie tun können |
| --- | --- |
| Capsule | Rechte und Isolation Ihrer Teams verwalten, Gruppen und neue Tenants erstellen. |
| ArgoCD | Für Ihre Anwendungsbereitstellungen verwenden, sobald installiert. |
| cert-manager | `ClusterIssuer` hinzufügen und Ihre Zertifikate verwalten, ohne das Tool selbst zu ändern. |
| Harbor | Ihre Images speichern oder als Cache verwenden. |
| Kasten | Labels zu Ihren Objekten hinzufügen, um Ihre Anwendungssicherungen zu verwalten, ohne die Kasten-Konfiguration zu ändern. |
| Kyverno | Keine direkte Politik-Hinzufügung: Jede Anfrage richtet sich an Cloud Temple. |
| Überwachung | Überwachung und alle Cluster-Protokolle nur lesend einsehen. |
| OpenCost | Kosten einsehen, ohne Änderungsrechte. |
| Rook-Ceph | Kein Zugriff auf den Storage-Backend. |
| System-Namespaces (`owner=cloud-temple`) | Nur lesend; jede Änderung (z. B. von CoreDNS) erfolgt über eine Anfrage an Cloud Temple. |

### Managed Core Kubernetes

Sie verfügen über einen vollständigen Administratorzugriff (`cluster-admin`) auf all Ihre Umgebungen. Keine Politik wird von Cloud Temple auferlegt: Sie sind vollständig frei, aber verantwortlich für Konfigurationsfehler, die die Stabilität des Clusters beeinträchtigen könnten, beispielsweise ein fehlerhafter Webhook, der die API blockiert.

---

<div class="row">
  <div class="col col--4">
    <div className="card">
      <div className="card__header">
        <h3>Tutorial: Ihre erste Anwendung bereitstellen</h3>
      </div>
      <div className="card__body">
        <p>Folgen Sie einem detaillierten Guide, um sich zu verbinden, eine "Hello World"-Anwendung bereitzustellen und sie im Internet bereitzustellen.</p>
      </div>
      <div className="card__footer">
        <a href="./tutorials/firstdeploy" className="button button--primary button--block">Tutorial starten →</a>
      </div>
    </div>
  </div>
  <div class="col col--4">
    <div className="card">
      <div className="card__header">
        <h3>Tutorial: Das Netzwerk verstehen</h3>
      </div>
      <div className="card__body">
        <p>Entdecken Sie das Adressierungsplan, die Ingress-Controller und wie Sie Ihre Dienste sicher bereitstellen.</p>
      </div>
      <div className="card__footer">
        <a href="./tutorials/networking" className="button button--primary button--block">Netzwerk-Tutorial ansehen →</a>
      </div>
    </div>
  </div>
  <div class="col col--4">
    <div className="card">
      <div className="card__header">
        <h3>Tutorial: Berechtigungen mit Capsule verwalten</h3>
      </div>
      <div className="card__body">
        <p>Lernen Sie, wie Sie Capsule verwenden, um Tenants zu erstellen und Berechtigungen an Ihre Teams zu delegieren.</p>
      </div>
      <div className="card__footer">
        <a href="./tutorials/usingcapsule" className="button button--primary button--block">Capsule entdecken →</a>
      </div>
    </div>
  </div>
</div>
