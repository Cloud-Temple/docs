---
title: Guida di avvio
---
import shivaVmHome from '@site/docs/iaas_vmware/images/shiva_vm_home.png'
import shivaVmHomeDesc from '@site/docs/iaas_vmware/images/shiva_vm_home_desc.png'
import shivaVmHomeAlarme from '@site/docs/iaas_vmware/images/shiva_vm_home_alarme.png'
import shivaVmActions from '@site/docs/iaas_vmware/images/shiva_vm_actions.png'
import shivaVmInformations from '@site/docs/iaas_vmware/images/shiva_vm_informations.png'
import shivaVmBandeauRapide from '@site/docs/iaas_vmware/images/shiva_vm_bandeau_rapide.png'
import shivaVmVueRapide from '@site/docs/iaas_vmware/images/shiva_vm_vue_rapide.png'
import shivaVmInfosGenerales from '@site/docs/iaas_vmware/images/shiva_vm_infos_generales.png'
import shivaVmInfosAvancees from '@site/docs/iaas_vmware/images/shiva_vm_infos_avancees.png'
import shivaEditCpuRam from '@site/docs/iaas_vmware/images/shiva_edit_cpu_ram.png'
import shivaVmDiskctrl_001 from '@site/docs/iaas_vmware/images/shiva_vm_diskctrl_001.png'
import shivaCpool_010 from '@site/docs/iaas_vmware/images/shiva_cpool_010.png'
import shivaCpool_011 from '@site/docs/iaas_vmware/images/shiva_cpool_011.png'
import shivaCpool_012 from '@site/docs/iaas_vmware/images/shiva_cpool_012.png'
import shivaCatalogs from '@site/docs/iaas_vmware/images/shiva_catalogs.png'
import shivaCatalogs_002 from '@site/docs/iaas_vmware/images/shiva_catalogs_002.png'
import shivaVmTemplate_002 from '@site/docs/iaas_vmware/images/shiva_vm_template_002.png'
import shivaVmTemplate_001 from '@site/docs/iaas_vmware/images/shiva_vm_template_001.png'
import shivaVmAdv_001 from '@site/docs/iaas_vmware/images/shiva_vm_adv_001.png'
import shivaVmAdv_002 from '@site/docs/iaas_vmware/images/shiva_vm_adv_002.png'
import shivaVmAdv_003 from '@site/docs/iaas_vmware/images/shiva_vm_adv_003.png'
import shivaVmAdv_004 from '@site/docs/iaas_vmware/images/shiva_vm_adv_004.png'
import shivaCpool_001 from '@site/docs/iaas_vmware/images/shiva_cpool_001.png'
import shivaEsx_001 from '@site/docs/iaas_vmware/images/shiva_esx_001.png'
import shivaEsx_002 from '@site/docs/iaas_vmware/images/shiva_esx_002.png'
import shivaCpool_003 from '@site/docs/iaas_vmware/images/shiva_cpool_003.png'
import shivaCpool_004 from '@site/docs/iaas_vmware/images/shiva_cpool_004.png'
import shivaCpool_005 from '@site/docs/iaas_vmware/images/shiva_cpool_005.png'
import shivaCpool_009 from '@site/docs/iaas_vmware/images/shiva_cpool_009.png'
import shivaCpool_007 from '@site/docs/iaas_vmware/images/shiva_cpool_007.png'
import shivaCpool_008Build from '@site/docs/iaas_vmware/images/shiva_cpool_008_build.png'
import shivaCpool_008Firm from '@site/docs/iaas_vmware/images/shiva_cpool_008_firm.png'
import shivaCpool_006 from '@site/docs/iaas_vmware/images/shiva_cpool_006.png'
import shivaSupport from '@site/docs/console/images/console_support_acces.jpg'
import shivaVmPolitiquesBackupAssignMandatory from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_assign_mandatory.png'
import shivaVmPolitiquesBackup from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup.png'
import shivaVmDisquesVirtuelsPolitiques from '@site/docs/iaas_vmware/images/shiva_vm_disques_virtuels_politiques.png'
import shivaVmPolitiquesBackupExecute from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_execute.png'
import shivaVmPolitiquesBackupExecute2 from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_execute2.png'
import shivaVmPolitiquesBackupRetirer from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_retirer.png'
import shivaVmPolitiquesBackupRetirerImpossible from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_retirer_impossible.png'
import shivaBackupHeld_001 from '@site/docs/iaas_vmware/images/shiva_backup_held_001.png'
import shivaBackupHeld_002 from '@site/docs/iaas_vmware/images/shiva_backup_held_002.png'
import shivaVmBackupRestaurer from '@site/docs/iaas_vmware/images/shiva_vm_backup_restaurer.png'
import shivaVmBackupTest from '@site/docs/iaas_vmware/images/shiva_vm_backup_test.png'
import shivaVmBackup_2prod from '@site/docs/iaas_vmware/images/shiva_vm_backup_2prod.png'
import iaasVmwareClusterProvisionedMemory from '@site/docs/iaas_vmware/images/iaas_vmware_cluster_provisioned_memory.png'
import iaasVmwareClusterUsedMemory from '@site/docs/iaas_vmware/images/iaas_vmware_cluster_used_memory.png'
import iaasVmwareClusterWorstCaseAllocationMemory from '@site/docs/iaas_vmware/images/iaas_vmware_cluster_worst_case_allocation_memory.png'
import iaasVmwareEsxMemory from '@site/docs/iaas_vmware/images/iaas_vmware_esx_memory.png'

