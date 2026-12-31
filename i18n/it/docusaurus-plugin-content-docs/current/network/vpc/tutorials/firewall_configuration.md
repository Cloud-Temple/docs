---
title: Filtrare i flussi con il firewall
---
import vpcFirewallNewService from '@site/docs/network/vpc/images/vpc_firewall_new_service.png'
import vpcFirewallNewGroup from '@site/docs/network/vpc/images/vpc_firewall_new_group.png'
import vpcFirewallNewPolicySources from '@site/docs/network/vpc/images/vpc_firewall_new_policy_sources.png'
import vpcFirewallNewPolicySummary from '@site/docs/network/vpc/images/vpc_firewall_new_policy_summary.png'
import vpcFirewallPolicies from '@site/docs/network/vpc/images/vpc_firewall_policies.png'
import vpcFirewallMap from '@site/docs/network/vpc/images/vpc_firewall_map.png'
import vpcFirewallActivateModal from '@site/docs/network/vpc/images/vpc_firewall_activate_modal.png'
import vpcFirewallIpStatus from '@site/docs/network/vpc/images/vpc_firewall_ip_status.png'
import vpcFirewallPolicyActions from '@site/docs/network/vpc/images/vpc_firewall_policy_actions.png'

Questo tutorial configura il firewall di un VPC che ospita un'applicazione a tre livelli: server web esposti su Internet, server applicativi e un database. Alla fine, ogni livello riceve solo i flussi di cui ha bisogno.

Il funzionamento del firewall è descritto in [Firewall](../firewall.md).

## Prerequisiti

* Un VPC. Il suo gateway non è necessario per attivare il firewall: serve solo per i flussi con Internet. Questo tutorial lo utilizza per esporre i server web, ciascuno con un IP pubblico: vedete [Configurazione della rete della VM](./vm_configuration.md).
* Un indirizzo IP statico riservato per l'interfaccia di rete di ogni macchina.
* Ogni livello sulla propria rete privata: le macchine di una stessa rete privata comunicano sempre tra loro tramite i loro indirizzi privati.
* I diritti `vpc_firewall_read` e `vpc_firewall_write`.

## Flussi da autorizzare

| Sorgente         | Destinazione     | Servizi                             | Uso                                |
|------------------|------------------|-------------------------------------|------------------------------------|
| **Internet**     | `web-frontend`   | `https` (tcp/443), `http` (tcp/80)  | Accesso degli utenti al sito       |
| `web-frontend`   | `app-backend`    | `app-api` (tcp/8080)                | Chiamate all'API applicativa       |
| `app-backend`    | `database`       | `postgresql` (tcp/5432)             | Accesso al database                |
| **Entire VPC**   | **Internet**     | `https` (tcp/443)                   | Aggiornamenti delle macchine       |

Una volta attivato il firewall, qualsiasi altro flusso tra reti private o con Internet viene bloccato: i server web, per esempio, non raggiungono il database.

I passi seguenti descrivono in dettaglio il flusso da `app-backend` verso `database`; gli altri flussi si creano allo stesso modo.

## Passo 1: Creare il servizio

Un servizio descrive un protocollo e le sue porte. È comune a tutti i VPC del tenant: verificate prima che non esista già.

1. Nel menu di navigazione, selezionate **Network** quindi **VPC**, e aprite la scheda **Firewall**.
2. Fate clic su **New service**.
3. Inserite il nome (`postgresql`), il protocollo (`tcp`) e la porta (`5432`). Più porte si separano con virgole e un intervallo si scrive `8000-8100`; **All ports** copre tutte le porte del protocollo.
4. Fate clic su **Create**.

<img src={vpcFirewallNewService} alt="Creazione di un servizio nella Console" />

:::tip
La creazione di un servizio è disponibile direttamente dalla procedura guidata di creazione di una policy, alla fase **Services**.
:::

## Passo 2: Creare il gruppo

Un gruppo riunisce gli indirizzi IP statici delle macchine che svolgono lo stesso ruolo.

1. Nella vista di dettaglio del VPC, aprite la scheda **Firewall**, quindi la vista **Groups**.
2. Fate clic su **New group**.
3. Inserite il nome (`database`) e selezionate gli indirizzi IP statici dei server di database. Ogni indirizzo è presentato con la sua rete privata.
4. Confermate la creazione.

