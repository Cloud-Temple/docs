---
title: Importare un disco dall'archiviazione oggetti
---

import importChoixType from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_02_choix_type.jpg'
import importChoixFichier from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_05_choix_fichier.jpg'
import importConfiguration from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_06_configuration.jpg'
import importSommaire from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_07_sommaire.jpg'

Questo tutorial spiega come importare un'immagine **VHD o VMDK** dal servizio **Archiviazione Oggetti Cloud Temple** e allegarla come **nuovo disco di dati** a una VM Instance esistente, dalla Console Cloud Temple.

L'importazione conserva il contenuto dell'immagine. Non sostituisce il disco di sistema e non crea una nuova macchina virtuale.

## Prerequisiti

- Una VM Instance esistente nel tenant selezionato, disponibile per un'operazione sui suoi dischi. L'importazione da questo assistente non è proposta per la famiglia **Enterprise**.
- Il permesso di gestione delle VM Instances (`public_cloud_vm_instances_management`).
- Il servizio Archiviazione Oggetti attivato e il permesso di lettura `object-storage_read`.
- Un'immagine compatibile già caricata in un bucket del tenant. Per trasferirla, consultate la [guida di avvio dell'archiviazione oggetti](/storage/oss/quickstart.md).
- Un tipo di archiviazione disponibile per la VM e una quota sufficiente per la **capacità virtuale** dell'immagine, che può essere superiore alla dimensione del file memorizzato nel bucket.