## Calcolo

### Gestione delle macchine virtuali

L'interfaccia di gestione delle vostre macchine virtuali è disponibile nella Console nel menu __'IaaS'__ situato sulla barra verde a sinistra dello schermo.

### Elenco delle macchine virtuali

Nella sezione __'Macchine virtuali'__, avete accesso all'elenco delle vostre macchine virtuali ospitate sul vostro Cloud di fiducia.

<img src={shivaVmHome} />

Avete accesso alle seguenti informazioni, per ogni macchina virtuale:

- il suo nome,
- i tag che le sono assegnati,
- il suo stato (spenta, accesa, in elaborazione, host disconnesso o non valido),
- il suo manager (in ambiente VMware, il Vcenter associato),
- il suo sistema operativo,
- La quantità di CPU virtuali (vCPU),
- La quantità di memoria virtuale (vRAM).

### Azioni sulle macchine virtuali

Le seguenti azioni sono possibili a partire da questa interfaccia:

- Aggiornare l'elenco delle macchine virtuali ;
- Esportare l'elenco nel formato CSV ;
- Filtrare l'elenco ;
- Cercare una macchina virtuale per nome ;
- Creare una nuova macchina virtuale.

<img src={shivaVmHomeDesc} />

__Un banner di allarme può essere presente in alto nell'elenco__ : indica che sono state attivate delle allarmi critiche su una o più delle vostre macchine virtuali.
Il pulsante __'Vedi'__ consente di consultare le macchine virtuali interessate da questa notifica.

<img src={shivaVmHomeAlarme} />

Quando si clicca sulla freccia a tendina verde a destra dell'elenco per una macchina virtuale:

<img src={shivaVmActions} />

Si accede a tutte le informazioni relative a questa:

<img src={shivaVmInformations} />

Un pannello rapido consente di eseguire le seguenti azioni:

<img src={shivaVmBandeauRapide} />

- Accendere la macchina virtuale ;
- Spegnerla ;
- Riavviarla ;
- Modificare le opzioni di alimentazione del SO guest ;
- Aprire la console ;
- Montare un ISO ;
- Smontare un ISO ;
- Clonare la macchina virtuale ;
- Spostarla (vMotion) ;
- Rinominarla ;
- Eliminarla.

Una vista rapida offre una visualizzazione dello __storage__, della __CPU__ e della __RAM__ della macchina virtuale.

<img src={shivaVmVueRapide} />

Nella scheda __'Informazioni generali'__, si trovano informazioni dettagliate relative alla propria macchina virtuale, come il suo OS, la sua posizione fisica (datacenter, datastore, ecc.), la RAM, la CPU, gli indirizzi IP, i log, e altro.

<img src={shivaVmInfosGenerales} />

Da questa vista, è possibile eseguire le seguenti azioni:

- Modificare il sistema operativo (la macchina virtuale deve essere spenta),
- Aggiornare la versione dell'hardware (la macchina virtuale deve essere spenta),
- Modificare la RAM o la CPU.

