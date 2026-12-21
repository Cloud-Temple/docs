---
title: Domande frequenti
description: Risolvi problemi di creazione, connessione, privilegi SQL e ripristino di PostgreSQL Solo e Duo.
---

# Domande frequenti su DBaaS PostgreSQL

## Non riesco a creare un’istanza. Cosa devo controllare?

Verifica il tenant selezionato nella Console. Se la voce di menu non compare o puoi solo visualizzare le istanze, chiedi all’amministratore di controllare l’attivazione di DBaaS e le tue [autorizzazioni](../console/iam/concepts.md). Per visualizzare le istanze serve `dbaas_read`, per crearle serve `dbaas_write`. Se un’offerta è disattivata, verificane la disponibilità per la tua organizzazione. Il solo permesso di scrittura non dà accesso al progetto pilota.

## Cosa succede se scelgo «Automatica» per la zona di disponibilità?

**Automatica** seleziona una zona per Solo e due zone distinte per Duo. Il failover è indipendente e rimane manuale durante il progetto pilota.

## Perché una configurazione non è disponibile?

Le opzioni del modulo dipendono da organizzazione, versione PostgreSQL e zona. Se la richiesta viene respinta per capacità insufficiente, l’istanza non viene creata. Prova un’altra zona o configurazione.

Se l’esito è **in verifica**, controlla prima l’elenco delle istanze e l’attività. Una nuova richiesta potrebbe creare una seconda istanza.

## L’attività è ancora in corso. Devo ripetere la richiesta? {/* #suivi */}

Aggiorna l’elenco delle istanze e apri la scheda della risorsa. Dopo una creazione o un ripristino, cerca il nome richiesto. Se l’istanza è in funzione, [prova la connessione](./tutorials/postgresql/quickstart.md#connexion) e verifica i dati attesi. Per un database o un account, consulta il relativo elenco sull’istanza.

Evita di ripetere la richiesta finché l’esito è incerto. Se la discrepanza persiste, comunica all’assistenza il tenant, il nome dell’istanza, l’azione, l’ora con il fuso orario e l’identificativo dell’attività, se disponibile. Non includere password o token.

## Perché non posso scegliere 32 GiB?

Il catalogo può escludere valori come 32 GiB nell’intervallo da 5 a 1024 GiB. Se ti servono almeno 32 GiB, scegli 33 GiB se disponibile.

## Posso aumentare lo spazio di archiviazione o cambiare configurazione dopo la creazione? {/* #capacite */}

La Console non consente ancora queste modifiche su un’istanza esistente. Per PostgreSQL Solo, prevedi spazio per i dati, gli indici e la loro crescita. Aggiungere un database sulla stessa istanza non libera spazio sul volume.

Per cambiare configurazione, [crea un’istanza](./tutorials/postgresql/quickstart.md) con le risorse necessarie. Pianifica il trasferimento di ogni database e la ripresa delle scritture. Il ripristino a un istante preciso mantiene la configurazione e il volume originali. Per cambiare dimensioni, usa [l’esportazione e l’importazione](./tutorials/postgresql/restauration.md#une-base).

## Come si collega un’applicazione ospitata su una rete privata?

La connessione a PostgreSQL avviene tramite Internet con TLS. L’istanza non dispone di un endpoint privato. Se l’applicazione utilizza un gateway NAT, aggiungi l’indirizzo IPv4 pubblico di uscita del gateway alle origini autorizzate.

## Perché la connessione scade se l’istanza è pronta?

Controlla l’IP pubblico in uscita del client SQL, le **Origini consentite** e le regole del firewall in uscita. Usa la porta della scheda, che può differire da quella standard di PostgreSQL.

## Perché il certificato viene rifiutato?

**Solo** — Usa il nome DNS in **Connessione**. Un IP o alias potrebbe non corrispondere al certificato. Verifica l’[autorità di certificazione](./tutorials/postgresql/quickstart.md#connexion). Se il client interpreta `system` come file, controlla la versione e configura un archivio di fiducia supportato dal driver. Mantieni attivo `verify-full`.

Per una Duo del progetto pilota usa i parametri di connessione dell’istanza. La modalità `verify-ca` convalida la catena dei certificati senza verificare il nome host. Se la tua applicazione richiede `verify-full`, verifica la compatibilità con il supporto prima della distribuzione.

## Posso rivedere una password?

La password appare una volta sola. Se hai chiuso la finestra senza salvarla, rinnovala e aggiorna le applicazioni che la usano.

## Perché un account di lettura e scrittura non può creare tabelle?

**Lettura/scrittura** riguarda i dati. Controlla il database selezionato nel client SQL e usa `app_owner` per creare tabelle e schemi.

## Cosa succede in caso di guasto o manutenzione?

In caso di perdita del server Solo, Cloud Temple ripristina il servizio dai backup. Tutti i database dell’istanza restano indisponibili durante il ripristino. Anche la manutenzione del motore può interrompere le connessioni. Configura le applicazioni per la riconnessione.

In caso di perdita del server, le scritture successive all’ultimo istante recuperabile potrebbero andare perse. Prima di riprendere le scritture, verifica i parametri di connessione nella Console e le ultime transazioni dell’applicazione.

**Duo** — Se il server primario non è disponibile durante il progetto pilota, contatta il supporto. Prima del failover manuale, verifica con il supporto che la replica sia aggiornata. In caso contrario, le ultime scritture potrebbero andare perse.

## Come riprendo le scritture dopo un failover Duo? {/* #duo */}

Il failover cambia il server primario e può interrompere le sessioni SQL. Dopo la conferma, verifica i parametri di connessione dell’istanza, apri nuove sessioni e controlla le ultime transazioni confermate prima di ripetere una scrittura dall’esito incerto.

## Cosa succede quando ripristino un’istanza Duo?

Se il ripristino è disponibile per la tua Duo, viene creata una nuova Duo con la stessa configurazione e lo stesso volume. Il servizio seleziona automaticamente due zone distinte. L’origine resta invariata. Per usare la copia, utilizza i suoi parametri di connessione.

## Posso avviare un backup su richiesta o estendere il periodo di conservazione?

I backup sono automatici e vengono conservati per sette giorni. Per conservare una copia di un database più a lungo o prima di una modifica, [esportalo con `pg_dump`](./tutorials/postgresql/restauration.md#une-base). L’esportazione non estende il periodo di ripristino nella Console.

## Perché non posso ripristinare dopo un backup riuscito?

Su una nuova istanza, il primo backup può essere già verificato mentre l’inventario dei backup non è ancora disponibile. Attendi che compaia il periodo di ripristino prima di scegliere un istante.

Il backup conferma l’esistenza di una copia. Serve anche il registro delle transazioni. Controlla il **Periodo di ripristino** e gli avvisi di archiviazione WAL. Se il periodo resta indisponibile, contatta l’assistenza.

## Posso tornare indietro di una settimana esatta?

Solo se l’istante rientra nel periodo. Sette giorni di conservazione non garantiscono sette giorni completi. L’inizio dipende dalla creazione dell’istanza e dai backup conservati.

## Come ripristino un solo database?

Ripristina una copia dell’intera istanza, [esporta il database necessario](./tutorials/postgresql/restauration.md#une-base) e importalo separatamente. Le applicazioni restano connesse all’origine finché non le riconfiguri.

## Perché non posso eliminare un database o un account?

Chiudi le sessioni e attendi la fine delle operazioni. Per un database revoca i privilegi degli account secondari. Per un account verifica oggetti posseduti e dipendenze. Non puoi eliminare singolarmente il database iniziale o l’account principale.
