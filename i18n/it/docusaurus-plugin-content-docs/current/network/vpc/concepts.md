---
title: Concetti
---

<a id="concepts-vpc"></a>
<a id="définition-et-positionnement"></a>

## Presentazione

Il **VPC (Virtual Private Cloud)** è un servizio di rete gestito che consente di creare reti private isolate, sicure e gestibili dalla console Cloud Temple. Offre un'esperienza cloud-native: la configurazione della rete e della sicurezza è automatizzata, senza apparati di rete da installare né da gestire.

Le reti private del VPC interconnettono i servizi **IaaS OpenSource**, **IaaS VMware** e **VM Instances**.

### VPC vs Private Backbone

Sono proposte due modalità di consumo della rete:

* **Private Backbone (offerta storica)**:
  * ideale per gli esperti che cercano la massima autonomia e configurazioni di rete specifiche (L2 esteso);
  * richiede l'installazione e la gestione manuale di apparati di sicurezza (firewall, router);
  * gestione manuale del piano di indirizzamento.

* **VPC**:
  * progettato per un'esperienza cloud-native e automatizzata;
  * sicurezza integrata (gateway, filtraggio, NAT) senza gestione di apparati di terze parti;
  * servizio gestito, in alta disponibilità;
  * ideale per i progetti moderni, il DevOps e l'hosting di applicazioni web.

<a id="cas-dusage"></a>

### Destinatari e casi d'uso

* **Hosting applicativo critico** che richiede un isolamento forte.
* **Segmentazione multi-progetto** (produzione, pre-produzione, sviluppo).
* **Ambienti di test** effimeri e isolati.
* **Fondamenta di rete sovrane** per i dati sensibili.

## Vantaggi

| Vantaggio                   | Descrizione                                                                                 |
|-----------------------------|---------------------------------------------------------------------------------------------|
| Alta disponibilità          | Il piano dati è progettato per una disponibilità del 99,99 %.                               |
| Multi-zona senza riconfigurazione | Uno stesso piano di indirizzamento si estende su più zone di disponibilità, senza riconfigurazione IP. |
| Sicurezza integrata         | Gateway, filtraggio e NAT sono inclusi, senza apparati di rete da gestire.                  |
| Gestione unificata          | Gestione dalla console o tramite API.                                                       |
| Sovranità                   | Servizio qualificato SecNumCloud.                                                           |

<a id="fonctionnalités-principales"></a>

## Funzionalità

| Funzionalità                  | Descrizione                                                                 |
|-------------------------------|-----------------------------------------------------------------------------|
| **Reti private regionali**    | Distribuzione multi-AZ e propagazione L2 trasparente.                       |
| **Private Networks**          | Reti segmentate a cui si collegano le macchine IaaS OpenSource, IaaS VMware e VM Instances. |
| **Routing nativo**            | Routing tra le reti private di uno stesso VPC, senza configurazione. Con il firewall attivato, passano solo i flussi autorizzati. |
| **IPAM & DHCP**               | Prenotazione degli indirizzi IP privati per indirizzo MAC, assegnati alle macchine tramite DHCP. |
| **Accesso a Internet**        | Uscita verso Internet una volta attivato il gateway: tramite l'IP flottante della macchina, se ne ha uno, altrimenti tramite l'indirizzo IP pubblico del VPC. |
| **IP flottanti**              | Indirizzo IP pubblico associato a un indirizzo IP privato, per esporre una macchina su Internet (traduzione di indirizzo 1:1). |
| **DNS inverso (PTR)**         | Record PTR personalizzabile per ogni IP flottante, nella Console e tramite l'API: vedete [Configurazione della rete della VM](./tutorials/vm_configuration.md#3-record-ptr-di-un-indirizzo-ip-pubblico-opzionale). |
| **Firewall**                  | Filtraggio dei flussi tra le reti private e con Internet, tramite gruppi di indirizzi e servizi. Configurabile nella Console e tramite l'API: vedete [Firewall](./firewall.md). |

### Modalità di distribuzione

Il tipo del VPC si sceglie al momento della sua creazione. Designa l'infrastruttura che ospita le istanze del VPC (router, gateway): in entrambi i casi, un VPC appartiene a un solo tenant.

