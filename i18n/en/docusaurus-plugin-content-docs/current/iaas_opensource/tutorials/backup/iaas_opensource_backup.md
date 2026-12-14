---
title: Back up and restore a virtual machine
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

This tutorial describes how to manage the backups of an OpenIaaS virtual machine from the Cloud Temple Console: assign a backup policy, remove it, monitor backup runs and restore a machine. How backup works is described in [Virtual machine backup](../../concepts.md#virtual-machine-backup).

## Add a backup policy

1. In the **OpenIaaS** menu, open the **Virtual Machines** page.
2. Select the virtual machine, then the **Backup Policies** tab.

   <img src={backupPolicyOpenIaas_001} alt="Backup Policies tab of a virtual machine" />

3. Click **Add a policy**, choose the policy from the list, then click **Add**.

   <img src={backupPolicyOpenIaas_002} alt="Add a policy window" />

## Remove a backup policy

:::warning[At least one policy per machine]
SecNumCloud requires at least one backup policy to be assigned to each virtual machine.
:::

1. Open the **Backup Policies** tab of the virtual machine.
2. In the policy's action menu, choose **Remove**, then confirm.

   <img src={backupPolicyOpenIaas_003} alt="Remove action in a backup policy menu" />

## Check backup runs

1. In the **Backup** menu, open the **Reports** page, then select a policy.

   <img src={backupPolicyOpenIaas_004} alt="Selecting a policy on the Reports page" />

2. The policy's backups are displayed, sorted by **Start Date**.

   <img src={backupPolicyOpenIaas_005} alt="List of a policy's backups" />

3. To display the details of a backup, use the **View** action.

   <img src={backupPolicyOpenIaas_006} alt="Details of a backup" />

## Restore a virtual machine

Restoring does not replace the original virtual machine: it creates a new, dated virtual machine on the selected storage.

1. On the **Virtual Machines** page, select the virtual machine, then the **Backups** tab.
2. In the action menu of the backup to restore, choose **Restore**.

   <img src={backupRestorationOpenIaas_001} alt="Restore action in a backup menu" />

3. Select the destination block storage, then click **Restore**. Check **Generate a new MAC address** if the original machine stays in service on the same network: two interfaces that share a MAC address on the same network conflict.

   <img src={backupRestorationOpenIaas_002} alt="Restore window with the choice of destination storage" />
