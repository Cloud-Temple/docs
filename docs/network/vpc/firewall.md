---
title: Pare-feu
---
import vpcFirewallMap from '@site/docs/network/vpc/images/vpc_firewall_map.png'

## Présentation

Le pare-feu du VPC filtre les flux qui traversent le routeur du VPC : entre ses réseaux privés, et entre le VPC et Internet. Une fois activé, il refuse tout flux qu'aucune politique n'autorise. Il se configure par VPC, dans la Console Cloud Temple ou par l'API.

## Principe de fonctionnement

* **Tout est refusé, sauf ce qu'une politique autorise.** Une politique autorise l'ouverture de connexions de ses sources vers ses destinations, pour ses services. Les réponses à une connexion autorisée passent sans règle supplémentaire.
* **Le pare-feu filtre le trafic routé.** Le trafic entre deux machines d'un même réseau privé ne passe pas par le routeur : il n'est jamais filtré. Pour séparer deux machines, placez-les sur des réseaux privés distincts.
* **Les services du routeur restent joignables.** DHCP, DNS, NTP et le ping de la passerelle répondent aux machines quel que soit l'état du pare-feu.

## Objets du pare-feu

| Objet         | Portée | Rôle |
|---------------|--------|------|
| **Service**   | Tenant | Un protocole et, pour TCP et UDP, des ports. Un service se réutilise dans tous les VPC du tenant. |
| **Groupe**    | VPC    | Un ensemble d'adresses IP statiques du VPC, qui peuvent appartenir à plusieurs réseaux privés. |
| **Politique** | VPC    | Une autorisation : des groupes sources vers des groupes destinations, pour un ou plusieurs services. |

### Services

* Le protocole est un mot-clé IANA en minuscules (`tcp`, `udp`, `icmp`, `gre`, `esp`…) ou `tcp_udp`, qui couvre TCP et UDP. Le mot-clé ne correspond pas toujours au nom courant : OSPF s'écrit `ospfigp`. La Console propose la liste des protocoles acceptés.
* Les ports ne s'indiquent que pour `tcp`, `udp` et `tcp_udp` : un port (`443`), une plage (`8000-8100`) ou une liste des deux (`443,8000-8100`), de 16 éléments au plus, sans chevauchement. Sans port, le service couvre tous les ports du protocole.
* Un service se modifie à tout moment : la modification s'applique à tous les VPC dont les politiques l'utilisent. Un service utilisé par une politique ne peut pas être supprimé.

Les services se gèrent dans l'onglet **Pare-feu** de la liste des VPC, puisqu'ils sont communs à tous les VPC du tenant. L'assistant de création d'une politique permet aussi d'en créer un.

### Groupes

* Un membre de groupe est une adresse IP statique d'un réseau privé du VPC : une machine en fait partie par l'adresse IP réservée pour son interface réseau.
* Un groupe utilisé par une politique ne peut pas être supprimé. Retirer un membre est toujours possible : cela ne peut que réduire les flux autorisés.

Chaque VPC dispose de deux groupes fournis par la plateforme, qui ne se modifient pas et ne se suppriment pas :

| Groupe | Désigne |
|---|---|
| **Internet** | Tout ce qui est à l'extérieur du VPC. |
| **Tout le VPC** | Toutes les adresses IP statiques du VPC, y compris celles créées après la politique. |

### Politiques

Une politique autorise chacun de ses services, de chacune de ses sources vers chacune de ses destinations. Elle peut être désactivée sans être supprimée : elle n'autorise alors plus rien et conserve sa configuration.

Règles de composition :

* **Internet** et **Tout le VPC** sont seuls de leur côté de la politique.
* **Tout le VPC** s'associe uniquement à **Internet** ou à lui-même :
  * **Tout le VPC** vers **Internet** : sortie vers Internet de toutes les machines du VPC ;
  * **Internet** vers **Tout le VPC** : entrée vers toutes les machines du VPC qui ont une IP publique ;
  * **Tout le VPC** vers **Tout le VPC** : flux entre tous les réseaux privés du VPC.
* Un même groupe ne peut pas être à la fois source et destination, sauf **Tout le VPC**.
* Une source et une destination ne peuvent pas avoir de membres sur un même réseau privé : ce trafic ne passe pas par le routeur, la règle ne s'appliquerait jamais. Ce contrôle s'applique aussi à l'ajout d'un membre dans un groupe déjà utilisé par une politique.

## Flux avec Internet

* **Entrant** : une politique dont la source est **Internet** n'atteint que les membres de destination qui ont une IP publique (IP flottante). Les autres ne sont pas joignables depuis Internet : la Console le signale à la création de la politique, et les groupes concernés portent la mention **Ouvert à internet**.
* **Sortant** : une fois le pare-feu activé, la sortie vers Internet demande aussi une politique, dont la destination est **Internet**. Par exemple, **Tout le VPC** vers **Internet** pour `https` permet à toutes les machines de télécharger leurs mises à jour.

