---
title: Guida introduttiva
---
import openIaasVirtualMachinesList from '@site/docs/iaas_opensource/images/open_iaas_virtual_machines_list.png'
import openIaasVirtualMachinesListActions from '@site/docs/iaas_opensource/images/open_iaas_virtual_machines_list_actions.png'
import openIaasVirtualMachineOverview from '@site/docs/iaas_opensource/images/open_iaas_virtual_machine_overview.png'
import openIaasVirtualMachineActions from '@site/docs/iaas_opensource/images/open_iaas_virtual_machine_actions.png'
import openIaasVirtualMachineOverviewInformations from '@site/docs/iaas_opensource/images/open_iaas_virtual_machine_overview_informations.png'
import openIaasVirtualMachineAdvancedOverview from '@site/docs/iaas_opensource/images/open_iaas_virtual_machine_advanced_overview.png'
import openIaasReplicationMenu from '@site/docs/iaas_opensource/images/open_iaas_replication_menu.png'
import openIaasReplicationPoliciesView from '@site/docs/iaas_opensource/images/open_iaas_replication_policies_view.png'
import openIaasReplicationPolicyForm1 from '@site/docs/iaas_opensource/images/open_iaas_replication_policy_form1.png'
import openIaasReplicationPolicyForm2 from '@site/docs/iaas_opensource/images/open_iaas_replication_policy_form2.png'
import openIaasVmReplicationSection from '@site/docs/iaas_opensource/images/open_iaas_vm_replication_section.png'
import openIaasReplicationPoliciesTable from '@site/docs/iaas_opensource/images/open_iaas_replication_policies_table.png'
import openIaasReplicationReplicasTable from '@site/docs/iaas_opensource/images/open_iaas_replication_replicas_table.png'
import openIaasVmConsoleBtn from '@site/docs/iaas_opensource/images/open_iaas_vm_console_btn.png'
import openIaasVmConsoleOpen from '@site/docs/iaas_opensource/images/open_iaas_vm_console_open.png'
import openIaasVmConsoleClipboard from '@site/docs/iaas_opensource/images/open_iaas_vm_console_clipboard.png'

## Calcolo

### Gestione delle macchine virtuali

L'interfaccia di gestione delle vostre macchine virtuali è disponibile nella Console nel menu __'OpenIaaS'__ situato nella barra verde a sinistra dello schermo.

### Elenco delle macchine virtuali

Nella sezione __'Macchine virtuali'__, avete accesso all'elenco delle vostre macchine virtuali ospitate sul vostro Cloud attendibile.

<img src={openIaasVirtualMachinesList} />

Avete accesso alle seguenti informazioni, per ogni macchina virtuale:

- Il suo nome.
- Il suo stato (spento, acceso).
- La sua zona di disponibilità (AZ).
- Il suo sistema operativo.
- La quantità di CPU virtuali (vCPU).
- La quantità di memoria virtuale (vRAM).

### Azioni sulle macchine virtuali

Le seguenti azioni sono possibili da questa interfaccia:

- Aggiornare l'elenco delle macchine virtuali.
- Filtrare l'elenco.
- Cercare una macchina virtuale per nome.
- Creare una nuova macchina virtuale.

<img src={openIaasVirtualMachinesListActions} />

Quando si fa clic sulla freccia a discesa verde sulla destra dell'elenco per una macchina virtuale, si accede a tutte le informazioni relative a essa.

<img src={openIaasVirtualMachineOverview} />

Una barra rapida consente di eseguire le seguenti azioni:

<img src={openIaasVirtualMachineActions} />

- Accendere la macchina virtuale.
- Spegnerla.
- Riavviarla.
- Aprire la console.
- Montare un ISO.
- Smontare un ISO.
- Convertire la macchina virtuale in modello.
- Spostarla.
- Rinominarla.
- Eliminarla.

