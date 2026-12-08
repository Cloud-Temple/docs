---
title: Kosten mit OpenCost verfolgen
---
import opencostui from '@site/docs/managed_kubernetes/tutorials/images/opencost.png'
import opencostgrafana from '@site/docs/managed_kubernetes/tutorials/images/opencostgrafana.png'
import opencostmcp from '@site/docs/managed_kubernetes/tutorials/images/opencostmcp.png'
import opencostmcp2 from '@site/docs/managed_kubernetes/tutorials/images/opencostmcp2.png'
import opencostmcp3 from '@site/docs/managed_kubernetes/tutorials/images/opencostmcp3.png'

## Ziele

Dieses Tutorial stellt Ihnen **OpenCost** vor, das integrierte Tool zur Überwachung und Optimierung der Kosten in Ihrem **Managed Kubernetes**-Cluster. Am Ende dieses Guides sind Sie in der Lage:

- **Zugriff** auf die OpenCost-Oberfläche zu erhalten.
- Die **Struktur** der Oberfläche und die verfügbaren Ansichten zu **verstehen**.
- Die **Verteilung** der Kosten Ihrer Anwendungen und Ihrer Infrastruktur zu **analysieren**.

## Was ist OpenCost?

OpenCost ist eine Open-Source-Lösung und Standard der CNCF (Cloud Native Computing Foundation), die eine Echtzeit-Einblick in die Kosten Ihrer Kubernetes-Umgebungen bietet. Es hilft Ihnen, genau zu verstehen, welche Ressourcen in Ihrem Cluster verbraucht werden und wie sich dies in Kosten niederschlägt.

Im Produkt Managed Kubernetes ist OpenCost vorinstalliert und konfiguriert, um Ihnen einen klaren Überblick über Ihre Ausgaben zu geben. Es ist direkt mit den tatsächlichen Kosten der Cloud Temple-Infrastruktur parametrisiert.

## Zugriff auf die OpenCost-Oberfläche

Die OpenCost-Oberfläche wird über eine sichere URL bereitgestellt, die Ihrem Cluster zugeordnet ist. Für den Zugriff verwenden Sie die folgende URL und ersetzen `identifiant` durch die Bezeichnung Ihres Clusters (z. B. `ctodev`):

`https://opencost.external-secured.identifiant.mk.ms-cloud-temple.com`

:::info

Der Zugriff auf diese URL ist auf die IP-Adressen beschränkt, die Sie beim Cloud Temple-Support angemeldet haben. Wenn Sie keinen Zugriff erhalten können, wenden Sie sich bitte an den Support, um die Firewall-Regeln zu überprüfen.

:::


<img src={opencostui} alt="OpenCost UI"/>

## Kostenverteilung erkunden (Allocations)

Die Hauptansicht und die detaillierteste Ansicht von OpenCost ist das Dashboard **Allocations**. Hier können Sie den Verbrauch Ihrer Ressourcen in Echtzeit visualisieren.

Diese Ansicht ermöglicht es Ihnen, die Kosten nach nativen Kubernetes-Konzepten aufzuteilen. Das Dropdown-Menü „Aggregate by" ist das Hauptwerkzeug für Ihre Analyse. Es ermöglicht Ihnen, die Kosten nach folgenden Kriterien zu gruppieren:

- **Namespace**: Für eine Ansicht nach Umgebung oder nach Team.
- **Deployment**, **StatefulSet** usw.: Zur Analyse der Kosten einer bestimmten Anwendung.
- **Controller**: Für eine technischere Ansicht.

### Aggregation nach Labels

Für eine noch genauere finanzielle Analyse kann OpenCost die Kosten basierend auf **Kubernetes-Labels** aggregieren. Es gibt keine direkte „Label"-Option im Menü, aber OpenCost verarbeitet Ihre Labels und ermöglicht es Ihnen, benutzerdefinierte Aggregationen zu erstellen. Dafür ist eine konsistente Labeling-Strategie unerlässlich. Zum Beispiel können Sie mit Labels wie `team: backend` oder `product: api-gateway` die Kosten analysieren, die genau Ihrer Organisation entsprechen.
Für diese Art der Analyse müssen Sie die KI-Integration von OpenCost nutzen.

## Grafana-Dashboard

Ein Grafana-Dashboard ist ebenfalls verfügbar, um die OpenCost-Daten zu visualisieren. Dieses Dashboard bietet eine alternative und ergänzende Ansicht zur OpenCost-Oberfläche und bewahrt den vollständigen Verlauf der Kostenmetriken, sodass Sie Trends langfristig analysieren können.

