---
slug: /dbaas/tutorials
title: Gestire un’istanza PostgreSQL
sidebar_label: Gestione
description: Gestire gli accessi
---

import base from '@site/docs/dbaas/images/dbaas_base_001.png';
import bases from '@site/docs/dbaas/images/dbaas_bases_001.png';
import compte from '@site/docs/dbaas/images/dbaas_compte_001.png';
import comptes from '@site/docs/dbaas/images/dbaas_comptes_001.png';
import rotation from '@site/docs/dbaas/images/dbaas_rotation_001.png';
import metriques from '@site/docs/dbaas/images/dbaas_metriques_001.png';

# Gestire un’istanza PostgreSQL

In **Database → Istanze**, apri un’istanza con stato **In funzione**. Su una stessa istanza, attendi la fine di ogni operazione prima di avviare la successiva. La scheda **Informazioni** consente di consultare le **Attività della Console** se disponi dei permessi corrispondenti.

- [Creare un’istanza e connettersi](./quickstart.md)
- [Verificare l’accesso con psql e Sequelize](./connexion.md)
- [Ripristinare un’istanza a un istante scelto](./restauration.md)

## Creare un database e un account applicativo {/* #compte */}

Un’applicazione deve leggere e modificare i dati del database `commandes`. Usa l’account `service_commandes`. L’account principale resta riservato alla creazione degli oggetti SQL.

### Aggiungere un database

In **Database**, fai clic su **Nuovo database**, inserisci `commandes` e conferma. Attendi la fine dell’attività e verifica che il database compaia nell’elenco.

<img src={base} alt="Creazione del database commandes" loading="lazy" />

Verifica che il database mostri lo stato **Pronto**. Connettiti a `commandes` con `app_owner` per creare gli schemi e le tabelle necessari all’applicazione.

<img src={bases} alt="Database app e commandes pronti sulla stessa istanza" loading="lazy" />

### Concedere l’accesso al database

In **Account**, fai clic su **Nuovo account** e inserisci `service_commandes`. Seleziona il database `commandes` e il profilo **Lettura/scrittura**. Per uno strumento di consultazione, scegli **Lettura**. Fai clic su **Crea**.

<img src={compte} alt="Assegnazione del profilo Lettura/scrittura all’account service_commandes sul database commandes" loading="lazy" />

Verifica che l’account sia **Attivo** e che nei suoi privilegi compaia solo il database desiderato.

<img src={comptes} alt="Account principale e account applicativo con i rispettivi privilegi" loading="lazy" />

Nel menu **Azioni**, seleziona **Rinnova password** nella riga di `service_commandes`. Salva la password non appena viene mostrata.

<img src={rotation} alt="Menu Azioni dell’account applicativo e opzione di rinnovo della password" loading="lazy" />

