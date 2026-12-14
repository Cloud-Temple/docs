---
title: Novità sui prodotti
sidebar_position: 999
---

# Novità sui prodotti

> Questo changelog elenca esclusivamente le nuove funzionalità e le evoluzioni significative della piattaforma Cloud Temple.
> Le correzioni dei bug sono volutamente escluse.

## v5.6.0 — 2026-12-09

### [Console](/console)
- Pagine Calcolo e Archiviazione (VMware, OpenIaaS): nuovo menu laterale con filtro, una scheda richiudibile per zona e accesso diretto alle risorse di ogni cluster o pool
- Snapshot (VMware, OpenIaaS, VM Instances): azioni proposte agli utenti che dispongono del nuovo permesso dedicato agli snapshot, senza la gestione completa della macchina virtuale
- Date visualizzate nel formato della lingua della console su tutti gli schermi e negli export: GG/MM/AAAA in francese, MM/GG/AAAA in inglese
- Profilo: una notifica conferma l'invio dell'e-mail di aggiornamento del profilo, di reimpostazione della password o del MFA

### [Console — Organizzazione](/console/iam/concepts)
- Elenco dei tenant: una sola notifica di successo dopo la modifica dei prodotti di un tenant

### [Console — Attività](/console)
- Cronologia di un'attività: data dell'attività visualizzata nell'intestazione

### Etichette
- Scheda di una macchina virtuale (VMware, OpenIaaS): tag visualizzati in elenco puntato chiave / valore, aggiunta in un suggerimento che propone le chiavi esistenti e i loro valori noti
- Gestione raggruppata dei tag (macchine virtuali VMware e OpenIaaS, apparecchiature Bastion): presenza di ciascuna chiave sulla selezione e avviso prima di sostituire un valore esistente
- Elenco delle macchine virtuali e delle apparecchiature Bastion: i primi due tag visibili su ogni riga, elenco completo con un clic e filtro per tag al clic su un punto elenco

### [Ordini](/console/orders)
- Ordini: date dell'elenco, dell'export CSV e del dettaglio di un ordine nel formato della lingua della console

### [Metriche](/console/metrics/concepts)
- Schede host, datastore e Block Storage (VMware, OpenIaaS): grafici delle metriche visualizzati direttamente sulla scheda; il dettaglio di un Block Storage è suddiviso in schede Metriche e Dischi

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Scelta dell'archiviazione (creazione e distribuzione di macchina virtuale, aggiunta di disco, migrazione, replicazione, clonazione): un cluster di archiviazione (SDRS) con capacità nulla è grigio e non è più selezionabile
- Aggiunta di disco: il riepilogo visualizza l'archiviazione infine scelta
- Clonazione di una macchina virtuale: preselezione del cluster di archiviazione della macchina sorgente

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Aggiunta di disco: preselezione del Block Storage che ospita tutti i dischi della macchina virtuale
- Macchina virtuale spenta o sospesa: un aiuto spiega che non è associata a nessun host, nel filtro per host dell'elenco e nella scheda Informazioni

### [VM Instances](/public_cloud/vm_instances)
- Dimensione dei dischi: la dimensione massima è quella del tipo di archiviazione e non è più limitata a 2048 GiB

### [Rete](/network/network_overview)
- Propagazione di una rete dalla scheda Reti della pagina Calcolo (VMware, OpenIaaS): le reti già propagate sono grigie e non possono più essere selezionate

### [VPC](/network/vpc)
- Nuovo firewall VPC, in beta: attivazione dal dettaglio di un VPC, con il suo stato visualizzato nell'elenco dei VPC e nell'intestazione del VPC
- Firewall VPC: creazione di gruppi, servizi e politiche che autorizzano i flussi, con tutto rifiutato per impostazione predefinita, con una vista topologica delle regole e visite guidate
- Firewall VPC: stato di raggiungibilità di ciascuna IP statica e di ciascun adattatore di rete, con segnalazione delle IP pubbliche fatturate ma non raggiungibili
- Firewall VPC: permessi dedicati di lettura e scrittura, distinti da quelli del VPC
- Configurazione della registrazione PTR (DNS inverso) delle IP pubbliche
- Visualizzazione del PTR dell'IP pubblico associato nell'elenco delle IP statiche di una rete privata
- Possibilità di cancellare la descrizione di un'IP pubblica

### [Object Storage](/storage/oss)
- Scheda di un bucket: aiuti e pulsanti accessibili da tastiera e denominati per i lettori dello schermo
- Scadenza delle vecchie versioni: la FAQ precisa il comportamento quando il versioning è sospeso

### [Database gestiti](/databases_overview)
- Ripristino di un'istanza in una nuova istanza, a una data e un'ora del suo periodo di ripristino, dalla scheda Backup della scheda Informazioni; la scheda Backup viene rimossa

## v5.5.0 — 2026-11-30

### [Console — Organizzazione](/console/iam/concepts)
- Elenco dei tenant: apertura della console da un link esplicito in una nuova scheda
- Elenco dei tenant: accesso alla modifica dei prodotti cliccando sulla riga di un tenant attivo
- Elenco dei tenant: riorganizzazione del menu delle azioni con Copia UUID, Modifica prodotti e Accedi al tenant

### [Gestione dei costi](/console/billing/concepts)
- Report di consumo: selezione di un mese tra gli ultimi 24 mesi per evitare errori sui periodi che si sovrappongono a due mesi; il primo giorno del mese, il report si apre sul mese precedente

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- Blocco della cancellazione dell'ultimo host ESX di un cluster ancora associato a un cluster di archiviazione, con indicazione degli elementi da gestire

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- Possibilità di ordinare la cancellazione di un pool, con verifica dei prerequisiti e protezione delle risorse durante la cancellazione
- Segnalazione delle operazioni che richiedono di spostare previamente i nodi VPC ospitati su un pool

### [IaaS OpenSource — Backup](/iaas_opensource)
- Ripristino di un replica: precompilazione delle reti a partire dalle schede di rete della macchina sorgente
- Ripristino PRA: possibilità di conservare l'IP statico VPC della macchina sorgente, con avviso sul rischio di conflitto se entrambe le macchine funzionano simultaneamente

### [VM Instances](/public_cloud/vm_instances)
- Distinzione tra una zona temporaneamente non disponibile per manutenzione e un'esaurimento delle scorte
- Importazione di disco: possibilità di concedere gli accessi Console e VM Instances al bucket in un'unica fase
- Importazione di disco: sostituzione della stima del costo di archiviazione con un'informazione che spiega che la capacità reale del disco sarà nota solo dopo l'importazione

### [Bare Metal](/iaas_bare-metal)
- Azione Copia UUID accessibile anche senza permesso di gestione o di apertura della console del server

### [Rete](/network/network_overview)
- Visualizzazione dei server DNS e NTP degli accessi Internet Private Backbone, con possibilità di copiare i loro valori

### [VPC](/network/vpc)
- Visualizzazione della posizione dei nodi dei VPC dedicati, con la loro zona di disponibilità e il loro pool
- Possibilità di ordinare la migrazione di un nodo VPC verso un altro pool idoneo
- Identificazione delle IP statiche condivise tra una macchina OpenIaaS e la sua copia PRA

### [Object Storage](/storage/oss)
- Consultazione e configurazione della scadenza automatica delle vecchie versioni di un bucket
- Accesso agli elementi eliminati e alla cronologia delle versioni quando il versioning del bucket è sospeso

### [Marketplace](/marketplace)
- Distribuzione VMware: conservazione dell'immagine selezionata e delle associazioni di rete durante i passaggi avanti e indietro nell'assistente
- Distribuzione OpenIaaS: visualizzazione di un errore con possibilità di riprovare quando i dettagli di un'immagine non possono essere caricati

## v5.4.0 — 2026-11-24

### [Metriche](/console/metrics/concepts)
- Grafici delle metriche: le soglie di allarme sono ora tracciate in tratteggio

### [Database gestiti](/databases_overview)
- Nuovo prodotto Basi di dati, in beta e disponibile su attivazione: istanze gestite con le loro basi, account SQL, sorgenti di rete autorizzate, backup, ripristino e metriche

## v5.3.1 — 2026-11-23

### [VM Instances](/public_cloud/vm_instances)
- Aggiornamento dell'importazione di disco in base alla famiglia di istanze

## v5.3.0 — 2026-11-23

### [Console](/console)
- Rinnovamento: rifiniture visive delle modali, degli assistenti di creazione di macchina virtuale e del tunnel di ordinazione
- Selettori di risorse: cancellare la ricerca con la croce rivisualizza l'intero elenco
- Guest tools: il loro stato viene aggiornato automaticamente dopo l'avvio o il riavvio di una macchina virtuale (VMware, OpenIaaS, VM Instances)

### [Console — Attività](/console)
- Attività: cronologia più precisa delle azioni eseguite, ora consultabile dal dettaglio di un'attività
- Ogni utente può ora consultare le proprie attività e seguirne l'aggiornamento in tempo reale, senza permesso particolare; il permesso activity_read consente di consultare tutte le attività del tenant

### [Gestione dei costi](/console/billing/concepts)
- Report di consumo: nuova presentazione in tabella, con gruppi richiudibili per prodotto, ricerca ed export CSV

### [Ordini](/console/orders)
- Export CSV dell'elenco degli ordini, con in opzione gli indirizzi IP pubblici consegnati

### [Supporto](/console)
- Interventi: nuova presentazione raggruppata per giorno, con filtri per categoria e per stato, e la scelta del periodo

### [Metriche](/console/metrics/concepts)
- Scheda Macchine virtuali: nuova sotto-scheda Grafici (una curva per macchina virtuale), con filtro di date e filtri per macchina virtuale, host, cluster o pool (VMware, OpenIaaS)

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Aggiunta di un disco: il cluster di datastore (SDRS) della macchina virtuale è preselezionato
- Dashboard: il contatore « VM con indirizzi MAC duplicati » conta le macchine virtuali e non più le loro schede di rete

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Dashboard: il contatore « VM con indirizzi MAC duplicati » conta le macchine virtuali e non più le loro schede di rete

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- Calcolo: l'elenco degli host può essere ordinato per zona di disponibilità
- Cancellazione di un Block Storage: la console richiede che sia in manutenzione e che un altro Block Storage del pool rimanga attivo
- Cancellazione di un Block Storage: il pulsante Elimina si attiva non appena il nome inserito corrisponde, senza uscire dal campo

