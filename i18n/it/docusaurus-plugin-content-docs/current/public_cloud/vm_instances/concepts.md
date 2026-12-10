---
title: Concetti
---

## Presentazione

Il servizio **VM Instances** è un prodotto di compute mutualizzato che consente di distribuire macchine virtuali on demand, senza gestire l'infrastruttura sottostante. Propone diverse classi di servizio, dallo sviluppo a costo controllato fino alla produzione critica, e si integra nativamente con le reti Cloud Temple. È possibile partire con una singola VM e far evolvere l'utilizzo senza minimi.

### Target e casi d'uso

- **Team di sviluppo** : ambienti di test e di accettazione a costo controllato.
- **Produzione web e applicativa** : hosting di applicazioni aziendali e siti web.
- **Applicazioni ad alto consumo di dati** : database, elaborazione dati.
- **Imprese e settore pubblico** : hosting di dati in un ambiente sovrano.

## Vantaggi

| Vantaggio               | Descrizione                                                                                         |
|------------------------|-----------------------------------------------------------------------------------------------------|
| Flessibilità e scelta   | Diverse classi di servizio e gabariti per adattare il costo a ciascun utilizzo.                       |
| Semplicità di gestione  | L'infrastruttura è interamente gestita; le VM vengono distribuite dalla Marketplace in pochi minuti. |
| Sovranità           | Dati ospitati in Francia, su un servizio qualificato SecNumCloud.                                   |
| Integrazione completa   | Compatibile con VPC e Private Backbone, gestibile tramite API e Terraform.                  |
| Scalabilità            | Nessun minimo: si parte con una singola VM.                                                   |

## Funzionalità

| Funzionalità             | Descrizione                                                                                       |
|----------------------------|---------------------------------------------------------------------------------------------------|
| Classi di servizio         | Development, General Purpose e Performance (vCPU dedicati).                                        |
| Gabariti predefiniti e custom | Gabariti pronti all'uso, oppure numero di vCPU e quantità di RAM scelti liberamente.             |
| Distribuzione Marketplace    | Creazione di VM dalle immagini ufficiali della Marketplace Cloud Temple.                      |
| Cloud-init                 | Preconfigurazione automatica delle istanze all'avvio.                                         |
| Scelta della zona           | Selezione della zona di disponibilità al momento della distribuzione.                                             |
| Snapshots                  | Creazione e gestione di snapshot dalla Console.                                               |
| Storage persistente        | Disco di sistema e volumi aggiuntivi Flash, in classe Standard o Enterprise.                   |
| Rete                     | Fino a 7 schede di rete, VPC con IP flottante, Private Backbone.                                 |
| Backup (opzionale)   | Backup automatico giornaliero con una ritenzione in base alla famiglia di VM.                    |

### Distribuzione e immagini

