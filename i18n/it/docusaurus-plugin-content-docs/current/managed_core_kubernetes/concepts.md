---
title: Concetti (Core) di Managed Kubernetes
sidebar_label: Concetti (Core)
---
import archi_overview from '@site/docs/managed_kubernetes/images/archi_overview.png'

:::info[Servizio gestito, fuori Console]

Managed Core Kubernetes si sottoscrive presso i team Cloud Temple. Non si ordina dalla Console Cloud Temple, che non offre per questo servizio né vista né API.

:::

## Presentazione

Managed Core Kubernetes è una piattaforma di orchestrazione dei container gestita, basata su standard open source validati dalla CNCF. Ogni cluster viene deployato in un ambiente dedicato al cliente e distribuito su tre zone di disponibilità. Cloud Temple gestisce le fondamenta di Kubernetes (OS, control plane, rete, load balancer) e vi lascia liberi di costruire la vostra piattaforma con i vostri propri strumenti di deployment continuo, di osservabilità, di backup o di sicurezza.

Per una piattaforma consegnata pronta all'uso, con questi strumenti già integrati, vedere l'offerta [Managed Kubernetes](../managed_kubernetes/concepts.md), che confronta anche le due offerte componente per componente.

### Target e casi d'uso

Managed Core Kubernetes si rivolge ai team che padroneggiano Kubernetes e l'ecosistema cloud-native: team piattaforma, architetti cloud, organizzazioni dotate di una stack tecnica propria e aziende regolate. Casi d'uso tipici:

- **Piattaforme interne (IDP)**: costruzione di una piattaforma su misura per gli sviluppatori.
- **Applicazioni cloud-native**: architetture microservizi con una stack personalizzata.
- **Ambienti multipli**: separazione sviluppo, test e produzione.
- **Conformità normativa**: deployment su una piattaforma sovrana e controllata.

## Vantaggi

| Vantaggio               | Descrizione                                                                                                        |
|------------------------|--------------------------------------------------------------------------------------------------------------------|
| Fondamenta gestite     | L'infrastruttura, l'OS e i componenti della piattaforma di base sono gestiti per voi.                              |
| Libertà di costruzione | Installate e configurate la vostra propria stack (osservabilità, CI/CD, sicurezza…).                              |
| Alta disponibilità     | Il cluster è distribuito su tre zone di disponibilità.                                                             |
| Sicurezza by design    | OS minimalista e immutabile, gestito esclusivamente via API, senza shell né accesso SSH.                          |
| Compatibile CNCF       | Gli standard open source evitano la dipendenza tecnologica e garantiscono la portabilità delle vostre applicazioni. |

## Funzionalità

