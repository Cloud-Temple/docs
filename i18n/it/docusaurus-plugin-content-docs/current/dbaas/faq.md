---
title: Domande frequenti
description: Risolvi i problemi comuni di creazione, connessione, privilegi SQL e ripristino di DBaaS PostgreSQL.
---

# Domande frequenti su DBaaS PostgreSQL

## Non riesco a creare un’istanza. Cosa devo controllare?

Verifica il tenant selezionato nella Console. Se la voce di menu non compare o puoi solo visualizzare le istanze, chiedi all’amministratore di controllare l’attivazione di DBaaS e i tuoi [permessi](../console/iam/concepts.md). Per visualizzare le istanze serve `dbaas_read`, per crearle serve `dbaas_write`. Un’offerta disattivata nel modulo non è disponibile per l’ordine.

## Come scegliere tra Solo e Duo?

Scegli **Solo** se l’applicazione può restare ferma per il tempo di un ripristino, ad esempio in sviluppo o in collaudo. Scegli **Duo** se deve ripartire senza attendere questo ripristino. L’offerta non può essere modificata dopo la creazione. [Confronta le offerte](./concepts.md#offres).

In entrambi i casi, esporta i dati che devi conservare per più di sette giorni. Il secondo server di una Duo non sostituisce un backup: riproduce anche le eliminazioni.

## Cosa succede se scelgo «Automatica» per la zona di disponibilità?

Il servizio seleziona una zona per Solo, o due zone distinte per Duo. Queste zone non cambiano dopo la creazione dell’istanza.

Per una Duo, questa scelta è indipendente dalla [modalità di failover](./concepts.md#bascule), che può essere automatica o manuale.

## Perché una configurazione non è disponibile?

La disponibilità dipende dalla tua organizzazione e dalla capacità disponibile. Consulta le opzioni proposte nel modulo. Se la creazione viene rifiutata per capacità insufficiente, non viene creata alcuna istanza. Prova una configurazione o un volume più piccoli. Se il rifiuto persiste, contatta l’[assistenza](../console/console_quickstart.md#accesso-al-supporto-tecnico).

Se l’esito è **in verifica**, controlla prima l’elenco delle istanze e l’attività. Una nuova richiesta potrebbe creare una seconda istanza.

## L’attività è ancora in corso. Devo ripetere la richiesta? {/* #suivi */}

Aggiorna l’elenco delle istanze e apri la scheda della risorsa interessata. Dopo una creazione o un ripristino, cerca il nome richiesto. Se l’istanza è in funzione, [prova la connessione](./tutorials/postgresql/quickstart.md#connexion) e verifica i dati attesi. Per un database o un account, consulta il relativo elenco sull’istanza.

Evita di ripetere la richiesta finché l’esito è incerto. Se la discrepanza persiste, comunica all’assistenza il tenant, il nome dell’istanza, l’azione, l’ora con il fuso orario e l’identificativo dell’attività, se puoi accedervi. Non includere password o token.

## Perché il modulo rifiuta 32 GiB?

Il catalogo non propone la dimensione di 32 GiB, qualunque sia la configurazione. Se ti servono almeno 32 GiB, scegli 33 GiB.

## Posso cambiare offerta, configurazione o spazio di archiviazione dopo la creazione? {/* #capacite */}

L’offerta, la configurazione e lo spazio di archiviazione di un’istanza esistente non sono modificabili. Non puoi quindi trasformare una Solo in una Duo. Fin dalla creazione, prevedi spazio per i dati, gli indici e la loro crescita. Se il volume si avvicina al limite, aggiungere un database sulla stessa istanza non libera spazio.

Per cambiare configurazione, [crea un’istanza](./tutorials/postgresql/quickstart.md) con le risorse necessarie. Pianifica il trasferimento di ogni database, la creazione degli account SQL e la ripresa delle scritture. Il ripristino a un istante preciso mantiene l’offerta, la configurazione e il volume dell’origine. Per scegliere un’altra configurazione, [trasferisci i database dall’istanza attiva](./tutorials/postgresql/restauration.md#transfert).

## Come si collega un’applicazione ospitata su una rete privata?

La connessione a PostgreSQL avviene tramite Internet con TLS. L’istanza non dispone di un endpoint privato. Se l’applicazione utilizza un gateway NAT, aggiungi l’IPv4 pubblico in uscita del gateway alle **Origini consentite**.

## Perché la connessione scade se l’istanza è pronta?

Lo stato dell’istanza non garantisce che la tua rete consenta la connessione. Verifica l’indirizzo pubblico in uscita dal computer che apre la sessione SQL, le **Origini consentite** e le regole in uscita del firewall. Usa la porta mostrata nella scheda dell’istanza, che può differire da quella abituale di PostgreSQL.

## Perché il client rifiuta il certificato?

Mantieni l’host esattamente come indicato in **Connessione**. Un alias o un altro indirizzo potrebbe non corrispondere al certificato. Verifica poi che il client usi l’[autorità di certificazione corretta](./tutorials/postgresql/quickstart.md#connexion). Se il client interpreta `system` come nome di file, controlla la versione e configura l’archivio dei certificati attendibili supportato dal driver. Mantieni la modalità di verifica indicata dalla Console per l’istanza.

## Posso rivedere una password?

La password appare una sola volta. Se hai chiuso la finestra senza salvarla, rinnova quella dell’account interessato, poi aggiorna le applicazioni che la usano.

## Perché il mio account di lettura/scrittura non può creare una tabella?

Il profilo **Lettura/scrittura** riguarda i dati. Usa `app_owner` per creare le tabelle e gli schemi nel database desiderato. Verifica anche di aver selezionato il database corretto nel client SQL.

## Cosa succede in caso di guasto o manutenzione?

**Solo** — In caso di perdita del server, Cloud Temple ristabilisce il servizio a partire dai backup. Tutti i database dell’istanza restano indisponibili durante l’intervento. Anche una manutenzione del motore può interrompere le connessioni. Prevedi la riconnessione delle applicazioni.

Le scritture successive all’ultimo istante recuperabile possono andare perse. Prima di riprendere le scritture, verifica i parametri di connessione nella Console e controlla le ultime transazioni dell’applicazione.

**Duo** — Se il server primario è perso e il secondo è aggiornato, il secondo subentra, automaticamente o su tuo ordine in base alla modalità scelta. Le connessioni vengono interrotte durante il failover. Se il secondo è in ritardo, o se il suo stato non può essere confermato, la decisione spetta a te. Consulta il [dettaglio delle situazioni](./concepts.md#bascule).

## Come riprendo le scritture dopo un failover Duo? {/* #duo */}

:::danger[Se hai accettato una perdita di dati]
Non riprendere subito le scritture. Alcune transazioni già confermate all’applicazione possono mancare sul nuovo server primario, ad esempio un ordine o un pagamento. Il ritorno del precedente server non le reintegra.

1. Sospendi i processi che scrivono nei database.
2. Confronta i dati presenti con i log dell’applicazione e con gli altri tuoi sistemi. Parti dall’ultimo ritardo noto, se viene mostrato: è un’indicazione riferita a un momento preciso, non un limite garantito.
3. Correggi le discrepanze, poi riprendi i processi.
:::

I parametri di connessione non cambiano. Apri nuove sessioni e rinnova le connessioni dei pool se l’applicazione non lo fa da sola.

Se una connessione si è interrotta durante un commit, la scrittura può essere stata registrata oppure no. Verificane la presenza prima di ripeterla, per evitare un duplicato.

## Le scritture restano in attesa su un’istanza Duo. È un guasto?

Se il secondo server diventa indisponibile, le scritture restano in attesa per un breve momento, senza errori, prima di riprendere sul solo server primario. Imposta i timeout dell’applicazione in modo che tolleri questa pausa. Se l’applicazione interrompe una scrittura in attesa, verifica l’esito prima di ripeterla.

Se l’attesa si prolunga, cerca un blocco o una transazione lunga, poi contatta l’[assistenza](../console/console_quickstart.md#accesso-al-supporto-tecnico).

## Cosa crea il ripristino di un’istanza Duo?

Crea una nuova istanza Duo con la stessa configurazione e lo stesso volume. Il servizio sceglie due zone distinte. L’origine resta intatta. Come per una Solo, la nuova istanza ha i propri parametri di connessione e non può essere a sua volta ripristinata. Verifica la sua modalità di failover prima di collegarvi le applicazioni.

## Posso avviare un backup su richiesta o estendere il periodo di conservazione?

No. I backup sono automatici e la loro conservazione è impostata su sette giorni. Per conservare una copia di un database più a lungo o prima di una modifica, esportalo direttamente dall’istanza attiva con `pg_dump`, adattando l’[esempio di comando](./tutorials/postgresql/restauration.md#pg-dump). Verifica di poter importare questo archivio in un database di prova vuoto. Questa esportazione non estende il periodo di ripristino nella Console.

## Un backup è riuscito. Perché il ripristino non è disponibile?

Dopo la creazione di un’istanza, il backup iniziale può essere già verificato mentre l’inventario dei backup non è ancora disponibile. Attendi che compaia il periodo di ripristino prima di scegliere un istante.

L’ultimo backup indica che è stata eseguita una copia. Per proporre un istante di ripristino, il servizio deve disporre anche del log delle transazioni necessario. Verifica il **Periodo di ripristino** e gli avvisi di archiviazione WAL. Se il periodo resta indisponibile, contatta l’[assistenza](../console/console_quickstart.md#accesso-al-supporto-tecnico).

Un’istanza creata tramite ripristino non offre un periodo di ripristino, anche se i suoi backup riescono. Per tornare a un istante precedente alla sua creazione, usa l’istanza originale se esiste ancora e se il suo periodo include quell’istante. Consulta [Ricollegare un’applicazione alla copia](./tutorials/postgresql/restauration.md#reconnexion).

## Posso tornare indietro di una settimana esatta?

Solo se l’istante cercato rientra nel periodo mostrato. Un’istanza creata da meno di sette giorni offre una cronologia più breve. Il periodo può anche essere assente se l’archiviazione del log delle transazioni non riesce o se l’istanza è stata creata tramite ripristino.

## Come ripristino un database senza toccare gli altri?

Il ripristino crea una copia dell’intera istanza. Puoi poi [estrarre il solo database necessario](./tutorials/postgresql/restauration.md#une-base) e importarlo separatamente. Le applicazioni restano connesse all’origine finché non ne modifichi la configurazione.

## Perché l’eliminazione di un database o di un account viene rifiutata?

Chiudi le sessioni interessate e verifica che l’operazione precedente sia terminata. Per un database, revoca i privilegi assegnati agli account secondari. Per un account, verifica gli oggetti che gli appartengono e le sue dipendenze. La Console protegge il database iniziale e l’account principale dall’eliminazione individuale.
