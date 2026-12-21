---
slug: /dbaas/tutorials
title: Gestire un’istanza PostgreSQL Solo
description: Gestisci account SQL e rete, consulta le metriche e ripristina PostgreSQL Solo a un istante preciso.
---

import base from '@site/docs/dbaas/images/dbaas_base_001.png';
import bases from '@site/docs/dbaas/images/dbaas_bases_001.png';
import compte from '@site/docs/dbaas/images/dbaas_compte_001.png';
import comptes from '@site/docs/dbaas/images/dbaas_comptes_001.png';
import rotation from '@site/docs/dbaas/images/dbaas_rotation_001.png';
import metriques from '@site/docs/dbaas/images/dbaas_metriques_001.png';

# Gestire un’istanza PostgreSQL Solo

In **Database → Istanze** apri un’istanza **In funzione**. Attendi la fine di ogni operazione prima di avviarne un’altra sulla stessa istanza. Con i permessi necessari consulta **Attività della Console** in **Informazioni**.

- [Creare un’istanza e connettersi](./quickstart.md)
- [Verificare l’accesso con psql e Sequelize](./connexion.md)
- [Ripristinare un’istanza a un istante preciso](./restauration.md)

## Creare un database e un account applicativo {/* #compte */}

L’applicazione legge e modifica `commandes` con `service_commandes`. Riserva l’account principale alla creazione di oggetti SQL.

### Aggiungere un database

In **Database** fai clic su **Nuovo database**, inserisci `commandes` e conferma. Controlla l’elenco al termine dell’attività.

<img src={base} alt="Creazione del database commandes" loading="lazy" />

Verifica lo stato **Pronto**. Usa `app_owner` su `commandes` per creare schemi e tabelle.

<img src={bases} alt="app e commandes pronti sulla stessa istanza" loading="lazy" />

### Concedere l’accesso

In **Account** scegli **Nuovo account** e inserisci `service_commandes`. Seleziona `commandes` e **Lettura/scrittura**. Per la consultazione scegli **Lettura**. Fai clic su **Crea**.

<img src={compte} alt="Lettura e scrittura per service_commandes su commandes" loading="lazy" />

Verifica che l’account sia **Attivo** e acceda solo al database previsto.

<img src={comptes} alt="Privilegi degli account principale e applicativo" loading="lazy" />

In **Azioni** per `service_commandes` scegli **Rinnova password**. Salvala appena appare.

<img src={rotation} alt="Menu di rinnovo della password" loading="lazy" />

Usa host, porta e [impostazioni TLS](./quickstart.md#connexion) dell’istanza. Sostituisci `app` con `commandes` e `app_owner` con `service_commandes` nell’applicazione. Verifica l’accesso con il [tutorial di psql e Sequelize](./connexion.md).

I nomi di database e account iniziano con una minuscola. Usa minuscole, cifre o `_` fino a 63 caratteri.

### Modificare o revocare l’accesso

In **Account** scegli **Modifica privilegi**. Aggiungi un database, cambia il profilo o rimuovilo. Controlla tutti i privilegi prima di salvare. L’elenco sostituisce il precedente.

**Disattiva** blocca nuove connessioni. Le sessioni aperte restano attive. Scegli **Riattiva** per consentire nuove connessioni.

### Rinnovare una password

1. Individua le applicazioni interessate e prepara l’aggiornamento dei segreti.
2. In **Account** scegli **Rinnova password** per l’account.
3. Conferma e salva la password nel gestore di segreti prima di chiudere la finestra.
4. Aggiorna le applicazioni e prova una **nuova connessione**. Le sessioni precedenti possono continuare a funzionare.

:::warning
Se sospetti che un account sia stato compromesso, disattivalo se l’opzione è disponibile. La disattivazione e il cambio della password non chiudono le sessioni aperte. Chiudi le connessioni che controlli e contatta subito l’assistenza per le sessioni sospette. Prima di riattivare l’account, cambia la password e verifica le autorizzazioni.
:::

## Modificare le origini consentite

Cambia gateway senza interrompere le riconnessioni.

1. In **Informazioni → Origini consentite** scegli **Modifica origini consentite**.
2. Mantieni le origini necessarie e aggiungi l’IPv4 pubblico in uscita del nuovo gateway in formato CIDR. Salva e attendi la fine dell’attività.
3. Prova una nuova connessione SQL tramite il nuovo gateway.
4. Rimuovi il vecchio indirizzo quando non serve più. Mantieni almeno un’origine.

Il salvataggio sostituisce l’elenco. Rimuovere un’origine lascia aperte le sessioni esistenti.

## Monitorare l’utilizzo

Apri **Metriche** e verifica l’orario. I grafici delle nuove istanze possono restare vuoti fino ai primi campioni. Dati mancanti non indicano consumo nullo.

<img src={metriques} alt="Periodo e prime metriche" loading="lazy" />

| Osservazione | Cosa verificare |
| --- | --- |
| Volume quasi pieno | Individua database, tabelle e indici più grandi. Tutti i database condividono il volume. |
| Connessioni vicine al limite | Confronta le sessioni attive con le dimensioni dei pool di connessioni. |
| Sessioni in attesa di blocchi | Cerca transazioni lunghe e operazioni concorrenti. |
| Archiviazione WAL fallita | Controlla il periodo di ripristino in **Informazioni**. Se l’avviso persiste contatta l’assistenza. |

## Eliminare un’istanza {/* #suppression */}

:::danger[Eliminazione definitiva]
Dopo l’eliminazione non puoi ripristinare l’istanza dalla Console. Esporta i dati necessari e verificane la leggibilità.
:::

Controlla il nome, soprattutto se esiste una copia. Ferma le applicazioni e attendi la fine delle operazioni. Scegli **Elimina istanza**, conferma e verifica che l’attività termini e l’istanza scompaia dall’elenco.