Nella configurazione dell’applicazione, riporta l’host, la porta e i [parametri TLS](./quickstart.md#connexion) dell’istanza. Sostituisci il database `app` con `commandes` e l’account `app_owner` con `service_commandes`. Il [tutorial di psql e Sequelize](./connexion.md) mostra come verificare questo accesso.

Per i nomi di database e account, inizia con una lettera minuscola. Usa poi lettere minuscole, cifre o il carattere `_`, fino a un massimo di 63 caratteri. I prefissi `pg_` e `dbaas_` vengono rifiutati.

### Modificare o revocare un accesso

In **Account**, seleziona **Modifica privilegi** nella riga dell’account. Aggiungi un database, modificane il profilo o rimuovilo dall’elenco. Verifica tutte le assegnazioni prima di confermare, perché l’elenco salvato sostituisce il precedente.

Per sospendere le nuove connessioni di un account, seleziona **Disattiva**. Le sessioni già aperte restano attive. Seleziona **Riattiva** per consentire nuove connessioni.

### Rinnovare una password

1. Individua le applicazioni che usano l’account e prepara l’aggiornamento dei loro segreti.
2. In **Account**, seleziona **Rinnova password** per questo account.
3. Conferma e tieni aperta la finestra. Copia la password nel gestore di segreti prima di chiudere la finestra.
4. Aggiorna le applicazioni interessate e prova una **nuova connessione**. Una sessione aperta prima del rinnovo può continuare a funzionare con la sua autenticazione iniziale.

:::warning
In caso di sospetta compromissione, disattiva l’account interessato se l’azione è disponibile. La disattivazione e il rinnovo della password non chiudono le sessioni aperte. Chiudi le connessioni che controlli e contatta immediatamente l’assistenza per le sessioni sospette. Prima di riattivare l’account, rinnova la password e verifica gli accessi autorizzati.
:::

## Modificare le origini consentite

Per spostare un’applicazione su un nuovo gateway senza interromperne le riconnessioni, procedi in due fasi.

1. In **Informazioni → Origini consentite**, apri **Modifica origini consentite**.
2. Mantieni le origini necessarie e aggiungi l’IPv4 pubblico in uscita del nuovo gateway in formato CIDR. Salva l’elenco e attendi la fine dell’attività.
3. Prova una nuova connessione SQL dal nuovo gateway.
4. Rimuovi il vecchio indirizzo quando nessuna applicazione lo usa più. Mantieni almeno un’origine.

L’elenco salvato sostituisce il precedente. La rimozione di un’origine lascia aperte le sessioni già stabilite.

## Monitorare l’utilizzo dell’istanza

Apri **Metriche** e controlla la data della misurazione. In un’istanza recente, alcuni grafici possono essere vuoti in attesa delle prime rilevazioni. Una misurazione assente non significa che il consumo sia nullo.

<img src={metriques} alt="Selezione del periodo e primi indicatori su una nuova istanza" loading="lazy" />

| Osservazione | Verifica da effettuare |
| --- | --- |
| Il volume PostgreSQL si avvicina alla sua capacità | Individua i database, le tabelle e gli indici che occupano più spazio. Tutti i database condividono lo stesso volume. Se è saturo, le scritture non riescono. |
| Il numero di connessioni si avvicina al limite | Confronta il numero di sessioni attive con le dimensioni dei pool di connessioni delle applicazioni. |
| Alcune sessioni attendono un blocco | Cerca le transazioni lunghe e le operazioni concorrenti nell’applicazione. |
| L’archiviazione WAL non riesce | Controlla il periodo di ripristino in **Informazioni**. Se l’avviso persiste, contatta l’assistenza. |

## Cambiare la modalità di failover di un’istanza Duo {/* #mode-bascule */}

La [modalità di failover](../../concepts.md#bascule) può essere modificata su un’istanza esistente. Verifica prima lo stato dell’istanza. Se attende il tuo ordine dopo la perdita del server primario, il passaggio alla modalità automatica avvia subito il failover se è possibile senza perdite. Le connessioni in corso vengono allora interrotte.

Dopo un failover, verifica anche che la modalità attiva sia quella che hai scelto.

Se alcune scritture rischiano di andare perse, il cambio di modalità non avvia nulla. Leggi [Come riprendo le scritture dopo un failover Duo?](../../faq.md#duo) prima di dare il tuo consenso.

## Eliminare un’istanza {/* #suppression */}

:::danger[Eliminazione definitiva]
L’eliminazione distrugge l’istanza, tutti i suoi database e i suoi backup. Questi dati non possono più essere ripristinati. Esporta i dati da conservare e verifica di poter rileggere le esportazioni.
:::

Verifica il nome dell’istanza, in particolare se esiste una copia ripristinata. Arresta le applicazioni che la usano e attendi la fine delle operazioni in corso, compresi i ripristini avviati a partire da questa istanza. Seleziona **Elimina istanza**, conferma, poi verifica che l’attività sia terminata e che l’istanza sia scomparsa dall’elenco.
