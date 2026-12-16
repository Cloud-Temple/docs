---
title: Importer un disque depuis le stockage objet
---

import importChoixType from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_02_choix_type.jpg'
import importChoixFichier from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_05_choix_fichier.jpg'
import importConfiguration from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_06_configuration.jpg'
import importSommaire from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_07_sommaire.jpg'

Ce tutoriel explique comment importer une image **VHD ou VMDK** depuis le service **Stockage Objet Cloud Temple** et l'attacher comme **nouveau disque de données** à une VM Instance existante, depuis la Console Cloud Temple.

L'import conserve le contenu de l'image. Il ne remplace pas le disque système et ne crée pas une nouvelle machine virtuelle.

## Prérequis

- Une VM Instance existante dans le tenant sélectionné, disponible pour une opération sur ses disques. L’import depuis cet assistant n’est pas proposé pour la famille **Enterprise**.
- La permission de gestion des VM Instances (`public_cloud_vm_instances_management`).
- Le service Stockage Objet activé et la permission de lecture `object-storage_read`.
- Une image compatible déjà déposée dans un bucket du tenant. Pour la transférer, consultez le [guide de démarrage du stockage objet](/storage/oss/quickstart.md).
- Un type de stockage disponible pour la VM et un quota suffisant pour la **capacité virtuelle** de l'image, qui peut être supérieure à la taille du fichier stocké dans le bucket.

Pour un bucket privé ou personnalisé, l'accès de VM Instances doit être autorisé. L'assistant permet d'accorder cet accès avec la permission `object-storage_write`, comme décrit à l’[étape 3](#étape-3--autoriser-laccès-et-choisir-le-fichier).

## Préparer l'image disque

### Formats proposés dans la Console

| Format | Préparation |
| --- | --- |
| **VHD dynamique** (`.vhd`) | Utilisez un VHD dynamique autonome. Les VHD fixes ou différentiels doivent être convertis au préalable. |
| **VMDK** (`.vmdk`) | Utilisez le disque d'un export OVF/OVA compatible (`streamOptimized`) ou un VMDK autonome de type `monolithicSparse`. Un descripteur seul, un disque dépendant d'un parent ou un disque réparti sur plusieurs fichiers ne suffit pas. |
| **OVA** | Extrayez d'abord le fichier VMDK de l'archive, puis déposez ce fichier dans le bucket. L'archive OVA elle-même ne peut pas être sélectionnée pour l'import. |
| **Autres formats** | Convertissez l'image en VHD dynamique avant de la déposer. L'assistant décrit ici permet de sélectionner les extensions `.vhd` et `.vmdk`. Renommer l'extension d'un fichier ne convertit pas son contenu. |

Pour extraire une archive OVA, exécutez la commande suivante dans un dossier de travail contenant votre export, nommé ici `export.ova` :

```bash
tar -xf export.ova
```

Si une conversion est nécessaire, travaillez sur un export terminé, qui n'est plus modifié par la VM source. Exemple avec QEMU, où `source.img` désigne l'image à convertir :

```bash
qemu-img convert -p -O vpc -o subformat=dynamic,force_size=on source.img disk.vhd
```

L'option `force_size=on` conserve la taille virtuelle de la source. Pour les options de conversion, consultez la [documentation de qemu-img](https://www.qemu.org/docs/master/tools/qemu-img.html).

La compatibilité est contrôlée lors de l'import : l'extension du fichier ne garantit pas que sa structure est acceptée. Si un VHD ou un VMDK est refusé, suivez le message d'erreur pour préparer une image compatible.

### Taille du disque et objet source

La taille du nouveau disque est déterminée par la **taille virtuelle de l'image, arrondie au Gio supérieur**. Elle n'est pas saisie dans l'assistant. Par exemple, un fichier compressé de 8 Gio peut représenter un disque virtuel de 100 Gio : c'est cette capacité virtuelle qui doit tenir dans le quota de stockage.

