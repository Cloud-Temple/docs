---
title: Pare-feu
---
import vpcFirewallMap from '@site/docs/network/vpc/images/vpc_firewall_map.png'

## Présentation

Le pare-feu du VPC contrôle les échanges entre vos réseaux privés, et entre vos machines et Internet. Vous décrivez les flux dont vos applications ont besoin : une fois le pare-feu activé, tout le reste est bloqué.

Il se configure pour chaque VPC, dans l'onglet **Pare-feu** de la Console ou par l'API, avec les droits `vpc_firewall_read` pour la consultation et `vpc_firewall_write` pour les modifications.

Pour une mise en place pas à pas, suivez le tutoriel [Filtrer les flux avec le pare-feu](./tutorials/firewall_configuration.md).

## Principe de fonctionnement

* **Tout est bloqué, sauf ce que vous autorisez.** Une autorisation, appelée politique, permet à des machines d'ouvrir des connexions vers d'autres machines, pour des services donnés. Les réponses passent automatiquement.
* **Les machines d'un même réseau privé communiquent toujours entre elles par leurs adresses privées.** Le pare-feu contrôle les échanges entre réseaux privés et avec Internet. Il filtre aussi une connexion vers l'IP publique d'une machine du même réseau privé : utilisez plutôt son adresse privée. Pour séparer deux machines, placez-les sur des réseaux privés distincts.
* **Les services de la passerelle restent disponibles**, quel que soit l'état du pare-feu : attribution des adresses (DHCP), résolution de noms (DNS) par la passerelle et ping de la passerelle. Une fois le pare-feu activé, une machine qui utilise un serveur DNS externe a besoin d'une politique vers **Internet** pour ce service : DNS (TCP et UDP, port 53).

## Services, groupes et politiques

| Objet         | Répond à la question | Exemple |
|---------------|----------------------|---------|
| **Service**   | Quel trafic ?        | `https` : TCP, port 443 |
| **Groupe**    | Quelles machines ?   | `web-frontend` : les serveurs web |
| **Politique** | Qui peut joindre qui, et pour quel trafic ? | `web-frontend` vers `app-backend`, pour `app-api` |

### Services

Un service désigne un protocole (TCP, UDP, ICMP…) et, pour TCP et UDP, un port, une plage de ports ou tous les ports.

Les services sont communs à tous les VPC du tenant : un service se crée une fois et se réutilise partout. Sa modification s'applique à toutes les politiques qui l'utilisent. Les services se gèrent dans l'onglet **Pare-feu** de la liste des VPC, ou directement depuis l'assistant de création d'une politique.

### Groupes

Un groupe rassemble des machines qui jouent le même rôle, par l'adresse IP statique réservée pour leur interface réseau. Un groupe peut réunir des machines de plusieurs réseaux privés, et une machine peut appartenir à plusieurs groupes. Seules les adresses IP statiques du VPC peuvent en faire partie : un groupe ne désigne jamais une adresse ou une plage extérieure au VPC.

Chaque VPC dispose aussi de deux groupes fournis par la plateforme :

| Groupe | Désigne |
|---|---|
| **Internet** | Tout ce qui est à l'extérieur du VPC. |
| **Tout le VPC** | Toutes les machines qui ont une adresse IP statique réservée dans le VPC, y compris celles ajoutées plus tard. |

Une machine sans adresse IP statique réservée n'appartient à aucun groupe, pas même **Tout le VPC** : une fois le pare-feu activé, elle ne communique plus qu'avec les machines de son réseau privé et avec les services de la passerelle.

### Politiques

Une politique autorise des groupes sources à ouvrir des connexions vers des groupes destinations, pour un ou plusieurs services. Le sens compte : une politique de `app-backend` vers `database` ne permet pas à la base de données d'ouvrir une connexion vers les serveurs d'application.

Quelques besoins courants :

| Besoin | Source | Destination |
|---|---|---|
| Donner accès à Internet à toutes les machines | **Tout le VPC** | **Internet** |
| Publier un site sur Internet | **Internet** | Le groupe des serveurs web |
| Ouvrir un flux entre deux tiers d'une application | Le groupe qui appelle | Le groupe appelé |
| Laisser communiquer tous les réseaux privés du VPC | **Tout le VPC** | **Tout le VPC** |

Certaines combinaisons ne sont pas possibles :

