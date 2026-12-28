---
slug: /dbaas/quickstart
title: Creare un’istanza PostgreSQL
sidebar_label: Distribuzione
description: Creare un’istanza Solo o Duo
---

import Link from '@docusaurus/Link';

import creation from '@site/docs/dbaas/images/dbaas_creation_001.png';
import placement from '@site/docs/dbaas/images/dbaas_placement_001.png';
import configuration from '@site/docs/dbaas/images/dbaas_configuration_001.png';
import acces from '@site/docs/dbaas/images/dbaas_acces_001.png';
import recap from '@site/docs/dbaas/images/dbaas_recap_001.png';
import suivi from '@site/docs/dbaas/images/dbaas_suivi_001.png';

# Creare un’istanza e connettersi a PostgreSQL

Al termine di questa guida avrai aperto una sessione sul database iniziale `app` da un computer autorizzato.

## Prima di iniziare

- Seleziona il tenant in cui il servizio è attivo. Verifica di disporre dei permessi `dbaas_read` e `dbaas_write`.
- Individua l’indirizzo IPv4 pubblico in uscita del computer che eseguirà il client SQL. Il browser potrebbe usare un altro indirizzo.
- Prepara un client PostgreSQL compatibile con i parametri TLS dell’istanza, ad esempio `psql` con libpq 16 o una versione successiva.

## 1. Creare l’istanza

**Passaggio 1.** Nella Console apri **Database → Istanze**, poi **Nuova istanza**.

**Passaggio 2.** Assegna un nome all’istanza, ad esempio `commandes-exemple`. Seleziona **PostgreSQL** e una versione disponibile. Il nome di un’istanza eliminata resta riservato.

<img src={creation} alt="Nome della nuova istanza e scelta di PostgreSQL nella Console" loading="lazy" />

**Passaggio 3.** Se l’applicazione non dipende da una zona precisa, lascia **Automatica**. Il servizio sceglie una zona di disponibilità per un’istanza Solo, o due zone distinte per un’istanza Duo. Per scegliere tu, seleziona una zona per Solo o due zone diverse per Duo.

<img src={placement} alt="Posizionamento automatico e zone di disponibilità proposte" loading="lazy" />

**Passaggio 4.** In **Configurazione**, indica lo spazio di archiviazione desiderato, seleziona il tipo **Solo** o **Duo**, poi scegli una configurazione. Duo è disponibile a partire dalla configurazione M. Il modulo precisa i limiti applicabili alla configurazione. [Confronta le offerte](../../concepts.md#offres) e [le configurazioni](../../concepts.md#gabarits).

Per un’istanza Duo, scegli anche la [modalità di failover](../../concepts.md#bascule). Lascia **Automatica**, a meno che tu non voglia decidere personalmente il failover in caso di perdita del server primario.

<img src={configuration} alt="Scelta della configurazione Solo S tra quelle proposte" loading="lazy" />

**Passaggio 5.** In **Accesso**, aggiungi almeno un’origine consentita in formato CIDR. Per un solo indirizzo, usa il suffisso `/32`. L’esempio fittizio `203.0.113.42/32` deve essere sostituito con il tuo indirizzo in uscita.

<img src={acces} alt="Aggiunta di un solo indirizzo IPv4 fittizio con il suffisso /32" loading="lazy" />

**Passaggio 6.** In **Riepilogo**, verifica l’offerta, la configurazione, lo spazio di archiviazione, le origini e il costo stimato. Fai poi clic su **Crea**.

<img src={recap} alt="Riepilogo dell’ordine prima della conferma" loading="lazy" />

Nell’elenco, individua il nome che hai scelto. Segui l’attività di creazione e attendi che lo stato passi a **In funzione**. Se la richiesta è in verifica, controllane lo stato prima di creare un’altra istanza.

<img src={suivi} alt="Elenco delle istanze durante la creazione di un’istanza di prova" loading="lazy" />

## 2. Ottenere la password dell’account principale

Apri l’istanza, poi la scheda **Account**. Nella riga di `app_owner`, seleziona **Rinnova password** e conferma. Tieni aperta la finestra finché la password non viene mostrata e salvala in un gestore di segreti prima di chiudere la finestra.

:::warning[Visualizzazione unica]
Questa azione sostituisce la password dell’account. In un’istanza già in uso, le applicazioni che usano questo account dovranno ricevere la nuova password per riconnettersi.
:::

## 3. Configurare il client SQL {/* #connexion */}

In **Informazioni → Connessione**, annota i parametri dell’istanza. Puoi copiare l’**URI di connessione** se il client lo supporta. Non contiene la password.

| Parametro | Valore da usare |
| --- | --- |
| Host | Host mostrato nella Console, mantenuto invariato per la verifica del certificato |
| Porta | Porta indicata per questa istanza |
| Database | `app` |
| Account | `app_owner` per questa prima connessione |
| Modalità SSL | Modalità mostrata nella Console per questa istanza. `verify-full` verifica l’autorità di certificazione e il nome del server. `verify-ca` verifica solo l’autorità |
| Binding del canale TLS | `channel_binding=require` |

Nell’URI mostrato dalla Console, `sslrootcert=system` indica un’autorità pubblica. Se questo parametro è assente, l’URI da solo non precisa il certificato da usare. Controlla il campo `trust` della risposta a `GET /v1/instances/{id}/connection` nell’<Link to="/console/api">API della Console</Link> o chiedi questa informazione all’amministratore. Non disattivare la verifica del certificato.

- **Autorità pubblica** (`public-ca`). Con libpq 16 o una versione successiva, `sslrootcert=system` usa l’archivio dei certificati attendibili del sistema.
- **Autorità DBaaS** (`dbaas-ca`). Scarica il [certificato radice DBaaS](https://pki.dbaas.cloud-temple.app/pki/ca/root.pem). Indica il percorso di questo file nel parametro `sslrootcert` del client.

Mantieni la modalità di verifica indicata dalla Console. Non usare `verify-ca` con un’autorità pubblica: verrebbe accettato qualsiasi certificato emesso da tale autorità. Consulta la [documentazione TLS di PostgreSQL](https://www.postgresql.org/docs/current/libpq-ssl.html) se il client richiede una configurazione particolare.

## 4. Verificare la connessione

Dal computer autorizzato, apri un terminale. Sostituisci i valori tra parentesi angolari con i parametri dell’istanza, compresa la modalità SSL mostrata nella Console. Per un’istanza che usa l’autorità DBaaS, usa il percorso del file scaricato nel passaggio precedente.

```bash
psql "host=<host> port=<port> dbname=app user=app_owner sslmode=<ssl-mode> sslrootcert=<root-ca-path> channel_binding=require" -W
```

Per un’autorità pubblica con libpq 16 o successiva, sostituisci `sslrootcert=<root-ca-path>` con `sslrootcert=system`. Inserisci la password quando il client la richiede. Evita di includerla nel comando o nell’URI.

In `psql`, inserisci `\conninfo`. Verifica che la connessione usi TLS, che il database sia `app` e che l’account sia `app_owner`. Per cambiare database o account, esci con `\q` e ripeti il comando adattando `dbname` e `user`.

Ora puoi [verificare l’accesso con psql e Sequelize](./connexion.md). Se hai creato l’istanza solo per questa prova, ricordati di [eliminarla](./administration.md#suppression) dopo le verifiche.
