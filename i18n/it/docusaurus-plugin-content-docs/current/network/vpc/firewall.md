---
title: Firewall
---
import vpcFirewallMap from '@site/docs/network/vpc/images/vpc_firewall_map.png'

## Presentazione

Il firewall del VPC filtra i flussi che attraversano il router del VPC: tra le sue reti private, e tra il VPC e Internet. Una volta attivato, rifiuta qualsiasi flusso che nessuna policy autorizza. Si configura per VPC, nella Console Cloud Temple o tramite l'API.

## Principio di funzionamento

* **Tutto è rifiutato, tranne ciò che una policy autorizza.** Una policy autorizza l'apertura di connessioni dalle sue sorgenti verso le sue destinazioni, per i suoi servizi. Le risposte a una connessione autorizzata passano senza regole aggiuntive.
* **Il firewall filtra il traffico instradato.** Il traffico tra due macchine di una stessa rete privata non passa dal router: non viene mai filtrato. Per separare due macchine, collocatele su reti private distinte.
* **I servizi del router restano raggiungibili.** DHCP, DNS, NTP e il ping del gateway rispondono alle macchine qualunque sia lo stato del firewall.

## Oggetti del firewall

| Oggetto       | Ambito | Ruolo |
|---------------|--------|------|
| **Servizio**  | Tenant | Un protocollo e, per TCP e UDP, delle porte. Un servizio si riutilizza in tutti i VPC del tenant. |
| **Gruppo**    | VPC    | Un insieme di indirizzi IP statici del VPC, che possono appartenere a più reti private. |
| **Policy**    | VPC    | Un'autorizzazione: da gruppi sorgente verso gruppi destinazione, per uno o più servizi. |

### Servizi

* Il protocollo è una parola chiave IANA in minuscolo (`tcp`, `udp`, `icmp`, `gre`, `esp`…) oppure `tcp_udp`, che copre TCP e UDP. La parola chiave non corrisponde sempre al nome comune: OSPF si scrive `ospfigp`. La Console propone l'elenco dei protocolli accettati.
* Le porte si indicano solo per `tcp`, `udp` e `tcp_udp`: una porta (`443`), un intervallo (`8000-8100`) o un elenco di entrambi (`443,8000-8100`), di 16 elementi al massimo, senza sovrapposizioni. Senza porta, il servizio copre tutte le porte del protocollo.
* Un servizio si modifica in qualsiasi momento: la modifica si applica a tutti i VPC le cui policy lo utilizzano. Un servizio utilizzato da una policy non può essere eliminato.

I servizi si gestiscono nella scheda **Firewall** dell'elenco dei VPC, poiché sono comuni a tutti i VPC del tenant. Anche la procedura guidata di creazione di una policy consente di crearne uno.

### Gruppi

* Un membro di un gruppo è un indirizzo IP statico di una rete privata del VPC: una macchina ne fa parte tramite l'indirizzo IP riservato per la sua interfaccia di rete.
* Un gruppo utilizzato da una policy non può essere eliminato. Rimuovere un membro è sempre possibile: può soltanto ridurre i flussi autorizzati.

Ogni VPC dispone di due gruppi forniti dalla piattaforma, che non si modificano e non si eliminano:

| Gruppo | Designa |
|---|---|
| **Internet** | Tutto ciò che si trova all'esterno del VPC. |
| **Entire VPC** | Tutti gli indirizzi IP statici del VPC, compresi quelli creati dopo la policy. |

### Policy

Una policy autorizza ciascuno dei suoi servizi, da ciascuna delle sue sorgenti verso ciascuna delle sue destinazioni. Può essere disattivata senza essere eliminata: in tal caso non autorizza più nulla e conserva la sua configurazione.

Regole di composizione:

* **Internet** e **Entire VPC** occupano da soli il loro lato della policy.
* **Entire VPC** si associa solo a **Internet** o a sé stesso:
  * **Entire VPC** verso **Internet**: uscita verso Internet di tutte le macchine del VPC;
  * **Internet** verso **Entire VPC**: ingresso verso tutte le macchine del VPC che hanno un IP pubblico;
  * **Entire VPC** verso **Entire VPC**: flussi tra tutte le reti private del VPC.
* Uno stesso gruppo non può essere contemporaneamente sorgente e destinazione, tranne **Entire VPC**.
* Una sorgente e una destinazione non possono avere membri su una stessa rete privata: questo traffico non passa dal router, la regola non si applicherebbe mai. Questo controllo si applica anche all'aggiunta di un membro a un gruppo già utilizzato da una policy.

## Flussi con Internet

* **In entrata**: una policy la cui sorgente è **Internet** raggiunge solo i membri di destinazione che hanno un IP pubblico (IP flottante). Gli altri non sono raggiungibili da Internet: la Console lo segnala alla creazione della policy, e i gruppi interessati riportano la dicitura **Open to the internet**.
* **In uscita**: una volta attivato il firewall, anche l'uscita verso Internet richiede una policy, la cui destinazione è **Internet**. Per esempio, **Entire VPC** verso **Internet** per `https` permette a tutte le macchine di scaricare i loro aggiornamenti.