### [VM Instances](/public_cloud/vm_instances)
- Possibilità di importare un disco dall'Object Storage; se il bucket non autorizza ancora l'accesso di VM Instances, l'assistente consente di concederlo
- Scheda Informazioni: visualizzazione dello stato dei guest tools
- Quote: le etichette precisano che la quota si applica nel limite delle scorte disponibili, e che un'esaurimento delle scorte può verificarsi indipendentemente dalla vostra quota
- Le schede di una macchina virtuale sono nello stesso ordine nell'elenco e nel dettaglio
- Aggiornare una macchina virtuale ricarica la scheda visualizzata (schede di rete o snapshot)

### [VPC](/network/vpc)
- Ordine di VPC: l'offerta « Condiviso » è sempre disponibile, l'offerta « Dedicato » richiede un ambiente OpenIaaS

### [Object Storage](/storage/oss)
- Bucket privati o personalizzati: possibilità di concedere l'accesso alla Console e a VM Instances senza inserire i loro indirizzi IP
- Whitelist di un bucket: gli indiraggi aggiunti dalla piattaforma (accesso Cloud Temple, indirizzi gestiti) sono raggruppati per origine, a parte quelli che avete inserito

### [Marketplace](/marketplace)
- Creazione di una macchina virtuale dal Marketplace: un messaggio ricorda di cambiare la password dell'eventuale account predefinito dell'immagine, con un link alla sua scheda

## v5.2.0 — 2026-11-06

### [Console](/console)
- Elenco delle macchine virtuali: il pulsante di apertura della console torna direttamente su ogni riga, fuori dal menu delle azioni
- Console delle macchine virtuali: le azioni della barra degli strumenti sono raggruppate dietro un pulsante flottante, che si può spostare nella finestra
- Schede di rete (OpenIaaS, VM Instances): il messaggio di scarto di indirizzo IP nomina la rete privata e, per una macchina spenta, indica che l'indirizzo configurato sarà assegnato da DHCP al primo avvio
- Pagine Calcolo e Archiviazione (VMware, OpenIaaS): lo stato richiuso o espanso del menu dei cluster e dei pool è memorizzato per ogni pagina, e il menu richiuso indica la selezione corrente al passaggio del mouse
- Uscita dalla manutenzione di un datastore VMware o di un Block Storage OpenIaaS: bloccata finché una cancellazione è in corso sulla risorsa o uno dei suoi genitori (cluster, pool, zona di disponibilità)
- Filtro di date: un intervallo può coprire un solo giorno, regolando le ore di inizio e di fine
- Selettore di tenant: il tenant corrente è ora elencato e contrassegnato « Attuale »

### [Console — Attività](/console)
- Log: il filtro « Data di creazione » è ora identico nelle schede Recenti e Archiviati e consente di scegliere le ore

### [Console — Notifiche](/console)
- Possibilità di nascondere le notifiche di successo, dalla notifica stessa o dal profilo utente

### [Supporto](/console)
- Incidenti: aggiunta della paginazione

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Export CSV delle macchine virtuali: nuova colonna VLAN nelle informazioni dettagliate

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Modifica delle vCPU: il numero di vCPU non può più superare il numero di core del più piccolo host del pool, e sono proposte solo le valori di core per socket compatibili

## v5.1.0 — 2026-10-30

### [Console](/console)
- Nuovo tema « Sistema », che segue automaticamente la modalità chiara o scura del sistema operativo, applicato per impostazione predefinita quando nessun tema è stato scelto
- Copia dell'UUID dal menu delle azioni di ogni riga dell'elenco delle macchine virtuali
- Banner dei trasferimenti di file: barra di progresso allargata, titolo ed etichette adattate allo stato dei trasferimenti
- Export CSV dei grafici: date nel formato della lingua della console

### [Console — Organizzazione](/console/iam/concepts)
- Elenco dei tenant: il nome di un tenant in fase di creazione è ora conservato dopo un ricaricamento della pagina e visualizzato agli altri proprietari dell'organizzazione

### [Gestione dei costi](/console/billing/concepts)
- Il report di consumo diventa una scheda del Gestore dei costi, visualizzata da sola quando il monitoraggio dei costi non è attivato
- Visualizzazione del nome commerciale dei SKU nei grafici, nelle tabelle e nel report di consumo; il nome tecnico resta indicato nelle tabelle e nel report
- Filtri per prodotto, SKU e tenant sul grafico « Consumo mensile », applicati automaticamente al clic su una fetta di un grafico a torta dell'anteprima
- Colori assegnati a ciascun prodotto, SKU e tenant piuttosto che al loro rango nei grafici: i filtri non modificano più i colori
- Modalità Confronta: l'evoluzione sul periodo parte dal primo mese consumato e segnala i nuovi consumi

### [Ordini](/console/orders)
- Il menu Ordini è spostato sotto il Marketplace, dopo il Catalogo
- Selettori di tipi di ordine (zone di disponibilità, cluster, datastore, pool, block storage, server e volumi Bare Metal): visualizzazione del nome commerciale e della sua descrizione

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- Migrazione tra cluster: un fallimento della verifica di compatibilità non visualizza più un dettaglio tecnico

### [VM Instances](/public_cloud/vm_instances)
- Visualizzazione delle scorte limitate sui tipi di archiviazione, nell'elenco e, per il tipo selezionato, direttamente nel campo
- Dimensione di un disco: un superamento del massimo visualizza ora un errore che ne spiega la causa (limite del tipo di archiviazione o quota residua)

### [LLMaaS](/llmaas)
- Test di un modello: gli errori di invio, di trascrizione e di microfono visualizzano il messaggio del servizio o un'etichetta tradotta, anziché un codice tecnico

## v5.0.0 — 2026-10-15

### [Console](/console)
- Nuova console: rifacimento completo dell'interfaccia, con un nuovo design e un tema scuro
- Scelta del tema chiaro o scuro dal profilo, con anteprime
- Tour guidato della nuova console al primo accesso
- Possibilità di tornare alla versione precedente della console dalla finestra « Novità », finché resta disponibile
- Navigazione: i prodotti sono raggruppati in un'unica sezione, il Marketplace è posizionato sotto il Gestore dei costi e « Public Cloud » diventa « VM Instances »
- Menzione SecNumCloud nell'intestazione delle pagine dei prodotti qualificati
- I moduli in più passaggi non si chiudono più con un clic fuori dalla finestra
- Nuova pagina di dettaglio delle macchine virtuali VMware, OpenIaaS e VM Instances, che riunisce informazioni, consumo e ultime attività
- Menu di azioni su ogni riga dell'elenco delle macchine virtuali

### [Console — Attività](/console)
- Dettaglio delle attività arricchito con le risorse interessate man mano che avanzano

### [Gestione dei costi](/console/billing/concepts)
- Grafici a torta dell'anteprima cliccabili per accedere direttamente al dettaglio del consumo

### [Ordini](/console/orders)
- Nuova presentazione del dettaglio di un ordine

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- Pagine Compute e Storage ripensate: intestazione del cluster con il suo consumo e nuove schede host e datastore

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- Pagine Compute e Storage ripensate: intestazione del pool con il suo consumo e nuove schede host, block storage e zona di disponibilità

### [VM Instances](/public_cloud/vm_instances)
- Le informazioni di una macchina virtuale restano consultabili durante un'operazione in corso

### [Object Storage](/storage/oss)
- Esploratore file ripensato: struttura ad albero, pannello di dettaglio, trascinamento e monitoraggio dei trasferimenti nell'elenco
- Visualizzazione e ripristino dei file eliminati sui bucket versionati

### [Bastion](/bastion)
- Pulsante « Copia tutto » per il YAML di deploy nel dettaglio di un'appliance

### [Marketplace](/marketplace)
- Scheda di un elemento del Marketplace: indice e colonna di destra visibili durante lo scrolling

## v4.53.2 — 2026-10-23

### [Console](/console)
- Miglioramenti tecnici minori

## v4.53.1 — 2026-10-15

### [Console](/console)
- Miglioramenti tecnici minori

## v4.53.0 — 2026-10-14

### [Console](/console)
- Protezione dei trasferimenti file in corso in caso di scadenza della sessione: interruzione della ridirezione automatica, visualizzazione dell'avanzamento e possibilità di riconnettersi in una nuova scheda

### [Console — Organizzazione](/console/iam/concepts)
- Eliminazione di un tenant: l'istruzione di conferma viene ora visualizzata sopra il campo di inserimento

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- Possibilità di richiedere il riavvio di un host ESX dall'elenco degli host

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- Possibilità di richiedere il riavvio di un host XCP dall'elenco degli host, con un avviso di indisponibilità del pool quando è coinvolto l'ultimo host attivo

### [VM Instances](/public_cloud/vm_instances)
- Visualizzazione dei badge beta sulle famiglie di istanze e le classi di storage interessate
- Visualizzazione degli indicatori di disponibilità e di scorte basse in base alla famiglia, alla zona e allo storage selezionati, con disattivazione delle opzioni non disponibili
- Import di un disco dati VHD o VMDK dall'Object Storage del tenant, con selezione del file e monitoraggio dell'avanzamento
- Limitazione a 8 schede di rete per macchina virtuale, con indicazione del limite durante la creazione e l'aggiunta di una scheda
- Visualizzazione del prezzo dello storage e del costo stimato durante l'aggiunta di un disco, nonché del costo dopo l'estensione
- Identificazione delle macchine virtuali in errore tramite uno stato dedicato e aggiunta del filtro corrispondente
- Creazione, ripristino e modifica della politica di backup di una macchina virtuale: vengono proposte solo le politiche compatibili con la famiglia di istanze
- Ripristino di un backup: vengono proposte solo le famiglie di istanze verso cui il backup può essere ripristinato

## v4.52.2 — 2026-10-09

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- Possibilità di staccare l'ultimo cluster di storage da un cluster di hypervisor

## v4.52.0 — 2026-10-06

### [IaaS VMware — Backup](/iaas_vmware)
- Ripristino di una macchina virtuale i cui dischi sono distribuiti su più datastore: scelta di un datastore di destinazione per ogni datastore di origine

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Scheda Snapshots: identificazione del tipo di ogni snapshot (manuale, backup, replicazione, orfano)
- Ricollocazione di una macchina virtuale: possibilità di mantenere l'host di origine per migrare solo lo storage, ora utilizzabile su un pool mono-host

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- Host master: rimozione delle azioni di manutenzione e indicazione del percorso da seguire per la sua eliminazione (eliminazione del suo pool)
- Storage: messa in manutenzione e uscita dalla manutenzione di un Block Storage dalla console

