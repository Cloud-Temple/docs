---
title: Concetti
description: Scopri come funzionano l’istanza PostgreSQL Solo, i database, gli accessi SQL e il periodo di ripristino.
---

import Link from '@docusaurus/Link';

# Come funziona un’istanza PostgreSQL Solo

## Presentazione

Un’istanza PostgreSQL Solo ospita uno o più database su un unico server. È adatta agli ambienti di sviluppo e di test e alle applicazioni che tollerano interruzioni del servizio.

## Vantaggi

È possibile scegliere separatamente la configurazione dell’istanza e lo spazio di archiviazione. I backup automatici consentono di recuperare i dati a un istante preciso, anche tra due backup giornalieri.

## Funzionalità

| Impostazione | Ambito | Esempio |
| --- | --- | --- |
| Zona di disponibilità | Istanza | Scegli una zona proposta o il posizionamento automatico |
| Dimensione e spazio | Tutti i database | Due database condividono il volume scelto alla creazione |
| Origini autorizzate | Tutte le connessioni all’istanza | Autorizza l’IP pubblico in uscita dell’applicazione |
| Permessi SQL | Account e database | Concedi la lettura su un database e la lettura e scrittura su un altro |
| Ripristino | Intera istanza | Ripristina tutti i database allo stesso istante su una nuova istanza |

## Architettura

La **dimensione dell’istanza** determina le CPU virtuali e la memoria. Lo **spazio di archiviazione** è condiviso da tutti i database. Aggiungere un database non riserva memoria né un volume separato.

Solo usa un unico server senza server di riserva. Un’interruzione può rendere indisponibili tutti i database.

## Regioni e zone di disponibilità

Ogni istanza Solo risiede in una sola zona di disponibilità. Durante la creazione, scegli una delle zone proposte nella Console o seleziona **Automatica** per lasciare la scelta al servizio.

## Specifiche tecniche

### Configurazioni PostgreSQL Solo {/* #gabarits */}

Lo spazio di archiviazione si sceglie separatamente per tutte e sette le configurazioni. Verifica nel modulo di creazione quali sono disponibili per la tua organizzazione nella zona scelta.

| Configurazione | vCPU | Memoria |
| --- | --- | --- |
| Solo S | 1 | 2 GiB |
| Solo M | 2 | 4 GiB |
| Solo L | 2 | 8 GiB |
| Solo XL | 4 | 16 GiB |
| Solo 2XL | 8 | 32 GiB |
| Solo 4XL | 16 | 64 GiB |
| Solo 8XL | 32 | 128 GiB |

Per ogni configurazione è possibile scegliere un volume da 5 a 1024 GiB con incrementi di 1 GiB, esclusi 32 GiB.

Se serve più memoria, scegliendo L invece di M ottieni il doppio della memoria a parità di vCPU. XL è la prima configurazione con più di due vCPU.

### Backup e periodo di ripristino

Il backup automatico è pianificato ogni giorno tra le **03:00 e le 03:30 UTC**. È completo una volta alla settimana e differenziale negli altri giorni. I backup vengono conservati per **sette giorni**.

Tra un backup e l’altro, PostgreSQL registra le modifiche nel log delle transazioni (WAL). Per il ripristino a un istante preciso (PITR), il servizio parte da un backup e riapplica le modifiche fino all’istante richiesto.

Il **periodo di ripristino** nella Console indica gli istanti selezionabili. L’inizio dipende dai backup conservati e la fine dall’archiviazione del WAL. Per un’istanza recente la cronologia può coprire meno di sette giorni.

:::tip[Esempio]
Se hai confermato per errore un’eliminazione alle 14:12 e il periodo include le 14:11, puoi ripristinare alle 14:11 anche se il backup risale a diverse ore prima. La copia conserva i dati eliminati ed esclude tutte le modifiche successive alle 14:11.
:::

Consulta il [tutorial sul ripristino](./tutorials/restauration.md).

## Sicurezza e conformità

### Tre requisiti per accedere ai dati

1. **Rete.** L’IPv4 pubblico in uscita del client SQL deve rientrare in un intervallo autorizzato. Se usi un gateway, indica l’indirizzo dopo la traduzione degli indirizzi (NAT).
2. **Connessione cifrata.** Il client verifica il certificato e il nome host del server con i parametri dell’istanza.
3. **Account SQL.** L’account deve essere attivo e disporre dei permessi necessari sul database.

I <Link to="/console/iam">permessi della Console</Link> consentono di gestire il servizio. Per connetterti a PostgreSQL usa un account SQL dell’istanza.

### Account principale e account applicativi

Il database iniziale si chiama `app`. L’account principale `app_owner` può creare schemi, tabelle e indici nei database gestiti dell’istanza. Non dispone dei privilegi di superutente PostgreSQL.

Crea un account per applicazione e assegna solo i permessi necessari su ciascun database. **Lettura** consente di consultare i dati. **Lettura/scrittura** consente anche di inserirli, modificarli ed eliminarli. Nessuno dei due profili consente di creare tabelle.

## Responsabilità

Cloud Temple gestisce la manutenzione del server e del motore PostgreSQL, i backup automatici e il ripristino del servizio in caso di perdita del server.

Gestisci le origini autorizzate, gli account SQL e i relativi permessi, gli schemi, le tabelle e i dati. Monitora lo spazio disponibile sul volume condiviso dai database.