L'indirizzo IP visto da un servizio remoto è descritto nelle [domande frequenti](./faq.md#come-accedono-a-internet-le-mie-macchine).

## Attivazione

Il firewall si attiva e si disattiva per VPC. Le policy possono essere preparate prima dell'attivazione: finché il firewall è disattivato, non filtrano nulla, e la vista **Map** della Console mostra i flussi che saranno autorizzati una volta attivato il firewall.

<img src={vpcFirewallMap} />

Prima di confermare l'attivazione, la Console indica le macchine che resterebbero isolate nella loro rete privata, gli IP pubblici che diventerebbero irraggiungibili da Internet e le policy senza effetto.

:::warning[Preparare le policy prima dell'attivazione]
Attivato senza policy, il firewall rifiuta tutti i flussi instradati, compresa l'uscita verso Internet. Create prima le policy necessarie alle vostre applicazioni.
:::

L'attivazione e la disattivazione si applicano a tutte le istanze del VPC:

* durante l'attivazione, il VPC filtra già come se fosse attivato;
* durante la disattivazione, il filtraggio può ancora applicarsi;
* se l'operazione non va a buon fine su tutte le istanze, il VPC resta in questo stato intermedio: rilanciate l'operazione per completarla, oppure l'operazione inversa per rinunciarvi.

## Stati

### Stato di una policy

| Stato | Significato |
|---|---|
| **Enabled** | La policy si applica. |
| **Paused** | La policy è attivata, ma il firewall del VPC è disattivato: si applicherà alla sua attivazione. |
| **Disabled** | La policy non autorizza nulla. |
| **Ineffective** | Mostrato accanto allo stato: la policy non produce alcuna regola, per esempio perché uno dei suoi gruppi è vuoto. Il motivo si visualizza al passaggio del mouse. |

### Stato di una macchina

Quando il firewall è attivato, una colonna **Firewall** indica se ogni indirizzo IP statico è **Allowed** o **Blocked**: nelle schede di rete delle macchine virtuali e nell'elenco degli indirizzi IP di una rete privata. Una macchina bloccata è isolata nella sua rete privata. Il dettaglio dello stato fornisce la causa di un blocco e i flussi possibili con Internet e con le altre reti private, e propone un'azione per porvi rimedio, come l'aggiunta a un gruppo.

L'API fornisce questo stato per ogni indirizzo IP statico, con la prima causa di un rifiuto:

| Causa | Significato |
|---|---|
| `not_a_group_member` | L'indirizzo non appartiene ad alcun gruppo. Poiché ogni indirizzo è membro di **Entire VPC**, questa causa segnala un'anomalia: contattate il supporto. |
| `groups_have_no_policy` | Nessuna policy utilizza i gruppi di questo indirizzo. |
| `policies_disabled` | Tutte le policy che utilizzano i suoi gruppi sono disattivate. |
| `floating_ip_missing` | L'indirizzo è la destinazione di una policy la cui sorgente è **Internet**, ma non ha un IP pubblico. |
| `policies_have_no_effect` | Le policy che utilizzano i suoi gruppi non producono alcuna regola, per esempio perché il gruppo dall'altro lato è vuoto. |

Questo stato descrive ciò che prevede la configurazione, non il traffico effettivamente osservato.

## Da sapere

* **Le connessioni stabilite sopravvivono alla revoca.** Eliminare o disattivare una policy rifiuta le nuove connessioni, ma una connessione già aperta continua finché trasporta traffico.
* **Modifiche concorrenti tramite l'API.** La modifica di una policy non è protetta contro le scritture concorrenti: prevale l'ultima. Rileggete la policy subito prima di modificarla.

## Configurare il firewall tramite l'API

Le operazioni del firewall sono descritte nel [portale API](../../console/api.md#accesso-al-portale-api) della Console. Richiedono i diritti `vpc_firewall_read` per la lettura e `vpc_firewall_write` per le modifiche, attivazione compresa. I percorsi seguenti fanno parte del modulo `vpc`: `https://shiva.cloud-temple.com/api/vpc/v1/firewall/services`, per esempio.

| Risorsa | Percorso |
|---|---|
| Servizi del tenant | `/v1/firewall/services` |
| Protocolli accettati | `/v1/firewall/protocols` |
| Gruppi e membri | `/v1/vpc/{vpcId}/firewall/groups` |
| Policy | `/v1/vpc/{vpcId}/firewall/policies` |
| Attivazione | `/v1/vpc/{vpcId}/firewall/secure_mode` |
| Stato degli indirizzi IP | `/v1/vpc/{vpcId}/firewall/static_ips` |

Nell'API, i gruppi forniti dalla piattaforma si chiamano `INTERNET` e `VPC`. Le modifiche sono asincrone: restituiscono un'[attività](../../console/api.md#le-attività), il cui stato finale indica il risultato o la causa di un rifiuto.

## Responsabilità

La definizione delle policy è di competenza del cliente. La ripartizione delle responsabilità è dettagliata nella [matrice delle responsabilità (RACI) VPC](../../contractual/network/raci_vpc.md).