### [IaaS OpenSource — Backup](/iaas_opensource)
- Report di backup: le esecuzioni di una politica sono ordinate per data di inizio, dalla più recente alla più antica

### [Marketplace](/marketplace)
- Deploy di un'immagine: precompilazione della configurazione cloud-init (user-data e configurazione di rete) fornita dall'immagine, modificabile prima del deploy

## v4.51.0 — 2026-09-18

### [Console — Organizzazione](/console/iam/concepts)
- Aggiunta di una colonna « Tipo » (SecNumCloud / Legacy) nell'elenco dei tenant
- Il preferito di un tenant viene ora indicato da un badge « Preferito » nell'elenco dei tenant

### [Identità e accessi (IAM)](/console/iam)
- Chiarimento dell'impatto della reregistrazione di un utente: la modale di conferma specifica che verrà inviato un nuovo e-mail di registrazione

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Invio delle scorciatoie da tastiera di sistema (Alt+Tab, ⌘, Esc…) alla console della macchina virtuale a schermo intero (API Keyboard Lock, browser Chromium)

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Chiarimento dell'avviso al spostamento di un disco virtuale: le macchine virtuali associate non vengono più indicate come sospese, solo alcune azioni sono temporaneamente non disponibili

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- Dettaglio di un pool: visualizzazione e gestione dei Block Storage da Compute, e degli host da Storage (schede incrociate)

## v4.50.0 — 2026-09-10

### [Console](/console)
- Aggiornamento delle unità di quota visualizzate (GiB)

### [Console — Organizzazione](/console/iam/concepts)
- Visualizzazione del monitoraggio della preparazione di un tenant alla sua creazione

### [Ordini](/console/orders)
- Aggiunta del comando di eliminazione di un IP pubblico VPC
- Aggiunta del comando di eliminazione di un IP Private Backbone

### [VPC](/network/vpc)
- Visualizzazione dello stato di configurazione e scelta di IP statico sulle operazioni di macchine virtuali
- Possibilità di scegliere una rete VPC e di configurarvi un IP statico in tutti i moduli che richiedono una configurazione di rete su una macchina virtuale (creazione, deploy, migrazione, ripristino, export)

## v4.49.3 — 2026-09-09

### [Bare Metal](/iaas_bare-metal)
- Aggiunta della colonna « Fabric » nella scheda di rete di un server Bare Metal

## v4.49.1 — 2026-09-03

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- L'azione « Associa un IP pubblico » della scheda « Schede di rete » è grigia quando la gateway del VPC non è abilitata

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- L'azione « Associa un IP pubblico » della scheda « Schede di rete » è grigia quando la gateway del VPC non è abilitata

### [VM Instances](/public_cloud/vm_instances)
- L'azione « Associa un IP pubblico » della scheda « Schede di rete » è grigia quando la gateway del VPC non è abilitata

## v4.49.0 — 2026-08-31

### [Console](/console)
- Avvio automatico del tutorial di benvenuto al primo accesso di un utente
- Rimozione delle notifiche di errore al caricamento della dashboard quando gli ambienti non sono provisionati

### [Console — Organizzazione](/console/iam/concepts)
- Visualizzazione del prezzo di attivazione di un tenant nella modale di creazione, in modalità Organizzazione

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Associazione e dissociazione di un IP pubblico dalla scheda « Schede di rete » di una macchina virtuale connessa a un VPC

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- Visualizzazione del tipo di blade anziché la sua descrizione nella « Classe » dei cluster

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Il numero di vCPU proposto al ridimensionamento di una macchina virtuale è ora limitato dalla sua capacità massima
- Associazione e dissociazione di un IP pubblico dalla scheda « Schede di rete » di una macchina virtuale connessa a un VPC

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- Visualizzazione del tipo di blade anziché la sua descrizione nella « Classe » dei pool

### [IaaS OpenSource — Backup](/iaas_opensource)
- Nota al ripristino che specifica che la macchina virtuale di origine non viene sostituita: viene creata una nuova macchina virtuale con data

### [VM Instances](/public_cloud/vm_instances)
- Nascondimento dei campi e messaggio esplicito quando nessun storage è disponibile, all'aggiunta e all'estensione di un disco
- Associazione e dissociazione di un IP pubblico dalla scheda « Schede di rete » di una macchina virtuale connessa a un VPC
- Possibilità di scegliere un template personalizzato (vCPU e RAM liberi, nei limiti della famiglia di istanze) alla creazione, al ripristino e al ridimensionamento di una VM Instance

### [Bare Metal](/iaas_bare-metal)
- Visualizzazione del tipo di blade anziché la sua descrizione nella « Classe » dei server Bare Metal

### [Rete](/network/network_overview)
- Riservazione di IP interco: blocco degli indirizzi di rete e di broadcast, e indicatore « Riservata » sugli IP riservati

### [VPC](/network/vpc)
- Il pulsante « Nuovo VPC » dell'elenco è ora grigio quando il limite di VPC è raggiunto

## v4.48.0 — 2026-08-13

### [Console](/console)
- Miglioramento della persistenza della scelta della lingua, ora legata al profilo utente

### [Console — Organizzazione](/console/iam/concepts)
- I prodotti di un tenant sono ora raggruppati in base al fatto che siano modificabili, non disattivabili o non disponibili, con il motivo del blocco

### [Gestione dei costi](/console/billing/concepts)
- La sezione Gestore dei costi non viene più visualizzata sulla dashboard Organizzazione quando l'organizzazione non ne è idonea
- Visualizzazione di una card di errore, anziché un costo nullo, quando il recupero dei consumi fallisce sulla dashboard Organizzazione
- Le righe del piano di supporto sono ora raggruppate sotto « Support » nel costo per tenant, anziché un tenant « Sconosciuto »

### [Ordini](/console/orders)
- Messaggio esplicito quando non c'è più spazio disponibile sufficiente per un tipo di storage, durante l'ordine di una zona di disponibilità o di un pool

### [Supporto](/console)
- Le descrizioni e i report post-incidente sono ora formattati (markdown) sulla pagina Incidenti
- I messaggi globali di supporto sono ora visualizzati in modalità Organizzazione

### [VM Instances](/public_cloud/vm_instances)
- Il costo stimato visualizzato durante la creazione di una VM Instance è ora mensile, su una base di 730 h/mese

### [VPC](/network/vpc)
- Il nome del VPC viene ora visualizzato davanti a quello della rete nei selettori di rete
- Il nome del VPC precede ora quello della rete nella scheda Adattatori di rete delle macchine virtuali
- Armonizzazione dei colori delle etichette di tipo di VPC (condiviso, dedicato) con quelli delle reti
- L'opzione VM Instances è ora disponibile dal modulo di associazione di un IP statico
- Gli adattatori di rete già associati a un IP statico sono ora grigi nel modulo di associazione

### [Object Storage](/storage/oss)
- Scelta dello stile di indirizzamento (path-style o virtual-hosted) durante la generazione di un link di condivisione di un file
- Avviso sui bucket il cui nome non è compatibile DNS: è possibile solo l'accesso path-style

### [Marketplace](/marketplace)
- Vengono ora proposte solo le zone di disponibilità compatibili con l'immagine selezionata durante il deploy dal Marketplace
- Il prezzo di un prodotto del Marketplace deployato come VM Instance indica ora che è calcolato in base a CPU, RAM e storage

### [Housing (Colocation)](/housing)
- Aggiunta dei tipi di interfaccia 1000BASE-SX e 10GBASE-SR alla riservazione di spazio in colocation

## v4.47.0 — 2026-07-30

### [Console](/console)
- La documentazione Swagger del modulo Ordini è ora disponibile

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Durante il deploy di una macchina virtuale, vengono ora proposti solo gli elementi deployabili del catalogo (OVF e modelli di macchina virtuale)

### [VM Instances](/public_cloud/vm_instances)
- Il costo stimato (orario) viene ora visualizzato durante la creazione di un'istanza, con il dettaglio per voce (vCPU, RAM, dischi)

### [VPC](/network/vpc)
- Durante l'ordine di un nuovo VPC, è ora possibile scegliere un deploy su un ambiente dedicato (la propria infrastruttura OpenIaaS) o su un ambiente condiviso (sotto riserva di un abbonamento al prodotto VM Instances)

### [Object Storage](/storage/oss)
- Le maiuscole vengono ora rifiutate nel nome di un bucket, in conformità alle regole di denominazione

### [Marketplace](/marketplace)
- È ora possibile deployare una VM Instance (Public Cloud) direttamente dalla scheda di un prodotto Marketplace

## 2026-07-27 — Database gestiti (Preview)

### [MariaDB gestito](/managed_mariadb)
- Il modello di deploy Distributed è rinominato MultiAZ
- I template di istanza arrivano ora fino a 6X-Large (32 vCPU e 128 Gio di memoria) e lo storage espandibile a caldo fino a 512 Gio
- Pubblicazione delle raccomandazioni di dimensionamento che spiegano la calibrazione dei parametri del motore, con un avviso sull'attivazione di `performance_schema` sotto il template X-Large
- Il ripristino a un istante dato non viene più proposto: i backup si basano ora sui backup fisici giornalieri e sugli export logici, senza archiviazione continua dei log delle transazioni

### [PostgreSQL gestito](/managed_postgresql)
- Nuova architettura basata sull'operatore Kubernetes CloudNative-PG e sul plugin di backup Barman Cloud
- Tre modelli di deploy: StandAlone in istanza singola, Replica con tre istanze replicate in modo asincrono con failover automatico, e Enterprise con tre istanze replicate in modo sincrono su almeno due nodi, la durabilità è garantita senza blocchi in caso di indisponibilità di un nodo
- Deploy dichiarativo tramite risorse personalizzate Kubernetes, utilizzabile tramite Terraform o Helm, e export nativo delle metriche verso Prometheus

## v4.46.0 — 2026-07-24

### [Console — Organizzazione](/console/iam/concepts)
- È ora possibile creare un tenant direttamente dalla pagina Tenants, selezionando i prodotti associati

