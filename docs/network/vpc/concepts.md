---
title: Concepts
---

<a id="concepts-vpc"></a>
<a id="définition-et-positionnement"></a>

## Présentation

Le **VPC (Virtual Private Cloud)** est un service de réseau managé qui permet de créer des réseaux privés isolés, sécurisés et pilotables depuis la Console Cloud Temple. Il offre une expérience cloud-native : la configuration du réseau et de la sécurité est automatisée, sans équipement réseau à installer ni à gérer.

Les réseaux privés du VPC interconnectent les services **IaaS OpenSource**, **IaaS VMware** et **VM Instances**.

### VPC vs Backbone Privé

Deux modes de consommation réseau sont proposés :

* **Backbone Privé (offre historique)** :
  * idéal pour les experts recherchant une autonomie maximale et des configurations réseau spécifiques (L2 étendu) ;
  * nécessite l'installation et la gestion manuelle d'équipements de sécurité (pare-feu, routeurs) ;
  * gestion manuelle du plan d'adressage.

* **VPC** :
  * conçu pour une expérience cloud-native et automatisée ;
  * sécurité intégrée (passerelle, filtrage, NAT) sans gestion d'équipements tiers ;
  * service managé, en haute disponibilité ;
  * idéal pour les projets modernes, DevOps et l'hébergement d'applications web.

<a id="cas-dusage"></a>

### Publics et cas d'usage

* **Hébergement applicatif critique** nécessitant une isolation forte.
* **Segmentation multi-projets** (production, pré-production, développement).
* **Environnements de test** éphémères et isolés.
* **Socles réseau souverains** pour les données sensibles.

## Avantages

| Avantage                    | Description                                                                                 |
|-----------------------------|---------------------------------------------------------------------------------------------|
| Haute disponibilité         | Le plan de données est conçu pour une disponibilité de 99,99 %.                             |
| Multi-zones sans reconfiguration | Un même plan d'adressage s'étend sur plusieurs zones de disponibilité, sans reconfiguration IP. |
| Sécurité intégrée           | Passerelle, filtrage et NAT sont inclus, sans équipement réseau à gérer.                    |
| Pilotage unifié             | Gestion depuis la Console ou par API.                                                       |
| Souveraineté                | Service qualifié SecNumCloud.                                                               |

<a id="fonctionnalités-principales"></a>

## Fonctionnalités

