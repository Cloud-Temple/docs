---
slug: /dbaas/tutorials/restauration
title: Ripristinare un’istanza PostgreSQL
sidebar_label: Ripristino
description: Scegliere data e ora
---

import fiche from '@site/docs/dbaas/images/dbaas_fiche_001.png';
import restauration from '@site/docs/dbaas/images/dbaas_restauration_001.png';

# Ripristinare PostgreSQL a un istante scelto

Il ripristino crea una **nuova istanza** con tutti i database nello stato in cui si trovavano all’istante scelto. L’istanza di origine resta disponibile e continua a ricevere le scritture delle applicazioni.

Gli identificativi, gli indirizzi e i parametri di connessione visibili nelle schermate sono fittizi. Usa quelli delle tue istanze.

Un’importazione ha sovrascritto il catalogo dei prodotti alle 16:59 UTC. Vuoi ritrovare i prezzi precedenti senza interrompere le vendite. Ti basta un’istanza esistente con un periodo di ripristino che includa l’istante desiderato. Scegli un istante successivo all’ultima modifica da conservare e precedente all’importazione.

:::warning[Prima di confermare]
La nuova istanza mantiene l’offerta, la configurazione e il volume dell’origine: ripristinare una Duo crea un’altra Duo. Viene fatturata separatamente fino alla sua eliminazione. Se vuoi recuperare solo un database, prevedi un’esportazione da questa nuova istanza.