Una scheda __'Avanzate'__ consente di consultare informazioni più specifiche come le informazioni "VMware tools", la versione hardware, il manager, ecc...

<img src={shivaVmInfosAvancees} />

### Snapshot di una macchina virtuale

Uno snapshot cattura lo stato di una macchina virtuale in un dato istante. Serve come punto di ritorno prima di un'intervento, come un aggiornamento o una migrazione.

Le seguenti operazioni sono possibili sugli snapshot di una macchina virtuale:

- creare uno snapshot ;
- modificarne il nome e la descrizione ;
- eliminarlo ;
- ripristinare la macchina virtuale allo stato dello snapshot.

Le autorizzazioni richieste sono le seguenti:

| Operazione | Autorizzazione |
|---|---|
| Consultare gli snapshot | `compute_iaas_vmware_read` |
| Creare, modificare, eliminare o ripristinare uno snapshot | `compute_iaas_vmware_snapshot` **o** `compute_iaas_vmware_management` |
| Ripristinare una macchina virtuale collegata a una rete VPC | In aggiunta alla riga precedente: `vpc_write` |

La consolidazione dei dischi e le altre operazioni di gestione della macchina virtuale (modifica, eliminazione, ecc.) restano riservate all'autorizzazione `compute_iaas_vmware_management`. Per delegare solo gli snapshot, ad esempio a uno script, vedere il [PAT limitato agli snapshot](../console/api.md#pat-limitato-agli-snapshot).

:::warning[Ripristino di uno snapshot]
Ripristinare uno snapshot riporta la macchina virtuale allo stato dello snapshot: i dati scritti dopo sono persi. Un'autorizzazione `compute_iaas_vmware_snapshot` resta quindi un diritto sensibile.
:::

### Modifica della RAM o della CPU di una macchina virtuale

Andare nella scheda __'Macchine Virtuali'__, visualizzare i dettagli di una macchina virtuale,
selezionare la scheda __'Informazioni generali'__ e cliccare sul pulsante di modifica della variabile da modificare:

<img src={shivaEditCpuRam} />

### Le modalità dei dischi

È possibile aggiungere diverse modalità di dischi:

- __Persistente__ : Le modifiche vengono immediatamente e definitivamente scritte sul disco virtuale. __Questa è la modalità consigliata.__
- __Indipendente non-persistente__ : Le modifiche apportate al disco virtuale vengono registrate in un nuovo log e eliminate allo spegnimento. Non influenzato dagli snapshot. __Non è supportato dal backup.__
- __Indipendente persistente__ : Le modifiche vengono immediatamente e definitivamente scritte sul disco virtuale. Non influenzato dagli snapshot. __Non è supportato dal backup.__

### Gestione dei controller della macchina virtuale

È possibile modificare il tipo di controller di disco per la propria macchina virtuale.

<img src={shivaVmDiskctrl_001} />

Le macchine virtuali possono essere dotate di controller SCSI e NVME, con un limite di 4 controller di ciascun tipo. Ogni controller può gestire fino a 15 dischi.

Un controller SCSI può essere configurato con diversi sottotipi: Para Virtual, Bus Logic, LSI Logic o LSI Logic SAS.

Il controller Para Virtual si distingue per la sua capacità estesa. Può supportare fino a 64 dischi quando la versione hardware della macchina virtuale è compatibile con un ESXi in versione 6.7 o superiore.

> __Importante__ : Se si desidera modificare il tipo di un controller Para Virtual che possiede più di 15 dischi, sarà necessario prima staccare i dischi sugli slot interessati.

### Console di una macchina virtuale

La console di una macchina virtuale è accessibile dall'elenco delle macchine virtuali cliccando sull'icona __'Console'__ :

<img src={shivaCpool_010} />

Si apre una nuova scheda del browser e viene visualizzata la console della propria macchina, basata su un client __VNC__ :

<img src={shivaCpool_011} />

È possibile nel menu __VNC__ :

- richiedere l'invio di tasti particolari,
- forzare un mapping della tastiera (nel caso in cui non sia stato possibile identificare correttamente la propria tastiera),
- aprire un campo di testo trasmissibile alla macchina. Questo metodo sostituisce il vecchio appunti non funzionante,
- passare in modalità a schermo intero.

__Nota__ :
Il ridimensionamento della finestra è automatico.