L'adresse IP vue par un service distant est décrite dans la [FAQ](./faq.md#comment-mes-machines-accèdent-elles-à-internet-).

## Activation

Le pare-feu s'active et se désactive par VPC. Les politiques peuvent être préparées avant l'activation : tant que le pare-feu est désactivé, elles ne filtrent rien, et la vue **Carte** de la Console montre les flux qui seront autorisés une fois le pare-feu activé.

<img src={vpcFirewallMap} />

Avant de confirmer l'activation, la Console indique les machines qui seraient isolées dans leur réseau privé, les IP publiques qui deviendraient injoignables depuis Internet et les politiques sans effet.

:::warning[Préparer les politiques avant d'activer]
Activé sans politique, le pare-feu refuse tous les flux routés, y compris la sortie vers Internet. Créez d'abord les politiques nécessaires à vos applications.
:::

L'activation et la désactivation s'appliquent à toutes les instances du VPC :

* pendant l'activation, le VPC filtre déjà comme s'il était activé ;
* pendant la désactivation, le filtrage peut encore s'appliquer ;
* si l'opération n'aboutit pas sur toutes les instances, le VPC reste dans cet état intermédiaire : relancez l'opération pour la terminer, ou l'opération inverse pour y renoncer.

## Statuts

### Statut d'une politique

| Statut | Signification |
|---|---|
| **Activée** | La politique s'applique. |
| **En pause** | La politique est activée, mais le pare-feu du VPC est désactivé : elle s'appliquera à son activation. |
| **Désactivée** | La politique n'autorise rien. |
| **Sans effet** | Affiché à côté du statut : la politique ne produit aucune règle, par exemple parce qu'un de ses groupes est vide. Le motif s'affiche au survol. |

### Statut d'une machine

Lorsque le pare-feu est activé, une colonne **Pare-feu** indique si chaque adresse IP statique est **Autorisée** ou **Bloquée** : dans les cartes réseau des machines virtuelles et dans la liste des adresses IP d'un réseau privé. Une machine bloquée est isolée dans son réseau privé. Le détail de l'état donne la cause d'un blocage, les flux possibles avec Internet et avec les autres réseaux privés, et propose une action pour y remédier, comme l'ajout à un groupe.

L'API fournit ce statut pour chaque adresse IP statique, avec la première cause d'un refus :

| Cause | Signification |
|---|---|
| `not_a_group_member` | L'adresse n'appartient à aucun groupe. Toute adresse étant membre de **Tout le VPC**, cette cause signale une anomalie : contactez le support. |
| `groups_have_no_policy` | Aucune politique n'utilise les groupes de cette adresse. |
| `policies_disabled` | Toutes les politiques qui utilisent ses groupes sont désactivées. |
| `floating_ip_missing` | L'adresse est la destination d'une politique dont la source est **Internet**, mais elle n'a pas d'IP publique. |
| `policies_have_no_effect` | Les politiques qui utilisent ses groupes ne produisent aucune règle, par exemple parce que le groupe en face est vide. |

Ce statut décrit ce que prévoit la configuration, pas le trafic réellement observé.

## Bon à savoir

* **Les connexions établies survivent à la révocation.** Supprimer ou désactiver une politique refuse les nouvelles connexions, mais une connexion déjà ouverte continue tant qu'elle transporte du trafic.
* **Modifications concurrentes par l'API.** La modification d'une politique n'est pas protégée contre les écritures concurrentes : la dernière l'emporte. Relisez la politique juste avant de la modifier.

## Configurer le pare-feu par l'API

Les opérations du pare-feu sont décrites dans le [portail API](../../console/api.md#accès-au-portail-api) de la Console. Elles demandent les droits `vpc_firewall_read` pour la lecture et `vpc_firewall_write` pour les modifications, activation comprise. Les chemins ci-dessous font partie du module `vpc` : `https://shiva.cloud-temple.com/api/vpc/v1/firewall/services`, par exemple.

| Ressource | Chemin |
|---|---|
| Services du tenant | `/v1/firewall/services` |
| Protocoles acceptés | `/v1/firewall/protocols` |
| Groupes et membres | `/v1/vpc/{vpcId}/firewall/groups` |
| Politiques | `/v1/vpc/{vpcId}/firewall/policies` |
| Activation | `/v1/vpc/{vpcId}/firewall/secure_mode` |
| Statut des adresses IP | `/v1/vpc/{vpcId}/firewall/static_ips` |

Dans l'API, les groupes fournis par la plateforme s'appellent `INTERNET` et `VPC`. Les modifications sont asynchrones : elles renvoient une [activité](../../console/api.md#les-activités), dont l'état final indique le résultat ou la cause d'un refus.

## Responsabilités

La définition des politiques relève du client. La répartition des responsabilités est détaillée dans la [matrice de responsabilités (RACI) VPC](../../contractual/network/raci_vpc.md).