| Fonctionnalité                | Description                                                                 |
|-------------------------------|-----------------------------------------------------------------------------|
| **Réseaux privés régionaux**  | Déploiement multi-AZ et propagation L2 transparente.                        |
| **Private Networks**          | Réseaux segmentés auxquels se connectent les machines IaaS OpenSource, IaaS VMware et VM Instances. |
| **Routage natif**             | Routage entre les réseaux privés d'un même VPC, sans configuration. Pare-feu activé, seuls les flux autorisés passent. |
| **IPAM & DHCP**               | Réservation des adresses IP privées par adresse MAC, attribuées aux machines par DHCP. |
| **Accès Internet**            | Sortie vers Internet une fois la passerelle activée : par l'IP flottante de la machine si elle en a une, sinon par l'adresse IP publique du VPC. |
| **IP flottantes**             | Adresse IP publique associée à une adresse IP privée, pour exposer une machine sur Internet (traduction d'adresse 1:1). |
| **DNS inverse (PTR)**         | Enregistrement PTR personnalisable pour chaque IP flottante, dans la Console et par l'API : voir [Configuration réseau de la VM](./tutorials/vm_configuration.md#3-enregistrement-ptr-dune-ip-publique-optionnel). |
| **Pare-feu**                  | Filtrage des flux entre les réseaux privés et avec Internet, par groupes d'adresses et services. Configurable dans la Console et par l'API : voir [Pare-feu](./firewall.md). |

### Modes de déploiement

Le type du VPC se choisit à sa création. Il désigne l'infrastructure qui héberge les instances du VPC (routeurs, passerelle) : dans les deux cas, un VPC appartient à un seul tenant.

* **Dédié** : les instances du VPC sont déployées sur votre infrastructure IaaS OpenSource. Ce type nécessite une souscription à l'offre IaaS OpenSource et au moins une zone de disponibilité OpenIaaS.
* **Mutualisé** : les instances du VPC sont hébergées sur l'infrastructure mutualisée de Cloud Temple. Ce type ne demande aucune infrastructure préalable, pour les besoins ponctuels ou les environnements cloud-native.

## Architecture

Le VPC repose sur une architecture redondante et hautement disponible, qui s'appuie sur le backbone inter-AZ à faible latence de Cloud Temple.

### Composants clés

* **Routeur VPC** : au cœur de chaque VPC, il route le trafic entre les différents Private Networks (trafic est-ouest) et porte le service DHCP et le pare-feu.
* **Private Networks (VLANs)** : segments de réseau de niveau 2 qui connectent vos machines virtuelles. Ils s'étendent nativement sur plusieurs zones de disponibilité sans reconfiguration IP.
* **Passerelle externe (External Gateway)** : point d'entrée et de sortie optionnel pour le trafic Internet (nord-sud). Elle assure la traduction d'adresses : sortie par l'IP flottante de la machine ou, à défaut, par l'adresse IP publique du VPC ; exposition des machines par IP flottante.

## Régions et zones de disponibilité

Le VPC est disponible dans la région FR1. Ses réseaux privés s'étendent sur plusieurs zones de disponibilité, avec un plan d'adressage unique.

## Caractéristiques techniques

| Paramètre                 | Valeur                          |
|---------------------------|---------------------------------|
| VPC par tenant            | 8                               |
| Réseaux privés par VPC    | 16                              |
| Adressage IP              | IPv4 privé (RFC 1918)           |
| Taille d'un réseau privé  | `/24` au minimum                |
| Trafic inter-AZ           | Inclus                          |
| Trafic entrant            | Inclus                          |

### Limites

* 8 VPC par tenant et 16 réseaux privés par VPC.
* Les réseaux privés sont en IPv4, dans les plages RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), de taille `/24` ou plus grande, sans chevauchement au sein d'un même VPC.
* Dans chaque réseau privé, les adresses attribuables aux machines commencent à l'adresse réseau + 10 (par exemple `192.168.1.10` pour `192.168.1.0/24`). Les adresses précédentes sont réservées : la passerelle utilise la première (`192.168.1.1`).

## Sécurité et conformité

Le VPC est certifié HDS et ISO 27001, et qualifié SecNumCloud.

<a id="isolation-et-sécurité"></a>

### Isolation et sécurité

Le VPC garantit une isolation stricte :

* chaque VPC est une entité réseau indépendante, logiquement isolée des autres tenants ;
* avec le type Dédié, les instances du VPC sont déployées sur vos propres ressources IaaS OpenSource ;
* toutes les opérations de configuration sont traçables via la Console.

## Disponibilité du service

| Élément                                                      | Objectif de disponibilité, mesuré sur un mois |
|--------------------------------------------------------------|-----------------------------------------------|
| Plan de données (routage inter-réseaux, NAT, DNAT)           | 99,99 %                                       |
| Plan de contrôle (API, Console)                              | 99,9 %                                        |

## Responsabilités

La répartition des responsabilités entre le client et Cloud Temple est détaillée dans la [matrice de responsabilités (RACI) VPC](../../contractual/network/raci_vpc.md).

## Réversibilité

La configuration du VPC (réseaux privés, adresses IP, IP publiques, pare-feu) se lit par l'API : vous pouvez l'exporter avant la fin du service.

## Prochaines évolutions

Suivez l'évolution du produit sur la [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3AVPC).

## Tarification

Les tarifs du VPC sont publiés sur la page produit du site Cloud Temple :
[VPC — tarifs](https://www.cloud-temple.com/produits/virtual-private-cloud-souverain/).