### [Console — Attività](/console)
- I log di attività possono ora essere filtrati per modulo

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- L'indirizzo IP pubblico viene ora visualizzato nell'elenco delle interfacce di rete di una macchina virtuale collegata a un VPC
- Una scheda « Stato » è ora disponibile nei dettagli di una macchina virtuale, accessibile dall'elenco

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- È ora possibile ordinare una replica VMware tra zone di disponibilità

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- L'elenco delle interfacce di rete di una macchina virtuale collegata a un VPC visualizza ora l'indirizzo IP pubblico
- Una scheda « Stato » è ora disponibile nei dettagli di una macchina virtuale aperta dall'elenco

### [VM Instances](/public_cloud/vm_instances)
- L'indirizzo IP pubblico viene ora visualizzato nell'elenco degli adattatori di rete di un'istanza collegata a un VPC
- Una scheda « Stato » è ora disponibile nei dettagli di un'istanza, accessibile dall'elenco

### [Housing (Colocation)](/housing)
- Gli ordini di Colocation sono ora disponibili: prenotazione dello spazio, installazione e rimozione di attrezzature
- Gli ordini di Colocation per interventi sono ora disponibili: assistenza tecnica e smart hands
- Gli ordini di Colocation per cablaggio e decablaggio (CPE) sono ora disponibili
- Gli ordini di Colocation non supportati dalla console sono ora chiaramente segnalati, con un invito a contattare il supporto

## v4.45.5 — 2026-07-23

### [VM Instances](/public_cloud/vm_instances)
- La creazione di un'istanza si basa ora sulla selezione di un'immagine di sistema, che sostituisce i modelli

## v4.45.4 — 2026-07-22

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Durante la configurazione dei core per socket di una macchina virtuale OpenIaaS, la topologia del processore (numero di socket e core per socket) viene ora visualizzata esplicitamente

### [LLMaaS](/llmaas)
- L'importo minimo di credito LLMaaS è stato modificato; consulta il [catalogo tariffario ufficiale Cloud Temple](https://www.cloud-temple.com/nos-tarifs-publics/).

## v4.45.3 — 2026-07-21

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Durante il deployment di una macchina virtuale, un messaggio « Nessun modello disponibile » viene ora visualizzato quando il catalogo è vuoto

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Durante il deployment di una macchina virtuale, un messaggio « Nessun modello disponibile » viene ora visualizzato quando il catalogo è vuoto

## v4.45.2 — 2026-07-17

### [Console](/console)
- Miglioramenti tecnici minori

## v4.45.0 — 2026-07-10

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Durante un'operazione bloccante, le macchine virtuali visualizzano ora uno stato esplicito: backup, snapshot o ripristino in corso
- La modifica del CPU si adatta ora all'opzione di aggiunta CPU a caldo (CPU hot add) e allo stato della macchina virtuale

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Durante un'operazione bloccante, le macchine virtuali visualizzano ora uno stato esplicito (backup, snapshot o ripristino in corso)
- I dettagli di una macchina virtuale presentano ora un riepilogo dell'utilizzo (CPU, RAM, storage)

### [VM Instances](/public_cloud/vm_instances)
- Le istanze visualizzano ora uno stato esplicito (backup, snapshot o ripristino in corso) durante un'operazione bloccante
- Le metriche di utilizzo istantaneo (CPU, RAM, storage) vengono ora visualizzate per ogni istanza
- L'unicità del nome viene ora controllata sia alla creazione che al ripristino di un'istanza

### [Rete](/network/network_overview)
- Durante un ordine che comporta una fase di propagazione, le nuove reti vengono create solo alla validazione finale dell'ordine

## v4.44.2 — 2026-07-03

### [VM Instances](/public_cloud/vm_instances)
- Il tipo di rete (backbone privato) viene ora visualizzato sugli adattatori di rete di un'istanza, anche senza la funzionalità VPC

## v4.44.1 — 2026-07-02

### [Console](/console)
- Miglioramenti tecnici minori

## v4.44.0 — 2026-07-02

### [Ordini](/console/orders)
- Le azioni di provisioning dell'infrastruttura tengono ora conto dei ruoli di business (calcolo, rete, VPC, bare metal…) in aggiunta ai diritti di ordine

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Il monitoraggio dell'invio dei file ISO e OVF è stato migliorato ed è ora possibile annullare un invio in corso

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Il monitoraggio dell'invio dei file ISO e XVA è stato migliorato ed è ora possibile annullare un invio in corso

### [VM Instances](/public_cloud/vm_instances)
- Le dimensioni del disco non accettano più valori decimali, sia alla creazione di un'istanza che all'aggiunta o all'estensione di un disco

### [VPC](/network/vpc)
- Dalla scheda di rete di una macchina virtuale associata a una rete VPC, è ora possibile accedere direttamente al VPC interessato (VMware, OpenIaaS e VM Instances)
- Alcuni ordini VPC possono ora essere eseguiti in parallelo: aggiunta di un gateway durante la creazione di una rete privata (e viceversa), e più eliminazioni simultanee di reti private

## 2026-06-30 — API Metriche

### [Metriche](/console/metrics/concepts)
- Un token di accesso può ora verificare la disponibilità del servizio di metriche tramite l'endpoint API `HEAD /v1/configuration`

## v4.43.0 — 2026-06-30

### [Console](/console)
- I selettori di rete distinguono ora visivamente le reti VPC e Backbone privato
- Un tutorial interattivo è ora disponibile nella pagina Utenti

### [Console — Attività](/console)
- È ora possibile consultare i dettagli di un'attività espandendone la riga negli elenchi Recenti e Archiviati
- Ogni attività dispone ora di una pagina di dettaglio dedicata, accessibile tramite link diretto
- I dettagli di un'attività sono ora accessibili dalle notifiche di successo e di errore
- È ora possibile consultare il JSON completo di un'attività, copiarlo o scaricarlo
- L'elenco delle attività archiviate può ora essere ordinato per data di creazione

### [Ordini](/console/orders)
- La visualizzazione della progressione di un ordine è stata ripensata

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- I dettagli di una macchina virtuale vengono ora visualizzati in una nuova vista
- Durante la modifica a caldo, la coerenza tra CPU e core per socket viene controllata: vengono visualizzati degli avvisi e i valori non validi non vengono accettati

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- È ora possibile richiedere l'eliminazione di un ambiente IaaS

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Una nuova vista di dettaglio è disponibile per le macchine virtuali
- È ora possibile filtrare l'elenco delle macchine virtuali per zona di disponibilità (AZ)

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- La pagina di uno Storage Repository visualizza ora la data di acquisizione dello snapshot di un disco

### [VM Instances](/public_cloud/vm_instances)
- I dettagli di un'istanza vengono visualizzati in una nuova vista
- Il pulsante « Avvia un backup ora » è ora disabilitato quando il backup non è disponibile

### [VPC](/network/vpc)
- La descrizione dell'indirizzo IP pubblico viene ora visualizzata durante la sua associazione a una rete privata

### [Object Storage](/storage/oss)
- È ora possibile aggiungere una descrizione agli indirizzi IP autorizzati (whitelist) di un bucket

## v4.42.0 — 2026-06-22

### [Console](/console)
- La sezione « Privacy » è stata aggiornata

### [Object Storage](/storage/oss)
- La disponibilità del certificato TLS wildcard per l'accesso S3 in host-style viene ora indicata
- È ora possibile caricare un file su S3 da un URL pre-firmato
- È ora possibile attivare il versioning su un bucket
- È ora possibile gestire le versioni di un file

## v4.41.1 — 2026-06-11

### [Ordini](/console/orders)
- Il massimo disponibile durante l'ordine di un Block Storage è stato aggiornato

## v4.41.0 — 2026-06-08

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- I messaggi relativi agli stock sono ora più precisi durante l'ordine di hypervisor o l'aumento della RAM di un cluster

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Durante l'aggiunta di un disco esistente a una macchina virtuale, l'UUID del disco viene ora visualizzato quando più dischi hanno lo stesso nome

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- Un avviso viene ora visualizzato durante la richiesta di aggiornamento dell'host master di un pool

### [VPC](/network/vpc)
- L'ordine di un VPC richiede ora che una zona di disponibilità OpenIaaS sia stata deployata

## 2026-06-06 — Server MCP della Console

- Risorsa di aiuto per l'autenticazione che descrive l'ottenimento di un token di accesso personale e il formato di header atteso; gli errori di autenticazione indicano ora la causa e la procedura da seguire
- Modifica di configurazione con impatto: l'URL dell'API inserita nella configurazione del server deve ora includere il segmento `/api`, da aggiornare prima del deployment di questa versione per evitare errori 404. L'URL viene controllata all'avvio e l'infrastruttura di chiavi pubbliche private è supportata

## 2026-06-05 — Server MCP della Console

- Consultazione del nome e della versione del server deployato

## v4.40.0 — 2026-06-02

### [Console](/console)
- Un percorso di benvenuto interattivo è ora disponibile

### [Console — Organizzazione](/console/iam/concepts)
- Il gestore dei costi è ora disponibile nella vista organizzazione
- La vista organizzazione beneficia ora di una visualizzazione dedicata

### [Ordini](/console/orders)
- La fase di rete non viene più visualizzata negli ordini quando è abilitato solo il prodotto VPC

### [Supporto](/console)
- I piani e i contatti di supporto sono stati aggiornati

### [Ticket di supporto](/console)
- Le funzionalità di managed service sono state rimosse dai ticket di supporto

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Le funzionalità della libreria di contenuti pubblici sono state rimosse

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Il valore predefinito della fase CloudInit è stato aggiornato per i deployment OpenIaaS dalla Marketplace
- L'invio di caratteri speciali dalla clipboard della console di una macchina virtuale è stato migliorato

### [Rete](/network/network_overview)
- È ora possibile eliminare la descrizione di un indirizzo IP
- È ora possibile compilare il campo `description` durante la creazione di una rete virtuale
- È ora possibile compilare il campo `description` durante la modifica di una rete virtuale

### [VPC](/network/vpc)
- La descrizione di un IP flottante VPC viene ora visualizzata
- È ora possibile modificare la descrizione di un IP flottante VPC

## 2026-05-25 — Server MCP della Console

- Ogni rifiuto di autorizzazione indica ora il prodotto interessato e il nome esatto dell'autorizzazione da abilitare sul token di accesso personale

## 2026-05-24 — Server MCP della Console

