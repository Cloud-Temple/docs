---
title: Guida di avvio (onboarding)
description: "Create la vostra organizzazione, proteggete i vostri accessi, aprite i vostri ambienti, invitate i vostri team e attivate i vostri prodotti. La configurazione sulla piattaforma Cloud Temple, dall'iscrizione al primo deployment."
tags: [onboarding]
---
import shivaLogin from '@site/docs/console/images/shiva_login.png'
import dashboardPersonnaliser from '@site/docs/console/images/dashboard_personnaliser.jpg'
import imgSelector from '@site/docs/console/images/shiva_org_selector.png'
import tenantNew from '@site/docs/console/images/shiva_org_tenant_new.png'
import orgAccess from '@site/docs/console/images/shiva_org_access.png'
import shivaOnboard_004 from '@site/docs/console/iam/images/shiva_onboard_004.png'
import shivaOnboard_005 from '@site/docs/console/iam/images/shiva_onboard_005.png'
import supportSelectProduct from '@site/docs/console/images/console_support_new_ticket_select_product.png'
import tenantProductsEdit from '@site/docs/console/images/shiva_org_tenant_products_edit.png'
import shivaOnboard_008 from '@site/docs/console/images/shiva_onboard_008.png'

# Guida di avvio (onboarding)

Create la vostra organizzazione da un modulo online, in pochi minuti. I vostri ambienti vengono poi creati con un clic dalla Console. Potete attivare e disattivare prodotti in completa autonomia, con fatturazione a consumo. Il tutto su un'infrastruttura sovrana, operata in Francia. La Console segnala, tenant per tenant e prodotto per prodotto, ciò che rientra nella qualificazione **SecNumCloud**.


## Cosa ottenete iscrivendovi

- **Senza ritardo** : un modulo basta. La vostra organizzazione viene creata automaticamente, in pochi minuti, senza intervento dei nostri team.
- **Senza impegno di volume** : i prodotti in self-service sono fatturati a consumo.
- **Senza addendum** : aprite nuovi ambienti sotto il vostro contratto esistente, nelle condizioni che esso prevede.
- **Sovrano per costruzione** : infrastruttura operata in Francia, e un perimetro di qualificazione **SecNumCloud** identificato nella Console.

<a id="les-trois-parcours"></a>

## Le fasi della vostra configurazione

Questa pagina descrive la vostra configurazione end-to-end, nell'ordine in cui la vivete. Ogni fase è breve e rimanda alla documentazione di riferimento per il dettaglio.