Nella scheda di informazione '__Generali__', si trovano informazioni dettagliate relative alla propria macchina virtuale, come la posizione fisica (AZ, Pool, Host), la RAM, la CPU, gli indirizzi IP e altro.

<img src={openIaasVirtualMachineOverviewInformations} />

Una scheda '__Avanzate__' consente di consultare informazioni più specifiche:

- UUID della macchina virtuale
- Guest tools
- Sistema operativo guest
- Unità DVD

Nonché modificare alcune opzioni quali:

- Ordine di avvio
- Secure boot
- Avvio automatico (impossibile se non è associata alcuna politica di backup alla VM)

<img src={openIaasVirtualMachineAdvancedOverview} />

### Snapshot di una macchina virtuale

Uno snapshot acquisisce lo stato di una macchina virtuale in un dato momento. Funge da punto di ripristino prima di un intervento, come un aggiornamento o una migrazione.

Sugli snapshot di una macchina virtuale sono possibili le seguenti operazioni:

- creare uno snapshot;
- modificarne il nome e la descrizione;
- eliminarlo;
- ripristinare la macchina virtuale allo stato dello snapshot.

I permessi richiesti sono i seguenti:

| Operazione | Permesso |
|---|---|
| Consultare gli snapshot | `compute_iaas_opensource_read` |
| Creare, modificare, eliminare o ripristinare uno snapshot | `compute_iaas_opensource_snapshot` **o** `compute_iaas_opensource_management` |
| Ripristinare una macchina virtuale collegata a una rete VPC | In aggiunta alla riga precedente: `vpc_write` |

L'eliminazione di un disco virtuale e le altre operazioni di gestione della macchina virtuale (modifica, eliminazione, ecc.) restano riservate al permesso `compute_iaas_opensource_management`. Per delegare solo gli snapshot, ad esempio a uno script, vedere il [PAT limitato agli snapshot](../console/api.md#pat-limitato-agli-snapshot).

:::warning[Ripristino di uno snapshot]
Il ripristino di uno snapshot riporta la macchina virtuale allo stato dello snapshot: i dati scritti successivamente vengono persi. Un permesso `compute_iaas_opensource_snapshot` resta quindi un diritto sensibile.
:::

### Console di una macchina virtuale

La console di una macchina virtuale è accessibile dall'elenco delle macchine virtuali facendo clic sull'icona __'Console'__ :

<img src={openIaasVmConsoleBtn} />

Si apre una nuova scheda del browser e viene visualizzata la console della vostra macchina, basata su un client VNC :

<img src={openIaasVmConsoleOpen} />

Nel menu VNC è possibile :

- richiedere l'invio di tasti particolari,
- forzare la mappatura della tastiera (nel caso in cui la vostra macchina virtuale non abbia la stessa disposizione della tastiera del vostro browser web),
- aprire un campo di testo da inviare alla macchina. Questo metodo sostituisce il vecchio sistema di appunti non funzionante,
- passare alla modalità a schermo intero,
- modificare le dimensioni della finestra (ridimensionamento).

#### Supporto layout tastiera

La digitazione eseguita nella console dipende dalla lingua della tastiera del browser web, dalla lingua della tastiera della macchina virtuale e dall'attivazione o meno dell'opzione 'enforce keyboard' a sinistra dello schermo.
Di seguito una sintesi delle possibili situazioni:

| Lingua tastiera macchina fisica (input) | Lingua tastiera macchina virtuale | Opzione 'enforce keyboard' selezionata | Risultato (output) |
| ------------------------------------------------- | ----------------------------------------- | -------------------------------------- | ------------------------ |
| Francese                                          | Francese                                  | No                                     | ✅                       |
| Francese                                          | Francese                                  | Sì                                     | Non consigliato            |
| Francese                                          | Inglese                                   | No                                     | Inglese                  |
| Francese                                          | Inglese                                   | Sì                                     | ✅                       |
| Inglese                                           | Francese                                  | No                                     | Francese                 |
| Inglese                                           | Francese                                  | Sì                                     | ✅                       |
| Inglese                                           | Inglese                                   | No                                     | ✅                       |
| Inglese                                           | Inglese                                   | Sì                                     | Non consigliato            |