Un’istanza creata tramite ripristino non offre un periodo di ripristino: non puoi ripristinarla a sua volta. Se intendi trasferire le applicazioni su questa istanza, leggi prima [Ricollegare un’applicazione alla copia](#reconnexion).
:::

## Scegliere la data di ripristino

Nell’istanza di origine, apri **Informazioni → Backup**. Verifica il **Periodo di ripristino** e il fuso orario mostrato.

<img src={fiche} alt="Periodo di ripristino e pulsante Ripristina nella scheda dell’origine" loading="lazy" />

Fai clic su **Ripristina**. Seleziona una data e un’ora nel periodo proposto. Se i log sono in UTC, converti l’ora dell’incidente nel fuso orario del browser.

In questo esempio ripristiniamo `commandes-exemple` alle 16:58 UTC, ovvero alle 17:58 a Parigi, il 16 dicembre. Scegli per la copia un nome mai usato, ad esempio `commandes-copie`. Verifica le origini consentite proposte, in particolare se riservi il ripristino a un team dedicato al recupero.

<img src={restauration} alt="Ripristino alle 17:58 di Parigi in una nuova istanza commandes-copie" loading="lazy" />

Rileggi la data, l’ora e il fuso orario nel riepilogo. Conferma e segui l’attività di ripristino.

Quando la nuova istanza mostra **In funzione**, apri la sua scheda. Usa i suoi parametri di connessione e ottieni la password del suo account principale da **Account**.

Sulla **nuova istanza**, rinnova la password di ogni account SQL secondario prima di riutilizzarlo. Verifica i dati attesi prima di modificare la configurazione delle applicazioni.

Se il servizio conferma che l’istante scelto non può essere ripristinato, elimina automaticamente la nuova istanza. Il nome resta riservato. Se l’esito è ancora in verifica, controlla l’attività e l’elenco delle istanze prima di inviare una nuova richiesta. Se la situazione persiste, contatta l’assistenza.

## Verificare la copia

Apri una connessione in lettura sulla copia con i [parametri TLS di questa istanza](./quickstart.md#connexion). In `psql`, usa `\conninfo` per verificare l’host, la porta e il database prima di qualsiasi operazione.

Nel nostro esempio, confronta il prezzo di un prodotto modificato dall’importazione sull’origine e sulla copia. La copia deve mostrare il vecchio prezzo. Verifica anche che sia presente una modifica precedente all’istante scelto.

Se vuoi correggere solo i prezzi, esporta i codici prodotto e i prezzi dalla copia. Verifica le modifiche avvenute dopo l’importazione prima di applicare la correzione sull’origine.

## Ricollegare un’applicazione alla copia {/* #reconnexion */}

Se recuperi [un solo database](#une-base), passa direttamente alla sezione successiva. Per usare la copia al posto dell’istanza originale, verifica prima tutti i database interessati. Le scritture eseguite sull’origine dopo l’istante scelto non vengono trasferite automaticamente.

:::warning[La copia non consente di tornare a un istante scelto]
Il backup della copia viene eseguito automaticamente, ma non puoi ripristinarla a un istante precedente. Un errore commesso dopo il passaggio alla copia non può quindi essere annullato con un ripristino.

Per mantenere questa possibilità, importa i dati recuperati nell’istanza originale o in una nuova istanza creata tramite il modulo. Per l’istanza originale, segui [Recuperare un solo database](#une-base) per ogni database. Per una nuova istanza, segui [Trasferire dati recuperati](#transfert-copie).

Se usi la copia, esporta regolarmente i suoi database con `pg_dump`. Un’esportazione contiene solo i dati presenti nel momento in cui viene eseguita.
:::

1. Verifica le origini consentite e i privilegi dell’account applicativo sulla copia. Dalla rete dell’applicazione, apri una nuova connessione con l’host, la porta, i parametri TLS e la password della copia. Controlla i dati con questo account. Per un’istanza Duo, verifica anche la [modalità di failover](../../concepts.md#bascule) della copia e modificala se necessario.
2. Sospendi le scritture sull’origine e gestisci le modifiche da conservare avvenute dopo l’istante scelto. Aggiorna la configurazione di ogni applicazione e rinnova le connessioni dei suoi pool. Prima di riprendere le scritture, verifica che nessuna applicazione scriva ancora sull’origine.

## Recuperare un solo database {/* #une-base */}

Supponiamo che l’istanza ospiti `commandes` e `facturation`. Solo il database `commandes` deve tornare a uno stato precedente.

:::warning
Prima dell’importazione, verifica in **Metriche** lo spazio disponibile sul volume di destinazione. Prevedi spazio per i dati, gli indici e i file temporanei. La dimensione dell’archivio compresso non basta per stimare questo fabbisogno. Se lo spazio è insufficiente, usa un’altra istanza per evitare di saturare il volume condiviso con `facturation`.
:::

1. Ripristina l’istanza all’istante desiderato e verifica il contenuto di `commandes` sulla copia.
2. Esporta solo questo database con [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) in formato personalizzato.
3. Sull’istanza di destinazione, crea un database vuoto con un altro nome, ad esempio `commandes_recuperees`. Importa l’archivio in questo database con [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) usando l’account principale. Se i ruoli originali sono assenti, usa le opzioni `--no-owner` e `--no-acl`, poi assegna i privilegi dalla Console.
4. Verifica i dati e i privilegi. Prima di passare al nuovo database, sospendi le scritture sul database interessato e riporta le modifiche da conservare avvenute dopo l’istante ripristinato.
5. Aggiorna la configurazione delle applicazioni e rinnova le loro connessioni. Verifica che usino il nuovo database prima di riprendere le scritture.

Il database `facturation` originale resta aggiornato.

### Esempio con pg_dump e pg_restore {/* #pg-dump */}

In questo esempio, esporti `commandes` dalla **copia ripristinata**. Importi poi l’archivio in `commandes_recuperees`, un database vuoto creato nella Console sull’**istanza originale**. I due database esistenti restano al loro posto.

Usa gli strumenti client della stessa versione principale del server. In una directory privata, sostituisci i valori tra parentesi angolari con i [parametri di connessione](./quickstart.md#connexion) di ciascuna istanza, compresa la modalità SSL: può differire tra una Solo e una Duo. Quando richiesto, inserisci la password del relativo account principale.

```bash
umask 077
pg_dump --format=custom --file=commandes.dump \
  --dbname="host=<copy-host> port=<copy-port> dbname=commandes user=app_owner sslmode=<copy-sslmode> sslrootcert=<copy-ca> channel_binding=require"

pg_restore --single-transaction --no-owner --no-acl \
  --dbname="host=<original-host> port=<original-port> dbname=commandes_recuperees user=app_owner sslmode=<original-sslmode> sslrootcert=<original-ca> channel_binding=require" \
  commandes.dump
```

L’importazione viene eseguita in un’unica transazione. Gli oggetti appartengono ad `app_owner` e i privilegi originali non vengono ripresi. Verifica che `commandes_recuperees` contenga i valori precedenti all’incidente e che `facturation` conservi le sue scritture più recenti. Riassegna i privilegi necessari prima di collegare l’applicazione. Proteggi l’archivio, che contiene i dati del database.

Se una colonna usa una sequenza, verifica che un nuovo inserimento generi un identificativo univoco. Dopo un ripristino, la sequenza può essere avanzata oltre l’ultimo identificativo presente nella tabella. Un salto nella numerazione non basta per concludere che siano andate perse delle righe.

## Trasferire i database in un’altra istanza {/* #transfert */}

Segui questa procedura per cambiare offerta, configurazione o volume, o per passare da PostgreSQL 17 a PostgreSQL 18. L’esportazione parte dall’**istanza attiva**, senza un ripristino preliminare: una copia ripristinata non contiene le scritture eseguite dopo l’istante scelto.

1. Crea l’istanza di destinazione con la configurazione desiderata. Il database `app` è già presente. Crea gli altri database, poi gli account SQL e i relativi privilegi.
2. Esegui una prima prova di esportazione e importazione senza interrompere le applicazioni. Importa in database temporanei, con altri nomi, per lasciare vuoti i database definitivi. Verifica così i parametri di connessione delle due istanze. Misura la durata, verifica i dati, poi elimina questi database temporanei.
3. Sospendi le scritture di tutte le applicazioni sull’istanza attiva. Verifica che nessuna sessione scriva ancora.
4. Esporta ogni database dall’istanza attiva e importalo nel database vuoto corrispondente, con i comandi dell’[esempio precedente](#pg-dump). Per passare da PostgreSQL 17 a 18, usa `pg_dump` e `pg_restore` in versione 18. La compatibilità di un’esportazione di PostgreSQL 18 con PostgreSQL 17 non è garantita.
5. Controlla i dati e prova una connessione con ogni account applicativo. Aggiorna la configurazione delle applicazioni, rinnova le loro connessioni, poi riprendi le scritture sulla destinazione.

Conserva la vecchia istanza fino al termine delle verifiche. Continua a essere fatturata fino alla sua eliminazione.

### Trasferire dati recuperati {/* #transfert-copie */}

Se riparti da una copia ripristinata, prepara la destinazione ed esegui la prova come nei passaggi 1 e 2, esportando dalla copia. Procedi poi in questo ordine:

1. Sospendi le scritture sull’istanza usata dalle applicazioni, che si tratti dell’istanza originale o della copia. Verifica che nessuna sessione scriva ancora.
2. Esporta i database dalla copia e importali nei database vuoti della destinazione.
3. Se le applicazioni usano ancora l’istanza originale, individua le scritture da conservare avvenute dopo l’istante scelto e riportale sulla destinazione. La copia non le contiene.
4. Controlla i dati e i privilegi. Attendi che il periodo di ripristino compaia sulla destinazione.
5. Aggiorna la configurazione delle applicazioni, rinnova le loro connessioni, poi riprendi le scritture sulla destinazione.

## Dopo il recupero

Se devi tornare a un istante precedente alla creazione della copia, conserva l’origine e controlla il suo periodo di ripristino. Gli istanti più vecchi ne escono progressivamente. L’origine non contiene le scritture eseguite sulla copia. Eliminare l’origine elimina anche la sua cronologia di ripristino. Un’esportazione consente di ritrovare solo i dati che contiene.

Se la copia serviva solo a estrarre dati, [elimina la copia temporanea](./administration.md#suppression) dopo aver convalidato l’importazione. Se le applicazioni usano ormai la copia, conservala ed esporta regolarmente i suoi database. Verifica il nome dell’istanza e le connessioni di ogni applicazione prima di qualsiasi eliminazione.
