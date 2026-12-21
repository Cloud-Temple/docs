---
title: Concetti
description: Scopri DBaaS, le offerte PostgreSQL Solo e Duo e le risorse condivise dai database di un’istanza.
---

import Link from '@docusaurus/Link';

# Come funziona un’istanza DBaaS

## Presentazione

Un’**istanza** è la risorsa che crei, configuri ed elimini nella Console. Il **motore** determina come le applicazioni accedono ai dati. L’**offerta** definisce il numero di server e la loro distribuzione tra le zone di disponibilità.

## Vantaggi

È possibile scegliere separatamente la configurazione dell’istanza e lo spazio di archiviazione. I backup automatici consentono di recuperare i dati a un istante preciso, anche tra due backup giornalieri.

## Funzionalità

Al momento è disponibile solo **PostgreSQL**. Le impostazioni seguenti si applicano all’istanza o ai singoli database.

| Impostazione | Ambito | Esempio |
| --- | --- | --- |
| Zona di disponibilità | Istanza | Una zona per Solo, due zone distinte per Duo |
| Dimensione e spazio | Tutti i database | Due database condividono il volume scelto alla creazione |
| Origini autorizzate | Tutte le connessioni all’istanza | Autorizza l’IP pubblico in uscita dell’applicazione |
| Permessi SQL | Account e database | Concedi la lettura su un database e la lettura e scrittura su un altro |
| Ripristino | Intera istanza | Ripristina tutti i database allo stesso istante su una nuova istanza |

## Architettura

La **dimensione dell’istanza** determina le CPU virtuali e la memoria. Lo **spazio di archiviazione** è condiviso da tutti i database. Aggiungere un database non riserva memoria né un volume separato.

### Offerte PostgreSQL {/* #offres */}

**Solo** ospita i database su un unico server. In caso di guasto, i database possono restare indisponibili fino al ripristino del servizio. Solo è adatto allo sviluppo, ai test e alle applicazioni che tollerano interruzioni.

**Duo (progetto pilota)** comprende due server in un’unica istanza. Il server primario riceve le scritture e le replica sul secondo server. Durante il progetto pilota il passaggio è manuale. Se il server primario non è disponibile, contatta l’assistenza Cloud Temple per valutare il passaggio al secondo server con il team del progetto pilota. Se il secondo server non è aggiornato, le scritture non replicate potrebbero andare perse.

Anche le eliminazioni accidentali vengono replicate. Per recuperare i dati precedenti, usa il ripristino a un istante preciso quando la Console mostra un periodo di ripristino.

## Regioni e zone di disponibilità

Per Solo il servizio sceglie una zona, per Duo ne seleziona due distinte. Se scegli tu le zone di Duo, seleziona due zone diverse dal catalogo. Il posizionamento automatico determina dove vengono creati i server. Durante il progetto pilota Duo, il failover rimane manuale.

## Specifiche tecniche

### Configurazioni PostgreSQL Solo e Duo {/* #gabarits */}

La configurazione determina le risorse di ciascun server. Un’istanza Duo M dispone di due server con 2 vCPU e 4 GiB ciascuno. Le query dell’applicazione vengono eseguite sul server primario.

| Solo | Duo (progetto pilota) | vCPU per server | Memoria per server |
| --- | --- | --- | --- |
| Solo S | — | 1 | 2 GiB |
| Solo M | Duo M | 2 | 4 GiB |
| Solo L | Duo L | 2 | 8 GiB |
| Solo XL | Duo XL | 4 | 16 GiB |
| Solo 2XL | Duo 2XL | 8 | 32 GiB |
| Solo 4XL | Duo 4XL | 16 | 64 GiB |
| Solo 8XL | Duo 8XL | 32 | 128 GiB |

Scegli il volume indipendentemente dalla configurazione. In un’istanza Duo da 100 GiB ogni server conserva una copia degli stessi dati. Hai a disposizione 100 GiB per i database. Consulta le offerte disponibili per la tua organizzazione nel catalogo.

Per ogni configurazione è possibile scegliere un volume da 5 a 1024 GiB con incrementi di 1 GiB, esclusi 32 GiB.

Se serve più memoria, scegliendo L invece di M ottieni il doppio della memoria a parità di vCPU. XL è la prima configurazione con più di due vCPU.

### Backup e periodo di ripristino (PostgreSQL Solo)

Il backup automatico è pianificato ogni giorno tra le **03:00 e le 03:30 UTC**. È completo una volta alla settimana e differenziale negli altri giorni. I backup vengono conservati per **sette giorni**.

Tra un backup e l’altro, PostgreSQL registra le modifiche nel log delle transazioni (WAL). Per il ripristino a un istante preciso (PITR), il servizio parte da un backup e riapplica le modifiche fino all’istante richiesto.

Il **periodo di ripristino** nella Console indica gli istanti selezionabili. L’inizio dipende dai backup conservati e la fine dall’archiviazione del WAL. Per un’istanza recente la cronologia può coprire meno di sette giorni.

:::tip[Esempio]
Se hai confermato per errore un’eliminazione alle 14:12 e il periodo include le 14:11, puoi ripristinare alle 14:11 anche se il backup risale a diverse ore prima. La copia conserva i dati eliminati ed esclude tutte le modifiche successive alle 14:11.
:::

Consulta il [tutorial sul ripristino](./tutorials/postgresql/restauration.md).

## Sicurezza e conformità

### Tre requisiti per accedere ai dati

1. **Rete.** L’IPv4 pubblico in uscita del client SQL deve rientrare in un intervallo autorizzato. Se usi un gateway, indica l’indirizzo dopo la traduzione degli indirizzi (NAT).
2. **Connessione cifrata.** Usa host, porta, autorità di certificazione e modalità TLS indicati per l’istanza.
3. **Account SQL.** L’account deve essere attivo e disporre dei permessi necessari sul database.

I <Link to="/console/iam/concepts">permessi della Console</Link> consentono di gestire il servizio. Per connetterti a PostgreSQL usa un account SQL dell’istanza.

### Account principale e account applicativi (PostgreSQL)

Il database iniziale si chiama `app`. L’account principale `app_owner` può creare schemi, tabelle e indici nei database gestiti dell’istanza. Non dispone dei privilegi di superutente PostgreSQL.

Crea un account per applicazione e assegna solo i permessi necessari su ciascun database. **Lettura** consente di consultare i dati. **Lettura/scrittura** consente anche di inserirli, modificarli ed eliminarli. Nessuno dei due profili consente di creare tabelle.

I permessi valgono anche per le tabelle che `app_owner` crea successivamente nel database interessato, sia in `public` sia negli schemi creati da `app_owner`. Il profilo **Lettura/scrittura** consente anche di usare le sequenze create da questo account, ad esempio per generare un identificativo durante un inserimento.

## Responsabilità

Cloud Temple gestisce la manutenzione del server e del motore PostgreSQL, i backup automatici e il ripristino del servizio in caso di perdita del server.

Gestisci le origini autorizzate, gli account SQL e i relativi permessi, gli schemi, le tabelle e i dati. Monitora lo spazio disponibile sul volume condiviso dai database.
