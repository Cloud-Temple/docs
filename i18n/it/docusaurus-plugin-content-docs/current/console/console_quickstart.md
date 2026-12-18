---
title: Visita della Console
---
import shivaProfil_006 from '@site/docs/console/images/shiva_profil_006.png'
import shivaSupport from '@site/docs/console/images/console_support_acces.jpg'
import shivaSupport_01 from '@site/docs/console/images/shiva_support_01.png'
import shivaSupport_02 from '@site/docs/console/images/shiva_support_02.png'
import shivaSupport_03 from '@site/docs/console/images/shiva_support_03.png'
import consoleNavigation from '@site/docs/console/images/console_navigation.jpg'
import shivaLogs from '@site/docs/console/images/shiva_logs.png'
import shivaLogsDetail from '@site/docs/console/images/shiva_logs_detail.png'
import consoleNouveautes from '@site/docs/console/images/console_nouveautes.jpg'
import shivaSupportCriticities from '@site/docs/console/images/shiva_incident_criticities.png'
import imgSelector from '@site/docs/console/images/shiva_org_selector.png'
import imgDashboard from '@site/docs/console/images/shiva_org_dashboard.png'
import imgTenants from '@site/docs/console/images/shiva_org_tenants.png'
import imgUsers from '@site/docs/console/images/shiva_org_users.png'
import imgCostsOverview from '@site/docs/console/images/shiva_org_costs_overview.png'
import imgCostsConsumption from '@site/docs/console/images/shiva_org_costs_consumption.png'

Questa pagina illustra l'interfaccia della Console Cloud Temple: dove trovare ogni funzione e cosa consente.

:::tip[Sei alle prime armi?]
La creazione della vostra organizzazione, la connessione, il doppio fattore, gli indirizzi IP autorizzati, la creazione di un tenant, l'invito dei vostri collaboratori, l'attivazione dei prodotti e l'accesso all'API sono descritti, in ordine, in [Onboarding](./onboarding.md).
:::

## Prerequisiti

