---
slug: /dbaas/quickstart
title: Creare un’istanza PostgreSQL
description: Crea PostgreSQL Solo nella Console e verifica la connessione TLS ad app.
---

import Link from '@docusaurus/Link';

import creation from '@site/docs/dbaas/images/dbaas_creation_001.png';
import placement from '@site/docs/dbaas/images/dbaas_placement_001.png';
import configuration from '@site/docs/dbaas/images/dbaas_configuration_001.png';
import acces from '@site/docs/dbaas/images/dbaas_acces_001.png';
import recap from '@site/docs/dbaas/images/dbaas_recap_001.png';
import suivi from '@site/docs/dbaas/images/dbaas_suivi_001.png';

# Creare un’istanza e connettersi a PostgreSQL

Ti collegherai al database iniziale `app` da un computer autorizzato.

## Prima di iniziare

- Seleziona il tenant con il servizio attivo. Verifica i permessi `dbaas_read` e `dbaas_write`.
- Individua l’IPv4 pubblico in uscita del computer del client SQL. Il browser potrebbe usarne un altro.
- Usa un client PostgreSQL compatibile con le impostazioni TLS, come `psql` con libpq 16 o successiva.

## 1. Creare l’istanza

**Passaggio 1.** Nella Console apri **Database → Istanze**, poi **Nuova istanza**.

**Passaggio 2.** Scegli un nome come `commandes-exemple`. Seleziona **PostgreSQL** e una versione disponibile. I nomi delle istanze eliminate restano riservati.

<img src={creation} alt="Nome dell’istanza e scelta di PostgreSQL" loading="lazy" />

**Passaggio 3.** Lascia **Automatica** se l’applicazione non richiede una zona specifica. Alla creazione il servizio sceglie una delle zone di disponibilità proposte. Se applicazione e database devono trovarsi nella stessa zona, selezionala dall’elenco.

<img src={placement} alt="Posizionamento automatico e zone disponibili" loading="lazy" />

**Passaggio 4.** In **Configurazione**, scegli **Solo** se ci sono più offerte. Seleziona la configurazione e indica lo spazio entro i limiti mostrati. [Confronta le configurazioni](../../concepts.md#gabarits).

<img src={configuration} alt="PostgreSQL Solo S con 5 GiB di spazio" loading="lazy" />

**Passaggio 5.** In **Accesso**, aggiungi almeno un’origine in formato CIDR. Usa `/32` per un indirizzo. Sostituisci `203.0.113.42/32` con l’IP in uscita e il prefisso.

<img src={acces} alt="IPv4 di esempio con /32" loading="lazy" />

**Passaggio 6.** In **Riepilogo**, controlla configurazione, spazio, origini e costo stimato. Fai clic su **Crea**.

<img src={recap} alt="Riepilogo prima della conferma" loading="lazy" />

Trova l’istanza nell’elenco. Segui l’attività fino allo stato **In funzione**. Se è in verifica, controlla l’esito prima di inviare un’altra richiesta.

<img src={suivi} alt="Elenco durante la creazione" loading="lazy" />

## 2. Ottenere la password principale

Apri **Account** nell’istanza. Scegli **Rinnova password** per `app_owner` e conferma. Attendi che appaia e salvala in un gestore di segreti prima di chiudere la finestra.

:::warning[Visualizzazione unica]
La password viene sostituita. Le applicazioni che usano questo account devono ricevere la nuova password per riconnettersi.
:::

## 3. Configurare il client SQL {/* #connexion */}

Consulta **Informazioni → Connessione**. Se supportato, copia l’**URI di connessione**. Non contiene la password.

| Parametro | Valore |
| --- | --- |
| Host | Nome DNS esatto della Console per verificare il certificato |
| Porta | Porta dell’istanza |
| Database | `app` |
| Account | `app_owner` per la prima connessione |
| Modalità SSL | `verify-full` verifica la catena dei certificati e il nome host |
| Binding del canale TLS | `channel_binding=require` |

Nell’URI mostrato dalla Console, `sslrootcert=system` indica un’autorità pubblica. Se il parametro è assente, l’URI da solo non indica il certificato da usare. Controlla il campo `trust` della risposta a `GET /v1/instances/{id}/connection` nell’<Link to="/console/api">API della Console</Link> o chiedi all’amministratore. Mantieni attiva la verifica del certificato.

- **Autorità pubblica** (`public-ca`). Da libpq 16, `sslrootcert=system` usa l’archivio di fiducia del sistema.
- **Autorità DBaaS** (`dbaas-ca`). Scarica il [certificato radice DBaaS](https://pki.dbaas.cloud-temple.app/pki/ca/root.pem) e impostane il percorso in `sslrootcert`.

Mantieni attiva la verifica del nome host. Consulta la [documentazione TLS di PostgreSQL](https://www.postgresql.org/docs/current/libpq-ssl.html) per le impostazioni specifiche.

## 4. Verificare la connessione

Apri un terminale sul computer autorizzato. Sostituisci i segnaposto tra parentesi angolari con i valori dell’istanza. Per la CA DBaaS usa il percorso del file scaricato.

```bash
psql "host=<host> port=<port> dbname=app user=app_owner sslmode=verify-full sslrootcert=<root-ca-path> channel_binding=require" -W
```

Per una CA pubblica con libpq 16 o successiva sostituisci `sslrootcert=<root-ca-path>` con `sslrootcert=system`. Inserisci la password al prompt. Evita di includerla nei comandi o negli URI.

In `psql` esegui `\conninfo`. Verifica TLS, database `app` e account `app_owner`. Per cambiare esci con `\q` e ripeti il comando adattando `dbname` e `user`.

Ora puoi [verificare l’accesso con psql e Sequelize](./connexion.md). Se l’istanza serve solo per il test, [eliminala](./administration.md#suppression) al termine.
