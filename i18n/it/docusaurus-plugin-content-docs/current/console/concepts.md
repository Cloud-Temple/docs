---
title: Concetti della Console
---

## Presentazione

La **Console Cloud Temple** è il punto di accesso ai prodotti Cloud Temple che integra: calcolo, archiviazione, rete, sicurezza, IA e altri. Alcuni servizi gestiti (Kubernetes gestito, database gestiti, AIOps) si sottoscrivono presso i team Cloud Temple e non si gestiscono dalla Console. Da lì ordinate e gestite le vostre risorse in self-service, gestite le identità e gli accessi, monitorate le operazioni e aprite le vostre richieste di supporto.

È progettata *API-first*: l'interfaccia web si basa sull'API pubblica, che potete utilizzare direttamente, con il provider Terraform o con il server MCP.

Si rivolge ai team IT che amministrano la propria piattaforma, ai team DevOps che la automatizzano, ai team di sicurezza e conformità che controllano gli accessi e la tracciabilità, e ai team di produzione che monitorano le operazioni.

Il modello su cui si basa la Console (organizzazione, tenant, utenti e permessi) è descritto nella sezione Architettura; la sua documentazione di riferimento è il modulo [IAM](./iam/concepts.md).

## Vantaggi

| Vantaggio | Descrizione |
|---|---|
| Punto di accesso unico | Le risorse dei prodotti integrati nella Console in un unico portale, con un solo set di credenziali. |
| Self-service | Create, configurate e eliminate le vostre risorse in qualsiasi momento, senza intervento di Cloud Temple. |
| Automazione | La piattaforma si gestisce tramite API o con Terraform, con configurazioni versionabili e integrabili nelle vostre pipeline CI/CD. |
| Sicurezza e tracciabilità | Accessi filtrati per indirizzo IP, doppio fattore, permessi per tenant e registrazione delle azioni. |

## Funzionalità