* **Internet** et **Tout le VPC** s'utilisent seuls de leur côté de la politique, et **Tout le VPC** ne s'associe qu'à **Internet** ou à lui-même.
* Une source et une destination ne peuvent pas avoir de machines sur un même réseau privé : ces machines communiquent déjà par leurs adresses privées, sans passer par le pare-feu.

Une politique se désactive sans être supprimée : elle n'autorise plus rien et se réactive telle quelle. Désactiver ou supprimer une politique bloque les nouvelles connexions ; une connexion déjà ouverte se poursuit tant qu'elle transporte du trafic.

## Flux avec Internet

Les flux avec Internet passent par la passerelle du VPC, qui doit être activée.

* **Entrant** : seules les machines qui ont une IP publique (IP flottante) sont joignables depuis Internet. La Console signale une politique depuis **Internet** vers des machines sans IP publique, et les groupes joignables depuis Internet portent la mention **Ouvert à internet**.
* **Sortant** : une fois le pare-feu activé, l'accès à Internet demande lui aussi une politique, vers **Internet**. Par exemple, **Tout le VPC** vers **Internet** pour `https` permet à toutes les machines de télécharger leurs mises à jour.

L'adresse IP vue par un service distant est décrite dans la [FAQ](./faq.md#comment-mes-machines-accèdent-elles-à-internet-).

## Activation

Préparez vos politiques avant d'activer le pare-feu : tant qu'il est désactivé, rien n'est bloqué, et la vue **Carte** de la Console montre les flux qu'elles autoriseront.

<img src={vpcFirewallMap} alt="Vue Carte du pare-feu : les groupes et les flux entre eux" />

Avant de confirmer l'activation, la Console fait le bilan : les machines qui seraient isolées dans leur réseau privé, les IP publiques qui deviendraient injoignables depuis Internet et les politiques sans effet.

:::warning[Préparer les politiques avant d'activer]
Activé sans politique, le pare-feu bloque tous les échanges entre réseaux privés et avec Internet, accès à Internet compris. Avant de l'activer, créez les politiques dont vos machines ont besoin, en particulier pour :

* les accès d'administration (SSH, RDP) ;
* la résolution de noms, si vos machines utilisent des serveurs DNS externes ;
* les mises à jour et la supervision ;
* les flux de vos applications.
:::

Le filtrage commence dès le début de l'activation, et peut se poursuivre jusqu'à la fin de la désactivation. Si l'une ou l'autre n'aboutit pas, relancez-la pour la terminer, ou lancez l'opération inverse pour y renoncer.

## Statuts

### Statut d'une politique

| Statut | Signification |
|---|---|
| **Activée** | La politique s'applique. |
| **En pause** | La politique est activée, mais le pare-feu du VPC est désactivé : elle s'appliquera à son activation. |
| **Désactivée** | La politique n'autorise rien. |
| **Sans effet** | Affiché à côté du statut : la politique n'autorise en pratique aucun flux, par exemple parce qu'un de ses groupes est vide. Le motif s'affiche au survol. |

### Statut d'une machine

Lorsque le pare-feu est activé, la colonne **Pare-feu** indique si chaque machine est **Autorisée** ou **Bloquée**, dans la liste des adresses IP d'un réseau privé et dans les cartes réseau des machines virtuelles. Une machine bloquée ne communique plus qu'avec les machines de son réseau privé et avec les services de la passerelle.

Le détail de l'état montre les flux possibles avec Internet et avec les autres réseaux privés. Pour une machine bloquée, il donne la cause et propose une action pour y remédier, comme l'ajout à un groupe. Une machine est bloquée lorsque :

* aucune politique n'utilise ses groupes ;
* les politiques qui utilisent ses groupes sont toutes désactivées ;
* elle n'est concernée que par des flux depuis Internet, sans avoir d'IP publique ;
* les politiques qui utilisent ses groupes n'ont pas d'effet, par exemple parce que le groupe en face est vide.

Ce statut décrit ce que prévoit la configuration, pas le trafic réellement observé.

## Configurer le pare-feu par l'API

Les opérations de la Console sont disponibles par l'API, décrite dans le [portail API](../../console/api.md#accès-au-portail-api) de la Console.

## Responsabilités

La définition des politiques relève du client. La répartition des responsabilités est détaillée dans la [matrice de responsabilités (RACI) VPC](../../contractual/network/raci_vpc.md).