#### Supporto disposizioni tastiera

L'immissione effettuata nella console dipende dalla lingua della tastiera del browser web, dalla lingua della tastiera della macchina virtuale e dall'attivazione o meno dell'opzione 'enforce keyboard' a sinistra dello schermo. Ecco una sintesi delle situazioni possibili:

| Lingua della tastiera della macchina fisica (input) | Lingua della tastiera della macchina virtuale | Opzione 'enforce keyboard' selezionata | Risultato (output)        |
| ------------------------------------------------- | ----------------------------------------- | -------------------------------------- | ------------------------ |
| Francese                                          | Francese                                  | No                                     | ✅                       |
| Francese                                          | Francese                                  | Sì                                     | Non consigliato          |
| Francese                                          | Inglese                                   | No                                     | Inglese                  |
| Francese                                          | Inglese                                   | Sì                                     | ✅                       |
| Inglese                                           | Francese                                  | No                                     | Francese                 |
| Inglese                                           | Francese                                  | Sì                                     | ✅                       |
| Inglese                                           | Inglese                                   | No                                     | ✅                       |
| Inglese                                           | Inglese                                   | Sì                                     | Non consigliato          |

__Nota__ :

- Se alcuni caratteri non vengono trasmessi con l'immissione manuale, è possibile provare tramite gli appunti.

#### Funzionamento degli appunti

Questa funzionalità consente di inviare un'intera stringa di caratteri alla propria macchina virtuale. È importante notare che il tasto "enforce keyboard" influenza il modo in cui questa stringa di caratteri
verrà trasmessa alla propria macchina virtuale. Se si nota durante l'immissione nella console che l'opzione "enforce keyboard" è necessaria, ricordarsi di attivarla prima di utilizzare gli appunti.
Questa funzionalità può essere utilizzata per l'invio di una password, di un comando, o di un contenuto di file di configurazione, ad esempio:

<img src={shivaCpool_012} />

Al clic sul pulsante "Paste", il contenuto del proprio campo di testo viene inviato alla propria macchina virtuale.

### Cataloghi di macchine virtuali Cloud Temple

Cloud Temple mette a disposizione un catalogo di `Templates` regolarmente arricchito e aggiornato dai nostri team.
Attualmente comprende diverse decine di `Templates` e immagini da montare sulle proprie macchine virtuali.

<img src={shivaCatalogs} />

Per pubblicare un ISO/OVF, è necessario andare nella vista __'Catalogo'__ e cliccare sul pulsante __'pubblicare dei file'__ in alto nella pagina:

<img src={shivaCatalogs_002} />

È possibile trasformare una VM in modello ed esportarla nel catalogo. Per fare ciò, selezionare una macchina virtuale e utilizzare il pulsante di azione __'clone'__ :

<img src={shivaVmTemplate_002} />

Selezionare __'Esporta in vm-template'__ :

<img src={shivaVmTemplate_001} />

Quindi compilare le informazioni necessarie. Sarà poi possibile distribuire una nuova VM a partire dal modello dal pulsante __'Nuova macchina virtuale'__ o dalla pagina __'Cataloghi'__. È anche possibile esportare la VM nel formato OVF.

__Buono a sapersi__: è possibile convertire un file OVA in OVF e viceversa.
Il metodo più comunemente utilizzato è Vmware convertor ma esiste anche un metodo semplice utilizzando ```tar```

Estrazione del file ova:

```
tar -xvf vmName.ova
```

Creare un file OVA da un file OVF:

```
tar -cvf vmName-NEW.ova vmName.ovf vmName-disk1.vmdk vmName.mf
```

### Configurazione avanzata delle macchine virtuali: Extra Config

Le Extra Config forniscono un modo flessibile per includere coppie chiave=valore nella configurazione di una macchina virtuale. Le chiavi e i valori vengono interpretati dal sistema quando la macchina virtuale viene distribuita.

Ora è possibile modificare personalmente le proprietà di tipo __Extra Config__ nelle opzioni avanzate di una macchina virtuale:

<img src={shivaVmAdv_001} />

È possibile aggiungere una proprietà da un elenco di chiavi. Inoltre, è possibile modificare il valore di una chiave che si è aggiunta personalmente. Le coppie chiave=valore già esistenti non sono modificabili.

