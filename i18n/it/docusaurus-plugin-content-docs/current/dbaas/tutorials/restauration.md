---
title: Ripristinare un’istanza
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

Collegati in lettura con i [parametri TLS della copia](../quickstart.md#connexion). In `psql` verifica prima host, porta e database con `\conninfo`.

Confronta un prodotto interessato sulle due istanze. La copia deve mostrare il vecchio prezzo. Verifica anche una modifica precedente all’istante scelto.

Per correggere solo i prezzi, esporta codici e prezzi dalla copia. Controlla le modifiche successive all’importazione prima di correggere l’origine. [Elimina la copia](../tutorials.md#suppression) dopo la verifica.

## Recuperare un solo database {/* #une-base */}

L’istanza ospita `commandes` e `facturation`. Vuoi recuperare solo `commandes`.

1. Ripristina l’istanza all’istante scelto e verifica `commandes` sulla copia.
2. Esporta solo questo database con [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) in formato personalizzato.
3. Crea a destinazione un database vuoto con un nuovo nome come `commandes_recuperees`. Importa con [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) e l’account principale. Se mancano i ruoli originali usa `--no-owner` e `--no-acl` e assegna i privilegi dalla Console.
4. Verifica dati e privilegi. Decidi come gestire le scritture successive prima di reindirizzare l’applicazione.

Il database originale `facturation` resta aggiornato. Al termine elimina la copia temporanea.
