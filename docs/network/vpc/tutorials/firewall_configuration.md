---
title: Filtrer les flux avec le pare-feu
---
import vpcFirewallNewService from '@site/docs/network/vpc/images/vpc_firewall_new_service.png'
import vpcFirewallNewGroup from '@site/docs/network/vpc/images/vpc_firewall_new_group.png'
import vpcFirewallNewPolicySources from '@site/docs/network/vpc/images/vpc_firewall_new_policy_sources.png'
import vpcFirewallNewPolicySummary from '@site/docs/network/vpc/images/vpc_firewall_new_policy_summary.png'
import vpcFirewallPolicies from '@site/docs/network/vpc/images/vpc_firewall_policies.png'
import vpcFirewallMap from '@site/docs/network/vpc/images/vpc_firewall_map.png'
import vpcFirewallActivateModal from '@site/docs/network/vpc/images/vpc_firewall_activate_modal.png'
import vpcFirewallIpStatus from '@site/docs/network/vpc/images/vpc_firewall_ip_status.png'
import vpcFirewallPolicyActions from '@site/docs/network/vpc/images/vpc_firewall_policy_actions.png'

Ce tutoriel met en place le pare-feu d'un VPC qui héberge une application en trois tiers : des serveurs web exposés sur Internet, des serveurs d'application et une base de données. À la fin, chaque tier ne reçoit que les flux dont il a besoin.

Le fonctionnement du pare-feu est décrit dans [Pare-feu](../firewall.md).

## Prérequis

* Un VPC. Sa passerelle n'est pas nécessaire pour activer le pare-feu : elle ne sert qu'aux flux avec Internet. Ce tutoriel l'utilise pour exposer les serveurs web, chacun avec une IP publique : voir [Configuration réseau de la VM](./vm_configuration.md).
* Une adresse IP statique réservée pour l'interface réseau de chaque machine.
* Chaque tier sur son propre réseau privé : les machines d'un même réseau privé communiquent toujours entre elles par leurs adresses privées.
* Les droits `vpc_firewall_read` et `vpc_firewall_write`.

## Flux à autoriser

| Source           | Destination      | Services                            | Usage                              |
|------------------|------------------|-------------------------------------|------------------------------------|
| **Internet**     | `web-frontend`   | `https` (tcp/443), `http` (tcp/80)  | Accès des utilisateurs au site     |
| `web-frontend`   | `app-backend`    | `app-api` (tcp/8080)                | Appels de l'API applicative        |
| `app-backend`    | `database`       | `postgresql` (tcp/5432)             | Accès à la base de données         |
| **Tout le VPC**  | **Internet**     | `https` (tcp/443)                   | Mises à jour des machines          |

Une fois le pare-feu activé, tout autre flux entre réseaux privés ou avec Internet est bloqué : les serveurs web, par exemple, n'atteignent pas la base de données.

Les étapes suivantes détaillent le flux `app-backend` vers `database` ; les autres flux se créent de la même façon.

## Étape 1 : Créer le service

Un service décrit un protocole et ses ports. Il est commun à tous les VPC du tenant : vérifiez d'abord qu'il n'existe pas déjà.

1. Dans le menu de navigation, sélectionnez **Réseau** puis **VPC**, et ouvrez l'onglet **Pare-feu**.
2. Cliquez sur **Nouveau service**.
3. Renseignez le nom (`postgresql`), le protocole (`tcp`) et le port (`5432`). Plusieurs ports se séparent par des virgules et une plage s'écrit `8000-8100` ; **Tous les ports** couvre tous les ports du protocole.
4. Cliquez sur **Créer**.

<img src={vpcFirewallNewService} alt="Création d'un service dans la Console" />

:::tip
La création d'un service est disponible directement depuis l'assistant de création d'une politique, à l'étape **Services**.
:::

## Étape 2 : Créer le groupe

Un groupe rassemble les adresses IP statiques des machines qui jouent le même rôle.

1. Dans la vue de détail du VPC, ouvrez l'onglet **Pare-feu**, puis la vue **Groupes**.
2. Cliquez sur **Nouveau groupe**.
3. Renseignez le nom (`database`) et sélectionnez les adresses IP statiques des serveurs de base de données. Chaque adresse est présentée avec son réseau privé.
4. Validez la création.