Per un bucket privato o personalizzato, l'accesso di VM Instances deve essere autorizzato. L'assistente consente di concedere questo accesso con il permesso `object-storage_write`, come descritto al [passo 3](#passo-3--autorizzare-laccesso-e-scegliere-il-file).

## Preparare l'immagine del disco

### Formati proposti nella Console

| Formato | Preparazione |
| --- | --- |
| **VHD dinamico** (`.vhd`) | Utilizzate un VHD dinamico autonomo. I VHD fissi o differenziali devono essere convertiti in precedenza. |
| **VMDK** (`.vmdk`) | Utilizzate il disco di un export OVF/OVA compatibile (`streamOptimized`) o un VMDK autonomo di tipo `monolithicSparse`. Un semplice descrittore, un disco dipendente da un genitore o un disco distribuito su più file non è sufficiente. |
| **OVA** | Estraete prima il file VMDK dall'archivio, quindi caricatelo nel bucket. L'archivio OVA stesso non può essere selezionato per l'importazione. |
| **Altri formati** | Convertite l'immagine in VHD dinamico prima di caricarla. L'assistente descritto qui consente di selezionare le estensioni `.vhd` e `.vmdk`. Rinominare l'estensione di un file non ne converte il contenuto. |

Per estrarre un archivio OVA, eseguite il seguente comando in una cartella di lavoro contenente il vostro export, denominato qui `export.ova` :

```bash
tar -xf export.ova
```

Se è necessaria una conversione, lavorate su un export completato, che non viene più modificato dalla VM di origine. Esempio con QEMU, dove `source.img` designa l'immagine da convertire :

```bash
qemu-img convert -p -O vpc -o subformat=dynamic,force_size=on source.img disk.vhd
```

L'opzione `force_size=on` conserva la dimensione virtuale dell'origine. Per le opzioni di conversione, consultate la [documentazione di qemu-img](https://www.qemu.org/docs/master/tools/qemu-img.html).

La compatibilità è controllata durante l'importazione: l'estensione del file non garantisce che la sua struttura sia accettata. Se un VHD o un VMDK viene rifiutato, seguite il messaggio di errore per preparare un'immagine compatibile.

### Dimensione del disco e oggetto sorgente

La dimensione del nuovo disco è determinata dalla **dimensione virtuale dell'immagine, arrotondata al Gio superiore**. Non viene inserita nell'assistente. Ad esempio, un file compresso di 8 Gio può rappresentare un disco virtuale di 100 Gio: è questa capacità virtuale che deve rientrare nella quota di archiviazione.

:::caution[Conservare la sorgente durante l'importazione]
Non modificate, non sostituite e non eliminate l'oggetto sorgente durante l'importazione. Conservate anche gli accessi necessari al bucket fino alla fine dell'operazione.
:::

## Passo 1 — Aprire l'assistente di aggiunta disco

1. Nella Console, aprite **Cloud Public > VM Instances**.
2. Selezionate la VM di destinazione per aprire il suo pannello di dettaglio.
3. Aprite la scheda **Dischi**.
4. Fate clic su **+ Aggiungi un disco**.

{/* CAPTURE 01 — Onglet Disques et bouton Ajouter un disque. */}

Al passo **Tipo**, scegliete **Importare dall'archiviazione oggetti**, quindi fate clic su **Avanti**.

<img src={importChoixType} alt="Étape Type : importer une image depuis le stockage objet." style={{maxWidth: 1200, width: '100%'}} />

Se appare solo il modulo di creazione di un disco vuoto, verificate la famiglia della VM, l'attivazione del servizio Archiviazione Oggetti e il vostro permesso `object-storage_read`. L'importazione non è proposta per una VM di famiglia **Enterprise**.

## Passo 2 — Selezionare il bucket

Al passo **Bucket**, selezionate il bucket contenente la vostra immagine. L'elenco consente di cercare un bucket per nome. Fate clic su **Avanti**.

{/* CAPTURE 03 — Étape Bucket, liste ouverte et bucket de démonstration sélectionné. */}

Un bucket grigio non può essere utilizzato per questa importazione. Passateci sopra per leggere il motivo: il nome deve in particolare rispettare il formato accettato dall'assistente.

## Passo 3 — Autorizzare l'accesso e scegliere il file

### Autorizzare VM Instances ad accedere al bucket

Se il bucket privato o personalizzato non autorizza ancora VM Instances, il passo **File immagine** mostra una richiesta di autorizzazione al posto dei file.

Se gli accessi della **Console** e di **VM Instances** sono entrambi assenti, fate clic su **Accettare entrambi** per autorizzarli in un unico passo. Se manca un solo accesso, il pulsante è **Accettare**. Attendete quindi che l'accesso sia effettivo; il messaggio « Richiesta di autorizzazione inviata. L'accesso sarà effettivo tra qualche istante. » può apparire temporaneamente.

{/* CAPTURE 04 — Demande des accès Console et VM Instances, bouton Accepter les deux. */}

L'autorizzazione è concessa a livello del bucket. Può essere revocata dalla sua scheda **Parametro bucket**; attendete la fine delle importazioni che utilizzano questo bucket prima di rimuoverla. Per le regole di questa autorizzazione, vedere [Autorizzare l'accesso della Console e di VM Instances a un bucket](../../../storage/oss/tutorials/cloud-temple-access.md).

Se non disponete di `object-storage_write`, chiedete a un utente abilitato di concedere questo accesso. I pulsanti di accettazione non vengono quindi proposti. Se l'accesso è già autorizzato, questa richiesta non appare.

### Scegliere l'immagine

Sfogate l'albero del bucket, aprite la cartella contenente l'immagine e selezionate il file `.vhd` o `.vmdk` da importare. Il nome del file selezionato appare sopra l'albero. Fate clic su **Avanti**.

<img src={importChoixFichier} alt="Étape Fichier image : sélection d'une image VHD dans le bucket de démonstration." style={{maxWidth: 1200, width: '100%'}} />

I file non ammissibili sono disabilitati; la loro indicazione spiega il blocco. Verificate il formato, il percorso del file e la quota disponibile. Se l'elenco non può essere caricato, consultate la sezione [Risoluzione dei problemi](#risoluzione-dei-problemi).

## Passo 4 — Configurare il disco

Al passo **Configurazione del disco**, compilate i seguenti parametri:

| Campo | Azione |
| --- | --- |
| **Nome** | Verificate il nome proposto a partire dal file o inserite un nome esplicito, ad esempio `donnees-archive`. Il nome è limitato a 128 caratteri; il prefisso `ctpub-` è riservato. |
| **Tipo di archiviazione** | Selezionate un tipo disponibile per la VM, la sua famiglia di istanza e la sua zona di disponibilità. |

<img src={importConfiguration} alt="Configuration du disque : nom, type de stockage et information sur la capacité." style={{maxWidth: 1200, width: '100%'}} />

Non c'è un campo di capacità per un'importazione: la dimensione è calcolata a partire dall'immagine. Fate clic su **Avanti**.

:::info[Stima dell'archiviazione]
L'assistente non mostra una stima del costo di archiviazione per un'importazione. Un riquadro nella configurazione e nel riepilogo precisa che la capacità è definita nel file e non può essere determinata dall'assistente prima dell'importazione. Le condizioni tariffarie sono disponibili nel [catalogo dei prezzi pubblici](https://www.cloud-temple.com/nos-tarifs-publics/).
:::

## Passo 5 — Verificare e avviare l'importazione

Il passo **Riepilogo** riepiloga:

- la sorgente: bucket, percorso del file e dimensione del file;
- la destinazione: macchina virtuale, nome del disco e tipo di archiviazione.

Verificate in particolare la VM di destinazione e il percorso completo del file. La dimensione visualizzata nella parte **Sorgente** è quella del file, non necessariamente la capacità del disco che verrà creato.

<img src={importSommaire} alt="Source dans le sommaire : bucket, fichier image et taille du fichier." style={{maxWidth: 1200, width: '100%'}} />

Fate clic su **Importare**. L'assistente si chiude e l'operazione viene avviata in modo asincrono. La chiusura dell'assistente non significa che il disco è pronto: attendete la fine dell'attività di importazione.

## Passo 6 — Seguire l'avanzamento

Nella scheda **Dischi**, la barra **Importazione del disco in corso...** mostra l'avanzamento. Una barra senza percentuale può apparire finché questa non è disponibile. Potete anche consultare l'attività corrispondente nella Console.

{/* CAPTURE 08 — Onglet Disques pendant l'import, bandeau et pourcentage visibles. */}

L'elaborazione può includere un'analisi e una conversione dell'immagine prima del suo allegamento. La percentuale può quindi evolvere in modo irregolare. Il trasferimento continua se lasciate il pannello della VM.

Attendete la fine dell'importazione prima di avviare un'altra operazione sui dischi di questa VM. L'eliminazione della VM o il ripristino di uno snapshot possono essere rifiutati finché l'importazione è attiva.

## Passo 7 — Verificare il disco importato

Quando l'importazione ha esito positivo, il nuovo disco appare nella tabella **Dischi**. Verificate il suo nome, la sua capacità e il suo tipo di archiviazione, quindi controllate il suo contenuto dal sistema operativo della VM.

{/* CAPTURE 09 — Tableau Disques après succès, nouveau disque et capacité visibles. */}

Se la VM era accesa ma l'allegamento a caldo non ha potuto essere effettuato, il messaggio di fine operazione può precisare che il disco sarà visibile al prossimo riavvio. Verificate questo messaggio prima di pianificare un riavvio.

:::warning[Non formattare un disco importato]
Il disco importato contiene già i dati dell'immagine sorgente. Non applicate i passaggi di partizionamento o formattazione del tutorial di aggiunta di un disco vuoto. Identificate le partizioni e i sistemi di file esistenti prima di montarli o di renderli disponibili.
:::

Su Linux, identificate il nuovo disco e i suoi sistemi di file con gli strumenti di gestione dei dischi della vostra distribuzione. Su Windows, consultate **Gestione disco** e verificate i volumi esistenti; non accettate un'inizializzazione o una formattazione senza aver verificato il contenuto atteso.

## Risoluzione dei problemi

### Il contenuto del bucket non viene visualizzato

L'autorizzazione di accesso della **Console** consente di sfogliare i file; quella di **VM Instances** consente di effettuare l'importazione. Si tratta di due autorizzazioni distinte, che l'assistente propone di concedere in un unico passo quando entrambe mancano.

Se un messaggio chiede di autorizzare la Console ad accedere al bucket, fate clic su **Accettare** con un account che dispone di `object-storage_write`, quindi riprovate il caricamento. Verificate anche che il file sia stato effettivamente trasferito nel bucket selezionato.

{/* CAPTURE 10 — Message d'accès Console dans le sélecteur de fichiers, avec Accepter. */}

### L'autorizzazione è richiesta senza pulsante di accettazione

Il vostro account non dispone di `object-storage_write`. Chiedete a un utente che dispone di questo permesso di concedere l'accesso indicato nel messaggio, quindi riaprite l'assistente.

{/* CAPTURE 11 — Demande d'accès VM Instances sans bouton, permission requise visible. */}

### Il file non può essere selezionato o l'importazione è rifiutata

| Situazione | Verifica o azione |
| --- | --- |
| File disabilitato nell'albero | Passate sopra il file per leggere il motivo. L'assistente accetta solo le estensioni `.vhd` e `.vmdk` e rifiuta in particolare un percorso contenente il carattere `<`. |
| Immagine non compatibile | Utilizzate un export autonomo compatibile, estraete il VMDK da un OVA o convertite l'immagine in VHD dinamico secondo il messaggio ricevuto. |
| Quota insufficiente o capacità oltre il limite | Verificate la dimensione virtuale dell'immagine e i limiti indicati dal servizio. Un piccolo file compresso può corrispondere a un disco di grande capacità. |
| Nessun tipo di archiviazione disponibile | Verificate i tipi proposti per la VM e la quota del tenant. Riprovate quando è disponibile archiviazione o contattate il supporto. |
| Un'altra operazione è in corso | Attendete la sua fine prima di rilanciare l'importazione. |

{/* CAPTURE 12 — Fichier désactivé et indication expliquant le refus de sélection. */}

### L'attività di importazione fallisce o il suo risultato è incerto

Consultate il messaggio dell'attività e conservate il suo identificativo per un'eventuale richiesta al supporto.

- **Sorgente modificata, mancante o non valida**: correggete l'oggetto sorgente e verificate i suoi accessi prima di avviare una nuova importazione.
- **Errore temporaneo di lettura o di trasferimento**: attendete la fine dell'attività e seguite il messaggio prima di riprovare.
- **Risultato sconosciuto o errore di allegamento/finalizzazione**: verificate l'elenco dei dischi e contattate il supporto prima di rilanciare. Un disco può essere stato creato anche se l'operazione non ha potuto essere confermata.

{/* CAPTURE 13 — Détail d'une activité d'import échouée, message et identifiant visibles. */}

## Approfondimenti

- [Aggiungere un disco vuoto a una VM](/public_cloud/vm_instances/tutorials/manage_disks.md).
- [Consultare la FAQ VM Instances](/public_cloud/vm_instances/faq.md).
- [Gestire l'archiviazione oggetti](/storage/oss/quickstart.md).
