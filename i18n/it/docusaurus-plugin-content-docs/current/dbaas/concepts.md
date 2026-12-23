---
title: Concetti
description: Architettura, configurazioni, limiti, backup e sicurezza di DBaaS PostgreSQL, offerte Solo e Duo.
---

import Link from '@docusaurus/Link';

## Presentazione

**DBaaS** (*Database as a Service*) fornisce istanze PostgreSQL che puoi creare e amministrare dalla Console Cloud Temple. Il server, il motore e i backup sono gestiti da Cloud Temple. Tu gestisci i database, i dati e l’accesso delle applicazioni.

Il servizio si rivolge ai team che usano PostgreSQL senza volersi occupare della sua gestione operativa. L’offerta **Solo** è adatta in particolare allo sviluppo, al collaudo e alle applicazioni che tollerano un’interruzione. L’offerta **Duo** si rivolge alle applicazioni che non possono attendere un ripristino in caso di perdita di un server.

Un’**istanza** è la risorsa che crei, configuri ed elimini nella Console. Può ospitare più database. L’**offerta** determina il numero di server dell’istanza e la loro distribuzione tra le zone di disponibilità.

## Vantaggi

| Vantaggio | Descrizione |
| --- | --- |
| Gestione operativa inclusa | La manutenzione del server e del motore PostgreSQL è a carico del servizio |
| Dimensionamento in due scelte | Alla creazione scegli la configurazione e il volume di archiviazione indipendentemente l’una dall’altro |
| Continuità a scelta | Scegli Solo o Duo per ogni istanza, in base alla criticità dell’applicazione |
| Ritorno a un istante preciso | Ritrovi i dati com’erano a un istante scelto, anche tra due backup giornalieri |
| Accessi sotto controllo | Scegli gli indirizzi autorizzati a connettersi e i privilegi di ogni account su ciascun database |
| Strumenti standard | I client, i driver e gli strumenti PostgreSQL che usi abitualmente si connettono senza componenti proprietari |

## Funzionalità

Il motore disponibile è **PostgreSQL**. Dalla Console puoi:

- creare ed eliminare un’istanza, i suoi database e i suoi account SQL;
- assegnare un profilo **Lettura** o **Lettura/scrittura** a un account, database per database;
- modificare gli indirizzi autorizzati a connettersi;
- ripristinare un’istanza a un istante preciso, in una nuova istanza;
- scegliere la modalità di failover di un’istanza Duo;
- consultare le metriche e le attività dell’istanza.

Ogni impostazione si applica all’intera istanza o a un database:

| Impostazione | Ambito | Esempio |
| --- | --- | --- |
| Zona di disponibilità | Istanza | Scegliere una zona per Solo, due zone distinte per Duo, oppure lasciare la scelta al servizio |
| Configurazione e spazio di archiviazione | Tutti i database | Due database condividono il volume scelto alla creazione |
| Origini consentite | Tutte le connessioni all’istanza | Autorizzare l’uscita Internet dell’applicazione |
| Privilegi SQL | Account e database | Concedere la lettura su un database e la lettura/scrittura su un altro |
| Ripristino | Intera istanza | Ritrovare tutti i database allo stesso istante in una nuova istanza |

## Architettura

Un’istanza Solo si basa su un server, collocato in una zona di disponibilità. Un’istanza Duo si basa su due server, collocati in due zone distinte. La **configurazione** determina il numero di processori virtuali e la memoria di ciascun server. Lo **spazio di archiviazione** determina lo spazio disponibile per l’insieme dei database. Aggiungere un database a un’istanza esistente non gli riserva né memoria né un volume separato.

Le applicazioni si connettono tramite Internet, in TLS, con l’host e la porta propri dell’istanza. Solo gli indirizzi che autorizzi possono aprire una connessione.

### Offerte Solo e Duo {/* #offres */}

| | Solo | Duo |
| --- | --- | --- |
| Server | Un server, in una zona | Due server, in due zone |
| Copie dei dati | Una copia | Due copie, con replica sincrona |
| Perdita del server primario | Ripresa del servizio a partire dai backup | Failover sul secondo server, in base al suo stato e alla modalità scelta |
| Configurazioni | Da S a 8XL | Da M a 8XL |
| Backup automatici e ripristino a un istante preciso | Sì | Sì |