1. [Creare la vostra organizzazione](#fase-1-creare-la-vostra-organizzazione) : il modulo di iscrizione e ciò che si innesca dietro.
2. [Connettersi e proteggere i propri accessi](#fase-2-connettersi-e-proteggere-i-propri-accessi) : la connessione, il doppio fattore e gli indirizzi IP autorizzati.
3. [Scegliere o creare un ambiente](#fase-3-scegliere-o-creare-un-ambiente) : un tenant per utilizzo, creato in pochi minuti e in autonomia.
4. [Invitare i propri collaboratori](#fase-4-invitare-i-propri-collaboratori) : i loro account e i loro diritti, tenant per tenant.
5. [Attivare i propri prodotti](#fase-5-attivare-i-propri-prodotti) : aprire, fermare o richiedere un prodotto.
6. [Automatizzare](#passo-6-automatizzare) : l'API della Console e il provider Terraform.

Una volta configurata, la [visita della Console](./console_quickstart) vi presenta il resto dell'interfaccia: dashboard, costi, logging, supporto.

## Il vocabolario, in due parole

Tutta la piattaforma si basa su due livelli.

**La vostra organizzazione**, siete voi: la vostra azienda. Essa porta il vostro contratto e la vostra fatturazione.

**Un tenant**, è un ambiente di lavoro all'interno della vostra organizzazione. Potete averne più di uno, separati gli uni dagli altri.

```
Votre organisation
├── Tenant « production »
├── Tenant « recette »
└── Tenant « lab »
```

Concretamente: firmate **un** contratto e aprite i vostri ambienti nelle condizioni che esso prevede, senza mai mescolare i vostri dati tra loro. Cloisonare un ambiente di test, isolare una filiale o allestire un lab non richiede un addendum.

Due ruoli ricevono degli accessi:

- il **proprietario dell'organizzazione** accede a tutto e invita gli altri utenti
- il **proprietario di un tenant** accede a quell'ambiente

Può essere la stessa persona.

---

<a id="parcours-1-créer-votre-organisation"></a>

## Fase 1. Creare la vostra organizzazione

Questo è il vostro punto di ingresso sulla piattaforma. Avviene una sola volta e si fa online.

### Il modulo di iscrizione

La vostra configurazione inizia con un **modulo di iscrizione online**, di cui il vostro referente Cloud Temple vi comunica l'accesso.

È breve e si compila in un'unica volta. Vi chiede quattro cose.

**Chi siete.** Il nome della vostra organizzazione, la sua forma giuridica, il suo paese di stabilimento e il suo numero SIREN.

**Chi gestirà la piattaforma.** Il nome, il cognome e l'indirizzo e-mail professionale della persona che sarà **proprietario dell'organizzazione**. È questa persona che riceverà gli accessi e che inviterà poi i propri collaboratori.

**Cosa ci metterete.** Il vostro settore di attività e la natura dei dati che il vostro progetto manipola: dati sanitari, dati personali, dati finanziari, dati sensibili.

**Da dove vi connetterete.** Gli indirizzi IP pubblici autorizzati a raggiungere la vostra Console.

:::caution[Gli indirizzi IP non sono opzionali]
Solo gli indirizzi che dichiarate potranno accedere alla Console.

Ricordate di includere **tutti** i vostri siti e le vostre uscite VPN. Un'omissione non è definitiva: l'elenco si arricchisce poi dalla Console, in autonomia (vedere [Aggiungere un indirizzo IP](#aggiungere-un-indirizzo-ip)).
:::

Concludete attestando di essere abilitato a impegnare la vostra organizzazione e accettando le **[condizioni generali](https://www.cloud-temple.com/contracts)**.

### Cosa succede dopo

Tutto è automatico. La vostra organizzazione viene creata a partire dalle informazioni che avete inserito e il vostro spazio si costruisce nei minuti successivi: il vostro annuario di identità, il vostro primo ambiente, i vostri accessi.

Non avete alcuna azione da compiere nel frattempo.

:::tip[Questo primo ambiente arriva vuoto]
L'ambiente creato dalla vostra iscrizione non ha **nessun prodotto attivato**: è montato dal nostro automa, senza modulo, quindi senza selezione possibile. È deliberato: nulla inizia a essere fatturato finché non avete attivato un prodotto voi stessi.

I quattro prodotti in self-service sono **disponibili** nella vostra Console sin dall'apertura. Disponibile non significa attivato: li attivate quando lo decidete, vedere [I prodotti](#les-produits).
:::

### Cosa ricevete

Un'e-mail di **creazione account**, indirizzata al proprietario designato. Vi definite la vostra password e attivate il vostro secondo fattore di autenticazione.

Dettagli: [Le e-mail che ricevete](#les-courriels-que-vous-recevez).

:::tip[E la parte contrattuale?]
Non vi blocca. Le informazioni amministrative e di fatturazione: coordinate di fatturazione, modalità di pagamento, riferimento del buono d'ordine si completano in parallelo, con il vostro referente Cloud Temple. Non aspettate che siano finalizzate per prendere in mano la piattaforma.
:::

---

<a id="connexion-à-votre-tenant-cloud-temple"></a>

## Fase 2. Connettersi e proteggere i propri accessi

<a id="vous-êtes-connecté"></a>

### Connettersi

La Console è accessibile all'indirizzo [shiva.cloud-temple.com](https://shiva.cloud-temple.com), oppure dall'indirizzo diretto che vi è stato comunicato via e-mail.

1. Nella prima pagina, indicate l'[organizzazione](./iam/concepts.md#organizzazioni) nella quale il vostro account è stato creato, poi cliccate su **Accedi**.
2. Autenticatevi con la vostra password, poi con il codice a uso unico del vostro secondo fattore.

<img src={shivaLogin} />

Arrivate sulla pagina di benvenuto della Console. Dopo aver [scelto il vostro tenant di lavoro](#scegliere-il-proprio-tenant-di-lavoro), la **Dashboard** raccoglie le informazioni a cui avete accesso. Il pulsante **Personalizza** permette di scegliere le card, le loro impostazioni e la loro organizzazione in schede: consultate la [guida della dashboard](./dashboard.md).

<img src={dashboardPersonnaliser} alt="Accès à la personnalisation du tableau de bord du tenant" />

### Il doppio fattore è obbligatorio

L'autenticazione a doppio fattore (MFA) è **obbligatoria** per tutti gli account della Console: dopo la password, la Console richiede un codice a uso unico. Lo attivate dall'e-mail di creazione account. Se la vostra organizzazione è federata al vostro stesso annuario, vedere i [meccanismi di autenticazione](./iam/concepts.md#meccanismi-di-autenticazione).

### Aggiungere un indirizzo IP

La Console essendo ospitata su un'infrastruttura qualificata SecNumCloud, il suo accesso è limitato agli indirizzi IP pubblici che avete autorizzato.

L'**aggiunta** si fa dalla Console, in **Amministrazione > Accessi**. La pagina elenca gli indirizzi pubblici autorizzati; il pulsante **« Aggiungi un IP »** ne dichiara uno nuovo, in notazione CIDR, con una descrizione.

Vi serve il diritto `console_public_access_read` per consultare l'elenco e `console_public_access_write` per arricchirlo.

Contate una **decina di minuti** prima che il nuovo indirizzo sia effettivo.

:::caution[Questo elenco è quello della vostra organizzazione]
C'è un solo elenco per tutta l'organizzazione. La pagina è raggiungibile da un tenant, ma **un indirizzo aggiunto lì autorizza l'accesso alla Console per tutta l'organizzazione**, non solo per quel tenant.
:::

La **rimozione** di un indirizzo, invece, passa tramite una **richiesta di supporto** dalla Console. È deliberato: rimuovere un accesso è un'operazione irreversibile per chi si connette dietro.

<img src={orgAccess} />

Per andare oltre: le [raccomandazioni di sicurezza](./security/security_recommendations.md) per l'accesso alla Console.

---

<a id="parcours-2-ajouter-un-environnement"></a>

## Fase 3. Scegliere o creare un ambiente

### Scegliere il proprio tenant di lavoro

Le risorse tecniche (calcolo, storage, rete…) sono **proprie di ciascun tenant** e non sono condivise tra tenant. Prima di agire, scegliete il tenant in cui lavorate:

- dalla barra in alto della Console, aprite il **selettore di tenant** (mostra la vostra organizzazione e, quando lavorate in un tenant, quel tenant) e cliccate sul tenant desiderato nella sezione **Tenants**;
- oppure da **Amministrazione > Tenants**, usate l'azione **« Connettersi al tenant »** di una riga.

Il selettore segnala con un badge **SecNumCloud** i tenant qualificati.

<img src={imgSelector} />

### Creare un nuovo ambiente

Avete già un'organizzazione e volete un nuovo ambiente, per un test, un nuovo progetto o una filiale.

**Fate tutto dalla Console, nelle condizioni del vostro contratto. Nessuna azione nei nostri confronti è necessaria.**

### Le fasi

1. Da **Amministrazione > Tenants**, cliccate su **« Nuovo tenant »**.
2. Dategli un **nome** parlante: *production*, *recette*, il nome di un progetto. Il nome è controllato in tempo reale; una descrizione è possibile.
3. Il creatore del tenant ne diventa proprietario di default. Potrà aggiungere altri responsabili in seguito, tramite la scheda **Utenti**, una volta connesso al tenant.
4. Scegliete i **prodotti** da attivare, poi validate con **« Crea »**.

<img src={tenantNew} />

### Cosa succede dopo

Il vostro ambiente si costruisce da solo, in pochi minuti. Non avete nulla da fare.

Se il proprietario del tenant non ha ancora un account, riceve la sua e-mail di creazione account. Se ne ha già uno, accede al nuovo ambiente senza nuova invito.

:::tip[Niente è attivato di default]
Scegliete i prodotti del tenant **sin dal modulo di creazione** (la fase 4 qui sopra) e fate evolvere questo perimetro in qualsiasi momento. Nessun prodotto si apre senza che lo abbiate spuntato: pagate solo ciò che consumate.
:::

---

## Fase 4. Invitare i propri collaboratori

Gli account sono **globali all'organizzazione**; i diritti, invece, si danno **tenant per tenant**.

1. **Invitate il collaboratore.** Da **Amministrazione > Utenti**, il pulsante **« Nuovo utente »** richiede il suo indirizzo e-mail. Riceve un'e-mail di verifica; il suo account appare grigio finché non l'ha validata.
2. **Dategli i suoi diritti.** Un account appena creato non ha **nessun diritto**. Nel menu **Azioni** dell'utente, scegliete **« Modifica »**, poi spuntate le permissioni necessarie, in ciascun tenant dove deve intervenire.

<img src={shivaOnboard_004} />

<img src={shivaOnboard_005} />

Per invitare un utente o dargli una permissione, vi serve il diritto `iam_write`, e potete dare solo una permissione che possedete voi stessi.

Il dettaglio delle procedure (reiscrizione, rimozione, proprietari di tenant) e l'elenco delle permissioni sono nella [riferenza IAM](./iam/concepts.md). Se la vostra organizzazione usa il proprio annuario di identità, vedere i [tutorial di federazione di identità](/console/iam/tutorials).

### Cambiare un responsabile

Il proprietario dell'organizzazione gestisce gli utenti e i loro diritti direttamente dalla Console: vedere [Identità e accessi](/console/iam).

Può anche **delegare** i suoi diritti a un partner esterno o a un project manager Cloud Temple: utile se affidate l'exploitation a un terzo.

---

<a id="parcours-3-faire-évoluer-un-environnement"></a>

## Fase 5. Attivare i propri prodotti

I vostri bisogni cambiano. Ecco come far evolvere il perimetro di un ambiente esistente.

### Attivare un prodotto

Se il prodotto fa parte del vostro catalogo e si integra alla Console, vi appare: **attivatelo in completa autonomia** sul tenant interessato. Contate qualche minuto prima che sia utilizzabile.

Dall'elenco dei vostri tenant, l'azione **« Modifica i prodotti »** apre il catalogo. Spuntate quelli che volete aprire, deselezionate quelli che volete fermare, poi **Salva**.

Se non appare, è perché non è ancora nel vostro catalogo, o perché si tratta di un servizio gestito fuori Console: vedere [Richiedere un prodotto aggiuntivo](#demander-un-produit-supplémentaire).

<img src={tenantProductsEdit} />

### Fermare un prodotto

Potete disattivare un prodotto di cui non vi servite più, e la fatturazione si ferma con esso.

Una verifica ha luogo prima: se delle risorse sono ancora consumate, la disattivazione è rifiutata e la Console vi indica cosa blocca. Eliminate queste risorse, poi riprovate.

È una protezione: evita di tagliare un servizio ancora usato e di perderne i dati.

### I prodotti {/* #les-produits */}

#### Cosa attivate voi stessi

Nessun prodotto è attivato di default, né alla creazione della vostra organizzazione, né a quella di un tenant. Quattro prodotti sono invece **disponibili** nella vostra Console sin dall'apertura: li attivate voi stessi, sul tenant di vostra scelta. Sono **fatturati a consumo**, senza impegno di volume né soglia da negoziare: pagate solo ciò che consumate.

| Prodotto | A cosa serve | Sapere di più |
| --- | --- | --- |
| **VM Instances** | Macchine virtuali on-demand | [Documentazione](/public_cloud/vm_instances) |
| **VPC** | Una rete privata virtuale | [Documentazione](/network/vpc) |
| **LLMaaS** | Modelli di IA sovrani | [Documentazione](/llmaas) |
| **Object Storage** | Storage compatibile S3 | [Documentazione](/storage/oss) |

#### Il resto del catalogo

Questi prodotti si attivano nell'ambito del vostro contratto, con il vostro referente commerciale:

- [IaaS VMware](/iaas_vmware) e [IaaS OpenSource](/iaas_opensource)
- [Bare Metal](/iaas_bare-metal)
- [PaaS OpenShift](/paas_openshift) e [Kubernetes gestito](/managed_kubernetes)
- Database gestiti: [PostgreSQL](/managed_postgresql), [MariaDB](/managed_mariadb)
- [Bastion](/bastion)
- [Colocation](/housing)
- [Private Backbone](/network/private_backbone) e [Internet](/network/internet)
- [Marketplace](/marketplace)

Panoramica: [i nostri prodotti su cloud-temple.com](https://www.cloud-temple.com/produits/).

### Richiedere un prodotto aggiuntivo {/* #demander-un-produit-supplémentaire */}

Il prodotto che desiderate non compare nella vostra Console? Due casi:

- **Servizio gestito fuori Console** (Kubernetes gestito, database gestiti, AIOps): non comparirà nella Console. Richiedetelo al vostro referente commerciale; i team Cloud Temple lo mettono in servizio.
- **Altro prodotto**: non è ancora presente nel vostro catalogo. Seguite questi passaggi:

1. Dalla Console, create una **richiesta di supporto**
2. Indicate il **prodotto** interessato e il volume previsto, se lo conoscete
3. Vi ricontatteremo per le condizioni
4. Una volta validato, il prodotto comparirà nella vostra Console
5. Potrete attivarlo su uno o più tenant

<img src={supportSelectProduct} />

#### Cambiare livello di supporto

Esistono tre livelli, presentati sul [nostro sito](https://www.cloud-temple.com/produits/niveaux-de-support).

Potete salire o scendere di livello: fate la richiesta tramite il supporto dalla Console, oppure al vostro referente commerciale.

---

## Passo 6. Automatizzare

Tutto ciò che fate nella Console è possibile anche tramite programma.

- **L'API della Console** dà accesso a tutte le sue funzionalità. Vi autenticate con una chiave API, o *Personal Access Token* (PAT), legata a un tenant e all'utente che l'ha creata. Il dettaglio delle chiamate è consultabile dal menu utente (il vostro avatar, in alto a destra), voce **APIs**. Vedere la [documentazione dell'API](./api.md).
- **Il provider Terraform** pilota la vostra piattaforma *as code*. Vedere [Terraform Provider](/terraform).

<img src={shivaOnboard_008} />

---

## Le email che ricevete {/* #les-courriels-que-vous-recevez */}

Un'unica email richiede un'azione da parte vostra.

### L'email di creazione dell'account

| | |
| --- | --- |
| **Mittente** | `shiva.support@cloud-temple.com` |
| **Chi la riceve** | Il proprietario dell'organizzazione, poi ogni proprietario di tenant che non ha ancora un account |
| **Cosa contiene** | Un link per scegliere la password e attivare il secondo fattore (OTP) |
| **Quando** | Qualche minuto dopo la creazione |
| **Validità** | **96 ore** |

:::warning[Link scaduto?]
Oltre le 96 ore, il link non funziona più. È una misura di sicurezza, non un guasto.

Scrivete a **`shiva.support@cloud-temple.com`**: ve ne inviamo uno nuovo.

È l'unico canale utilizzabile a questo stadio: senza accesso alla Console, non potete ancora aprirvi una richiesta.
:::

:::note[Niente ricevuto?]
Controllate la posta indesiderata: il messaggio viene talvolta filtrato. È spedito da **`shiva.support@cloud-temple.com`**: autorizzate questo indirizzo nella vostra casella di posta. Se non avete ricevuto nulla entro un'ora, contattateci allo stesso indirizzo.
:::

---

## Domande frequenti

**Quanto tempo richiede la creazione di un ambiente?**
Qualche minuto. La creazione è automatica, sia per il vostro primo arrivo che per un nuovo ambiente.

**Quanti tenant posso creare?**
Quanti ne servono, nelle condizioni del vostro contratto.

**Il mio progetto riguarda dati sanitari o dati sensibili. Posso iscrivermi online?**
Sì. Segnalatelo nel modulo: la vostra organizzazione viene creata normalmente e i nostri team vi accompagnano nell'apertura dei servizi interessati.

**Posso affidare la gestione a un fornitore esterno?**
Sì. Il proprietario dell'organizzazione può delegare i propri diritti a un partner esterno o a un project manager Cloud Temple.

**Ho dimenticato un indirizzo IP, non riesco più a connettermi.**
Se un collega della vostra organizzazione ha ancora accesso alla Console, aggiunge l'indirizzo da **Amministrazione > Accessi**. Se nessuno ha più accesso, scrivete a **`shiva.support@cloud-temple.com`**: è il canale di emergenza quando la Console è irraggiungibile.

**Ho appena attivato un prodotto, non lo vedo ancora.**
Aspettate qualche minuto. Se non compare ancora, contattate il supporto.

Altre domande su account e permessi: vedere le [domande frequenti IAM](./iam/quickstart.md).

---

## Andare oltre

<div class="card-grid">
  <div class="card">
    <h3>Visita della Console</h3>
    <p>Il resto dell'interfaccia: dashboard, costi, logging, supporto.</p>
    <a href="./console_quickstart" class="card-link">Fare la visita &rarr;</a>
  </div>
  <div class="card">
    <h3>Identità e accessi</h3>
    <p>Il riferimento degli account, dei proprietari e dei permessi, tenant per tenant.</p>
    <a href="./iam" class="card-link">Esplorare l'IAM &rarr;</a>
  </div>
  <div class="card">
    <h3>Ordinare risorse</h3>
    <p>Deployate le vostre prime risorse e seguite la loro messa a disposizione.</p>
    <a href="./orders" class="card-link">Vedere gli ordini &rarr;</a>
  </div>
  <div class="card">
    <h3>Fatturazione</h3>
    <p>Seguite il vostro consumo per tenant e per prodotto, nel corso del mese.</p>
    <a href="./billing/concepts" class="card-link">Accedere al modulo &rarr;</a>
  </div>
  <div class="card">
    <h3>Responsabilità condivise</h3>
    <p>Cosa opera Cloud Temple, cosa resta a vostro carico.</p>
    <a href="../shared-responsibility" class="card-link">Leggere il modello &rarr;</a>
  </div>
  <div class="card">
    <h3>Impegni e SLA</h3>
    <p>Livelli di servizio, disponibilità e condizioni contrattuali.</p>
    <a href="https://www.cloud-temple.com/contracts" class="card-link">Consultare gli impegni &rarr;</a>
  </div>
</div>