- Gestione del supporto da un agente: elenco e dettagli dei ticket, creazione, commento, chiusura, consultazione delle manutenzioni pianificate e delle loro categorie, incidenti del tenant e incidenti della piattaforma
- Opzione di distruzione dopo l'avvio sul deployment dalla Marketplace
- Percorso guidato di deployment di una macchina virtuale Linux
- Risorse consultabili direttamente: glossario dei termini IaaS OpenSource, topologia di un pool che riunisce host, repository di storage, reti e indicatori in un'unica lettura, e catalogo Marketplace filtrato sull'IaaS OpenSource

## 2026-05-23 — Server MCP della Console

- Percorso del catalogo Marketplace con filtri, e schede tecniche IaaS OpenSource (XVA) e VMware (OVF) che dettagliano processori, memoria, dischi e nomi esatti delle interfacce di rete
- Deployment di una macchina virtuale IaaS OpenSource da un elemento del catalogo, idempotente per nome
- Controllo dell'alimentazione delle macchine virtuali IaaS OpenSource — accensione, spegnimento, riavvio, pausa, sospensione e ripresa — idempotente per stato
- Monitoraggio delle operazioni lunghe tramite le attività

## 2026-05-22 — Server MCP della Console

- Consultazione estesa dell'IaaS OpenSource: pool, host, macchine virtuali, snapshot, adattatori di rete con rilevamento degli indirizzi MAC in duplicato, dischi virtuali e stato di replica, tutte queste operazioni in sola lettura
- Filtri applicabili lato server sull'insieme di questi elenchi

## v4.39.2 — 2026-05-22

### [Rete](/network/network_overview)
- È ora possibile eliminare il record PTR di un indirizzo IP pubblico o di un indirizzo IP di interconnessione

## v4.39.1 — 2026-05-20

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Le regole di denominazione degli snapshot di macchina virtuale sono state modificate

### [Bare Metal](/iaas_bare-metal)
- È ora possibile modificare la descrizione di una blade

### [Rete](/network/network_overview)
- È ora possibile modificare il record PTR di un indirizzo IP di interconnessione

## v4.39.0 — 2026-04-23

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- I dischi esistenti vengono ora visualizzati durante l'aggiunta di un nuovo disco
- Durante lo spostamento (vMotion) di una macchina virtuale in modalità « solo risorsa di calcolo », è ora possibile scegliere un cluster

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- I dischi esistenti vengono ora visualizzati durante l'aggiunta di un nuovo disco

### [VM Instances](/public_cloud/vm_instances)
- L'elenco delle VM Instances può ora essere esportato in formato CSV
- La visualizzazione della frequenza di una politica di backup è stata rivista

### [Bare Metal](/iaas_bare-metal)
- La selezione delle reti è ora obbligatoria durante la propagazione di una rete su un Bare Metal

## 2026-04-20 — Database gestiti (Preview)

### [MariaDB gestito](/managed_mariadb)
- Pubblicazione dei parametri motore associati a ogni template di istanza: `innodb_buffer_pool_size`, `innodb_buffer_pool_instances`, `max_allowed_packet` e `table_open_cache`
- Revisione dei template di istanza: il limite è ridotto a 3X-Large (8 vCPU e 32 Gio di memoria) e lo storage massimo estendibile a caldo passa da 512 Gio a 128 Gio

### [PostgreSQL gestito](/managed_postgresql)
- Pubblicazione dei parametri motore associati a ogni template di istanza: `shared_buffers`, `effective_cache_size`, `work_mem` e `max_connections`
- Revisione dei template di istanza: il limite è ridotto a 3X-Large (8 vCPU e 32 Gio di memoria) e lo storage massimo estendibile a caldo passa da 512 Gio a 128 Gio

## v4.38.1 — 2026-04-18

### [VM Instances](/public_cloud/vm_instances)
- Le reti proposte vengono ora filtrate sia alla creazione di un'istanza che alla modifica di un adattatore di rete

## v4.38.0 — 2026-04-17

### [Identità e accessi (IAM)](/console/iam)
- Sei nuove autorizzazioni sono disponibili: `billing_read`, `vpc_read`, `vpc_write`, `public_cloud_vm_instances_read`, `public_cloud_vm_instances_management` e `public_cloud_vm_instances_console_access`
- Il nome del prodotto interessato viene ora visualizzato in testa alla descrizione di ogni autorizzazione

### [Gestione dei costi](/console/billing/concepts)
- L'interfaccia del gestore dei costi è stata migliorata
- L'unità visualizzata nei grafici di consumo è stata aggiornata

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Durante il deployment di una macchina virtuale, la fase di selezione di un'immagine dalla Marketplace è stata rivista

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- È ora possibile alternare la visualizzazione della pagina catalogo tra griglia e tabella
- Il passaggio di selezione di un'immagine Marketplace durante il deployment di una macchina virtuale è stato aggiornato

### [VM Instances](/public_cloud/vm_instances)
- Il dashboard mostra ora l'utilizzo delle quote VM Instances
- Una nuova pagina presenta l'elenco delle VM Instances
- È ora possibile creare una nuova istanza
- È ora possibile consultare e gestire i dischi, gli adattatori di rete e gli snapshot di un'istanza
- È ora possibile aggiornare le capacità di un'istanza e modificarne lo stato
- È ora possibile accedere alla console di un'istanza

### [LLMaaS](/llmaas)
- La visualizzazione dei prezzi nella vista di consumo e il modulo di ricarica di credito sono stati aggiornati

## 2026-04-15 — Database gestiti (Preview)

### [MariaDB gestito](/managed_mariadb)
- Apertura in Preview di MariaDB Gestito: modelli StandAlone e Distributed in cluster a tre nodi dietro un proxy, archiviazione replicata su tre zone di disponibilità e impegno di disponibilità del 99,9 %

### [PostgreSQL gestito](/managed_postgresql)
- Apertura in Preview di PostgreSQL Gestito: modelli StandAlone e Distributed in cluster a tre nodi dietro un proxy, replicazione sincrona multi-zona senza perdita di dati e ripristino a un istante specifico

## v4.37.0 — 2026-04-02

### [Gestione dei costi](/console/billing/concepts)
- Aggiunta dell'importo previsionale sulla pagina di consumo per il grafico e la tendenza
- Miglioramento visivo in caso di errore o dati insufficienti sul consumo del mese corrente

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Miglioramento del modulo per deployare una macchina virtuale da un elemento del catalogo
- Aggiunta della possibilità di cambiare il tipo di visualizzazione (griglia o tabella) dalla pagina catalogo

## v4.36.0 — 2026-03-27

### [Console](/console)
- Aggiornamento dei grafici di metriche e consumo

### [Gestione dei costi](/console/billing/concepts)
- Aggiunta della pagina gestore dei costi
- Possibilità di visualizzare i costi del mese corrente
- Possibilità di visualizzare i costi su un intervallo di date e confrontare le tendenze

### [Ordini](/console/orders)
- Blocco del deprovisioning di un cluster di hypervisor quando un cluster di archiviazione è associato

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- Aggiunta di filtri e ordinamenti sull'elenco dei dischi dai dettagli di un Block Storage

### [VPC](/network/vpc)
- Miglioramento dell'interfaccia sul caricamento dei dati nei moduli

## v4.35.4 — 2026-03-18

### [Console](/console)
- Miglioramento della riconnessione ai websockets

### [Supporto](/console)
- Aggiunta di una soluzione di backup per la creazione di un ticket di supporto quando i websockets sono disconnessi

## v4.35.3 — 2026-03-17

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Aggiornamento del recupero dei dischi durante il caricamento dei replica dalla scheda Replicazione

## v4.35.0 — 2026-03-11

### [Ordini](/console/orders)
- Aggiunta dell'ordine di eliminazione di un mapping cpool/spool
- Aggiunta dell'ordine di deprovisioning di rete privata VPC
- Modifiche sull'ordine di deprovisioning di un volume Bare Metal, è ora possibile ordinare l'eliminazione dall'elenco dei volumi
- Aggiunta dell'ordine di eliminazione di mapping volume Bare Metal
- Aggiunta dell'ordine di deprovisioning di VPC
- Blocco del deprovisioning di un datastore se è l'ultimo di un datastore cluster

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Possibilità di aggiungere un limite di RAM su una macchina virtuale

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- Aggiornamento del multi vMotion VMware per consentire lo spostamento delle VM da un cluster all'altro

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- Aggiunta della possibilità di aggiornare un host
- Visualizzazione delle informazioni sugli aggiornamenti di un host

### [Rete](/network/network_overview)
- Disattivazione del pulsante di eliminazione della propagazione di rete quando nessuna propagazione è consegnata

### [LLMaaS](/llmaas)
- Visualizzazione del consumo raggruppato per tipo di token

## v4.34.0 — 2026-02-18

### [Console](/console)
- Aggiornamento maggiore del motore di rendering dell'applicazione
- I menu VMware e OpenIaaS non vengono visualizzati quando è abilitato solo il modulo metriche

### [Metriche](/console/metrics/concepts)
- Possibilità di esportare in CSV dalle pagine Metriche VMware e OpenIaaS

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Durante uno spostamento di macchina virtuale non è possibile selezionare lo stesso host di destinazione dell'host attuale della macchina virtuale
- Aggiunta del pulsante 'Nuovo catalogo' sulla pagina Catalogo VMware

## 2026-02-04 — Server MCP della Console

- Consultazione dei modelli di macchine virtuali, delle reti, degli host e dei depositi di archiviazione IaaS OpenSource

## 2026-02-03 — Server MCP della Console

- Messa a disposizione del server MCP (Model Context Protocol) della Console, autenticato tramite token di accesso personale
- Consultazione e controllo delle macchine virtuali VMware da un agente: elenco, dettagli, datacenter virtuali, accensione e spegnimento

## v4.33.0 — 2026-01-21

### [Ordini](/console/orders)
- Aggiunta dell'ordine di eliminazione di una propagazione di rete su OpenIaaS

### [Metriche](/console/metrics/concepts)
- Aggiunta di filtri per le pagine di metriche VMWare e OpenIaaS

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Aggiunta della pagina di metriche 'Macchine Virtuali'
- Aggiunta della pagina dei dettagli delle metriche per ogni VM

## v4.32.0 — 2026-01-14

### [Supporto](/console)
- Aggiornamento della modale di chiusura di un ticket di supporto

### [IaaS VMware — Backup](/iaas_vmware)
- Durante l'assegnazione di una politica di backup su un disco, viene ora proposto di inventariare il disco se non è riconosciuto dalla soluzione di backup