In un’istanza Duo le applicazioni usano un unico punto di connessione, che porta al **server primario**. Il **secondo server** conserva una copia dei dati e non è accessibile in lettura. Quando i due server sono sincronizzati, ogni scrittura attende la conferma del secondo: è quindi un po’ più lenta che in un’istanza Solo.

Duo protegge i database dalla perdita di un server. Anche le eliminazioni e gli errori di inserimento vengono replicati: per tornare indietro, usa il [ripristino a un istante preciso](#sauvegardes).

## Regioni e zone di disponibilità

DBaaS PostgreSQL è disponibile nella regione **FR1**. I dati sono ospitati in Francia.

Alla creazione scegli una zona di disponibilità per Solo o due zone distinte per Duo. Puoi anche lasciare **Automatica**: in questo caso è il servizio a scegliere per te. Le zone di un’istanza non cambiano dopo la creazione.

Consulta i [concetti relativi alle regioni e alle zone di disponibilità](../additional_content/concepts_regional.md).

## Specifiche tecniche

### Configurazioni {/* #gabarits */}

| Solo | Duo | vCPU per server | Memoria per server |
| --- | --- | --- | --- |
| Solo S | — | 1 | 2 GiB |
| Solo M | Duo M | 2 | 4 GiB |
| Solo L | Duo L | 2 | 8 GiB |
| Solo XL | Duo XL | 4 | 16 GiB |
| Solo 2XL | Duo 2XL | 8 | 32 GiB |
| Solo 4XL | Duo 4XL | 16 | 64 GiB |
| Solo 8XL | Duo 8XL | 32 | 128 GiB |

Le query delle applicazioni vengono eseguite sul server primario: un’istanza Duo M offre quindi ai database la stessa potenza di calcolo di un’istanza Solo M.

Se l’applicazione richiede più memoria, la configurazione L offre il doppio della memoria della M a parità di vCPU. XL è la prima configurazione con più di due vCPU.

### Spazio di archiviazione

Scegli il volume indipendentemente dalla configurazione. Il catalogo propone da 5 a 1024 GiB, con incrementi di 1 GiB, a eccezione di 32 GiB. La creazione viene rifiutata se la capacità disponibile è insufficiente al momento della richiesta.

In un’istanza Duo ogni server conserva una copia completa dei dati. Se scegli 100 GiB, hai a disposizione 100 GiB per i database.

### Limiti

| Elemento | Limite |
| --- | --- |
| Offerta, configurazione, spazio di archiviazione, zone e versione principale | Non modificabili dopo la creazione dell’istanza |
| Origini consentite | Da 1 a 16 intervalli IPv4 in formato CIDR per istanza. IPv6 e `0.0.0.0/0` non sono accettati |
| Accesso di rete | Solo tramite Internet, senza endpoint privato |
| Connessioni simultanee | Numero limitato per istanza: dimensiona i pool di connessioni delle applicazioni sullo stretto necessario |
| Nome di un’istanza | Massimo 128 caratteri. Il nome di un’istanza eliminata resta riservato |
| Nome di un database o di un account | Massimo 63 caratteri. I prefissi `pg_` e `dbaas_` vengono rifiutati |
| Privilegi di un account secondario | Massimo 16 database |
| Backup | Solo automatici, con una conservazione impostata su sette giorni |
| Istanza creata tramite ripristino | Non può essere a sua volta ripristinata a un istante preciso |
| Secondo server di un’istanza Duo | Nessun accesso in lettura |
| Tabelle `UNLOGGED` in un’istanza Duo | Contenuto non replicato, perso in caso di failover |
| Privilegi PostgreSQL | Nessun account superutente |

Per cambiare offerta, configurazione o volume, consulta le [domande frequenti](./faq.md#capacite).

## Sicurezza e conformità

DBaaS PostgreSQL è ospitato su un’infrastruttura qualificata SecNumCloud, certificata HDS e ISO 27001. Il servizio DBaaS in sé non è qualificato SecNumCloud.

### Tre condizioni per accedere ai dati

1. **Rete.** L’indirizzo IPv4 pubblico in uscita del client SQL deve rientrare in un intervallo autorizzato sull’istanza. Se il client passa da un gateway, conta l’indirizzo dopo la traduzione degli indirizzi (NAT).
2. **Connessione cifrata.** Usa l’host, la porta, l’autorità di certificazione e la modalità TLS indicati per l’istanza.
3. **Account SQL.** L’account deve essere attivo e disporre dei privilegi necessari sul database richiesto.

I <Link to="/console/iam/concepts">permessi della Console</Link> consentono di amministrare il servizio. Per aprire una sessione PostgreSQL, usa un account SQL dell’istanza.

### Account principale e account applicativi

Il database iniziale si chiama `app`. L’account principale `app_owner` consente di creare schemi, tabelle e indici nei database gestiti dell’istanza. Non dispone dei privilegi di superutente PostgreSQL.

Per l’uso ordinario, crea un account per applicazione e assegnagli i privilegi necessari su ciascun database. **Lettura** consente di consultare i dati. **Lettura/scrittura** consente anche di inserirli, modificarli ed eliminarli. Nessuno dei due profili consente di creare una tabella né di svuotarla con `TRUNCATE`.

I privilegi valgono anche per le tabelle che `app_owner` crea successivamente nel database interessato, sia in `public` sia negli schemi creati da `app_owner`. Il profilo **Lettura/scrittura** consente anche di usare le sequenze create da questo account, ad esempio per generare un identificativo durante un inserimento.

## Backup e continuità

### Backup e periodo di ripristino {/* #sauvegardes */}

Un backup automatico è pianificato ogni giorno tra le **03:00 e le 03:30 UTC**. Se un’esecuzione pianificata viene saltata, il backup può essere eseguito più tardi, al di fuori di questa fascia oraria. È previsto un backup completo ogni settimana, poi backup differenziali negli altri giorni. La conservazione è impostata su **sette giorni**.

Tra un backup e l’altro, PostgreSQL registra le modifiche nel log delle transazioni (WAL). Per un ripristino a un istante preciso (*Point-in-Time Recovery*, o PITR), il servizio parte da un backup e riapplica questo log fino all’istante richiesto.

Il **periodo di ripristino** mostrato nella Console indica gli istanti che puoi selezionare. L’inizio dipende dai backup conservati e la fine dall’archiviazione del log. Un’istanza recente offre quindi meno di sette giorni di cronologia.

Il ripristino crea una nuova istanza con l’offerta, la configurazione, il volume e la versione principale dell’origine. Il backup di questa nuova istanza viene eseguito automaticamente, ma l’istanza non offre un periodo di ripristino.

:::tip[Esempio]
Un’eliminazione accidentale è stata confermata alle 14:12. Se il periodo proposto include le 14:11, puoi ripristinare l’istanza alle 14:11, anche se il backup giornaliero è stato eseguito diverse ore prima. La copia conserva i dati eliminati ed esclude tutte le modifiche successive alle 14:11.
:::

Consulta il [tutorial sul ripristino](./tutorials/postgresql/restauration.md).

### Perdita del server o manutenzione di un’istanza Solo {/* #panne-solo */}

In caso di perdita del server, il servizio viene ristabilito a partire dai backup. Tutti i database dell’istanza restano indisponibili durante l’intervento e le scritture successive all’ultimo istante recuperabile possono andare perse. Anche una manutenzione del motore può interrompere le connessioni: prevedi la riconnessione automatica delle applicazioni.

### Failover di un’istanza Duo {/* #bascule */}

Durante un **failover**, il secondo server diventa il server primario. Puoi scegliere la modalità di failover:

- **Automatica** (impostazione predefinita). Se il server primario è perso e il secondo è aggiornato, il secondo subentra senza intervento.
- **Manuale**. In caso di perdita del server primario, il failover attende il tuo ordine. Fino ad allora i database restano indisponibili. Cloud Temple può tuttavia eseguire il failover dell’istanza senza perdite durante una manutenzione annunciata, o per proteggerla se il volume si avvicina alla saturazione.

| Situazione | Conseguenza |
| --- | --- |
| Il server primario è perso, il secondo è aggiornato | Il secondo subentra, automaticamente o su tuo ordine in base alla modalità scelta. Le scritture confermate vengono conservate. Se il precedente server primario non torna disponibile, Cloud Temple lo ricrea |
| Il server primario è perso, il secondo è in ritardo o il suo stato non può essere confermato | Nessun failover automatico, qualunque sia la modalità. Scegli tu: attendere il ritorno del server primario, oppure eseguire il failover accettando di perdere scritture già confermate. I database restano indisponibili fino alla tua decisione o al ritorno del server |
| Il secondo server è perso | Le scritture vengono sospese per un breve momento, poi riprendono sul solo server primario. Cloud Temple ricrea il secondo server |
| La zona che ospita l’accesso di rete ai database è persa | Cloud Temple ristabilisce l’accesso con un intervento manuale. Fino ad allora i database restano inaccessibili. I dati già replicati sono conservati nell’altra zona. Se anche il server primario è perso, si applicano le regole di failover riportate sopra |
| Entrambi i server sono persi | Il servizio viene ristabilito a partire dai backup, come per un’istanza Solo |

Dopo la perdita di un server, l’istanza funziona con una sola copia dei dati fino al ritorno del secondo. Un nuovo guasto in questo periodo non consente un failover.

Dopo un failover o un intervento, la modalità attiva può differire temporaneamente da quella che hai scelto. Se usi la modalità manuale, verifica che sia di nuovo attiva: fino ad allora, un nuovo guasto può attivare un failover automatico senza perdite.

Un failover interrompe le connessioni in corso. Le applicazioni si riconnettono con gli stessi parametri: prevedi una riconnessione automatica e controlla le transazioni il cui esito è rimasto sconosciuto.

:::warning[Cambiare modalità durante un guasto]
Se l’istanza attende il tuo ordine e il failover è possibile senza perdite, il passaggio alla modalità automatica lo avvia immediatamente. Se alcune scritture rischiano di andare perse, cambiare modalità non basta: resta necessario il tuo consenso esplicito.
:::

:::warning[Mantenere la garanzia sulle scritture]
Una sessione che imposta `synchronous_commit` su `local` o `off` non attende più la conferma del secondo server. Le sue ultime scritture possono andare perse durante un failover, anche se PostgreSQL le ha confermate. Mantieni l’impostazione predefinita per i dati importanti.
:::

Consulta le [domande frequenti](./faq.md#duo) per sapere come riprendere le scritture dopo un failover.

## Versioni e ciclo di vita

Scegli la versione principale di PostgreSQL alla creazione: **18** o **17**. Il modulo mostra le versioni disponibili per l’offerta scelta. Il ripristino mantiene la versione principale dell’origine. Per passare da PostgreSQL 17 a PostgreSQL 18, crea un’istanza in versione 18, poi [trasferisci i database](./tutorials/postgresql/restauration.md#transfert).

## Disponibilità del servizio

Cloud Temple si impegna su una disponibilità del 99,5% per mese solare, per le offerte Solo e Duo. Le modalità di misurazione e le esclusioni sono precisate nelle tue condizioni contrattuali.

## Responsabilità

Cloud Temple si occupa della manutenzione del server e del motore PostgreSQL, dei backup automatici e della ripresa del servizio in caso di perdita di un server. In un’istanza Duo, Cloud Temple ricrea anche il server perso.

Tu scegli la modalità di failover di un’istanza Duo e decidi se eseguire un failover che comporterebbe una perdita di scritture. Gestisci le origini consentite, gli account SQL e i relativi privilegi, gli schemi, le tabelle e i dati. Monitora lo spazio disponibile sul volume condiviso dai database.

## Reversibilità

Puoi esportare i database in qualsiasi momento, in autonomia, con gli strumenti standard di PostgreSQL e senza formati proprietari. Il tutorial [Trasferire i database in un’altra istanza](./tutorials/postgresql/restauration.md#transfert) descrive la procedura con `pg_dump` e `pg_restore`. Gli account SQL e le relative password non fanno parte dell’esportazione di un database: ricreali sull’istanza di destinazione.

L’eliminazione di un’istanza distrugge anche i suoi backup. Esporta i dati e verifica le esportazioni prima di richiederla.

## Prezzi

Il servizio è fatturato a ore; ogni ora iniziata viene addebitata. Lo spazio di archiviazione di un’istanza Duo viene conteggiato una sola volta, comprese le sue due copie. Per entrambe le offerte, i backup sono inclusi fino al doppio dello spazio di archiviazione allocato, dopo la compressione. Il volume aggiuntivo viene fatturato separatamente. I prezzi sono pubblicati nella pagina prodotto del sito Cloud Temple:
[DBaaS PostgreSQL — prezzi](https://www.cloud-temple.com/produits/database-as-a-service-postgresql/).