<img src={vpcFirewallNewGroup} alt="Creazione di un gruppo nella Console" />

Create allo stesso modo i gruppi `web-frontend` e `app-backend`. I gruppi **Internet** e **Entire VPC** sono forniti dalla piattaforma.

## Passo 3: Creare la policy

1. Nella vista **Policies**, fate clic su **New policy**.
2. Fase **Sources**: scegliete il gruppo `app-backend`. **Add a group** aggiunge un'altra sorgente; **New group** crea un gruppo senza uscire dalla procedura guidata.
   <img src={vpcFirewallNewPolicySources} alt="Procedura guidata di creazione di una policy, fase Sources" />
3. Fase **Destinations**: scegliete il gruppo `database`.
4. Fase **Services**: scegliete il servizio `postgresql`.
5. Fase **Summary**: verificate la direzione del flusso. L'opzione **Enable the policy as soon as it is created** è selezionata per impostazione predefinita; deselezionatela per preparare la policy senza applicarla.
   <img src={vpcFirewallNewPolicySummary} alt="Procedura guidata di creazione di una policy, fase Summary" />
6. Fate clic su **Create the policy**.

La policy autorizza `app-backend` ad aprire connessioni verso `database`, non il contrario. Le risposte del database passano senza altre policy.

Una policy la cui sorgente e la cui destinazione hanno macchine su una stessa rete privata non viene accettata: queste macchine comunicano già tramite i loro indirizzi privati, senza passare dal firewall.

Create poi le policy degli altri flussi della tabella. La vista **Policies** le elenca con i loro servizi e il loro stato: finché il firewall è disattivato, una policy attivata è **Paused**.

<img src={vpcFirewallPolicies} alt="Elenco delle policy del firewall" />

## Passo 4: Verificare con la mappa

Prima dell'attivazione, la vista **Map** mostra i flussi che saranno autorizzati: ogni gruppo vi figura con le sue reti private, e ogni freccia rappresenta una policy.

<img src={vpcFirewallMap} alt="Vista Map del firewall: i gruppi e i flussi tra di essi" />

Il riquadro **In no group** raccoglie le macchine che non appartengono ad alcun gruppo: le riguardano solo le policy di **Entire VPC**.

## Passo 5: Attivare il firewall

1. Nella scheda **Firewall** del VPC, fate clic su **Enable firewall**.
2. La finestra di conferma descrive l'effetto dell'attivazione:
   * le macchine isolate nella loro rete privata, verso le quali nessuna policy apre flussi;
   * gli IP pubblici irraggiungibili da Internet, in mancanza di una policy che ne autorizzi l'ingresso;
   * le policy senza effetto.
   <img src={vpcFirewallActivateModal} alt="Finestra di conferma dell'attivazione del firewall" />
3. Se questo bilancio corrisponde alla vostra intenzione, confermate con **Enable firewall**. Altrimenti, annullate e completate le policy.

Una volta completata l'attivazione, il firewall del VPC è **Enabled** e le policy **Paused** passano allo stato **Enabled**.

## Passo 6: Verificare lo stato di una macchina

Nella scheda **Private networks** del VPC, espandete una rete: la colonna **Firewall** indica se ogni indirizzo IP statico è **Allowed** o **Blocked**. Fate clic sullo stato per visualizzarne il dettaglio: la causa di un blocco, i flussi possibili con Internet e con le altre reti private, i gruppi dell'indirizzo e le azioni per porvi rimedio, come **Add to a group** o **Write a policy**.

<img src={vpcFirewallIpStatus} alt="Stato del firewall di un indirizzo IP statico" />

## Passo 7: Modificare o disattivare una policy

Il menu **⋮** di una policy propone **Edit**, **Disable** e **Delete**. Una policy disattivata non autorizza più nulla ma conserva la sua configurazione: lo stesso menu propone allora **Enable**.

<img src={vpcFirewallPolicyActions} alt="Menu delle azioni di una policy" />

:::info
Disattivare o eliminare una policy blocca le nuove connessioni. Una connessione già aperta continua finché trasporta traffico.
:::