### [Bare Metal](/iaas_bare-metal)
- L'eliminazione di un volume BFS su un Bare Metal è ora bloccata, il volume verrà eliminato all'eliminazione del Bare Metal
- Durante l'ordine di un Bare Metal, il primo volume viene ora rinominato 'volume BFS'

## v4.31.0 — 2026-01-07

### [IaaS VMware — Backup](/iaas_vmware)
- Aggiornamento delle spiegazioni tooltip sulle opzioni disponibili durante il ripristino di una macchina virtuale

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Gli snapshot associati alle politiche di backup sono ora visibili
- Visualizzazione dell'Host associato alla posizione di archiviazione di un ISO durante l'upload e dalla pagina catalogo

### [Object Storage](/storage/oss)
- Visualizzazione di una card esplicativa dalla scheda MPU incompleti quando l'IP della Console non è autorizzato impedendo la visualizzazione della scheda

### [Marketplace](/marketplace)
- Visualizzazione della card di errore durante l'accesso a una pagina della marketplace non esistente

## v4.30.1 — 2025-12-16

### [Console](/console)
- Miglioramento della visualizzazione di errori vuoti mostrando per impostazione predefinita lo status HTTP restituito

## v4.30.0 — 2025-12-12

### [VPC](/network/vpc)
- Possibilità di associare un'IP statica a un indirizzo MAC personalizzato

### [LLMaaS](/llmaas)
- Sulle metriche di consumo, filtraggio delle serie con valori pari a 0

## v4.29.0 — 2025-12-09

### [VPC](/network/vpc)
- Miglioramento della sincronizzazione delle azioni sulle pagine VPC
- Aggiunta dell'associazione di un'IP statica a un'IP pubblica dall'elenco delle IP statiche

### [Archiviazione](/storage/oss)
- Aggiunta degli MPU incompleti dalla pagina di un bucket
- Possibilità di eliminare un MPU incompleto

## v4.28.0 — 2025-11-21

### [Console](/console)
- Aggiunta della possibilità di visualizzare messaggi informativi globali visibili nell'intera applicazione

### [Ordini](/console/orders)
- Possibilità di ordinare un'aggiunta di credito LLMaaS per il tenant
- Possibilità di ordinare un VPC
- Possibilità di ordinare una rete privata in un VPC
- Possibilità di ordinare un'IP pubblica per il prodotto VPC
- Possibilità di attivare la gateway per un VPC
- Aggiunta della possibilità di ordinare l'eliminazione di un tenant

### [Metriche](/console/metrics/concepts)
- Miglioramento della visualizzazione dei tooltip sui grafici di metriche: è ora possibile fare clic su un punto per fissare il tooltip e consultare l'insieme dei dati

### [Rete](/network/network_overview)
- Raggruppamento delle pagine Reti e Internet sotto un unico prodotto: Backbone privato
- Aggiunta della gestione della registrazione PTR durante la modifica di un'IP pubblica
- Blocco della condivisione per alcuni tipi di rete

### [VPC](/network/vpc)
- Integrazione del prodotto VPC
- Aggiunta di una pagina che elenca i VPC
- Aggiunta di una pagina Dettagli di un VPC
- Possibilità di gestire le reti private, le IP pubbliche e la gateway di un VPC
- Possibilità di associare un'IP statica di una rete privata VPC a un adattatore di rete VMware o OpenIaaS
- Possibilità di associare un'IP statica con un'IP pubblica di un VPC

### [LLMaaS](/llmaas)
- Aggiunta di una scheda Fatturazione sulla pagina LLMaaS per i tenant con il prepagato attivato
- Visualizzazione del credito residuo per i tenant in modalità prepagata, sul dashboard e dalla scheda Fatturazione

## v4.27.0 — 2025-11-12

### [Ordini](/console/orders)
- Aggiunta di una verifica relativa allo stock disponibile durante l'ordine di risorse
- Aggiunta di un filtro per tipo di ordine e per prodotto sull'elenco degli ordini

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Miglioramento della console delle macchine virtuali. Migliore gestione della tastiera e aggiunta di un clipboard

### [IaaS VMware — Backup](/iaas_vmware)
- Aggiunta di un'alerta sul dashboard per i VSnap di backup SPP con un'occupazione troppo elevata

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Miglioramento della console delle macchine virtuali. Migliore gestione della tastiera e aggiunta di un clipboard

### [Marketplace](/marketplace)
- Aggiunta della possibilità di visualizzare i dettagli tecnici di un'immagine

## v4.26.5 — 2025-11-04

### [Console](/console)
- Miglioramento della dimensione dei grafici del dashboard durante il ridimensionamento della finestra

## v4.26.3 — 2025-10-31

### [Metriche](/console/metrics/concepts)
- Modifica del nome delle esportazioni di metriche presentate nei grafici

## v4.26.0 — 2025-10-22

### [Console](/console)
- Aggiunta di un pulsante per copiare l'UUID del perimetro attuale dal profilo utente
- Rifacimento completo del Dashboard
- Aggiunta di una riconnessione automatica al tracciamento attività quando la connessione è interrotta

### [Ordini](/console/orders)
- Aggiornamento dei moduli d'ordine per aggiungerli alle diverse pagine interessate (esempio nuovo Datastore dalla pagina Archiviazione)

### [Supporto](/console)
- Aggiunta dell'indirizzo email della persona che ha chiuso il ticket nella valutazione del ticket di supporto

### [Metriche](/console/metrics/concepts)
- Rifacimento del recupero delle metriche VMware, l'URL della pagina è ora /iaas/metrics
- Aggiunta di una scheda metriche di infrastruttura VMware sul Calcolo
- Aggiunta di una scheda metriche di infrastruttura VMware sull'Archiviazione
- Aggiunta di una pagina metriche per OpenIaaS
- Aggiunta di una scheda metriche di infrastruttura OpenIaaS sul Calcolo
- Aggiunta di una scheda metriche di infrastruttura OpenIaaS sull'Archiviazione

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Aggiunta delle nuove chiavi extra_config (guestinfo.metadata, guestinfo.metadata.encoding, guestinfo.userdata, guestinfo.userdata.encoding)
- Blocco della selezione di un hostcluster senza host attivo
- Durante la creazione di una macchina virtuale VMware la scelta del vCenter viene ora effettuata in base alla zona di disponibilità selezionata
- Aggiunta di limiti su nomi e descrizioni durante l'upload di un file su VMware

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Durante l'aggiunta di un disco OpenIaaS, le archiviazioni non appartenenti al Pool della macchina virtuale sono ora filtrate
- Durante uno snapshot, l'opzione per catturare la memoria è ora deselezionata per impostazione predefinita

### [IaaS OpenSource — Backup](/iaas_opensource)
- Aggiunta della possibilità di eseguire un backup dalla scheda backup di una macchina virtuale OpenIaaS

### [Rete](/network/network_overview)
- Rimozione del vincolo che impediva la selezione di più tipi di rete sulla pagina delle reti virtuali

### [Object Storage](/storage/oss)
- Ottimizzazione del recupero dei file di un bucket

### [PaaS OpenShift](/paas_openshift)
- Aggiunta di una pagina che elenca i cluster OpenShift
- Aggiunta di una pagina dettagli di un cluster OpenShift

### [Marketplace](/marketplace)
- Aggiunta di un filtro per UUID e possibilità di copiare l'UUID di un elemento

## v4.25.0 — 2025-10-16

### [Marketplace](/marketplace)
- Aggiornamento dell'utilizzo della configurazione avanzata e delle proprietà OVF durante il deployment di una macchina virtuale VMware

## v4.24.0 — 2025-09-24

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Possibilità di deployare un'immagine di macchina virtuale dall'elenco delle macchine virtuali

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Possibilità di deployare un'immagine di macchina virtuale dall'elenco delle macchine virtuali

### [Rete](/network/network_overview)
- Aggiunta di una validazione per bloccare l'eliminazione della condivisione di una rete se la rete è propagata in un altro Tenant

### [Marketplace](/marketplace)
- Aggiunta del prodotto Marketplace
- Aggiunta di una pagina che elenca le soluzioni disponibili nel catalogo
- Aggiunta di una pagina per consultare i dettagli di una soluzione
- Possibilità di deployare un'immagine di macchina virtuale su un ambiente OpenIaaS o VMware dai dettagli di una soluzione
- Possibilità di contattare un partner per una soluzione di servizi gestiti

## v4.23.0 — 2025-09-12

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Aggiunta del supporto per 4 nuovi valori extra-config

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Non visualizzare l'alerta HA sulle VM interessate quando l'ISO locale non è montato
- Durante l'aggiunta o il ridimensionamento di un disco, indicare se il SR associato è utilizzato per una configurazione di replicazione

### [IaaS OpenSource — Backup](/iaas_opensource)
- Aggiunta del nome dell'AZ sul report di backup

### [Object Storage](/storage/oss)
- Aggiornamento delle informazioni relative al ciclo di vita di un bucket

### [LLMaaS](/llmaas)
- Aggiunta del prodotto LLMaaS
- Aggiunta dell'elenco dei modelli disponibili
- Aggiunta dell'elenco delle chiavi API con possibilità di crearne
- Aggiunta del consumo per modelli e per chiavi
- Aggiunta dei dettagli di un modello
- Possibilità di testare un modello

## v4.22.1 — 2025-09-10

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Modifica delle alerte relative alla configurazione del formato del disco scelto, durante un vMotion che include lo storage

## v4.22.0 — 2025-09-02

### [Ordini](/console/orders)
- Aggiunta dell'ordine di eliminazione di una propagazione di rete dalla pagina di tutti gli ordini, l'insieme degli ordini disponibili è ora accessibile da questa pagina

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Aggiornamento delle condizioni sul cambio del formato del disco durante lo spostamento di una macchina virtuale e aggiunta di informazioni sul formato del disco attuale durante una configurazione per disco

## v4.21.0 — 2025-08-22

### [Console](/console)
- Aggiornamento della visualizzazione quando nessun dato è stato creato/provisionato o quando si verifica un errore durante l'ottenimento delle informazioni.

