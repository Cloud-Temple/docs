---
title: Eseguire il backup e ripristinare una macchina virtuale
tags:
  - iaas_opensource
  - tutorials
  - iaas_opensource_backup
---

import backupPolicyOpenIaas_001 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_001.png'
import backupPolicyOpenIaas_002 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_002.png'
import backupPolicyOpenIaas_003 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_003.png'
import backupPolicyOpenIaas_004 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_004.png'
import backupPolicyOpenIaas_005 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_005.png'
import backupPolicyOpenIaas_006 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_006.png'
import backupRestorationOpenIaas_001 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_restoration_iaas_opensource_001.png'
import backupRestorationOpenIaas_002 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_restoration_iaas_opensource_002.png'

Questo tutorial descrive la gestione dei backup di una macchina virtuale OpenIaaS dalla Console Cloud Temple: assegnare una politica di backup, rimuoverla, monitorare l'esecuzione dei backup e ripristinare una macchina. Il funzionamento del backup è descritto in [Backup delle macchine virtuali](../../concepts.md#backup-delle-macchine-virtuali).

## Aggiungere una politica di backup

1. Nel menu **OpenIaaS**, aprire la pagina **Macchine Virtuali**.
2. Selezionare la macchina virtuale, quindi la scheda **Politiche di backup**.

   <img src={backupPolicyOpenIaas_001} alt="Scheda Politiche di backup di una macchina virtuale" />

3. Fare clic su **Aggiungi una politica**, scegliere la politica nell'elenco, quindi fare clic su **Aggiungi**.

   <img src={backupPolicyOpenIaas_002} alt="Finestra Aggiungi una politica" />

## Rimuovere una politica di backup

:::warning[Almeno una politica per macchina]
SecNumCloud richiede che a ogni macchina virtuale sia assegnata almeno una politica di backup.
:::

1. Aprire la scheda **Politiche di backup** della macchina virtuale.
2. Nel menu delle azioni della politica, scegliere **Rimuovi**, quindi confermare.

   <img src={backupPolicyOpenIaas_003} alt="Azione Rimuovi nel menu di una politica di backup" />

## Verificare l'esecuzione dei backup

1. Nel menu **Backup**, aprire la pagina **Report**, quindi selezionare una politica.

   <img src={backupPolicyOpenIaas_004} alt="Selezione di una politica nella pagina Report" />

2. I backup della politica vengono visualizzati, ordinati per **Data di avvio**.

   <img src={backupPolicyOpenIaas_005} alt="Elenco dei backup di una politica" />

3. Per visualizzare il dettaglio di un backup, utilizzare l'azione **Visualizza**.

   <img src={backupPolicyOpenIaas_006} alt="Dettaglio di un backup" />

## Ripristinare una macchina virtuale

Il ripristino non sostituisce la macchina virtuale originale: crea una nuova macchina virtuale, datata, sullo storage selezionato.

1. Nella pagina **Macchine Virtuali**, selezionare la macchina virtuale, quindi la scheda **Backup**.
2. Nel menu delle azioni del backup da ripristinare, scegliere **Ripristina**.

   <img src={backupRestorationOpenIaas_001} alt="Azione Ripristina nel menu di un backup" />

3. Selezionare lo storage a blocchi di destinazione, quindi fare clic su **Ripristina**. Selezionare **Genera un nuovo indirizzo MAC** se la macchina originale resta in servizio sulla stessa rete: due interfacce che condividono un indirizzo MAC sulla stessa rete entrano in conflitto.

   <img src={backupRestorationOpenIaas_002} alt="Finestra di ripristino con la scelta dello storage di destinazione" />