* **Dedicated**: le istanze del VPC sono distribuite sulla vostra infrastruttura IaaS OpenSource. Questo tipo richiede una sottoscrizione all'offerta IaaS OpenSource e almeno una zona di disponibilità OpenIaaS.
* **Mutualized**: le istanze del VPC sono ospitate sull'infrastruttura condivisa di Cloud Temple. Questo tipo non richiede alcuna infrastruttura preliminare, per esigenze puntuali o ambienti cloud-native.

## Architettura

Il VPC si basa su un'architettura ridondante e ad alta disponibilità, che poggia sul backbone inter-AZ a bassa latenza di Cloud Temple.

### Componenti chiave

* **Router VPC**: al centro di ogni VPC, instrada il traffico tra le diverse Private Networks (traffico est-ovest) e ospita il servizio DHCP e il firewall.
* **Private Networks (VLAN)**: segmenti di rete di livello 2 che collegano le vostre macchine virtuali. Si estendono nativamente su più zone di disponibilità senza riconfigurazione IP.
* **Gateway esterno (External Gateway)**: punto di ingresso e di uscita opzionale per il traffico Internet (nord-sud). Assicura la traduzione degli indirizzi: uscita tramite l'IP flottante della macchina o, in mancanza, tramite l'indirizzo IP pubblico del VPC; esposizione delle macchine tramite IP flottante.

## Regioni e zone di disponibilità

Il VPC è disponibile nella regione FR1. Le sue reti private si estendono su più zone di disponibilità, con un piano di indirizzamento unico.

## Specifiche tecniche

| Parametro                 | Valore                          |
|---------------------------|---------------------------------|
| VPC per tenant            | 8                               |
| Reti private per VPC      | 16                              |
| Indirizzamento IP         | IPv4 privato (RFC 1918)         |
| Dimensione di una rete privata | `/24` come minimo          |
| Traffico inter-AZ         | Incluso                         |
| Traffico in entrata       | Incluso                         |

### Limiti

* 8 VPC per tenant e 16 reti private per VPC.
* Le reti private sono in IPv4, negli intervalli RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), di dimensione `/24` o più grande, senza sovrapposizione all'interno di uno stesso VPC.
* In ogni rete privata, gli indirizzi assegnabili alle macchine iniziano dall'indirizzo di rete + 10 (per esempio `192.168.1.10` per `192.168.1.0/24`). Gli indirizzi precedenti sono riservati: il gateway utilizza il primo (`192.168.1.1`).

## Sicurezza e conformità

Il VPC è certificato HDS e ISO 27001, e qualificato SecNumCloud.

<a id="isolation-et-sécurité"></a>

### Isolamento e sicurezza

Il VPC garantisce un isolamento rigoroso:

* ogni VPC è un'entità di rete indipendente, isolata logicamente dagli altri tenant;
* con il tipo Dedicated, le istanze del VPC sono distribuite sulle vostre proprie risorse IaaS OpenSource;
* tutte le operazioni di configurazione sono tracciabili tramite la console.

## Disponibilità del servizio

| Elemento                                                     | Obiettivo di disponibilità, misurato su un mese |
|--------------------------------------------------------------|-----------------------------------------------|
| Piano dati (routing tra reti, NAT, DNAT)                     | 99,99 %                                       |
| Piano di controllo (API, console)                            | 99,9 %                                        |

## Responsabilità

La ripartizione delle responsabilità tra il cliente e Cloud Temple è dettagliata nella [matrice delle responsabilità (RACI) VPC](../../contractual/network/raci_vpc.md).

## Reversibilità

La configurazione del VPC (reti private, indirizzi IP, IP pubblici, firewall) è leggibile tramite l'API: potete esportarla prima della fine del servizio.

## Prossime evoluzioni

Seguite l'evoluzione del prodotto sulla [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3AVPC).

## Prezzi

I prezzi del VPC sono pubblicati sulla pagina del prodotto sul sito Cloud Temple:
[VPC — prezzi](https://www.cloud-temple.com/produits/virtual-private-cloud-souverain/).