Si prega di contattare il supporto per qualsiasi richiesta di aggiunta di nuove chiavi.

<img src={shivaVmAdv_002} />

__Nota__ : *Per l'utilizzo di GPU da parte della macchina virtuale, è obbligatorio attivare la chiave 'pciPassthru.use64bitMMIO' e allocare la quantità di spazio MMIO (Memory-mapped I/O) necessaria tramite 'pciPassthru.64bitMMIOSizeGB'. Si raccomanda vivamente di fare riferimento alla [documentazione ufficiale Nvidia](https://docs.nvidia.com/vgpu/17.0/grid-vgpu-release-notes-vmware-vsphere/index.html#tesla-p40-large-memory-vms).*

### Configurazione avanzata delle macchine virtuali: vAPP

È inoltre possibile modificare le proprietà di tipo __vAPP__ nelle opzioni avanzate di una macchina virtuale:

<img src={shivaVmAdv_003} />

È possibile aggiungere una proprietà, modificarla o eliminarla. Vengono proposti quattro tipi di proprietà: Stringa, Numero, Booleano, Password:

<img src={shivaVmAdv_004} />

__Nota__ : *La macchina virtuale deve essere arrestata per modificare le sue proprietà vAPP.*

### Gestione degli __'ipervisori'__ e dei __'Cpool'__ (cluster di ipervisori)

La gestione dei propri ipervisori si effettua nel sottomenu __'Calcolo'__ del menu __'IaaS'__, situato nella barra verde a sinistra dello schermo.

<img src={shivaCpool_001} />

In questo sottomenu, è disponibile una vista su:

- Lo stack software degli ipervisori, il loro AZ e le loro risorse,
- Lo stack software di backup.

A gennaio 2024, l'offerta di ipervisore disponibile sull'infrastruttura qualificata Cloud Temple è basata su VMware. Il software di backup utilizzato è IBM Spectrum Protect Plus.

### Gestione dei cluster VMware

Per accedere alla gestione dei cluster VMware, cliccare nel sottomenu __'Calcolo'__ del menu __'IaaS'__ :

Per impostazione predefinita, la prima scheda elenca tutti gli ipervisori (tutti i cluster combinati):

<img src={shivaEsx_001} />

È possibile visualizzare i dettagli di un ipervisore cliccando sul suo nome:

<img src={shivaEsx_002} />

Esiste una scheda per ogni cluster di ipervisori per consultare i dettagli di ciascuno:

<img src={shivaCpool_003} />

Se si clicca su un cluster, si visualizza la sintesi della sua composizione:

- Il totale della potenza di calcolo espresso in Ghz,
- Il totale della memoria disponibile e il rapporto di utilizzo,
- Il totale dello spazio di archiviazione (tutti i tipi combinati) nonché la quota utilizzata,
- I meccanismi di automazione in caso di indisponibilità di una lama di calcolo (__'Vsphere DRS'__),
- Il numero di macchine virtuali,
- Il numero di ipervisori.

#### Interpretare i dati di consumo visualizzati

<img src={iaasVmwareClusterProvisionedMemory} />

__Memoria allocata (Cluster) :__ Questo grafico rappresenta la quantità totale di memoria allocata al cluster.

<img src={iaasVmwareClusterUsedMemory} />

__Memoria consumata (Cluster) :__ Questa vista mostra la memoria attivamente consumata esclusivamente dalle macchine virtuali del cluster. Ciò corrisponde alla memoria fisica effettivamente utilizzata dalle VM per le loro operazioni, il che è un indicatore chiave del carico di lavoro attuale.

<img src={iaasVmwareClusterWorstCaseAllocationMemory} />

__Allocazione nel caso peggiore (Cluster) :__ Questo grafico illustra la memoria che sarebbe necessaria se tutte le macchine virtuali del cluster venissero a consumare simultaneamente l'intera memoria che loro è stata allocata (lo scenario di consumo massimo). Il risultato integra anche la memoria necessaria al funzionamento del cluster nonché diversi parametri specifici di VMware (il calcolo non è semplicemente uguale alla somma della RAM di tutte le macchine virtuali). Ciò consente di anticipare i fabbisogni di risorse critiche e di prevenire l'esaurimento della memoria.

<img src={iaasVmwareEsxMemory} />