### [Supporto](/console)
- Apertura delle modali di supporto con il servizio associato pre-selezionato
- Aggiunta di un badge nel menu e nella navbar quando un ticket di supporto richiede una risposta

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Aggiunta della possibilità di esportare in CSV l'elenco delle repliche VMware
- Miglioramento del slider di selezione della RAM su alcuni ordini
- Aggiunta della gestione delle opzioni Static differed and immediate per il vMotion

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- Blocco dell'eliminazione di un cluster non vuoto o con host/datastore non in manutenzione

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Aggiunta della possibilità di esportare in CSV l'elenco delle repliche OpenIaaS e delle politiche associate
- Aggiunta di dettagli sugli strumenti utilizzati dalle macchine virtuali (pvDrivers, managementAgent e tools)
- Aggiunta di verifiche per l'alta disponibilità (HA)

### [Rete](/network/network_overview)
- Modifica della selezione di un indirizzo IPv4 con un elenco disponibile

## v4.20.0 — 2025-07-29

### [Ordini](/console/orders)
- Aggiunta di informazioni riguardanti le scorte limitate e l'esaurimento delle risorse di calcolo durante l'ordine di una nuova zona di disponibilità

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Aggiunta di un'opzione VMware Tools per sincronizzare l'ora con l'host
- Aggiornamento delle condizioni sulla crittografia di una macchina virtuale

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Rimozione delle informazioni di ultima esecuzione delle politiche di replica che causavano lentezze
- Gestione del TX checksumming per gli adattatori di rete
- Aggiunta di un avviso sulla replica OpenIaaS se il numero di AZ è inferiore a 2
- Aggiunta dell'alta disponibilità (HA) per i pool e le macchine virtuali

## v4.19.0 — 2025-07-24

### [Ordini](/console/orders)
- Aggiornamento dell'ordine di IP pubbliche con la possibilità di ordinare un prefisso IPv6
- Aggiornamento della visualizzazione degli ordini disponibili quando nessun ambiente è stato provisionato

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Aggiunta di un filtro replica sull'elenco delle macchine virtuali
- Aggiornamento della modale di creazione di una macchina virtuale

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Aggiunta di un filtro replica sull'elenco delle macchine virtuali

### [Rete](/network/network_overview)
- Aggiornamento della pagina Internet con l'aggiunta della gestione degli IPv6

## v4.18.0 — 2025-07-15

### [Console](/console)
- Aggiornamento della visualizzazione quando nessun dato è stato creato/provisionato o quando si verifica un errore durante il recupero delle informazioni.

### [Ordini](/console/orders)
- Aggiornamento delle fasi internet durante l'ordine di una nuova zona di disponibilità o di un nuovo pool

### [Supporto](/console)
- Aggiunta di un servizio di sicurezza per ogni prodotto durante la creazione di un ticket di supporto

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Aggiunta di un link da un ISO montato su un controller all'elemento corrispondente nel catalogo

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Aggiunta di una pagina Replica OpenIaaS con l'elenco delle repliche e le politiche di replica
- Possibilità di aggiungere ed eliminare una configurazione di replica a una macchina virtuale OpenIaaS
- Possibilità di creare ed eliminare una politica di replica
- Possibilità di ripristinare una replica
- Possibilità di esportare le macchine virtuali in formato CSV.

## v4.17.0 — 2025-06-20

### [Ordini](/console/orders)
- Possibilità di ordinare un Pool OpenIaaS
- Possibilità di ordinare l'associazione di un volume esistente a un Bare Metal esistente dalla pagina di un Bare Metal, dalla pagina di un volume e dalla pagina degli ordini

### [Supporto](/console)
- Possibilità di eliminare un file su un ticket di supporto
- La descrizione sulla soddisfazione alla chiusura di un ticket è ora facoltativa

## v4.16.0 — 2025-06-04

### [Console](/console)
- Aggiunta delle traduzioni in inglese sulla pagina dei report di consumo del menu ordini

### [Ordini](/console/orders)
- Possibilità di ordinare l'aumento di dimensione di un volume bare metal
- Possibilità di ordinare l'aumento di dimensione di un Block Storage OpenIaaS

### [Supporto](/console)
- Ridisegno della creazione di un ticket di supporto
- Interpretazione del markdown su un ticket di supporto e aggiornamento dell'ordine di visualizzazione dei commenti
- Aggiunta di un feedback alla chiusura di un ticket di supporto
- Aggiornamento della visualizzazione dei pittogrammi in base all'impatto di un incidente globale

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Aggiunta di un'opzione per conservare la configurazione di una macchina virtuale durante un ripristino in Produzione sul cluster di origine

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Aggiunta di un messaggio di avviso in caso di mancanza di spazio su disco su un Block Storage (90% utilizzato) e avviso durante gli ordini

### [Object Storage](/storage/oss)
- Aggiunta della descrizione dei ruoli S3 durante l'assegnazione su un bucket

## v4.15.1 — 2025-05-27

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Visualizzazione di un errore quando una rete è configurata in modo errato su un adattatore di rete di una macchina virtuale, impedendo anche l'avvio della macchina virtuale

## v4.15.0 — 2025-05-13

### [Console](/console)
- Ajustement des unités affichées sur les ressources infrastructures: GiB (Gibibyte) au lieu de GB (Gigabyte)

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Possibilità di spostare un disco OpenIaaS
- Possibilità di connettere e disconnettere un disco OpenIaaS
- Visualizzazione dello stato connesso/disconnesso di un disco
- Possibilità di copiare l'UUID di un disco, rete virtuale o snapshot
- Possibilità di scegliere il nome di una macchina virtuale durante un deploy di file XVA
- Aggiunta della possibilità di assegnare una politica di backup al momento dell'avvio di una macchina virtuale se non ne ha alcuna.

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- Aggiunta di azioni disponibili su un disco da un Block Storage

### [Bare Metal](/iaas_bare-metal)
- Aggiunta degli indirizzi MAC nella tabella delle interfacce di un Bare Metal
- Aggiunta di una pagina sui dettagli di un volume Bare Metal

## v4.14.0 — 2025-04-28

### [Console](/console)
- Possibilità di fissare delle pagine nel menu
- Aggiornamento del rendering delle documentazioni API

### [Ordini](/console/orders)
- Possibilità di ordinare l'eliminazione di un Block Storage OpenIaaS
- Possibilità di ordinare l'aggiunta di un Block Storage a un Pool OpenIaaS
- Possibilità di ordinare l'eliminazione di un Host OpenIaaS
- Aggiunta dell'informazione del prodotto interessato nell'elenco degli ordini
- Possibilità di ordinare l'aggiunta di un Host a un pool OpenIaaS

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Possibilità di mettere un Host in manutenzione
- Possibilità di modificare la descrizione di un modello
- Possibilità di scegliere un Host all'avvio di una macchina virtuale
- Aggiunta di una regola di unicità sul nome delle macchine virtuali OpenIaaS

## v4.13.0 — 2025-04-08

### [Console](/console)
- Aggiunta di statistiche e informazioni di contatto sulla pagina Support

### [Ordini](/console/orders)
- Ridisegno della visualizzazione dei dettagli di un ordine
- Ridisegno della visualizzazione delle scelte degli ordini
- Aggiornamento della visualizzazione per ordinare il primo baremetal quando non ce n'è nessuno
- Aggiornamento dell'ordine di un Bare Metal con la selezione della propagazione delle reti sulle interfacce del Bare Metal
- Possibilità di propagare un VLAN su un Bare Metal
- Possibilità di aggiungere un volume a un baremetal
- Possibilità di deprovisionare un volume da un Bare Metal
- Possibilità di deprovisionare un Bare Metal

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Aggiunta di un pulsante copia UUID sulle reti e i cataloghi VMware

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Aggiunta di un pulsante copia UUID sulle reti e i cataloghi OpenIaaS
- Aggiunta di un pulsante copia UUID su un Bare Metal

### [Bare Metal](/iaas_bare-metal)
- Aggiunta della visualizzazione delle interfacce di rete e delle reti che vi sono propagate su un baremetal
- Aggiunta delle azioni accendi, riavvia e spegni per un baremetal

### [Rete](/network/network_overview)
- Possibilità di visualizzare le propagazioni su un Bare Metal di una rete

## v4.12.0 — 2025-03-25

### [Console](/console)
- Possibilità di eliminare un IP whitelist dalla pagina accesso

### Etichette
- Aggiunta dei tag sulle macchine virtuali OpenIaaS

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- Aggiornamento del recupero delle raccomandazioni API sulle regole di affinità/anti-affinità di un HostCluster

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Visualizzazione dell'importazione di un XVA OpenIaaS nell'elenco dei download
- Possibilità di agganciare un disco esistente a una macchina virtuale
- Possibilità di staccare un disco esistente da una macchina virtuale

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- Aggiornamento della visualizzazione dei dischi di un Block Storage OpenIaaS

## v4.11.3 — 2025-03-21

### [Object Storage](/storage/oss)
- Aggiornamento del messaggio di errore durante l'accesso ai file di un bucket Object Storage

## v4.11.1 — 2025-03-12

### [Ordini](/console/orders)
- Aggiornamento dei nomi delle zone di disponibilità durante un ordine
- Modifica del minimo di datastore durante l'ordine di un datastoreCluster

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Quando il campo label dei hostCluster e datastoreCluster viene modificato a vuoto, il nome tecnico verrà applicato per impostazione predefinita

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Quando il campo label dei pool viene modificato a vuoto, il nome tecnico verrà applicato per impostazione predefinita
- Aggiunta di una bolla informativa sulla pagina catalogo e durante l'import ISO per indicare che il XVA è supportato durante la creazione di una macchina virtuale

## v4.11.0 — 2025-03-10

### [Ordini](/console/orders)
- Aggiornamento dei tipi di rete autorizzati durante la creazione di una AZ
- Aggiornamento delle risorse minime da provisionare durante l'ordine di una nuova zona di disponibilità

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Visualizzazione del nome della macchina virtuale nella scheda della console per VMware

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- Aggiunta della gestione dei label sui datastore cluster e host cluster VMware

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Consentire il deploy di una macchina virtuale via import XVA per OpenIaaS
- Aggiunta della gestione dei label sui pool OpenIaaS
- Visualizzazione del nome della macchina virtuale nella scheda della console per OpenIaaS

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- Aggiornamento delle informazioni CPU degli host e pool OpenIaaS

### [Bare Metal](/iaas_bare-metal)
- Aggiunta degli IOPS/TO sui volumi baremetal

## v4.10.0 — 2025-03-04