<img src={vpcFirewallNewGroup} alt="Création d'un groupe dans la Console" />

Créez de la même façon les groupes `web-frontend` et `app-backend`. Les groupes **Internet** et **Tout le VPC** sont fournis par la plateforme.

## Étape 3 : Créer la politique

1. Dans la vue **Politiques**, cliquez sur **Nouvelle politique**.
2. Étape **Sources** : choisissez le groupe `app-backend`. **Ajouter un groupe** ajoute une autre source ; **Nouveau groupe** crée un groupe sans quitter l'assistant.
   <img src={vpcFirewallNewPolicySources} alt="Assistant de création d'une politique, étape Sources" />
3. Étape **Destinations** : choisissez le groupe `database`.
4. Étape **Services** : choisissez le service `postgresql`.
5. Étape **Récapitulatif** : vérifiez le sens du flux. L'option **Activer la politique dès sa création** est cochée par défaut ; décochez-la pour préparer la politique sans l'appliquer.
   <img src={vpcFirewallNewPolicySummary} alt="Assistant de création d'une politique, étape Récapitulatif" />
6. Cliquez sur **Créer la politique**.

La politique autorise `app-backend` à ouvrir des connexions vers `database`, pas l'inverse. Les réponses de la base de données passent sans autre politique.

Une politique dont la source et la destination ont des machines sur un même réseau privé n'est pas acceptée : ces machines communiquent déjà par leurs adresses privées, sans passer par le pare-feu.

Créez ensuite les politiques des autres flux du tableau. La vue **Politiques** les liste avec leurs services et leur statut : tant que le pare-feu est désactivé, une politique activée est **En pause**.

<img src={vpcFirewallPolicies} alt="Liste des politiques du pare-feu" />

## Étape 4 : Vérifier avec la carte

Avant l'activation, la vue **Carte** montre les flux qui seront autorisés : chaque groupe y figure avec ses réseaux privés, et chaque flèche représente une politique.

<img src={vpcFirewallMap} alt="Vue Carte du pare-feu : les groupes et les flux entre eux" />

Le cadre **Dans aucun groupe** rassemble les machines qui n'appartiennent à aucun groupe : seules les politiques de **Tout le VPC** les concernent.

## Étape 5 : Activer le pare-feu

1. Dans l'onglet **Pare-feu** du VPC, cliquez sur **Activer le pare-feu**.
2. La fenêtre de confirmation décrit l'effet de l'activation :
   * les machines isolées dans leur réseau privé, auxquelles aucune politique n'ouvre de flux ;
   * les IP publiques injoignables depuis Internet, faute de politique qui autorise l'entrée vers elles ;
   * les politiques sans effet.
   <img src={vpcFirewallActivateModal} alt="Fenêtre de confirmation de l'activation du pare-feu" />
3. Si ce bilan correspond à votre intention, confirmez avec **Activer le pare-feu**. Sinon, annulez et complétez les politiques.

Une fois l'activation terminée, le pare-feu du VPC est **Activé** et les politiques **En pause** passent à l'état **Activée**.

## Étape 6 : Vérifier l'état d'une machine

Dans l'onglet **Réseaux privés** du VPC, dépliez un réseau : la colonne **Pare-feu** indique si chaque adresse IP statique est **Autorisée** ou **Bloquée**. Cliquez sur l'état pour en afficher le détail : la cause d'un blocage, les flux possibles avec Internet et avec les autres réseaux privés, les groupes de l'adresse, et les actions pour y remédier, comme **Ajouter à un groupe** ou **Écrire une politique**.

<img src={vpcFirewallIpStatus} alt="État d'une adresse IP statique vis-à-vis du pare-feu" />

## Étape 7 : Modifier ou désactiver une politique

Le menu **⋮** d'une politique propose **Modifier**, **Désactiver** et **Supprimer**. Une politique désactivée n'autorise plus rien mais conserve sa configuration : le même menu propose alors **Activer**.

<img src={vpcFirewallPolicyActions} alt="Menu des actions d'une politique" />

:::info
Désactiver ou supprimer une politique bloque les nouvelles connexions. Une connexion déjà ouverte continue tant qu'elle transporte du trafic.
:::