__Memoria consumata (ESX) :__ A differenza dei grafici del cluster, questo mostra l'intera memoria consumata su un host ESX specifico. Ciò include non solo la memoria utilizzata dalle macchine virtuali ospitate su questo host, ma anche la memoria consumata dal sistema dell'ipervisore stesso (overhead dell'ESXi).

<img src={shivaCpool_004} />

Si visualizza per ogni ipervisore nella scheda __'Hosts'__ :

- L'utilizzo __CPU__ e __Memoria__,
- Il numero di macchine virtuali assegnate,
- La disponibilità di un nuovo build per il sistema operativo dell'ipervisore, ove applicabile,
- Lo stato dell'ipervisore (connesso in produzione, in manutenzione, spento, ...),
- Un menu azioni.

<img src={shivaCpool_005} />

Diverse azioni sono possibili dalla scheda __'Hosts'__ :

- ordinare nuovi ipervisori tramite il pulsante __'Aggiungi un host'__ :

<img src={shivaCpool_009} />

- possibilità di consultare __il dettaglio di un ipervisore__ :

<img src={shivaCpool_007} />

- di entrare o uscire dallo __stato di manutenzione__ di un ipervisore,
- di __aggiornare__ ove applicabile questo ipervisore; per farlo, __deve essere obbligatoriamente in manutenzione__. Esistono due tipi di aggiornamenti:

1. I build VMware (le nuove versioni dell'ipervisore):

<img src={shivaCpool_008Build} />

1. L'aggiornamento del firmware della propria lama di calcolo (bios e firmware schede figlie):

<img src={shivaCpool_008Firm} />

*__Osservazione__* :

- *Cloud Temple mette a disposizione i build per gli ipervisori a intervalli regolari.
È importante aggiornare regolarmente i propri ipervisori, in particolare per consentire l'applicazione delle patch di sicurezza.
Tuttavia, __non aggiorniamo di nostra iniziativa i vostri ipervisori__. Cloud Temple non ha visibilità sugli impegni di disponibilità dei vostri workload.
Vi lasciamo quindi implementare la vostra gestione del cambiamento e applicare al momento migliore i nuovi build.*
- *Il processo di aggiornamento è completamente automatizzato. È necessario disporre di almeno due ipervisori nel proprio cluster per consentire un aggiornamento senza interruzione del servizio.*

{/*TODO: Add missing page. */}
{/* -*Il est nécessaire d'avoir les permissions adéquates pour effectuer les différentes actions.**/}

Si visualizza anche l'insieme delle regole di affinità/anti-affinità per il proprio cluster di ipervisori nella sezione __'Regole'__.

### Gestione dell'affinità delle proprie macchine virtuali

Le __regole di affinità e anti-affinità__ consentono di controllare la posizione delle macchine virtuali sui propri ipervisori.
Possono essere utilizzate per gestire l'utilizzo delle risorse del proprio __'Cpool'__.
Ad esempio, possono aiutare a bilanciare il carico di lavoro tra i server o a isolare i carichi di lavoro ad alto consumo di risorse.
In un __'Cpool'__ VMware, queste regole sono spesso utilizzate per gestire il comportamento delle macchine virtuali con vMotion.
vMotion consente di spostare macchine virtuali da un host all'altro senza interruzione del servizio.

È possibile configurare tramite la gestione delle regole:

- __Regole di Affinità__ : Queste regole assicurano che determinate macchine virtuali vengano eseguite sullo stesso host fisico.
Vengono utilizzate per migliorare le prestazioni mantenendo le macchine virtuali che comunicano frequentemente
insieme sullo stesso server per ridurre la latenza di rete. Le regole di affinità sono utili in scenari
dove le prestazioni sono critiche, come nel caso di database o applicazioni che richiedono una comunicazione rapida tra i server.

- __Regole di Anti-affinità__ : Al contrario, queste regole garantiscono che determinate macchine virtuali non vengano eseguite
sullo stesso host fisico. Sono importanti per la disponibilità e la resilienza, ad esempio,
per evitare che macchine critiche vengano tutte colpite in caso di guasto di un singolo server.
Le regole di anti-affinità sono cruciali per le applicazioni che richiedono alta disponibilità,
come negli ambienti di produzione dove la tolleranza ai guasti è una priorità.
Ad esempio, non si desidera che i propri due Active Directory siano sullo stesso ipervisore.

Durante la creazione di una regola, si definisce il tipo di regola (affinità / anti-affinità), il nome della regola,
il suo stato di attivazione (__'Stato'__) e le macchine interessate del proprio cluster di ipervisori.

<img src={shivaCpool_006} />

*Osservazione: le regole di affinità/anti-affinità proposte nella console sono regole che riguardano le macchine virtuali tra loro (nessuna regola tra ipervisori e macchine virtuali).*

## Backup

### Creare una politica di backup

Per aggiungere una nuova politica di backup, è necessario fare una richiesta al supporto. Il supporto è accessibile dall'icona del galleggiante in alto a destra della finestra.

La creazione di una nuova politica di backup viene effettuata tramite __una richiesta di servizio__ indicando:

    Il nome della propria Organizzazione
    Il nome di un contatto con la sua email e il numero di telefono per finalizzare la configurazione
    Il nome del tenant
    Il nome della politica di backup
    Le caratteristiche (x giorni, y settimane, z mesi, ...)

<img src={shivaSupport} alt="Icône de bouée donnant accès au support" />

### Assegnare una politica di backup a una macchina virtuale

Quando una SLA viene assegnata a una macchina virtuale (VM), tutti i dischi associati a questa VM ereditano automaticamente la stessa SLA. Successivamente, è possibile avviare manualmente l'esecuzione del backup tramite la scheda "Politiche di backup". In assenza di un avvio manuale, il backup verrà eseguito automaticamente secondo la pianificazione configurata dalla SLA.

SecNumCloud rende obbligatoria l'assegnazione di una politica di backup a una macchina virtuale prima del suo avvio. In caso contrario, si riceverà la seguente notifica:

<img src={shivaVmPolitiquesBackupAssignMandatory} />

Cliccare sulla scheda __'Politiche di backup'__ del menu della propria macchina virtuale. È possibile visualizzare la o le politiche di backup assegnate ad essa.

Per assegnare una nuova politica di backup alla macchina virtuale, cliccare sul pulsante __'Aggiungi una politica'__ e selezionare la politica di backup desiderata.

<img src={shivaVmPolitiquesBackup} />

### Assegnare una politica di backup a un disco virtuale

È inoltre possibile assegnare una SLA direttamente a un disco virtuale specifico di una macchina. In questo caso, la macchina virtuale non eredita questa SLA applicata individualmente al disco. Tuttavia, non è possibile avviare manualmente l'esecuzione del backup a livello dei dischi, poiché questa funzionalità non è supportata in Spectrum Protect Plus.

D'altra parte, è possibile escludere determinati dischi da una o più politiche di backup (SLA) della VM, il che consente di disassegnare una o più SLA su base disco per disco. Questo approccio offre la flessibilità di avviare manualmente l'esecuzione del backup di una SLA senza interessare tutti i dischi della macchina virtuale, consentendo così una gestione più granulare dei backup.

Cliccare sulla barra delle azioni del disco a cui si desidera assegnare una politica di backup. Quindi, cliccare su __'Politiche'__ e selezionare la politica di backup desiderata.

<img src={shivaVmDisquesVirtuelsPolitiques} />

*Nota* : La politica da aggiungere deve trovarsi in una zona di disponibilità diversa da quella della macchina virtuale.

### Eseguire una politica di backup

Nel menu __'Politiche di backup'__ della propria macchina virtuale, cliccare sul pulsante __'Esegui'__ della colonna __'Azioni'__ della politica di backup che si desidera eseguire.

<img src={shivaVmPolitiquesBackupExecute} />

Per eseguire una politica di backup, è inoltre possibile partire dalla sezione __'Backup'__ nel menu della
propria macchina virtuale. Cliccare sul pulsante __'Esegui il backup'__, quindi selezionare il backup che si desidera eseguire dall'elenco a discesa.

<img src={shivaVmPolitiquesBackupExecute2} />

### Rimuovere una politica di backup

Nel menu __'Politiche di backup'__ della propria macchina virtuale, cliccare sul pulsante __'Rimuovi'__ della colonna __'Azioni'__ della politica di backup che si desidera rimuovere.

<img src={shivaVmPolitiquesBackupRetirer} />

__Attenzione, non è possibile rimuovere l'ultima SLA su una macchina virtuale accesa :__

<img src={shivaVmPolitiquesBackupRetirerImpossible} />

### Eliminazione di una politica di backup: caso di una politica di backup sospesa ("held")

Quando l'ultima risorsa viene dissociata da una politica SLA, il sistema rileva automaticamente questa situazione. Di conseguenza, tutti i lavori associati a questa politica SLA passano automaticamente allo stato "Sospeso" ("Held"). È importante notare che a questo stadio, l'eliminazione diretta della politica SLA non è possibile a causa dell'esistenza di lavori dipendenti. Per procedere all'eliminazione della politica, è necessario seguire una serie di passaggi.

È necessario verificare che i lavori interessati siano effettivamente allo stato "Sospeso". Una volta effettuato questo controllo, questi lavori possono essere eliminati. Solo dopo aver eliminato questi lavori dipendenti, la politica SLA potrà essere definitivamente rimossa dal sistema.

Un caso particolare merita un'attenzione specifica: l'aggiunta di una nuova risorsa a una politica SLA i cui lavori dipendenti non sono stati eliminati. In questa situazione, gli identificativi dei lavori verranno conservati. Tuttavia, è cruciale notare che i lavori in stato "Sospeso" non riprenderanno automaticamente. Sarà necessaria un'intervento manuale per riattivarli e consentirne l'esecuzione.

nota: Per qualsiasi chiarimento su questa situazione, contattare il supporto Cloud Temple.

La console Cloud Temple impedisce l'assegnazione di una macchina virtuale a una politica sospesa:

<img src={shivaBackupHeld_001} />

Allo stesso modo, non è possibile avviare una macchina virtuale che è associata a una politica di backup sospesa:

<img src={shivaBackupHeld_002} />

### Ripristinare un backup

La scheda __'Backup'__ del menu delle vostre macchine virtuali consente di accedere all'elenco dei backup della stessa.
Per ripristinare un backup, fate clic sul pulsante __'Ripristina'__ sulla riga corrispondente al backup che si desidera ripristinare.

<img src={shivaVmBackupRestaurer} />

1. __Modalità di produzione__ : La modalità di produzione consente la ripresa dopo un incidente sul sito locale dall'archiviazione primaria o da un sito di ripresa dopo incidente remoto, sostituendo le immagini originali delle macchine con le immagini di recupero. Tutte le configurazioni vengono trasferite nell'ambito della ripresa, in particolare i nomi e gli identificatori, e tutti i lavori di copia dei dati associati alla macchina virtuale continuano a essere eseguiti. Nell'ambito di un ripristino in modalità di produzione, è possibile scegliere di sostituire l'archiviazione nella macchina virtuale con un disco virtuale proveniente da un backup precedente della macchina virtuale.

2. __Modalità di test__ : La modalità di test crea macchine virtuali temporanee per lo sviluppo, il test, la verifica di istantanea e la verifica di ripresa dopo incidente in base a una pianificazione ripetibile, senza impatto sugli ambienti di produzione. Le macchine di test vengono eseguite per il tempo necessario per effettuare il test e la verifica, quindi vengono eliminate. Tramite la rete isolata, è possibile creare un ambiente sicuro per testare i propri lavori senza interferire con le macchine virtuali utilizzate per la produzione. Le macchine virtuali create in modalità di test possiedono nomi e identificatori univoci per evitare qualsiasi conflitto nell'ambiente di produzione.

3. __Modalità clone__ : La modalità Clone crea copie delle macchine virtuali per i casi d'uso che richiedono copie permanenti o a esecuzione prolungata per l'esplorazione dei dati o la duplicazione di un ambiente di test su una rete isolata. Le macchine virtuali create in modalità clone possiedono nomi e identificatori univoci per evitare qualsiasi conflitto nell'ambiente di produzione. In modalità clone, è necessario prestare attenzione al consumo delle risorse poiché la modalità clone crea macchine permanenti o a lungo termine.

__Il ripristino è predefinito in modalità "TEST" per preservare la produzione__ ed è possibile scegliere il nome della vm ripristinata :

<img src={shivaVmBackupTest} />

Si noti che se i test sono soddisfacenti, è possibile passare una macchina virtuale dalla modalità di test alla modalità di produzione :

<img src={shivaVmBackup_2prod} />