- Avere un accesso alla Console: vedere [Onboarding](./onboarding.md).
- Connettersi da un indirizzo IP pubblico autorizzato: vedere [Aggiungere un indirizzo IP](./onboarding.md#aggiungere-un-indirizzo-ip).

<a id="connexion-à-votre-tenant-cloud-temple"></a>

## Vista organizzazione

:::info
La **vista organizzazione** è riservata ai **proprietari dell'organizzazione**.
:::

La **vista organizzazione** raggruppa le funzioni di gestione della vostra entità nella Console Cloud Temple: gestione dei tenant, degli utenti e delle loro autorizzazioni, controllo degli accessi e monitoraggio del consumo. Un'organizzazione federizza uno o più **tenant** (ambienti cloud isolati) e le autorizzazioni degli utenti sono soggette a una **segregazione per tenant**.

:::info
Questa sezione descrive l'**interfaccia**. Le procedure si trovano in [Onboarding](./onboarding.md); la documentazione di **riferimento** del modello organizzazione / tenant e delle autorizzazioni si trova nel modulo [IAM](iam/concepts.md).
:::

### Barra superiore e selezione del tenant di lavoro

In alto nella Console, il **selettore di tenant** visualizza la vostra organizzazione e, quando si lavora in un tenant, tale tenant. Il suo menu presenta l'organizzazione e, sotto, l'elenco dei vostri **tenant**, da cui si sceglie il tenant di lavoro: vedere [Scegliere il tenant di lavoro](./onboarding.md#scegliere-il-proprio-tenant-di-lavoro).

<img src={imgSelector} />

### Dashboard

La **Dashboard** è la pagina di benvenuto dell'organizzazione. Presenta una sintesi trasversale:

- lo stato dei **ticket di supporto** (aperti, risposte richieste, validazione cliente, incidenti);
- il **numero di tenant** dell'organizzazione;
- un **panoramica dei costi** (costo del mese in corso, ripartizione per tenant e per servizio).

<img src={imgDashboard} />

### Amministrazione dell'organizzazione

Il pannello **Amministrazione** della navigazione a sinistra raggruppa le pagine di governance dell'organizzazione.

| Pagina | Ruolo | Per agire |
|---|---|---|
| **Tenant** | Creare e far evolvere i tenant | [Creare un ambiente](./onboarding.md#creare-un-nuovo-ambiente), [attivare un prodotto](./onboarding.md#attivare-un-prodotto) |
| **Utenti** | Gestire gli account e le loro autorizzazioni | [Invitare i vostri collaboratori](./onboarding.md#fase-4-invitare-i-propri-collaboratori) |
| **Accessi** | Elenco degli IP pubblici autorizzati | [Aggiungere un indirizzo IP](./onboarding.md#aggiungere-un-indirizzo-ip) |
| **Log** | Registro delle attività (tracciabilità) | [Registrazione](#registrazione---monitoraggio-delle-attività) |
| **Supporto** | Ticket dell'organizzazione | [Supporto tecnico](#accesso-al-supporto-tecnico) |

Il **Gestore dei costi** (fuori dal pannello Amministrazione) fornisce il monitoraggio del consumo.

### Tenant

La pagina **Tenant** elenca l'insieme dei tenant dell'organizzazione. Una barra di ricerca e la paginazione facilitano la navigazione quando i tenant sono numerosi. Il pulsante **« Nuovo tenant »** crea un ambiente: vedere [Creare un nuovo ambiente](./onboarding.md#creare-un-nuovo-ambiente).

#### Azioni su un tenant

Il menu delle azioni di ogni riga propone:

- **Connettersi al tenant** — definisce questo tenant come tenant di lavoro;
- **Modificare i prodotti** — attiva o disattiva dei prodotti sul tenant, per far evolvere il suo perimetro;
- **Copia UUID** — copia l'identificativo tecnico del tenant (utile per l'API o un ticket di supporto).

Ogni tenant ha almeno un proprietario. Le regole (numero consigliato, tempo di propagazione, rimozione su richiesta di supporto, autorizzazioni di un proprietario) sono dettagliate nel modulo [IAM](iam/concepts.md#gestione-dei-proprietari-su-un-tenant).

:::info
Le operazioni sui tenant sono tracciate nella pagina **Log** (ad esempio « *Creating tenant…* » o « *Updating features on tenant…* »).
:::

<img src={imgTenants} />

### Utenti e autorizzazioni

La pagina **Utenti** elenca gli account dell'organizzazione. Le credenziali sono **globali all'organizzazione**; le autorizzazioni, invece, si definiscono **per tenant**. Il pulsante **« Nuovo utente »** invita un collaboratore: vedere [Invitare i vostri collaboratori](./onboarding.md#fase-4-invitare-i-propri-collaboratori).

Per ogni account sono visualizzati il **nome**, l'**e-mail**, il **tipo** di account — **Account federato** (registro di identità esterno) o **Account locale** — e dei riferimenti visivi: **Proprietario dell'organizzazione**, **Io**, o **Email non verificata** (account non finalizzato).

#### Strumenti della pagina

- **Filtri**: per **Proprietari dell'organizzazione**, **Tipo**, **Origine** e **Stato**.
- **Esporta CSV**: esportazione dell'elenco degli utenti e dei loro accessi, utile per l'audit.

#### Azioni su un account

Il menu delle azioni propone, a seconda dello stato dell'account:

- **Aggiungere come proprietario dell'organizzazione**;
- **Riiscrizione** — rinvia l'invito a un account non finalizzato;
- **Copia UUID**;
- **Eliminare**.

:::note
Non è possibile eliminare se stessi.
:::

#### Proprietario dell'organizzazione e proprietario di tenant

Queste sono due nozioni distinte:

- il **proprietario dell'organizzazione** si aggiunge dalla pagina **Utenti** (azione « Aggiungere come proprietario dell'organizzazione »); il suo **rimuovimento si effettua su richiesta di supporto**;
- il **proprietario di tenant** rientra nel perimetro di un tenant; le sue regole sono descritte nel modulo [IAM](iam/concepts.md#gestione-dei-proprietari-su-un-tenant).

:::info
In qualità di **proprietario dell'organizzazione**, si è di default **proprietario di tutti i tenant** dell'organizzazione. A questo titolo, si dispone dell'insieme delle autorizzazioni su ciascuno di questi tenant. Al contrario, se questo ruolo viene rimosso, si **non perde** queste autorizzazioni: esse restano acquisite sui tenant interessati.
:::

<img src={imgUsers} />

<a id="accès--whitelist-ip"></a>

### Report di consumo — Gestore dei costi

Il **Gestore dei costi** offre una vista del consumo dell'organizzazione, ripartita per tenant. Propone due schede.

#### Scheda « Panoramica »

Vista sintetica del mese in corso:

- indicatori chiave: **costo del mese in corso**, **costo dell'anno in corso**, **numero di prodotti attivi**;
- **Costo per tenant** — ripartizione dei costi tra i tenant;
- **Costo attuale per servizio** e **Costo attuale per prodotto** — principali voci di consumo.

#### Scheda « Consumo »

Report dettagliato e storico:

- selezione del **periodo** (mese di inizio e di fine) e dell'asse **« Visualizza per »**;
- viste **Consumo mensile**, **Totale**, **Previsione** e **Tendenza**;
- tabella espandibile per **Mese / Tenant / Servizio / Prodotto / Importo**, con la **tendenza** rispetto al mese precedente.

:::info
L'importo del mese in corso è **previsionale**: è stimato a partire dai giorni già consumati.
:::

<img src={imgCostsOverview} />

<img src={imgCostsConsumption} />

### Registrazione e supporto

- **Log** — la pagina **Attività** ripercorre le operazioni di lettura e scrittura dell'organizzazione (schede **Recenti** / **Archiviati**, filtri, esportazione CSV) a fini di tracciabilità. Vedere la sezione [Registrazione — Monitoraggio delle Attività](#registrazione---monitoraggio-delle-attività) qui sotto.
- **Supporto** — la pagina **Supporto** centralizza i **ticket dell'organizzazione** (indicatori, creazione di ticket, filtri, esportazione). La creazione e il monitoraggio delle richieste sono descritti nella sezione [Accesso al supporto tecnico](#accesso-al-supporto-tecnico) qui sotto.

## Dashboard del tenant

Dopo aver scelto il proprio tenant, la **Dashboard** raccoglie le informazioni accessibili al proprio utente sotto forma di card. La disposizione iniziale presenta gli alert, il consumo, gli ordini e le attività recenti, in base ai propri diritti.

Il pulsante **Personalizza** consente di aggiungere e regolare le card, di spostarle, di cambiarne la larghezza e di distribuirle in schede. La disposizione viene salvata per il proprio utente e il tenant selezionato.

Consultare [Personalizzare la dashboard](./dashboard.md) per scoprire le card, le loro impostazioni e il funzionamento del salvataggio.

## Accesso alle funzionalità utente tramite l'interfaccia web

Le funzionalità accessibili al proprio utente sono raggruppate nella navigazione a sinistra dello schermo. Le voci proposte dipendono dai prodotti attivati e dalle proprie autorizzazioni. Esse danno in particolare accesso a:

- L'__inventario__ delle proprie risorse,
- Il __monitoraggio delle operazioni__,
- La __gestione delle risorse IaaS__ (Calcolo, storage, rete, ...)
- La __gestione delle risorse OpenIaaS__ (Calcolo, storage, rete, ...)
- L'accesso ai __servizi accessori__ (Bastion, monitoring, ...)
- L'__amministrazione della propria organizzazione__ (Gestione dei tenant, dei diritti, ...)

<img src={consoleNavigation} alt="Navigazione della Console: dashboard, gestore dei costi, marketplace e prodotti" style={{maxWidth: 270}} />

- **Dashboard**: raccoglie le [card personalizzabili](./dashboard.md) del tenant.
- **Gestore dei costi**: consente di monitorare il consumo.
- **Marketplace**: dà accesso al catalogo e al monitoraggio degli ordini.
- **Prodotti**: raggruppa i servizi accessibili, in particolare VM Instances, VMware, OpenIaaS, OpenShift, Bare Metal, Bastion, Storage, Database, Rete, IA e Colocation.
- **Amministrazione**, più in basso nella navigazione: raggruppa in particolare Supporto, Utenti, Log e Accessi.

## Gestione della lingua

La console è disponibile in __francese__, __inglese__. È possibile cambiare la lingua di funzionamento grazie all'icona __lingua__ situata in alto a destra dello schermo.

Il cambio di lingua di un utente va effettuato nel suo __'Profilo'__, in alto a destra dello schermo, nei __'Impostazioni utente'__.

<img src={shivaProfil_006} />

La configurazione è fatta per ogni tenant [tenant](iam/concepts.md#tenant).

## Accesso al supporto tecnico

In qualsiasi momento, è possibile contattare __il team di supporto Cloud Temple__ tramite __l'icona 'boetta'__ situata in alto a destra dello schermo. La pagina **Supporto** è inoltre accessibile nella sezione **Amministrazione** della navigazione.

<img src={shivaSupport} alt="Icona di boetta che dà accesso al supporto" />

Si verrà guidati durante tutto il processo di richiesta di supporto.

Il primo passo è l'identificazione del tipo di richiesta di supporto:

- Richiedere un consiglio sull'utilizzo di un prodotto (fuori incidente),
- Richiedere un'assistenza in relazione al proprio account cliente,
- Dichiarare un incidente o richiedere un supporto tecnico.
- Richiedere l'assistenza di un servizio professionale (messa a disposizione di un ingegnere Cloud Temple su una problematica).

<img src={shivaSupport_01} />

Si ha quindi la possibilità di fornire dettagli e di allegare dei file (immagine o log, ad esempio).

Il richiedente può inoltre specificare un livello di criticità (P1 a P5) nella descrizione del ticket, nel caso di un incidente di sicurezza, come:

<img src={shivaSupportCriticities} />

__CRITICA (P1)__:

- Sospetto di fuga di dati sensibili
- Rilevamento di un accesso non autorizzato ai propri dati
- Compromissione delle proprie credenziali di amministrazione
- Indisponibilità totale dei propri servizi critici
- Comportamenti anomali su dati sensibili
- Violazione di dati di carattere personale

__ALTA (P2)__:

- Malfunzionamento degli accessi utente
- Anomalia nella cifratura dei propri dati
- Perdita di accesso a determinate funzionalità critiche
- Incoerenza nei dati
- Lentezze significative che impattano l'attività

__MEDIA (P3)__:

- Problema di performance localizzato
- Incidente su una funzione non critica
- Errore di configurazione con impatto limitato
- Difficoltà di accesso puntuale

__BASSA (P4)__:

- Richiesta di indagine
- Anomalia senza impatto diretto
- Domanda di conformità
- Necessità di chiarimento tecnico

__SERVIZIO OPERATIVO (P5)__:

- Servizio operativo senza rischio immediato

<img src={shivaSupport_02} />

Una volta effettuata la richiesta, è possibile ritrovare le proprie richieste tramite __l'icona 'boetta'__ situata in alto a destra dello schermo:

<img src={shivaSupport_03} />

## Registrazione - Monitoraggio delle Attività

La pagina delle attività è destinata a fornire una visibilità completa su tutte le operazioni di lettura e scrittura eseguite all'interno della console, garantendo così una tracciabilità e una sicurezza accresciute. Evidenzia le due schede principali: Recenti e Archiviati.

<img src={shivaLogs} />

È possibile aprire il dettaglio di un log espandendone la riga.

<img src={shivaLogsDetail} />

### __Struttura della Pagina__

#### __Schede__

- __Recenti__

- Operazioni recenti
- Monitoraggio in tempo reale

- __Archiviati__

- Operazioni su un periodo più lungo
- Operazioni archiviate per tracciabilità e conformità

#### __Informazioni Visualizzate__

- Data e Ora

- Tipo di operazione
  - Lo stato
- Utente
- Descrizione dell'operazione

#### __Funzionalità__

- Ricerca/Filtraggio per operazioni specifiche

### __Utilizzo__

- __Accesso:__ autorizzazione `activity_read`
- __Navigazione:__
  - Selezionare la scheda "Recenti" per le operazioni in tempo reale.
  - Scegliere "Archiviati" per consultare lo storico.
  - Utilizzare le funzionalità di ricerca e filtraggio per localizzare operazioni specifiche.

#### __Nota di Conformità__

Una volta terminata l'operazione, un'attività passa nella scheda "Archiviati" tra 24 e 30 ore dopo la sua creazione. Le attività archiviate sono conservate per __558 giorni__ (circa 18 mesi), oltre il minimo di 6 mesi associato alla qualificazione SecNumCloud della Console. Vedere [Attività](./concepts.md#attività).

## Consultazione degli ultimi aggiornamenti

Fare clic su **Novità**, in basso a sinistra della navigazione. Si avrà il dettaglio delle modifiche per ogni versione della Console Cloud Temple.

<img src={consoleNouveautes} alt="Pulsante Novità situato in basso nella navigazione" />

<a id="accès-aux-fonctionnalités-utilisateur-via-lapi"></a>
<a id="provider-terraform"></a>

## Automatizzare

L'API della Console e il provider Terraform sono presentati in [Onboarding](./onboarding.md#passo-6-automatizzare), e dettagliati nella [documentation de l'API](./api.md) e in [Terraform Provider](/terraform).
