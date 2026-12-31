---
title: Firewall
---
import vpcFirewallMap from '@site/docs/network/vpc/images/vpc_firewall_map.png'

## Presentazione

Il firewall del VPC controlla gli scambi tra le vostre reti private, e tra le vostre macchine e Internet. Descrivete i flussi di cui le vostre applicazioni hanno bisogno: una volta attivato il firewall, tutto il resto viene bloccato.

Si configura per ogni VPC, nella scheda **Firewall** della Console o tramite l'API, con i diritti `vpc_firewall_read` per la consultazione e `vpc_firewall_write` per le modifiche.

Per una configurazione passo dopo passo, seguite il tutorial [Filtrare i flussi con il firewall](./tutorials/firewall_configuration.md).

## Principio di funzionamento

* **Tutto è bloccato, tranne ciò che autorizzate.** Un'autorizzazione, chiamata policy, permette a delle macchine di aprire connessioni verso altre macchine, per determinati servizi. Le risposte passano automaticamente.
* **Le macchine di una stessa rete privata comunicano sempre tra loro tramite i loro indirizzi privati.** Il firewall controlla gli scambi tra reti private e con Internet. Filtra anche una connessione verso l'IP pubblico di una macchina della stessa rete privata: utilizzate invece il suo indirizzo privato. Per separare due macchine, collocatele su reti private distinte.
* **I servizi del gateway restano disponibili**, qualunque sia lo stato del firewall: assegnazione degli indirizzi (DHCP), risoluzione dei nomi (DNS) tramite il gateway e ping del gateway. Una volta attivato il firewall, una macchina che utilizza un server DNS esterno ha bisogno di una policy verso **Internet** per quel servizio: DNS (TCP e UDP, porta 53).

## Servizi, gruppi e policy

| Oggetto       | Risponde alla domanda | Esempio |
|---------------|-----------------------|---------|
| **Servizio**  | Quale traffico?       | `https`: TCP, porta 443 |
| **Gruppo**    | Quali macchine?       | `web-frontend`: i server web |
| **Policy**    | Chi può raggiungere chi, e per quale traffico? | `web-frontend` verso `app-backend`, per `app-api` |

### Servizi

Un servizio designa un protocollo (TCP, UDP, ICMP…) e, per TCP e UDP, una porta, un intervallo di porte o tutte le porte.

I servizi sono comuni a tutti i VPC del tenant: un servizio si crea una volta e si riutilizza ovunque. Ogni sua modifica si applica a tutte le policy che lo utilizzano. I servizi si gestiscono nella scheda **Firewall** dell'elenco dei VPC, oppure direttamente dalla procedura guidata di creazione di una policy.

### Gruppi

Un gruppo riunisce macchine che svolgono lo stesso ruolo, tramite l'indirizzo IP statico riservato per la loro interfaccia di rete. Un gruppo può comprendere macchine di più reti private, e una macchina può appartenere a più gruppi. Solo gli indirizzi IP statici del VPC possono farne parte: un gruppo non designa mai un indirizzo o un intervallo esterno al VPC.

Ogni VPC dispone inoltre di due gruppi forniti dalla piattaforma:

| Gruppo | Designa |
|---|---|
| **Internet** | Tutto ciò che si trova all'esterno del VPC. |
| **Entire VPC** | Tutte le macchine che hanno un indirizzo IP statico riservato nel VPC, comprese quelle aggiunte in seguito. |

Una macchina senza indirizzo IP statico riservato non appartiene ad alcun gruppo, nemmeno a **Entire VPC**: una volta attivato il firewall, comunica solo con le macchine della sua rete privata e con i servizi del gateway.

### Policy

Una policy autorizza dei gruppi sorgente ad aprire connessioni verso dei gruppi destinazione, per uno o più servizi. La direzione conta: una policy da `app-backend` verso `database` non permette al database di aprire una connessione verso i server applicativi.

Alcune esigenze comuni:

| Esigenza | Sorgente | Destinazione |
|---|---|---|
| Dare accesso a Internet a tutte le macchine | **Entire VPC** | **Internet** |
| Pubblicare un sito su Internet | **Internet** | Il gruppo dei server web |
| Aprire un flusso tra due livelli di un'applicazione | Il gruppo chiamante | Il gruppo chiamato |
| Lasciar comunicare tutte le reti private del VPC | **Entire VPC** | **Entire VPC** |

Alcune combinazioni non sono possibili:

* **Internet** e **Entire VPC** occupano da soli il loro lato della policy, e **Entire VPC** si associa solo a **Internet** o a sé stesso.
* Una sorgente e una destinazione non possono avere macchine su una stessa rete privata: queste macchine comunicano già tramite i loro indirizzi privati, senza passare dal firewall.

Una policy può essere disattivata senza essere eliminata: non autorizza più nulla e si riattiva così com'è. Disattivare o eliminare una policy blocca le nuove connessioni; una connessione già aperta continua finché trasporta traffico.

## Flussi con Internet

I flussi con Internet passano dal gateway del VPC, che deve essere attivato.

* **In entrata**: solo le macchine che hanno un IP pubblico (IP flottante) sono raggiungibili da Internet. La Console segnala le policy da **Internet** verso macchine senza IP pubblico, e i gruppi raggiungibili da Internet riportano la dicitura **Open to the internet**.
* **In uscita**: una volta attivato il firewall, anche l'accesso a Internet richiede una policy, verso **Internet**. Per esempio, **Entire VPC** verso **Internet** per `https` permette a tutte le macchine di scaricare i loro aggiornamenti.

L'indirizzo IP visto da un servizio remoto è descritto nelle [domande frequenti](./faq.md#come-accedono-a-internet-le-mie-macchine).

## Attivazione

Preparate le vostre policy prima di attivare il firewall: finché è disattivato, non viene bloccato nulla, e la vista **Map** della Console mostra i flussi che le vostre policy autorizzeranno.

<img src={vpcFirewallMap} alt="Vista Map del firewall: i gruppi e i flussi tra di essi" />

Prima di confermare l'attivazione, la Console ne presenta il bilancio: le macchine che resterebbero isolate nella loro rete privata, gli IP pubblici che diventerebbero irraggiungibili da Internet e le policy senza effetto.

:::warning[Preparare le policy prima dell'attivazione]
Attivato senza policy, il firewall blocca tutti gli scambi tra reti private e con Internet, compreso l'accesso a Internet. Prima di attivarlo, create le policy necessarie alle vostre macchine, in particolare per:

* gli accessi di amministrazione (SSH, RDP);
* la risoluzione dei nomi, se le vostre macchine utilizzano server DNS esterni;
* gli aggiornamenti e il monitoraggio;
* i flussi delle vostre applicazioni.
:::

Il filtraggio si applica fin dall'inizio dell'attivazione, e può proseguire fino al termine della disattivazione. Se l'una o l'altra non va a buon fine, rilanciatela per completarla, oppure avviate l'operazione inversa per rinunciarvi.

## Stati

### Stato di una policy

| Stato | Significato |
|---|---|
| **Enabled** | La policy si applica. |
| **Paused** | La policy è attivata, ma il firewall del VPC è disattivato: si applicherà alla sua attivazione. |
| **Disabled** | La policy non autorizza nulla. |
| **Ineffective** | Mostrato accanto allo stato: la policy in pratica non autorizza alcun flusso, per esempio perché uno dei suoi gruppi è vuoto. Il motivo si visualizza al passaggio del mouse. |

### Stato di una macchina

Quando il firewall è attivato, la colonna **Firewall** indica se ogni macchina è **Allowed** o **Blocked**, nell'elenco degli indirizzi IP di una rete privata e nelle schede di rete delle macchine virtuali. Una macchina bloccata può comunicare solo con le macchine della propria rete privata e con i servizi del gateway.

Il dettaglio dello stato mostra i flussi possibili con Internet e con le altre reti private. Per una macchina bloccata, indica la causa e propone un'azione per porvi rimedio, come l'aggiunta a un gruppo. Una macchina è bloccata quando:

* nessuna policy utilizza i suoi gruppi;
* le policy che utilizzano i suoi gruppi sono tutte disattivate;
* è interessata solo da flussi provenienti da Internet, senza avere un IP pubblico;
* le policy che utilizzano i suoi gruppi non hanno effetto, per esempio perché il gruppo dall'altro lato è vuoto.

Questo stato descrive ciò che prevede la configurazione, non il traffico effettivamente osservato.

## Configurare il firewall tramite l'API

Le operazioni della Console sono disponibili tramite l'API, descritta nel [portale API](../../console/api.md#accesso-al-portale-api) della Console.

## Responsabilità

La definizione delle policy è di competenza del cliente. La ripartizione delle responsabilità è dettagliata nella [matrice delle responsabilità (RACI) VPC](../../contractual/network/raci_vpc.md).