| Funzionalità | Descrizione |
|---|---|
| Console web | Dashboard, inventario delle risorse, comandi in self-service, accesso ai prodotti sottoscritti integrati nella Console. |
| Gestione delle identità e degli accessi | Organizzazione, tenant, utenti e permessi: vedere il modulo [IAM](./iam/concepts.md). |
| API REST | API documentata nel formato OpenAPI 3.0, consultabile dalla Console: vedere l'[API della Console](./api.md). |
| Provider Terraform | Provider `Cloud-Temple/cloudtemple`, pubblicato sul Terraform Registry: vedere il [provider Terraform](../terraform/terraform.md). |
| Server MCP | Connessione di un client IA compatibile MCP (*Model Context Protocol*) al vostro tenant, per interrogare il vostro ambiente. |
| Monitoraggio delle operazioni | [Operazioni pianificate e incidenti](./status.md), [registro delle attività](#attività). |
| Supporto | Creazione e monitoraggio delle richieste di supporto dalla Console. |

## Architettura

### Organizzazione e tenant

L'intera piattaforma si basa su due livelli.

**L'organizzazione** rappresenta la vostra entità: società, dipartimento o team. Porta il vostro contratto e la vostra fatturazione, e raccoglie tutti gli account utente. Definisce anche il meccanismo di autenticazione comune a questi account: locale alla Console, o federato al vostro stesso directory.

**Il tenant** è un ambiente di lavoro all'interno dell'organizzazione. Un'organizzazione ne contiene almeno uno. Le risorse ordinate sono assegnate a un tenant specifico e non sono condivise con gli altri tenant.

```
Votre organisation
├── Tenant « production »
├── Tenant « recette »
└── Tenant « lab »
```

La suddivisione in tenant è a vostra discrezione: per ambiente (produzione, collaudo), per applicazione o per criticità. Potete aggiungere tenant in qualsiasi momento, e nessun prodotto è abilitato di default: scegliete quelli di ciascun tenant. Il dettaglio è in [Organizzazioni](./iam/concepts.md#organizzazioni) e [Tenant](./iam/concepts.md#tenant).

Le risorse di un tenant sono distribuite in [regioni e zone di disponibilità](../additional_content/concepts_regional.md).

### Utenti e permessi

Le **credenziali** di un utente sono globali all'organizzazione. I suoi **permessi**, invece, si definiscono tenant per tenant: un account può essere autorizzato a ordinare risorse in un tenant, ma non in un altro.

Due ruoli da distinguere:

- il **proprietario dell'organizzazione** gestisce gli account, i tenant e gli indirizzi IP autorizzati. È di default proprietario di tutti i tenant dell'organizzazione;
- il **proprietario di un tenant** riceve l'insieme dei permessi legati ai prodotti abilitati su quel tenant.

La stessa persona può ricoprire entrambi i ruoli. Le regole complete sono in [Assegnazione dei permessi in un tenant](./iam/concepts.md#assegnazione-dei-permessi-in-un-tenant) e la [lista dei permessi](./iam/concepts.md#permessi).

### L'interfaccia e l'API

Tutto ciò che fate nella Console è anche possibile tramite la sua [API](./api.md). Si autentica con una **chiave API** (*Personal Access Token*), legata a un tenant e all'utente che l'ha creata. Il [provider Terraform](../terraform/terraform.md), che pilota la vostra piattaforma *as code*, si autentica anch'esso con credenziali API generate dalla Console.

### Attività

Ogni operazione eseguita dalla Console o tramite l'API genera un'**attività**: le scritture (creazione, modifica, eliminazione) come le letture. L'insieme delle attività forma il registro della Console. Lo consultate nel menu **Log** con il permesso `activity_read`, o tramite l'[API](./api.md#le-attività).

Il registro registra in particolare l'eliminazione di un utente e le modifiche ai suoi permessi, incluso il ritiro di un permesso.

Per una scrittura, l'attività serve anche a monitorare l'avanzamento dell'operazione: l'API restituisce il suo identificatore non appena la richiesta è accettata.

#### Recenti e Archiviati

Il registro presenta due schede:

- **Recenti**: le attività in corso e le più recenti;
- **Archiviati**: lo storico. Una volta terminata l'operazione, riuscita o in errore, l'attività vi passa tra 24 e 30 ore dopo la sua creazione, o entro 6 ore dalla fine di un'operazione più lunga.

Le attività archiviate sono conservate per **558 giorni** (circa 18 mesi) a partire dalla loro archiviazione. Queste durate sono fissate da Cloud Temple, identiche per tutti i tenant, e non sono configurabili.

#### Contenuto di un'attività

| Informazione | Descrizione |
|---|---|
| Identificatore | Identificatore univoco (UUID) dell'attività. |
| Tenant | Tenant o organizzazione su cui opera l'operazione. |
| Iniziatore | Identificatore dell'utente all'origine dell'operazione. |
| Tipo di operazione | Lettura (`read`) o scrittura (`write`). |
| Modulo | Prodotto interessato, ad esempio `ComputeActivity`, `IAMActivity` o `BackupActivity`. |
| Descrizione e tag | Etichetta dell'operazione e parole chiave associate. |
| Risorse interessate | Identificatori e tipi delle risorse interessate dall'operazione. |
| Data di creazione | Data e ora della richiesta. |
| Stato | In attesa, in corso (con il suo avanzamento), terminata (con il suo risultato, ad esempio l'identificatore della risorsa creata) o in errore (con il motivo). Le date di inizio e di fine sono indicate. |

Il modello completo è descritto nell'[API della Console](./api.md#le-attività).

Le attività tracciano le operazioni eseguite sulla Console e la sua API. Non coprono gli eventi dell'infrastruttura sottostante.

## Regioni e zone di disponibilità

La Console e l'API sono ospitate in Francia. Pilotano le risorse dei vostri tenant, distribuite nelle regioni e zone di disponibilità proprie di ciascun prodotto.

## Caratteristiche tecniche

### Interfaccia

La Console è disponibile in francese, inglese, tedesco, spagnolo e italiano.

### API e provider Terraform

- L'API segue il formato OpenAPI 3.0; la sua documentazione interattiva è accessibile dalla Console. Ogni richiesta di scrittura genera un'[attività](./api.md) che permette di monitorarne lo stato.
- Il provider Terraform è compatibile con Terraform 1.0 e versioni successive, nonché con OpenTofu.

### Server MCP

Il server MCP si basa sull'API pubblica e ne riprende i controlli: autenticazione tramite token di accesso personale, permessi, filtraggio per indirizzo IP e registrazione delle azioni. Un client IA agisce solo nei limiti dei permessi del token utilizzato.

### Limiti

- I limiti di throughput dell'API sono definiti per prodotto; oltre, l'API risponde con un errore HTTP 429: vedere l'[API della Console](./api.md).

## Sicurezza e conformità

### Accesso alla Console

L'accesso alla Console è protetto su due livelli:

- **gli indirizzi IP autorizzati**: solo gli indirizzi IP pubblici dichiarati dalla vostra organizzazione possono raggiungere la Console. La lista è unica per l'intera organizzazione, indipendentemente dal tenant da cui viene modificata;
- **il doppio fattore**: è obbligatorio per tutti gli account della Console. Se la vostra organizzazione è federata al vostro stesso directory, vedere i [meccanismi di autenticazione](./iam/concepts.md#meccanismi-di-autenticazione).

La procedura è descritta in [Connessione e sicurezza degli accessi](./onboarding.md#tappa-2-connettervi-e-proteggere-i-vostri-accessi).

### Tracciabilità

Ogni operazione, in lettura come in scrittura, è registrata sotto forma di [attività](#attività): identità dell'iniziatore, data, tipo di operazione e stato. Le attività archiviate sono conservate per 558 giorni (circa 18 mesi), oltre il minimo di 6 mesi associato alla qualificazione SecNumCloud della Console.

### Certificazioni

La Console è certificata HDS e ISO 27001, e inclusa nei servizi qualificati SecNumCloud e conformi C5.

## Reversibilità

La Console e l'API non archiviano i vostri dati applicativi: conservano i metadati di configurazione e i registri.

- **Configurazioni Terraform**: i vostri file di configurazione e il vostro file di stato (*state*) vi appartengono.
- **Registri di attività**: esportabili in formato CSV dal menu **Log** della Console o recuperabili tramite l'[API](./api.md#le-attività).

**Prima della chiusura del servizio**, esportate voi stessi i vostri registri di attività se desiderate conservarne una copia. Nel menu **Log**, cliccate su **Esporta CSV** in ciascuna scheda di cui desiderate conservare i dati (**Recenti**, **Archiviati**). I registri del perimetro interessato vengono eliminati alla chiusura del servizio e non sono più recuperabili successivamente.

## Tariffazione

La Console, l'API, il server MCP e il provider Terraform sono inclusi senza costo aggiuntivo in qualsiasi sottoscrizione Cloud Temple. Le risorse che ordinate sono fatturate secondo la tariffa di ciascun prodotto. Vedere la pagina prodotto del sito Cloud Temple:
[Console – API – Provider Terraform](https://www.cloud-temple.com/produits/console-api-provider-terraform/).
