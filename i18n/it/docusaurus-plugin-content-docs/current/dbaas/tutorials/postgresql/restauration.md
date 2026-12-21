---
slug: /dbaas/tutorials/restauration
title: Ripristinare un’istanza PostgreSQL
description: Scegli un istante, confronta la copia con l’origine e recupera i dati necessari.
---

import fiche from '@site/docs/dbaas/images/dbaas_fiche_001.png';
import restauration from '@site/docs/dbaas/images/dbaas_restauration_001.png';

# Ripristinare PostgreSQL a un istante preciso

Il ripristino crea una **nuova istanza** con tutti i database nello stato dell’istante scelto. L’origine resta disponibile e accetta le scritture.

Identificativi, indirizzi e parametri nelle immagini sono fittizi. Usa quelli delle tue istanze.

Un’importazione ha sovrascritto il catalogo alle 16:59 UTC. Vuoi recuperare i prezzi senza interrompere le vendite. Usa un’istanza esistente il cui periodo di ripristino copra l’istante desiderato. Scegli un momento tra l’ultima modifica da conservare e l’importazione.

:::warning[Prima di confermare]
La nuova istanza mantiene configurazione e volume dell’origine. Viene fatturata separatamente finché non la elimini. Per recuperare un solo database prevedi di esportarlo dalla nuova istanza.
:::

## Scegliere l’istante di ripristino

Nell’origine apri **Informazioni → Backup**. Controlla il **Periodo di ripristino** e il fuso orario.

<img src={fiche} alt="Periodo e pulsante Ripristina sull’origine" loading="lazy" />

Fai clic su **Ripristina**. Scegli data e ora nel periodo. Converti gli orari UTC dei log nel fuso del browser.

Ripristiniamo `commandes-exemple` alle 16:58 UTC, le 17:58 a Parigi il 16 dicembre. Scegli un nome mai usato come `commandes-copie`. Verifica le origini consentite, soprattutto se l’accesso è riservato al team di ripristino.

<img src={restauration} alt="Ripristino alle 17:58 di Parigi su commandes-copie" loading="lazy" />

Verifica data, ora e fuso nel riepilogo. Conferma e segui l’attività.

Quando la nuova istanza è **In funzione**, aprila. Usa i suoi parametri e ottieni la password principale in **Account**.

Sulla **nuova istanza** rinnova la password di ogni account SQL secondario prima di usarlo. Verifica i dati prima di riconfigurare le applicazioni.

Se il ripristino all’istante scelto fallisce, il servizio elimina automaticamente la nuova istanza. Il nome resta riservato.

## Verificare la copia

Collegati in lettura con i [parametri TLS della copia](./quickstart.md#connexion). In `psql` verifica prima host, porta e database con `\conninfo`.

Confronta un prodotto interessato sulle due istanze. La copia deve mostrare il vecchio prezzo. Verifica anche una modifica precedente all’istante scelto.

Per correggere solo i prezzi, esporta codici e prezzi dalla copia. Controlla le modifiche successive all’importazione prima di correggere l’origine.

## Collegare un’applicazione alla copia ripristinata {/* #reconnexion */}

Se recuperi [un solo database](#une-base), passa alla sezione successiva. Prima di sostituire l’istanza originale con la copia, verifica tutti i database interessati. Le scritture sulla sorgente successive all’istante scelto non vengono trasferite automaticamente.

1. Verifica le origini autorizzate e i permessi dell’account applicativo sulla copia. Dalla rete dell’applicazione, apri una nuova connessione con host, porta, parametri TLS e password della copia. Controlla i dati con questo account.
2. Sospendi le scritture sulla sorgente e integra le modifiche successive da conservare. Aggiorna la configurazione di ogni applicazione e rinnova le connessioni dei pool. Prima di riprendere le scritture, verifica che nessuna applicazione scriva ancora sulla sorgente.

## Recuperare un solo database {/* #une-base */}

L’istanza ospita `commandes` e `facturation`. Vuoi recuperare solo `commandes`.

:::warning
Prima di importare, controlla in **Metriche** lo spazio libero sul volume di destinazione. Prevedi spazio per dati, indici e file temporanei. La dimensione dell’archivio compresso non basta per stimare lo spazio necessario. Se lo spazio è insufficiente, usa un’altra istanza per evitare di saturare il volume condiviso con `facturation`.
:::

1. Ripristina l’istanza all’istante scelto e verifica `commandes` sulla copia.
2. Esporta solo questo database con [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) in formato personalizzato.
3. Crea a destinazione un database vuoto con un nuovo nome come `commandes_recuperees`. Importa con [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) e l’account principale. Se mancano i ruoli originali usa `--no-owner` e `--no-acl` e assegna i privilegi dalla Console.
4. Verifica dati e privilegi. Decidi come gestire le scritture successive prima di reindirizzare l’applicazione.

Il database originale `facturation` resta aggiornato.

### Esempio con pg_dump e pg_restore

In questo esempio, esporta `commandes` dalla **copia ripristinata**. Importa l’archivio in `commandes_recuperees`, un database vuoto creato nella Console sull’**istanza originale**. Entrambi i database esistenti rimangono invariati.

Usa strumenti client della stessa versione principale del server. In una directory privata, sostituisci i valori tra parentesi angolari con i [parametri di connessione](./quickstart.md#connexion) di ciascuna istanza. Quando richiesto, inserisci la password dell’account principale della relativa istanza.

```bash
umask 077
pg_dump --format=custom --file=commandes.dump \
  --dbname="host=<copy-host> port=<copy-port> dbname=commandes user=app_owner sslmode=verify-full sslrootcert=<copy-ca> channel_binding=require"

pg_restore --single-transaction --no-owner --no-acl \
  --dbname="host=<original-host> port=<original-port> dbname=commandes_recuperees user=app_owner sslmode=verify-full sslrootcert=<original-ca> channel_binding=require" \
  commandes.dump
```

L’importazione avviene in un’unica transazione. Gli oggetti appartengono ad `app_owner` e i permessi originali non vengono copiati. Verifica che `commandes_recuperees` contenga i valori precedenti all’incidente e che `facturation` conservi le modifiche successive. Assegna i permessi necessari prima di collegare l’applicazione. Proteggi l’archivio perché contiene i dati del database.

Se una colonna usa una sequenza, verifica che l’inserimento di una nuova riga generi un identificativo univoco. Dopo il ripristino, la sequenza può essere avanzata oltre l’ultimo identificativo della tabella. Un salto nella numerazione da solo non indica la perdita di righe.

## Dopo il ripristino

Se devi tornare a un istante precedente alla creazione della copia, conserva l’istanza originale e controlla il suo periodo di ripristino. Eliminandola perdi anche la sua cronologia di ripristino. Un’esportazione consente di recuperare solo i dati che contiene.

Se hai usato la copia solo per estrarre dati, [elimina la copia temporanea](./administration.md#suppression) dopo aver verificato l’importazione. Se le applicazioni ora usano la copia, conservala. Verifica il nome dell’istanza e le connessioni di ogni applicazione prima di procedere con qualsiasi eliminazione.