:::caution[Conserver la source pendant l'import]
Ne modifiez, ne remplacez et ne supprimez pas l'objet source pendant l'import. Conservez également les accès nécessaires au bucket jusqu'à la fin de l'opération.
:::

## Étape 1 — Ouvrir l'assistant d'ajout de disque

1. Dans la Console, ouvrez **Cloud Public > VM Instances**.
2. Sélectionnez la VM de destination pour ouvrir son panneau de détail.
3. Ouvrez l'onglet **Disques**.
4. Cliquez sur **+ Ajouter un disque**.

{/* CAPTURE 01 — Onglet Disques et bouton Ajouter un disque. */}

À l'étape **Type**, choisissez **Importer depuis le stockage objet**, puis cliquez sur **Suivant**.

<img src={importChoixType} alt="Étape Type : importer une image depuis le stockage objet." style={{maxWidth: 1200, width: '100%'}} />

Si seul le formulaire de création d’un disque vide apparaît, vérifiez la famille de la VM, l’activation du service Stockage Objet et votre permission `object-storage_read`. L’import n’est pas proposé pour une VM de famille **Enterprise**.

## Étape 2 — Sélectionner le bucket

À l'étape **Bucket**, sélectionnez le bucket contenant votre image. La liste permet de rechercher un bucket par son nom. Cliquez sur **Suivant**.

{/* CAPTURE 03 — Étape Bucket, liste ouverte et bucket de démonstration sélectionné. */}

Un bucket grisé ne peut pas être utilisé pour cet import. Survolez-le pour lire la raison : le nom doit notamment respecter le format accepté par l'assistant.

## Étape 3 — Autoriser l'accès et choisir le fichier

### Autoriser VM Instances à accéder au bucket

Si le bucket privé ou personnalisé n'autorise pas encore VM Instances, l'étape **Fichier image** affiche une demande d'autorisation à la place des fichiers.

Si les accès de la **Console** et de **VM Instances** sont tous deux absents, cliquez sur **Accepter les deux** pour les autoriser en une seule étape. Si un seul accès manque, le bouton est **Accepter**. Attendez ensuite que l’accès soit effectif ; le message « Demande d’autorisation envoyée. L’accès sera effectif dans quelques instants. » peut apparaître temporairement.

{/* CAPTURE 04 — Demande des accès Console et VM Instances, bouton Accepter les deux. */}

L'autorisation est accordée au niveau du bucket. Elle peut être révoquée depuis son onglet **Paramètre bucket** ; attendez la fin des imports qui utilisent ce bucket avant de la retirer. Pour les règles de cette autorisation, voir [Autoriser l'accès de la Console et de VM Instances à un bucket](../../../storage/oss/tutorials/cloud-temple-access.md).

Si vous ne disposez pas de `object-storage_write`, demandez à un utilisateur habilité d'accorder cet accès. Les boutons d’acceptation ne sont alors pas proposés. Si l'accès est déjà autorisé, cette demande n'apparaît pas.

### Choisir l'image

Parcourez l'arborescence du bucket, ouvrez le dossier contenant l'image et sélectionnez le fichier `.vhd` ou `.vmdk` à importer. Le nom du fichier sélectionné apparaît au-dessus de l'arborescence. Cliquez sur **Suivant**.

<img src={importChoixFichier} alt="Étape Fichier image : sélection d’une image VHD dans le bucket de démonstration." style={{maxWidth: 1200, width: '100%'}} />