I cluster si basano su Talos Linux ([https://www.talos.dev/](https://www.talos.dev/)), un sistema operativo dedicato a Kubernetes, leggero e sicuro. È immutabile, senza shell né accesso SSH, e configurato esclusivamente in modo dichiarativo tramite un'API gRPC.

| Componente                   | Descrizione                                                                                                   |
|-----------------------------|---------------------------------------------------------------------------------------------------------------|
| CNI Cilium                  | Networking dei container e policy di rete.                                                                    |
| MetalLB                     | Load balancer per esporre servizi in interno o su IP pubbliche.                                               |
| Storage distribuito Rook-Ceph (opzionale) | Installato alla consegna, poi gestito da voi (ciclo di vita, manutenzione, estensione di capacità). Volumi persistenti replicati, blocco e file. |
| Storage locale TopoLVM | Installato alla consegna, poi gestito da voi. Storage locale sui Worker Node, non replicato, per le applicazioni che replicano da sole i propri dati. Senza Ceph, è l'unico storage persistente del cluster. |

I componenti applicativi (ingress, osservabilità, backup, gestione dei certificati, governance) non sono inclusi: li scegliete e li gestite voi.

## Architettura

### Produzione (multi-zona)

<img src={archi_overview} />

Il cluster di produzione è distribuito su tre zone di disponibilità:

- **Control Plane**: tre nodi, uno per zona;
- **nodi di storage** (se Ceph è scelto): tre nodi Rook-Ceph dedicati, uno per zona, con dati replicati sulle tre zone;
- **nodi Worker**: almeno tre, uno per zona, regolabili secondo le vostre esigenze;
- **nodi Worker Bare Metal** (opzionale): server fisici, con o senza GPU, aggiunti per gruppi di tre;
- **Git Runner**: un nodo per i pipeline CI/CD;
- **firewall gestito**: una coppia di firewall in alta disponibilità (attivo-passivo), un membro per zona, che filtra le IP pubbliche dell'API Kubernetes. Se il membro attivo cade, l'altro riprende i suoi indirizzi, le sue sessioni e il suo routing in pochi secondi. Un firewall esistente del cliente può essere riutilizzato.

Un cluster può anche ospitare più **pool di nodi dedicati**, ciascuno con il proprio dimensionamento e i propri labels e taints Kubernetes. I nodi essendo provisionati da Cloud Temple, ogni evoluzione dei pool passa tramite una richiesta.

Un ambiente di **pre-produzione** equivalente alla produzione è fortemente raccomandato, senza essere obbligatorio: permette di validare ogni aggiornamento della piattaforma di base (Talos, Kubernetes, Cilium, MetalLB) prima della produzione.

### Integrazioni

- **Provider di identità**: integrazione opzionale via OIDC.
- **IaaS Cloud Temple**: interconnessione dei cluster con risorse virtualizzate, come database o componenti middleware.

## Regioni e zone di disponibilità

Managed Core Kubernetes è disponibile nella regione FR1. Ogni cluster è distribuito su tre zone di disponibilità. I dati sono ospitati in Francia.

## Caratteristiche tecniche

### Nodi di un cluster di produzione

| **Macchina**         | **Numero**  | **vCores** | **RAM** | **Storage locale**                                 |
| ------------------- | ----------- | ---------- | ------- | -------------------------------------------------- |
| Git Runner          | 1           | 4          | 8 Go    | OS: 30 Go                                          |
| Control Plane       | 3 (1 per AZ) | 8         | 12 Go   | OS: 128 Go                                         |
| Storage Node (se Ceph) | 3 (1 per AZ) | 12     | 24 Go   | OS: 128 Go + Ceph 500 Go minimo                    |
| Worker Node         | 3 e più (1 per AZ minimo) | 12 e più | 24 Go e più | OS: 128 Go + dati 100 Go (TopoLVM) |

### Template minimi

Sotto il template predefinito, un cluster può scendere fino a uno di questi due template:

| Ruolo | Numero | Dimensione minima |
| --- | --- | --- |
| Control Plane | 3 | 4 vCPU, 8 Go di RAM |
| Nodo Ceph (se Ceph) | 3 | 6 vCPU, 16 Go di RAM |
| Worker Node | 3 | 4 vCPU, 8 Go di RAM |

Con Ceph, il totale è di 9 nodi, 42 vCPU e 96 Go di RAM; senza Ceph, di 6 nodi, 24 vCPU e 48 Go di RAM. La piattaforma occupa meno di 1 vCPU e 2 Go di RAM per Worker Node.

### Limiti

| Parametro                        | Valore                              |
|----------------------------------|-------------------------------------|
| Numero di Worker Node            | 3 minimo (1 per zona), 100 massimo raccomandato |
| Pod per Worker Node              | 110 predefinito                     |

## Sicurezza e conformità

Managed Core Kubernetes è certificato HDS e ISO 27001, e disponibile su servizi qualificati SecNumCloud e conformi C5.

- **OS immutabile**: senza shell né accesso SSH, gestito esclusivamente via API.
- **Crittografia**: dati cifrati a riposo e in transito, crittografia fisica dei link tra zone di disponibilità.
- **Accesso**: disponete di un accesso amministratore completo (`cluster-admin`) su tutti i vostri ambienti. Nessuna policy è imposta da Cloud Temple; siete responsabili degli errori di configurazione che comprometterebbero la stabilità del cluster, ad esempio un webhook difettoso che blocca l'API.
- **Crittografia del traffico tra nodi**: il control plane e etcd sono sempre protetti da TLS. Il traffico tra pod di nodi diversi può inoltre essere cifrato da WireGuard, portato da Cilium. Questa opzione è disattivata predefinitamente e si attiva per cluster, su richiesta a Cloud Temple.
- **Tracciabilità**: log di audit completo.
- **Residenza dei dati**: Francia (FR1), in formati Kubernetes standard.

## Versioni e ciclo di vita

Versioni di riferimento (novembre 2026): **Kubernetes** v1.36.6, **Talos** v1.14.6. Le versioni esatte deployate figurano nel documento di architettura tecnica (DAT) di ogni cluster.

- **Kubernetes supportato:** N-2, con una nuova release supportata circa ogni quattro mesi.
- **Aggiornamenti:** Cloud Temple gestisce il patching di Talos e gli upgrade di versione di Kubernetes. Queste operazioni sono pianificate in coordinazione con voi, al fine di limitarne l'impatto sulle vostre operazioni.
  - **maggiori** (Kubernetes, Talos OS): pianificate tre volte all'anno, in rolling upgrade;
  - **minori e patch di sicurezza**: applicati automaticamente in un termine di 30 a 60 giorni.
- **Deprecazione:** la versione N-3 è deprecata 90 giorni dopo il rilascio della versione N.

## Disponibilità del servizio

L'obiettivo di disponibilità di un cluster di produzione (API Kubernetes) è del 99,95 %, misurato su un mese.

## Responsabilità

La ripartizione delle responsabilità è dettagliata nella [matrice delle responsabilità (RACI) Managed Kubernetes](../contractual/kubernetes/raci.md). Per l'offerta Core:

- **Cloud Temple** è responsabile della piattaforma di base: infrastruttura, OS Talos, control plane Kubernetes e backup di etcd, Cilium e MetalLB, e i loro aggiornamenti. Una modifica della configurazione di Cilium o di MetalLB passa tramite una richiesta a Cloud Temple. Il supporto di livello 1, 2 e 3 è incluso per questo perimetro; i tempi di gestione dipendono dalla gravità dell'incidente (P1 a P4).
- **Il cliente** è interamente autonomo e responsabile di ciò che deploya sulla piattaforma di base: applicazioni, operatori, ingress, strumenti di monitoraggio, di backup e di sicurezza. Assicura anche il ciclo di vita di Rook-Ceph e di TopoLVM dopo la loro installazione, incluso il recupero di un OSD Ceph dopo la sostituzione di un disco da parte di Cloud Temple.

## Reversibilità

I cluster si basano su standard open source e formati Kubernetes standard, il che garantisce la portabilità delle vostre applicazioni.

| Operazione                 | Deliverable                   | Termine       | Costo       |
|---------------------------|----------------------------|-------------|------------|
| Export delle applicazioni | Manifesti YAML Kubernetes | 15 giorni    | Senza costi |
| Assistenza alla migrazione | Supporto tecnico          | Su richiesta | Su preventivo  |

## Tariffazione

Il servizio gestito è fatturato mensilmente, per cluster; l'infrastruttura IaaS sottostante (compute, storage, rete) è fatturata in aggiunta, secondo il dimensionamento. Le tariffe sono pubblicate sulla pagina prodotto del sito Cloud Temple:
[Managed Kubernetes — tariffe](https://www.cloud-temple.com/produits/managed-kubernetes/).