### [Console](/console)
- Aggiornamento dei link verso la nuova documentazione pubblica

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Aggiunta di un'alerta per informare gli utenti in caso di duplicato di indirizzi MAC nell'elenco delle macchine virtuali e durante la creazione o modifica di adattatori di rete
- Aggiunta di un'opzione per forzare l'arresto o il riavvio di una macchina virtuale
- La memoria non sarà più inclusa per impostazione predefinita durante uno snapshot se la macchina virtuale non è accesa
- Possibilità di rinominare e ridimensionare un disco
- Aggiunta dell'eliminazione degli ISO e modelli dalla pagina catalogo
- Aggiunta della possibilità di eliminare il disco di configurazione 'Cloud Init' durante il deploy di una macchina virtuale

## v4.9.1 — 2025-02-27

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Possibilità di modificare un adattatore di rete su una macchina virtuale accesa

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Aggiunta di restrizioni sui caratteri consentiti nei nomi delle macchine virtuali OpenIaaS

## v4.9.0 — 2025-02-21

### [Console](/console)
- Rendere cliccabili i nomi nelle tabelle quando esiste una pagina correlata
- Migliorare l'apertura delle console per evitare l'apertura di più schede se più finestre sono aperte sulla stessa pagina
- Visualizzare un errore durante l'apertura di una console se il browser non consente le redirezioni sull'applicazione

### [Metriche](/console/metrics/concepts)
- Visualizzare l'unità della RAM sulla pagina salute delle macchine virtuali

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Bloccare la creazione di una macchina virtuale se lo spazio sui Block Storage selezionati non è sufficiente
- Svuotare gli indirizzi MAC per impostazione predefinita durante la creazione di una macchina virtuale OpenIaaS

### [Archiviazione](/storage/oss)
- Possibilità di copiare negli appunti un endpoint S3

## v4.8.0 — 2025-02-14

### [Ordini](/console/orders)
- Aggiunta dell'ordine di propagazione di una rete su Pool OpenIaaS
- Aggiunta degli ordini di propagazione di rete nella pagina di tutti gli ordini

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Visualizzazione del numero di dischi assegnati e disponibili per controller su una macchina virtuale
- Aggiornamento delle condizioni sul numero di dischi possibili da aggiungere su controller SCSI Para Virtual in base alla versione hardware della macchina virtuale

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Possibilità di aggiungere opzioni Cloud Init alla creazione di una macchina virtuale OpenIaaS
- Visualizzazione dei dischi nella pagina di un Block Storage
- Possibilità di aggiornare la configurazione del boot firmware di una macchina virtuale OpenIaaS
- Possibilità di clonare una macchina virtuale OpenIaaS

### [Rete](/network/network_overview)
- Aggiornamento della visualizzazione delle propagazioni di una rete e aggiunta di propagazioni OpenIaaS
- Aggiornamento della creazione di una rete e possibilità di propagare la rete sull'infrastruttura OpenIaaS dalla sua creazione

## v4.7.0 — 2025-02-03

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- L'export in OVF è bloccato quando la macchina virtuale è crittografata

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- Visualizzazione delle relazioni datastore cluster e host cluster nelle pagine Calcolo e Archiviazione

### [IaaS VMware — Backup](/iaas_vmware)
- Modifica dell'opzione di avvio dopo il ripristino per un ambiente SecNumCloud durante il ripristino in modalità clone o produzione su un host o cluster alternativo

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Aggiunta dei pulsanti monta e smonta un ISO OpenIaaS nella barra delle azioni di una macchina virtuale

### [Rete](/network/network_overview)
- Miglioramento della visualizzazione delle propagazioni delle reti quando sono in corso richieste di eliminazione di propagazioni

## v4.6.0 — 2025-01-30

### [Console](/console)
- Rimozione dei caratteri visualizzati durante l'auto-completamento nell'aggiunta di osservatori alla creazione di un ticket di supporto
- Aggiornamento della visualizzazione del menu e delle pagine disponibili per le offerte VMware e OpenIaaS su un nuovo ambiente senza zona di disponibilità provisionata

### [Console — Notifiche](/console)
- Aggiornamento della visualizzazione degli abbonamenti alle notifiche dalla pagina profilo

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Aggiunta della possibilità di crittografare una macchina virtuale

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Aggiunta dell'export come modello di una macchina virtuale

## v4.5.0 — 2025-01-17

### [Console](/console)
- Aggiunta della descrizione alla creazione e alla visualizzazione delle whitelists
- Possibilità di modificare la descrizione di una whitelist

### [Ordini](/console/orders)
- Aggiunta di un ordine per nuova Zona di Disponibilità OpenIaaS
- Aggiunta di un ordine per il Bare Metal
- Collegare un cluster di hypervisor a un cluster di storage

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Visualizzare la dimensione rimanente tra parentesi negli alberi di selezione dello storage

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- Aggiunta del caso peggiore di allocazione della memoria su un hostCluster VMware

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Aggiunta dell'upload ISO sui cataloghi OpenIaaS
- Aggiunta dello spostamento delle macchine virtuali OpenIaaS
- Possibilità di scegliere i dischi e le reti alla creazione di una macchina virtuale OpenIaaS

### [Bare Metal](/iaas_bare-metal)
- Aggiunta di una pagina che elenca i Bare Metal
- Aggiunta di una pagina che elenca i volumi Bare Metal
- Aggiunta di una pagina con i dettagli di un Bare Metal
- Aggiunta della possibilità di aprire una console Bare Metal

## v4.4.0 — 2025-01-13

### [Console](/console)
- Modifiche tecniche apportate durante il processo di autenticazione

## v4.3.0 — 2024-12-19

### [Console — Attività](/console)
- Aggiunta dei link "accedi alla risorsa" sulle attività legate a XOA e Object-Storage

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Aggiunta dei tag e dell'IP della macchina virtuale all'export CSV delle macchine virtuali

### [IaaS VMware — Backup](/iaas_vmware)
- Proposta di esportare solo gli elementi filtrati nell'export CSV dei report di backup nella sotto-scheda macchine virtuali

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- Aggiunta dei VM-template XOA dalla pagina cataloghi

### [Object Storage](/storage/oss)
- Possibilità di creare e reimpostare la chiave di accesso globale dagli account di storage

## v4.2.0 — 2024-12-10

### [Console](/console)
- Aggiunta di reindirizzamenti verso la status page

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Gli elementi già presenti in 'Il mio catalogo' restano ora visualizzati in 'Catalogo pubblico'
- Aggiunta di reindirizzamenti sui componenti citati in un elemento del catalogo VMware
- Aggiornamento della visualizzazione della RAM su un cluster di hypervisor
- Rimozione dell'opzione di replicare automaticamente i nuovi dischi che causava errori
- Aggiunta di validazioni sulla replicazione di una macchina virtuale
- Aggiunta di nuove extra config PCIPassthru dalla configurazione avanzata di una macchina virtuale per la gestione GPU
- Possibilità di aggiungere un controller PCI sulle macchine virtuali

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- Visualizzazione delle raccomandazioni e dei guasti DRS da un cluster di hypervisor
- Nuovo stato sugli hypervisor e datastore quando una richiesta di messa in manutenzione è in corso
- Aggiunta delle informazioni sul GPU di un hypervisor

### [IaaS VMware — Backup](/iaas_vmware)
- Rimozione di diverse opzioni Backup non funzionanti su macchine virtuali in modalità test

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Aggiunta di una pagina backup per la sezione backup OpenIaas che elenca gli errori, le politiche, i report dei backup e consente il recupero di macchine virtuali eliminate

### [IaaS OpenSource — Infrastruttura](/iaas_opensource)
- Aggiunta di una pagina per elencare le zone di disponibilità OpenIaas
- Aggiunta di una pagina storage per la sezione OpenIaas
- Aggiunta di una pagina compute per la sezione OpenIaas

### [Housing (Colocation)](/housing)
- Modifica delle informazioni visualizzate dalla pagina periferiche

## v4.1.1 — 2024-11-18

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Miglioramento dell'editing della memoria, la conversione viene effettuata verso l'unità con l'ultimo valore intero
- Durante una snapshot, il pulsante per salvare la RAM è disabilitato quando la macchina virtuale è spenta
- Quando più macchine virtuali sono espandute, l'elenco dei dischi non viene visualizzato immediatamente

### [IaaS VMware — Backup](/iaas_vmware)
- Aggiunta del pulsante di export CSV nella scheda macchine virtuali della pagina dei report di backup

## v4.1.0 — 2024-11-13

### [Console](/console)
- Possibilità di inviare un file durante un feedback

### [Identità e accessi (IAM)](/console/iam)
- Disattivazione della possibilità di eliminare un proprietario

### [Ordini](/console/orders)
- Aggiunta della gestione di aggiunta, eliminazione e modifica di un datastore dalla pagina degli ordini
- Aggiunta della possibilità di eliminare un Host

### [IaaS VMware — Macchine virtuali](/iaas_vmware)
- Aggiunta delle attività di snapshot nella scheda snapshot di una VM
- Visualizzazione della dimensione reale delle macchine virtuali nell'export CSV

### [IaaS VMware — Infrastruttura](/iaas_vmware)
- Nelle pagine compute e storage, il filtro sulle zone di disponibilità si applica anche alle schede di cluster
- Visualizzazione delle percentuali di utilizzo sulle barre di consumo (CPU / RAM / Storage)

### [IaaS OpenSource — Macchine virtuali](/iaas_opensource)
- Aggiunta di una validazione sulla presenza di politiche di backup sull'opzione di avvio automatico
- Aggiunta di un'opzione per forzare l'arresto/riavvio delle macchine virtuali senza guest-tools installati
- Miglioramento del messaggio di esecuzione di una politica OpenIaas su una macchina virtuale specifica

### [Bastion](/bastion)
- Aggiunta di una validazione sul campo Host di un dispositivo

## v4.0.3 — 2024-11-04

### [Console](/console)
- Miglioramenti e correzioni legati al nuovo design

## v4.0.2 — 2024-10-30

### [Console](/console)
- Miglioramenti e correzioni legati al nuovo design

## v4.0.1 — 2024-10-25

### [Console](/console)
- Miglioramenti e correzioni legati al nuovo design

## v4.0.0 — 2024-10-18

### [Console](/console)
- Nuovo design della Console
- Riprogettazione delle pagine infrastruttura e backup

---

:::info[Cronologia precedente]

La cronologia completa delle versioni precedenti alla v4.0 (da v1.0 a v3.38.1, da febbraio 2019 a ottobre 2024) è disponibile nella [cronologia Git](https://github.com/Cloud-Temple/docs) del progetto.

:::