Le VM Instances vengono distribuite dalle **immagini ufficiali della Marketplace Cloud Temple**. I template disponibili sono quelli della [Marketplace filtrata per OpenIaaS](https://www.cloud-temple.com/marketplace/?m_deployment%5B%5D=openiaas&post_type=marketplace). Questo catalogo di immagini selezionate garantisce ambienti testati, mantenuti e pronti all'uso per ciascun sistema operativo supportato.

Il servizio supporta **Cloud-init** per la preconfigurazione automatica delle istanze all'avvio (iniezione di chiavi SSH, configurazione di rete, script di inizializzazione, ecc.).

### Migrazione di un OS non presente nella Marketplace

Un sistema operativo non disponibile nella Marketplace può essere oggetto di una migrazione tramite ripristino **Veeam in modalità Bare Metal Recovery**, previa validazione tecnica. Il funzionamento dell'infrastruttura VM è in tal caso garantito, ma non quello dell'OS guest, delle sue applicazioni o degli agenti necessari quando questi non sono installati o configurati correttamente. Il supporto dell'OS guest è in tal caso limitato.

### Automazione

Il servizio è interamente gestibile tramite:

- **Console Cloud Temple** : interfaccia grafica per la gestione quotidiana e la visualizzazione delle metriche (CPU, RAM, disco);
- **API REST Cloud Temple** : controllo programmatico del ciclo di vita delle VM;
- **Provider Terraform Cloud Temple** : Infrastructure as Code.

## Architettura

Le VM Instances vengono eseguite su un'infrastruttura mutualizzata, con un'isolamento logico rigoroso tra i clienti. Tutti i volumi sono **volumi Flash persistenti montati in rete** (*network-attached*): non esiste storage locale effimero e i dati sono conservati indipendentemente dallo stato della macchina virtuale.

Ogni VM si connette al **VPC** o al **Private Backbone** tramite le proprie schede di rete e può essere distribuita dalla Marketplace nella zona di disponibilità scelta.

## Regioni e zone di disponibilità

Il servizio VM Instances è distribuito nella regione **FR1**. Al momento della creazione di una macchina virtuale, è possibile scegliere la **zona di disponibilità (AZ)** in cui verrà ospitata. Questa scelta non richiede l'attivazione della zona di disponibilità dell'offerta IaaS.

Per ulteriori informazioni sulle zone di disponibilità e le regioni Cloud Temple, consultare:

- [Concetti delle zone di disponibilità](../../additional_content/concepts_regional.md#zone-di-disponibilità)
- [Concetti delle regioni](../../additional_content/concepts_regional.md)

## Caratteristiche tecniche

### Classi di servizio

Il servizio propone tre classi di servizio adatte a diversi tipi di carichi di lavoro:

| Classe | Descrizione | Risorse |
|--------|-------------|------------|
| **Development** | Costo ottimizzato, per ambienti di test, integrazione e accettazione. Adatto a carichi non critici con utilizzo variabile. | Mutualizzate |
| **General Purpose** | Equilibrio ottimale vCPU/RAM per carichi di lavoro standard (applicazioni web, microservizi, database di dimensioni moderate). | Mutualizzate |
| **Performance** | Progettato per carichi di lavoro intensivi che richiedono elevate prestazioni CPU. **I vCPU sono dedicati** per garantire prestazioni costanti. | vCPU dedicati |

### Gabariti (Flavors)

Sono proposti gabariti predefiniti per ciascuna classe di servizio. È inoltre possibile creare **gabariti custom** scegliendo liberamente il numero di vCPU e la quantità di RAM.

#### Development

Ottimizzato per ambienti di test, integrazione e accettazione con un costo controllato.

| Flavor | vCPU | RAM | Utilizzo tipico |
|--------|------|-----|------------|
| dev.small | 1 | 2 Go | Test unitario, CI leggera |
| dev.medium | 2 | 4 Go | Integrazione, strumenti interni |
| dev.large | 4 | 8 Go | Ambiente di accettazione |

#### General Purpose

Adatto ad applicazioni web, microservizi e database di dimensioni moderate.

| Flavor | vCPU | RAM | Utilizzo tipico |
|--------|------|-----|------------|
| gp.small | 1 | 4 Go | Microservizio, test funzionale |
| gp.medium | 2 | 8 Go | Server web, applicazione leggera |
| gp.large | 4 | 16 Go | Applicazione standard |
| gp.xlarge | 8 | 32 Go | Database medio |
| gp.2xlarge | 16 | 64 Go | Applicazione critica |

#### Performance

I **vCPU sono dedicati** per garantire prestazioni costanti, anche sotto forte carico.

| Flavor | vCPU | RAM | Utilizzo tipico |
|--------|------|-----|------------|
| perf.medium | 2 | 4 Go | Calcolo leggero, CI/CD |
| perf.large | 4 | 8 Go | Elaborazione batch, codifica |
| perf.xlarge | 8 | 16 Go | Calcolo intensivo |
| perf.2xlarge | 16 | 32 Go | Simulazione, analytics |

#### Gabariti custom

È possibile creare un gabarito personalizzato selezionando liberamente:

- Il numero di vCPU
- La quantità di RAM

Questa flessibilità consente di adattare precisamente il dimensionamento alle esigenze applicative ottimizzando al contempo i costi.

I seguenti limiti si applicano per VM, in base alla famiglia selezionata e subordinatamente al quota e alla capacità disponibile.

| Famiglia | vCPU massimo | RAM massima |
| --- | ---: | ---: |
| Development | 16 | 24 Gio |
| General Purpose | 32 | 128 Gio |
| Enterprise (beta) | 32 | 128 Gio |

:::note
Le specifiche dei gabariti possono evolvere. Consultare la console Cloud Temple per l'elenco aggiornato.
:::

### Storage

Tutti i volumi del servizio VM Instances sono **volumi Flash persistenti montati in rete** (*network-attached*). Non esiste storage locale effimero: i dati sono conservati indipendentemente dallo stato della macchina virtuale.

#### Disco di sistema

Ogni macchina virtuale dispone automaticamente di un **disco di sistema Flash** per ospitare il sistema operativo. Questo disco è una risorsa di storage del servizio e non è gratuito; la sua dimensione dipende dal sistema operativo scelto:

- Dimensione: tra **15 e 100 Go** a seconda dell'OS selezionato.

Il disco di sistema è fatturato al **Go**. La sua creazione automatica con la VM significa che è necessario per la distribuzione dell'OS, e non che è incluso gratuitamente.

#### Volumi aggiuntivi

È possibile aggiungere volumi di storage supplementari a ciascuna macchina virtuale:

- **Dimensione** : da **1 a 2 048 Go** per volume
- **Numero massimo** : 16 volumi per VM
- **Soglia per famiglia** : **2 To per VM** in Development e General Purpose; **16 To per VM** in Enterprise
- **Granularità** : allocazione al Go
- **Fatturazione** : al Go allocato, con scelta della classe di storage

#### Classi di storage

Due classi di storage a blocchi sono disponibili per i volumi aggiuntivi:

| Classe | Utilizzo | Prestazioni | Dimensione minima | Dimensione massima |
| --- | --- | --- | --- | --- |
| **Enterprise** | Storage a blocchi ad alte prestazioni per carichi di lavoro sensibili alla latenza. | **7 500 IOPS/To** | **1 Go** | **2 048 Go** |
| **Standard** | Storage a blocchi standard adatto alla maggior parte dei carichi di lavoro. | **1 500 IOPS/To** | **1 Go** | **2 048 Go** |

Queste classi si basano sullo [storage a blocchi](../../storage/block/block_storage.md) di Cloud Temple, la cui pagina descrive la tecnologia e l'architettura.

### Rete

#### Interfaccia di rete

Ogni VM instance può disporre di **1 a 7 schede di rete**. Ogni scheda di rete è associata a **una sola rete**.

#### Compatibilità di rete

Questa interfaccia può essere connessa a due tipi di reti Cloud Temple:

- **Rete privata di backbone** : rete privata mutualizzata con isolamento logico rigoroso tra i tenant. Ideale per interconnettere le risorse Cloud Temple in un ambiente controllato. [Maggiori informazioni](../../network/private_network/private_network.md)
- **VPC (Virtual Private Cloud)** : rete privata interamente gestita che consente una segmentazione avanzata e una configurazione di rete dettagliata dei propri ambienti. [Maggiori informazioni](../../network/vpc/vpc.md)

#### IP flottante (Floating IP)

Su una rete **VPC**, è possibile associare un **IP flottante** a una VM instance. Un IP flottante è un indirizzo IP pubblico che è possibile allegare o staccare liberamente da un'istanza, indipendentemente dal suo ciclo di vita.

#### Appliance virtuali

Le appliance virtuali **Stormshield** e **FortiVM** sono compatibili con la **famiglia Enterprise**, subordinatamente al rispetto dei prerequisiti tecnici e del perimetro di supporto applicabile.

### Limiti

- **Volumi** : 16 volumi aggiuntivi per VM, da 1 a 2 048 Go ciascuno.
- **Schede di rete** : 7 per VM, con una sola rete per scheda.
- **Capacità disponibile** : la creazione e il riavvio di una VM sono subordinati alla capacità disponibile.

## Sicurezza e conformità

VM Instances è certificato HDS e ISO 27001, e qualificato SecNumCloud.

- **Isolamento** : ambiente mutualizzato con isolamento logico rigoroso tra i clienti.
- **Crittografia** : la crittografia a riposo dell'infrastruttura di storage sottostante è garantita dal servizio. VM Instances non consente di configurare una chiave client tramite un HSM-KMS per crittografare i propri volumi. La crittografia applicativa dei dati (file system, database) resta a carico del cliente.
- **Residenza dei dati** : dati ospitati in Francia.

<a id="protection-des-données"></a>

## Backup e continuità

### Backup (opzionale)

Il backup automatico è un'opzione fatturata in aggiunta. Quando è attivato, viene eseguito una volta al giorno, tra le **20:00 e le 22:00**. La frequenza automatica è fissa. La policy `No Backup` disattiva il backup automatico.

| Famiglia di VM | Policy di ritenzione |
| --- | --- |
| **Development (DEV)** e **General Purpose (GP)** | 7, 30 o 90 punti di ripristino. |
| **Enterprise** | 7, 30 o 90 giorni. |

Su **DEV** e **GP**, più backup effettuati lo stesso giorno contano ciascuno come un punto di ripristino. Ad esempio, con una policy di **30 punti di ripristino**, se 30 backup vengono effettuati lo stesso giorno, i 30 punti conservati corrispondono a quel solo giorno.

I backup sono memorizzati in bucket dedicati del servizio S3 di Cloud Temple. Questi bucket non sono direttamente accessibili ai clienti. I backup VM Instances non supportano l'immutabilità tramite S3 Object Lock né il ripristino file per file.

:::info
La replicazione delle VM non è inclusa.
:::

<a id="sla-et-disponibilité"></a>

## Disponibilità del servizio

L'obiettivo di disponibilità è del **99,9 % per VM Instance**, misurato su un mese. Copre le risorse di calcolo (CPU, RAM); la connettività di rete e lo storage persistente hanno i propri impegni separati. La garanzia delle risorse dipende dalla classe di servizio scelta.

I tool VM, preinstallati sulle immagini della Marketplace, sono necessari per la misurazione della disponibilità: è raccomandato non disattivarli né eliminarli.

## Responsabilità

La ripartizione delle responsabilità tra il cliente e Cloud Temple è dettagliata nella [matrice delle responsabilità (RACI) VM Instances](../../contractual/vm-instances/raci.md).

L'accesso al servizio per un **cliente diretto** richiede almeno il **Support Standard**, anche se il cliente amministra lui stesso l'OS e le applicazioni. Il **Support Basic** è destinato ai clienti accompagnati da un partner formato.

## Reversibilità

| Operazione                 | Consegna                              | Termine       | Costo       |
|---------------------------|---------------------------------------|-------------|------------|
| Esportazione dei dati        | Immagini dischi, in formati standard | 30 giorni | Senza costi |
| Assistenza alla migrazione | Supporto tecnico                     | Su richiesta | Su preventivo  |
| Cancellazione sicura           | Certificato di distruzione             | 7 giorni     | Incluso     |

## Tariffazione

Il compute è fatturato all'ora, senza impegno mensile; ogni ora iniziata è dovuta. L'arresto di una VM sospende la fatturazione dei vCPU e della RAM, ma non quella dello storage. Il dettaglio delle regole di fatturazione e dei quota è descritto nella [FAQ VM Instances](./faq.md). Le tariffe sono pubblicate sulla pagina prodotto del sito Cloud Temple:
[VM Instances — tariffe](https://www.cloud-temple.com/produits/vm-instances/).
