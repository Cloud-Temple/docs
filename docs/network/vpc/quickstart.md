---
title: Guide de démarrage du VPC
---
import newTabNetwork from '@site/docs/network/vpc/images/new_tab_network.png'
import vpcCreateButton from '@site/docs/network/vpc/images/vpc_create_button.png'
import vpcCreateModal from '@site/docs/network/vpc/images/vpc_create_modale.png'
import vpcOverview from '@site/docs/network/vpc/images/vpc.png'
import vpcDetailsView from '@site/docs/network/vpc/images/vpc_details_view.png'
import vpcNewPrivateNetwork from '@site/docs/network/vpc/images/vpc_new_private_network.png'
import vpcActivateGatewayButton from '@site/docs/network/vpc/images/vpc_activate_gateway_button.png'
import vpcActivateGatewayModal from '@site/docs/network/vpc/images/vpc_activate_gatewat_modale.png'
import vpcOrders from '@site/docs/network/vpc/images/vpc_orders.png'
import vpcStaticIps from '@site/docs/network/vpc/images/vpc_static_ips.png'
import vpcNewStaticIps from '@site/docs/network/vpc/images/vpc_new_static_ips.png'
import vpcNewStaticIpsModale from '@site/docs/network/vpc/images/vpc_new_static_ips_modale.png'
import vpcStaticIpsAssociate from '@site/docs/network/vpc/images/vpc_static_ips_associate_png.png'

# Guide de démarrage du VPC

Ce guide vous accompagne dans la création de votre premier Virtual Private Cloud (VPC) et le déploiement de vos premiers réseaux privés.

## Prérequis

Un VPC de type **Dédié** nécessite une souscription à l'offre **IaaS Open Source** et au moins une zone de disponibilité OpenIaaS. Le type **Mutualisé** ne demande aucune infrastructure préalable (voir les modes de déploiement dans les [concepts](./concepts.md)).

## Étape 1 : Accéder à la Console

1. Connectez-vous à la Console Cloud Temple.
2. Dans le menu de navigation, sélectionnez **Réseau** puis **VPC**.

<img src={newTabNetwork} />

## Étape 2 : Commander un VPC

1. Cliquez sur le bouton **Nouveau VPC**.
<img src={vpcCreateButton} />

2. Remplissez le formulaire guidé :
    * **Nom du VPC** : Choisissez un nom unique pour identifier votre environnement.
    * **Type** : **Mutualisé** ou **Dédié**, selon l'infrastructure qui hébergera le VPC. Le type Dédié n'est proposé qu'avec l'offre IaaS Open Source et au moins une zone de disponibilité OpenIaaS.
<img src={vpcCreateModal} />

3. Validez la création.

> **Note** : Le provisionnement du VPC est entièrement automatisé.

### Alternative : Via le menu Commandes

Vous pouvez également initier la commande de ressources VPC directement depuis le menu **Marketplace** > **Commandes**.

<img src={vpcOrders} />

<img src={vpcOverview} />

## Étape 3 : Créer des Réseaux Privés (Private Networks)

Une fois votre VPC actif :

1. Accédez au détail de votre VPC en cliquant sur son nom.
<img src={vpcDetailsView} />

2. Allez dans l'onglet **Réseaux Privés**.
3. Cliquez sur **Ajouter un réseau**.
4. Configurez votre réseau :
    * **Nom** : Nom du segment réseau (ex: `backend`, `frontend`).
    * **Plage IP** : plage d'adresses privées en notation CIDR (ex : `192.168.1.0/24`). Elle doit appartenir aux plages RFC 1918, être de taille `/24` ou plus grande et ne pas chevaucher les autres réseaux du VPC. Les adresses attribuables aux machines commencent à l'adresse réseau + 10 (`192.168.1.10` dans cet exemple).

Un VPC compte au plus 16 réseaux privés.

<img src={vpcNewPrivateNetwork} />

## Étape 4 : Activer la Passerelle et Commander des IPs Publiques

Pour permettre l'accès Internet et l'exposition de services :

1. Vérifiez si la passerelle est activée. Sinon, cliquez sur le bouton d'activation.
<img src={vpcActivateGatewayButton} />

<img src={vpcActivateGatewayModal} />

1. Une fois la passerelle active, allez dans l'onglet **IPs publiques**.
<img src={vpcStaticIps} />

> **Note** : La liste **IPs publiques** à la racine du menu VPC affiche toutes les IPs publiques (associées ou non). L'onglet **IPs publiques** dans le détail d'un VPC permet de gérer celles associées à ce VPC (nécessite la passerelle active).

1. Cliquez sur le bouton pour commander de nouvelles IPs, ou cliquez sur l'action "Associer" pour associer une des adresses IPs de la liste qui ne l'est pas encore.
<img src={vpcNewStaticIps} />

<img src={vpcStaticIpsAssociate} />
<img src={vpcNewStaticIpsModale} />

1. Sélectionnez le nombre d'IPs que vous souhaitez commander puis confirmez votre commande.

## Étape 5 : Connecter vos ressources

Vos réseaux privés sont désormais disponibles dans toutes les zones de disponibilité (AZ) de la région. Vous pouvez y connecter vos machines virtuelles IaaS Open Source, IaaS VMware ou VM Instances directement depuis leurs interfaces de configuration respectives.

Pour apprendre à configurer un réseau VPC sur une machine virtuelle, consultez notre tutoriel : [Configurer une IP Statique et une VM](./tutorials/vm_configuration.md).
