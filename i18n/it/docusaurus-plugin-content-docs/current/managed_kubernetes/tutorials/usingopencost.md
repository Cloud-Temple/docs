---
title: Monitorare i costi con OpenCost
---
import opencostui from '@site/docs/managed_kubernetes/tutorials/images/opencost.png'
import opencostgrafana from '@site/docs/managed_kubernetes/tutorials/images/opencostgrafana.png'
import opencostmcp from '@site/docs/managed_kubernetes/tutorials/images/opencostmcp.png'
import opencostmcp2 from '@site/docs/managed_kubernetes/tutorials/images/opencostmcp2.png'
import opencostmcp3 from '@site/docs/managed_kubernetes/tutorials/images/opencostmcp3.png'

## Obiettivi

Questo tutorial vi presenta **OpenCost**, lo strumento di monitoraggio e ottimizzazione dei costi integrato nel vostro cluster **Managed Kubernetes**. Al termine di questa guida, sarete in grado di:

- **Accedere** all'interfaccia di OpenCost.
- **Comprendere** la struttura dell'interfaccia e le viste disponibili.
- **Analizzare** la ripartizione dei costi delle vostre applicazioni e della vostra infrastruttura.

## Cos'è OpenCost?

OpenCost è una soluzione open-source, standard della CNCF (Cloud Native Computing Foundation), che fornisce una visibilità in tempo reale sui costi dei vostri ambienti Kubernetes. Vi aiuta a comprendere precisamente cosa consuma risorse nel vostro cluster e come ciò si traduce in termini di costi.

Nel prodotto Managed Kubernetes, OpenCost è preinstallato e configurato per fornirvi una visione chiara delle vostre spese. È direttamente parametrizzato con i costi reali dell'infrastruttura Cloud Temple.

## Accedere all'interfaccia OpenCost

L'interfaccia di OpenCost è esposta su un URL sicuro, specifico per il vostro cluster. Per accedervi, utilizzate l'URL seguente sostituendo `identifiant` con quello del vostro cluster (par exemple, `ctodev`) :

`https://opencost.external-secured.identifiant.mk.ms-cloud-temple.com`

:::info

L'accesso a questo URL è limitato agli indirizzi IP che avete dichiarato al supporto Cloud Temple. Se non riuscite ad accedervi, contattate il supporto per verificare le regole del firewall.

:::


<img src={opencostui} alt="OpenCost UI"/>

## Esplorare la ripartizione dei costi (Allocations)

La vista principale e più dettagliata di OpenCost è la dashboard **Allocations**. È qui che potete visualizzare il consumo delle vostre risorse in tempo reale.

Questa vista vi permette di scomporre i costi per concetti nativi Kubernetes. Il menu a discesa "Aggregate by" è lo strumento principale per la vostra analisi, vi permette di raggruppare i costi per:

- **Namespace**: Per avere una vista per ambiente o per team.
- **Deployment**, **StatefulSet**, etc.: Per analizzare il costo di un'applicazione specifica.
- **Controller**: Per una vista più tecnica.

### Aggregazione per Labels

Per un'analisi finanziaria ancora più dettagliata, OpenCost può aggregare i costi basandosi sui **labels Kubernetes**. Non c'è un'opzione "Label" diretta nel menu, ma OpenCost ingerisce i vostri labels e vi permette di creare aggregazioni personalizzate. Per questo, una strategia di labeling coerente è essenziale. Ad esempio, utilizzando dei labels come `team: backend` o `product: api-gateway`, potrete analizzare i costi che corrispondono precisamente alla vostra organizzazione.
Per questo tipo di analisi, dovete passare attraverso l'integrazione IA di opencost.

## Dashboard Grafana

Una dashboard Grafana è inoltre disponibile per visualizzare i dati di OpenCost. Questa dashboard offre una vista alternativa e complementare all'interfaccia di OpenCost, e conserva lo storico completo delle metriche di costo, permettendovi di analizzare le tendenze a lungo termine.

<img src={opencostgrafana} alt="OpenCost Grafana Dashboard"/>

## Utilizzo Avanzato: Integrazione con un'IA (Server MCP)

Per gli utenti avanzati, OpenCost può essere interrogato direttamente dall'assistente conversazionale Cline (ou autre) grazie al sistema di **MCP (Model Context Protocol) servers**. Questo vi permette di scriptare delle richieste e ottenere dati di costo direttamente nelle vostre conversazioni.

### 1. Configurazione del MCP OpenCost in Cline

Per collegare Cline alla vostra istanza OpenCost, dovete aggiungere la configurazione seguente al vostro file `cline_mcp_settings.json`. Questo file si trova generalmente nella directory di configurazione di Cline.

Consigliamo di creare un server MCP "opencost-xxxxx" dove xxxxx è il nome del vostro cluster Kubernetes gestito.
L'url del server MCP è di tipo `https://opencost-mcp.external-secured.identifiant.mk.ms-cloud-temple.com`
Ad esempio, per il cluster "bestie":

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

Per generare il valore `<TOKEN>` a partire dalle vostre credenziali, utilizzate uno dei seguenti comandi:

**Per Linux/macOS:**

```bash
echo -n 'finopsadm:VOTRE_MOT_DE_PASSE' | base64
```

**Per Windows (PowerShell):**

```powershell
$credentials = [System.Text.Encoding]::UTF8.GetBytes("finopsadm:VOTRE_MOT_DE_PASSE")
[System.Convert]::ToBase64String($credentials)
```

Una volta salvato questo file, Cline caricherà automaticamente il MCP `opencost-xxxxx` all'avvio.

### 2. Interrogare OpenCost con il MCP

:::info[Prérequis]

Per interagire con il MCP in linguaggio naturale, l'IA sottostante deve avere accesso a modelli di linguaggio (LLMs), sia localmente (LMStudio, etc), sia tramite una connessione a servizi pubblici come GPT-5 o Gemini, sia utilizzando il nostro prodotto **[LLM-as-a-Service](/llmaas)** sovrano.

:::


Dopo la configurazione, potete utilizzare gli strumenti LLM per effettuare richieste in linguaggio naturale su questo server MCP.

#### Esempio

"utilise le MCP "opencost-bestie", et dis moi quel pourcentage des coûts du cluster ne sont pas alloués à des ressources"
Ottenerete questo:
<img src={opencostmcp} alt="réponse IA opencost"/>

#### Esempio 2

"utilise le MCP "opencost-bestie",  et liste moi les coûts associés aux volumes persistants sur la journée d'hier"

<img src={opencostmcp2} alt="réponse IA opencost 2"/>

#### Esempio 3

"utilise le MCP opencost-bestie, et dis moi quel pourcentage des coûts du cluster alloués à l'application avec le label "nginx" . (filtre de la forme filter: "label:app:frontend" )"

<img src={opencostmcp3} alt="réponse IA opencost 3"/>

## Conclusione

OpenCost vi fornisce strumenti potenti per un'analisi dettagliata e in tempo reale dei costi del vostro cluster Kubernetes. Utilizzando principalmente la vista **Allocations** e combinandola con una buona strategia di labeling, potete ottenere una visione chiara delle vostre spese, allineata sia ai vostri deployment tecnici sia alla vostra organizzazione interna. L'utilizzo dei LLM e del server MCP opencost permette di andare oltre nell'exploitation dei dati.