Les fichiers non admissibles sont désactivés ; leur indication explique le blocage. Vérifiez le format, le chemin du fichier et le quota disponible. Si la liste ne peut pas être chargée, consultez la section [Résoudre un problème](#résoudre-un-problème).

## Étape 4 — Configurer le disque

À l'étape **Configuration du disque**, renseignez les paramètres suivants :

| Champ | Action |
| --- | --- |
| **Nom** | Vérifiez le nom proposé à partir du fichier ou saisissez un nom explicite, par exemple `donnees-archive`. Le nom est limité à 128 caractères ; le préfixe `ctpub-` est réservé. |
| **Type de stockage** | Sélectionnez un type disponible pour la VM, sa famille d'instance et sa zone de disponibilité. |

<img src={importConfiguration} alt="Configuration du disque : nom, type de stockage et information sur la capacité." style={{maxWidth: 1200, width: '100%'}} />

Il n'y a pas de champ de capacité pour un import : la taille est calculée à partir de l'image. Cliquez sur **Suivant**.

:::info[Estimation du stockage]
L’assistant n’affiche pas d’estimation du coût de stockage pour un import. Un encadré dans la configuration et le sommaire précise que la capacité est définie dans le fichier et ne peut pas être déterminée par l’assistant avant l’import. Les conditions tarifaires sont disponibles dans le [catalogue des tarifs publics](https://www.cloud-temple.com/nos-tarifs-publics/).
:::

## Étape 5 — Vérifier et lancer l'import

L'étape **Sommaire** récapitule :

- la source : bucket, chemin du fichier et taille du fichier ;
- la destination : machine virtuelle, nom du disque et type de stockage.

Vérifiez en particulier la VM de destination et le chemin complet du fichier. La taille affichée dans la partie **Source** est celle du fichier, pas nécessairement la capacité du disque qui sera créé.

<img src={importSommaire} alt="Source dans le sommaire : bucket, fichier image et taille du fichier." style={{maxWidth: 1200, width: '100%'}} />

Cliquez sur **Importer**. L'assistant se ferme et l'opération est lancée de manière asynchrone. La fermeture de l'assistant ne signifie pas que le disque est prêt : attendez la fin de l'activité d'import.

## Étape 6 — Suivre la progression

Dans l'onglet **Disques**, le bandeau **Import du disque en cours...** affiche la progression. Une barre sans pourcentage peut apparaître tant que celui-ci n'est pas disponible. Vous pouvez également consulter l'activité correspondante dans la Console.

{/* CAPTURE 08 — Onglet Disques pendant l'import, bandeau et pourcentage visibles. */}

Le traitement peut inclure une analyse et une conversion de l'image avant son attachement. Le pourcentage peut donc évoluer de manière irrégulière. Le transfert continue si vous quittez le panneau de la VM.

Attendez la fin de l'import avant de lancer une autre opération sur les disques de cette VM. La suppression de la VM ou la restauration d'un snapshot peut être refusée tant que l'import est actif.

## Étape 7 — Vérifier le disque importé

Lorsque l'import réussit, le nouveau disque apparaît dans le tableau **Disques**. Vérifiez son nom, sa capacité et son type de stockage, puis contrôlez son contenu depuis le système d'exploitation de la VM.

{/* CAPTURE 09 — Tableau Disques après succès, nouveau disque et capacité visibles. */}

Si la VM était allumée mais que le branchement à chaud n'a pas pu être effectué, le message de fin d'opération peut préciser que le disque sera visible au prochain redémarrage. Vérifiez ce message avant de planifier un redémarrage.

:::warning[Ne pas formater un disque importé]
Le disque importé contient déjà les données de l'image source. N'appliquez pas les étapes de partitionnement ou de formatage du tutoriel d'ajout d'un disque vide. Identifiez les partitions et les systèmes de fichiers existants avant de les monter ou de les mettre en ligne.
:::

Sous Linux, identifiez le nouveau disque et ses systèmes de fichiers avec les outils de gestion des disques de votre distribution. Sous Windows, consultez **Gestion des disques** et vérifiez les volumes existants ; n'acceptez pas une initialisation ou un formatage sans avoir vérifié le contenu attendu.

## Résoudre un problème

### Le contenu du bucket ne s'affiche pas

L'autorisation d'accès de la **Console** permet de parcourir les fichiers ; celle de **VM Instances** permet d'effectuer l'import. Ce sont deux autorisations distinctes, que l’assistant propose d’accorder en une seule étape lorsqu’elles manquent toutes les deux.

Si un message demande d'autoriser la Console à accéder au bucket, cliquez sur **Accepter** avec un compte disposant de `object-storage_write`, puis réessayez le chargement. Vérifiez aussi que le fichier a bien été transféré dans le bucket sélectionné.

{/* CAPTURE 10 — Message d'accès Console dans le sélecteur de fichiers, avec Accepter. */}

### L’autorisation est demandée sans bouton d’acceptation

Votre compte ne dispose pas de `object-storage_write`. Demandez à un utilisateur disposant de cette permission d'accorder l'accès indiqué dans le message, puis rouvrez l'assistant.

{/* CAPTURE 11 — Demande d'accès VM Instances sans bouton, permission requise visible. */}

### Le fichier ne peut pas être sélectionné ou l'import est refusé

| Situation | Vérification ou action |
| --- | --- |
| Fichier désactivé dans l'arborescence | Survolez le fichier pour lire la raison. L'assistant n'accepte que les extensions `.vhd` et `.vmdk` et refuse notamment un chemin contenant le caractère `<`. |
| Image non compatible | Utilisez un export autonome compatible, extrayez le VMDK d'une OVA ou convertissez l'image en VHD dynamique selon le message reçu. |
| Quota insuffisant ou capacité hors limite | Vérifiez la taille virtuelle de l'image et les limites indiquées par le service. Un petit fichier compressé peut correspondre à un disque de grande capacité. |
| Aucun type de stockage disponible | Vérifiez les types proposés pour la VM et le quota du tenant. Réessayez lorsque du stockage est disponible ou contactez le support. |
| Une autre opération est en cours | Attendez sa fin avant de relancer l'import. |

{/* CAPTURE 12 — Fichier désactivé et indication expliquant le refus de sélection. */}

### L'activité d'import échoue ou son résultat est incertain

Consultez le message de l'activité et conservez son identifiant pour une éventuelle demande au support.

- **Source modifiée, manquante ou non valide** : corrigez l'objet source et vérifiez ses accès avant de lancer un nouvel import.
- **Erreur temporaire de lecture ou de transfert** : attendez la fin de l'activité et suivez le message avant de réessayer.
- **Résultat inconnu ou erreur d'attachement/finalisation** : vérifiez la liste des disques et contactez le support avant de relancer. Un disque peut avoir été créé même si l'opération n'a pas pu être confirmée.

{/* CAPTURE 13 — Détail d'une activité d'import échouée, message et identifiant visibles. */}

## Aller plus loin

- [Ajouter un disque vide à une VM](/public_cloud/vm_instances/tutorials/manage_disks.md).
- [Consulter la FAQ VM Instances](/public_cloud/vm_instances/faq.md).
- [Gérer le stockage objet](/storage/oss/quickstart.md).
