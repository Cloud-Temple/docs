---
title: Migrer un nœud du VPC
---
import vpcNodeMigrationMenu from '@site/docs/network/vpc/images/vpc_node_migration_menu.png'
import vpcNodeMigrationNode from '@site/docs/network/vpc/images/vpc_node_migration_node.png'
import vpcNodeMigrationSummary from '@site/docs/network/vpc/images/vpc_node_migration_summary.png'
import vpcNodeMigrationOpeniaasAlert from '@site/docs/network/vpc/images/vpc_node_migration_openiaas_alert.png'
import vpcNodeMigrationOrder from '@site/docs/network/vpc/images/vpc_node_migration_order.png'

Avec le type **Dédié**, les instances du VPC (routeurs, passerelle), appelées nœuds dans la Console, sont déployées sur vos pools IaaS OpenSource. Ce tutoriel déplace un nœud vers un autre de vos pools : préparation, commande, suivi, puis contrôles après la migration.

:::info[VPC de type Dédié uniquement]
La migration ne s'applique qu'aux VPC de type **Dédié**. Les nœuds d'un VPC de type **Mutualisé** sont hébergés sur l'infrastructure mutualisée de Cloud Temple : ils ne se migrent pas, et la Console ne propose pas l'action **Migrer un nœud VPC**.
:::

## Quand migrer un nœud

Certaines opérations sur un pool échouent tant qu'il héberge un nœud du VPC. La Console les signale et propose de migrer le nœud :

* le redémarrage ou la mise à jour de l'hôte master du pool : l'opération est bloquée ;
* la mise en maintenance du dernier Block Storage disponible du pool : l'opération est bloquée ;
* la suppression d'un pool ou d'une zone de disponibilité : la vérification préalable exige qu'aucun nœud de VPC dédié ne se trouve dans la zone de disponibilité concernée. Déplacez chaque nœud concerné vers un pool d'une autre zone de disponibilité.

Si aucun autre de vos pools ne peut accueillir le nœud, la Console l'indique : l'opération n'est alors possible qu'après la suppression du VPC.

## Prérequis

* Un VPC de type **Dédié**.
* Un autre pool IaaS OpenSource, dans la zone de disponibilité de votre choix.
* Les droits `vpc_read`, `vpc_write` et `order_write` pour commander la migration, et `compute_iaas_opensource_read` pour lister vos pools.
* Aucune commande en cours sur le VPC, sur le nœud, sur son pool actuel ou sur le pool cible : la migration serait refusée.

## Préparer la migration

1. Repérez l'emplacement des nœuds : la colonne **Pools** de la liste des VPC affiche les pools qui hébergent les nœuds de chaque VPC dédié.
2. Choisissez un pool cible qui n'héberge pas déjà un autre nœud du même VPC : deux nœuds sur le même pool réduisent la redondance du VPC. La Console ne propose que des pools libres des autres nœuds du VPC ; s'il n'en reste aucun, elle propose les autres pools, avec un avertissement.
3. Un seul nœud d'un VPC se migre à la fois : pour en déplacer plusieurs, passez une commande par nœud, l'une après la fin de l'autre.
4. Planifiez la migration en dehors des périodes de forte activité de vos services.

## Effets de la migration

* Le nœud est recréé sur le pool cible, sous un nouvel identifiant.
* Les adresses du VPC ne changent pas : passerelle des réseaux privés, IP publique du VPC, IP publiques associées à vos machines. Vos machines ne demandent aucune reconfiguration.
* Tant que la commande est en cours, la Console refuse une autre migration d'un nœud du même VPC. Sur le pool de départ comme sur le pool cible, elle bloque aussi le redémarrage et la mise à jour de l'hôte master, ainsi que la mise en maintenance du dernier Block Storage disponible.

## Commander la migration

### Depuis la liste des VPC

1. Dans le menu de navigation, sélectionnez **Réseau** puis **VPC**. Dans l'onglet **VPCs**, ouvrez le menu d'actions du VPC, puis cliquez sur **Migrer un nœud VPC**. L'action n'est proposée que pour un VPC de type **Dédié**.  
<img src={vpcNodeMigrationMenu} alt="Action Migrer un nœud VPC dans le menu d'actions d'un VPC dédié" />

2. À l'étape **Nœud VPC**, choisissez le nœud à déplacer : la liste indique l'**Emplacement actuel** de chacun, avec sa zone de disponibilité et son pool. Si le VPC n'a qu'un nœud à déplacer, il est déjà sélectionné. Cliquez sur **Suivant**.  
<img src={vpcNodeMigrationNode} alt="Choix du nœud à migrer et de son emplacement actuel" />

3. À l'étape **Pool cible**, choisissez le pool de destination, puis cliquez sur **Suivant**.

4. Vérifiez le **Sommaire** (nœud, emplacement actuel, pool cible), puis cliquez sur **Migrer**.  
<img src={vpcNodeMigrationSummary} alt="Sommaire de la migration avant la commande" />

### Depuis IaaS OpenSource

Quand un nœud bloque une opération sur un pool, l'avertissement de la Console propose le bouton **Migrer un nœud VPC**. Il ouvre la même fenêtre, avec le nœud du pool déjà sélectionné.  
<img src={vpcNodeMigrationOpeniaasAlert} alt="Mise à jour d'un hôte bloquée par un nœud VPC, avec le bouton Migrer un nœud VPC" />

Sans les droits nécessaires, l'avertissement le signale à la place du bouton : un utilisateur qui les détient doit migrer le nœud avant l'opération.

## Suivre la migration

La migration est une commande, traitée automatiquement. Elle se suit dans le menu **Marketplace** > **Commandes**, sous le nom **Migrer un nœud VPC**, que le filtre **Type de commande** permet de retrouver : voir [Déployer des ressources](../../../console/orders.md).

Le détail de la commande indique son statut et ses dates. Sous **Détails de la commande**, il rappelle le VPC, l'**Emplacement actuel** et l'**Emplacement cible** du nœud. Une fois la migration terminée, la commande passe au statut **Livrée**.  
<img src={vpcNodeMigrationOrder} alt="Détail d'une commande de migration de nœud livrée" />

## Vérifier après la migration

1. Dans la liste des VPC, vérifiez que la colonne **Pools** affiche le pool cible.
2. Depuis une machine de chaque réseau privé, vérifiez qu'elle conserve son adresse IP et que ses flux habituels passent : vers les autres réseaux privés et, si la passerelle du VPC est activée, vers Internet.
3. Depuis Internet, vérifiez que les services exposés par une IP publique répondent.
4. Relancez l'opération que le nœud bloquait.