__Nota__ :

- Se alcuni caratteri non vengono immessi manualmente, potete provare tramite gli appunti.

#### Funzionamento degli appunti

Questa funzionalità vi permette di inviare una stringa di caratteri completa alla vostra macchina virtuale. È importante notare che il tasto "enforce keyboard" influenza il modo in cui questa stringa di caratteri
verrà trasmessa alla vostra macchina virtuale. Se durante la digitazione nella console riscontrate che l'opzione "enforce keyboard" è necessaria, ricordatevi di attivarla prima di utilizzare gli appunti.  
Questa funzionalità può essere utilizzata per l'invio di una password, di un comando o del contenuto di un file di configurazione, ad esempio:

<img src={openIaasVmConsoleClipboard} />

Al clic sul pulsante "Paste", il contenuto del vostro campo di testo viene inviato alla vostra macchina virtuale.

## Replicazione

### Accesso alla gestione della replicazione

L'interfaccia di gestione della replicazione è disponibile nella Console nel menu __'OpenIaaS'__ > __'Replicazione'__ situato nella barra verde a sinistra dello schermo.

<img src={openIaasReplicationMenu} />

### Creazione di una politica di replicazione

Nella sezione __'Replicazione'__, è possibile creare politiche che definiscono i parametri di protezione delle macchine virtuali.

<img src={openIaasReplicationPoliciesView} />

Per creare una nuova politica, fate clic sul pulsante __'Aggiungi politica'__. Si apre un modulo con i passaggi seguenti:

#### Passo 1 : Informazioni generali

- __Nome__ : Assegnate un nome esplicito alla vostra politica
- __Frequenza__ : Selezionate l'intervallo di replica (1-59 minuti o 1-24 ore)

<img src={openIaasReplicationPolicyForm1} />

#### Fase 2: Selezione dello storage

- __Zona di disponibilità__ : Selezionate la zona di destinazione
- __Pool__ : Scegliete il pool di risorse
- __Block Storage__ : Selezionate lo storage di destinazione

<img src={openIaasReplicationPolicyForm2} />

#### Fase 3: Validazione

Verificare i parametri e fare clic su __'Aggiungi'__ per creare la policy.

### Associazione di una VM alla replica

Per proteggere una macchina virtuale, accedete ai dettagli della vostra VM dall'elenco delle macchine virtuali.

Nella vista dettagliata della VM, troverete una sezione __'Replica'__ :

<img src={openIaasVmReplicationSection} />

I passaggi per associare una VM alla replica :

1. Cliccate su __'Configura una policy'__
2. Selezionate la policy di replica desiderata dall'elenco a discesa
3. Confermate la vostra scelta

La replica viene avviata automaticamente dopo la conferma.

### Gestione delle politiche e repliche

#### Vista delle politiche

La scheda __'Politiche'__ consente di visualizzare tutte le proprie politiche di replicazione:

<img src={openIaasReplicationPoliciesTable} />

Sono disponibili le seguenti informazioni per ogni politica:

- Il nome
- La frequenza di replicazione
- La zona di disponibilità di destinazione
- Il pool associato
- Lo storage a blocchi utilizzato

Le azioni disponibili includono:

- Visualizzare i dettagli di ogni politica
- Modificare le impostazioni
- Eliminare una politica non utilizzata

#### Vista delle repliche

La scheda __'Repliche'__ visualizza tutte le macchine virtuali in fase di replica:

<img src={openIaasReplicationReplicasTable} />

È possibile visualizzare:

- Il nome delle macchine virtuali replicate
- La posizione di origine e destinazione
- La politica di replica associata

Le azioni disponibili includono:

- Esportazione dei dati in formato CSV
- Visualizzazione dei dettagli di replica
- Gestione delle repliche per politica