<img src={opencostgrafana} alt="OpenCost Grafana Dashboard"/>

## Erweiterte Nutzung: Integration mit einer KI (MCP-Server)

Für fortgeschrittene Benutzer kann OpenCost direkt über den konversationellen Assistenten Cline (oder andere) abgefragt werden, dank des Systems **MCP (Model Context Protocol) servers**. Dies ermöglicht es Ihnen, Abfragen zu skripten und Kostendaten direkt in Ihren Konversationen zu erhalten.

### 1. Konfiguration des OpenCost-MCP in Cline

Um Cline mit Ihrer OpenCost-Instanz zu verbinden, müssen Sie die folgende Konfiguration zu Ihrer Datei `cline_mcp_settings.json` hinzufügen. Diese Datei befindet sich in der Regel im Konfigurationsverzeichnis von Cline.

Wir empfehlen, einen MCP-Server „opencost-xxxxx" zu erstellen, wobei xxxxx der Name Ihres verwalteten Kubernetes-Clusters ist.
Die URL des MCP-Servers ist vom Typ `https://opencost-mcp.external-secured.identifiant.mk.ms-cloud-temple.com`
Zum Beispiel für den Cluster „bestie":

```json
{
  "mcpServers": {
    "opencost-bestie": {
      "disabled": false,
      "timeout": 60,
      "type": "streamableHttp",
      "url": "https://opencost-mcp.external-secured.bestie.mk.ms-cloud-temple.com",
      "headers": {
        "Authorization": "Basic <TOKEN>"
      }
    }
  }
}
```

Um den Wert `<TOKEN>` aus Ihren Anmeldedaten zu generieren, verwenden Sie einen der folgenden Befehle:

**Für Linux/macOS:**

```bash
echo -n 'finopsadm:VOTRE_MOT_DE_PASSE' | base64
```

**Für Windows (PowerShell):**

```powershell
$credentials = [System.Text.Encoding]::UTF8.GetBytes("finopsadm:VOTRE_MOT_DE_PASSE")
[System.Convert]::ToBase64String($credentials)
```

Sobald diese Datei gespeichert wurde, lädt Cline den MCP `opencost-xxxxx` beim Start automatisch.

### 2. OpenCost mit dem MCP abfragen

:::info[Voraussetzungen]

Um mit dem MCP in natürlicher Sprache zu interagieren, muss die zugrunde liegende KI Zugriff auf Sprachmodelle (LLMs) haben, entweder lokal (LMStudio usw.), über eine Verbindung zu öffentlichen Diensten wie GPT-5 oder Gemini, oder durch die Nutzung unseres Produkts **[LLM-as-a-Service](/llmaas)** souveräne.

:::


Nach der Konfiguration können Sie die LLM-Tools verwenden, um Abfragen in natürlicher Sprache an diesen MCP-Server zu senden.

#### Beispiel

„Verwende den MCP „opencost-bestie" und sag mir, welcher Prozentsatz der Clusterkosten nicht an Ressourcen zugewiesen ist"
Sie erhalten Folgendes:
<img src={opencostmcp} alt="réponse IA opencost"/>

#### Beispiel 2

„Verwende den MCP „opencost-bestie" und liste mir die Kosten auf, die mit persistenten Volumes am gestrigen Tag verbunden sind"

<img src={opencostmcp2} alt="réponse IA opencost 2"/>

#### Beispiel 3

„Verwende den MCP opencost-bestie und sag mir, welcher Prozentsatz der Clusterkosten an die Anwendung mit dem Label „nginx" zugewiesen ist. (Filter der Form filter: "label:app:frontend" )"

<img src={opencostmcp3} alt="réponse IA opencost 3"/>

## Fazit

OpenCost bietet Ihnen leistungsfähige Werkzeuge für eine detaillierte Echtzeit-Analyse der Kosten Ihres Kubernetes-Clusters. Durch die Nutzung der Ansicht **Allocations** in Kombination mit einer guten Labeling-Strategie können Sie einen klaren Überblick über Ihre Ausgaben erhalten, der sowohl Ihren technischen Deployments als auch Ihrer internen Organisation entspricht. Die Nutzung von LLMs und des OpenCost-MCP-Servers ermöglicht eine noch tiefere Auswertung der Daten.
