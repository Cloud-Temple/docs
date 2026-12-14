---
title: Sauvegarder et restaurer une machine virtuelle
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

Ce tutoriel décrit la gestion des sauvegardes d'une machine virtuelle OpenIaaS depuis la Console Cloud Temple : assigner une politique de sauvegarde, la retirer, suivre l'exécution des sauvegardes et restaurer une machine. Le fonctionnement de la sauvegarde est décrit dans [Sauvegarde de machines virtuelles](../../concepts.md#sauvegarde-de-machines-virtuelles).

## Ajouter une politique de sauvegarde

1. Dans le menu **OpenIaaS**, ouvrez la page **Machines virtuelles**.
2. Sélectionnez la machine virtuelle, puis l'onglet **Politiques de sauvegardes**.

   <img src={backupPolicyOpenIaas_001} alt="Onglet Politiques de sauvegardes d'une machine virtuelle" />

3. Cliquez sur **Ajouter une politique**, choisissez la politique dans la liste, puis cliquez sur **Ajouter**.

   <img src={backupPolicyOpenIaas_002} alt="Fenêtre Ajouter une politique" />

## Retirer une politique de sauvegarde

:::warning[Au moins une politique par machine]
SecNumCloud impose qu'au moins une politique de sauvegarde soit assignée à chaque machine virtuelle.
:::

1. Ouvrez l'onglet **Politiques de sauvegardes** de la machine virtuelle.
2. Dans le menu d'actions de la politique, choisissez **Retirer**, puis confirmez.

   <img src={backupPolicyOpenIaas_003} alt="Action Retirer dans le menu d'une politique de sauvegarde" />

## Vérifier l'exécution des sauvegardes

1. Dans le menu **Sauvegarde**, ouvrez la page **Rapports**, puis sélectionnez une politique.

   <img src={backupPolicyOpenIaas_004} alt="Sélection d'une politique sur la page Rapports" />

2. Les sauvegardes de la politique s'affichent, triées par **Date de départ**.

   <img src={backupPolicyOpenIaas_005} alt="Liste des sauvegardes d'une politique" />

3. Pour afficher le détail d'une sauvegarde, utilisez l'action **Visualiser**.

   <img src={backupPolicyOpenIaas_006} alt="Détail d'une sauvegarde" />

## Restaurer une machine virtuelle

La restauration ne remplace pas la machine virtuelle d'origine : elle crée une nouvelle machine virtuelle, datée, sur le stockage sélectionné.

1. Sur la page **Machines virtuelles**, sélectionnez la machine virtuelle, puis l'onglet **Sauvegardes**.
2. Dans le menu d'actions de la sauvegarde à restaurer, choisissez **Restaurer**.

   <img src={backupRestorationOpenIaas_001} alt="Action Restaurer dans le menu d'une sauvegarde" />

3. Sélectionnez le stockage bloc de destination, puis cliquez sur **Restaurer**. Cochez **Générer une nouvelle adresse MAC** si la machine d'origine reste en service sur le même réseau : deux interfaces qui partagent une adresse MAC sur un même réseau entrent en conflit.

   <img src={backupRestorationOpenIaas_002} alt="Fenêtre de restauration avec le choix du stockage de destination" />
