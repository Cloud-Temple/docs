---
title: Concepts
sidebar_position: 2
---

<a id="concepts-du-stockage-objet-oss"></a>

## Présentation

Le **Stockage Objet** est un service de stockage distribué, évolutif et économique, pour les données non structurées. Compatible avec le protocole S3, il réplique automatiquement les données sur trois zones de disponibilité et ne facture pas les transferts sortants. Il convient à l'archivage, à la sauvegarde et au stockage de données applicatives dans un environnement souverain.

### Publics et cas d'usage

- **Développeurs d'applications** : stockage pour des applications cloud-native et des microservices.
- **Équipes DevOps** : sauvegarde et archivage de données critiques.
- **Données volumineuses** : gestion économique de gros volumes.
- **Contenus riches** : images, vidéos et documents.
- **Secteur public** : archivage long terme conforme aux exigences de souveraineté.

## Avantages

| Avantage                  | Description                                                                          |
|---------------------------|--------------------------------------------------------------------------------------|
| Évolutivité               | L'architecture horizontale s'adapte à la croissance de vos données.                  |
| Durabilité et redondance  | Les données sont réparties automatiquement sur trois zones de disponibilité.         |
| Pas de frais de sortie    | Le transfert sortant de vos données est gratuit.                                     |
| Compatibilité S3          | Les outils et SDKs S3 existants s'utilisent sans adaptation.                         |

## Fonctionnalités

| Fonctionnalité           | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| API compatible S3        | Accès par l'API S3, compatible à 97 % avec AWS S3.                          |
| Type de bucket           | Un seul type : « Performance ». |
| Réplication sur 3 zones  | Redondance automatique sur trois zones de disponibilité.                    |
| Erasure Coding           | Protection EC 12+4.                                                         |
| Chiffrement au repos     | Chiffrement côté serveur, activé au niveau du *namespace*.                  |
| Requêtes pré-signées     | URLs temporaires sécurisées.                                                |
| Modes d'accès réseau     | Contrôle de l'exposition réseau des buckets (public, privé, personnalisé).  |
| Clients universels       | AWS-CLI, S3CMD, minio-CLI, MC CLI.                                          |

### Composants principaux

- **Objets** : les données fondamentales stockées dans le service. Un objet est composé de données (le fichier lui-même) et de métadonnées (informations descriptives sur l'objet).
- **Buckets (conteneurs)** : les objets sont organisés en buckets. Un bucket est un conteneur pour les objets, et son nom doit être unique au sein du service.
- **Clés** : chaque objet d'un bucket est identifié de manière unique par une clé (un nom de fichier).
- **Endpoints** : les URLs régionales que vous utilisez pour accéder à l'API du service.

### Points de terminaison et styles d'adressage

Le point de terminaison (*endpoint*) d'un compte est l'URL de son *namespace* : `https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com`. La région `fr1` est la seule disponible. Un bucket est adressé de deux façons :

| Style | Format d'URL |
|---|---|
| *Path-style* | `https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com/VOTRE_BUCKET/objet` |
| *Virtual-hosted* (*host-style*) | `https://VOTRE_BUCKET.VOTRE_NAMESPACE.s3.fr1.cloud-temple.com/objet` |

- La région est celle de l'URL. Le paramètre de région des outils AWS (`region`, `region_name`) n'a pas d'effet sur le service : toute valeur est acceptée, y compris `us-east-1`, valeur par défaut de nombreux outils.
  Le service accepte toutes les valeurs de la même façon ; seul le comportement de certains outils change :
  - avec `us-east-1`, Boto3 génère les URL pré-signées en signature SigV2 (SigV4 avec les autres valeurs) ; celles des opérations sur un bucket, comme le listage, sont alors refusées (`SignatureDoesNotMatch`). Pour générer des URL pré-signées, imposez SigV4 avec `Config(signature_version="s3v4")` ;
  - à la création d'un bucket, AWS CLI transmet la région (`LocationConstraint`) sauf avec `us-east-1` ; le bucket est créé dans tous les cas.
- Dans les outils (AWS CLI, SDK, Rclone, Restic…), indiquez toujours l'URL du *namespace*, sans le nom du bucket : avec un endpoint qui contient le bucket, les requêtes échouent (`NoSuchKey`).
- Avec cet endpoint, AWS CLI et Boto3 utilisent le *path-style* par défaut. Pour passer en *virtual-hosted*, ajoutez `addressing_style = virtual` sous `s3 =` dans le profil de `~/.aws/config`, ou `Config(s3={"addressing_style": "virtual"})` dans Boto3.
- Le *virtual-hosted* suppose un nom de bucket compatible DNS ; sinon, seul le *path-style* est possible. La Console indique si le certificat TLS de votre *namespace* pour le *virtual-hosted* est disponible.

<a id="architecture-technique"></a>

## Architecture

Le service est construit sur une architecture distribuée qui garantit une haute durabilité et une haute disponibilité des données. Les objets sont stockés de manière redondante sur plusieurs nœuds de stockage, répartis sur trois zones de disponibilité.

- **Erasure Coding EC 12+4** : les données sont divisées en 12 segments et complétées par 4 segments de parité.
- **Distribution** : les segments sont répartis sur différents nœuds et racks.
- **Réseau** : réseau haute performance, jusqu'à 100 Gb/s.

L'accès au service se fait via une API RESTful standard, compatible avec le protocole S3, ce qui permet d'utiliser une large gamme d'outils et de SDKs existants. Le service s'intègre à la Console Cloud Temple et se pilote aussi en Infrastructure as Code avec Terraform.

## Régions et zones de disponibilité

Le Stockage Objet est disponible dans la région FR1. Les données sont réparties sur trois zones de disponibilité.

## Caractéristiques techniques

| Paramètre             | Valeur                                |
|-----------------------|---------------------------------------|
| Compatibilité         | 97 % AWS S3                           |
| Durabilité d'un objet | 99,9999999 % (neuf 9) par an, sur une région |
| Erasure Coding        | EC 12+4                               |
| Performance réseau    | 1 Gbps garanti, jusqu'à 100 Gb/s      |
| Chiffrement           | TLS 1.2 / 1.3 en transit, AES-256 au repos |

La durabilité porte sur la conservation de chaque objet stocké, pour un usage du service conforme aux bonnes pratiques et aux standards en vigueur. Elle ne couvre pas les modifications ou suppressions que vous effectuez, intentionnelles ou accidentelles, ni un usage du service en mode bloc, par exemple via FUSE, qui n'est pas autorisé.

### Limites

- 999 buckets par tenant.
- 10 buckets accessibles par compte de stockage.
- 5 To par objet.

<a id="sécurité-et-chiffrement"></a>

## Sécurité et conformité

Le Stockage Objet est certifié HDS et ISO 27001, conforme C5 et qualifié SecNumCloud.

La sécurité de vos données est une priorité. Le service intègre des mécanismes de chiffrement pour protéger vos données, qu'elles soient stockées (au repos) ou qu'elles transitent sur le réseau.

### Chiffrement des données au repos (Data at Rest Encryption - D@RE)

Pour protéger vos données stockées, le service utilise le chiffrement côté serveur.

- **Activation** : le chiffrement D@RE est activé au niveau du *namespace* (espace de nommage).
- **Algorithme** : chiffrement **AES 256 bits** certifié **FIPS 140-3**, via la bibliothèque logicielle **RSA BSAFE Crypto-J** en version **7.x**.
- **Fonctionnement** : lorsque vous écrivez un objet dans un bucket où D@RE est activé, le service chiffre automatiquement vos données avant de les écrire sur les disques. À la lecture, l'objet est déchiffré de manière transparente. La gestion des clés de chiffrement est entièrement prise en charge par le service.

### Chiffrement des données en transit

Toutes les communications avec l'API du service, que ce soit pour téléverser, télécharger ou gérer vos données, doivent être sécurisées.

- **Protocole** : l'utilisation du protocole **TLS (Transport Layer Security)**, versions **1.2 et 1.3**, est imposée.
- **Fonctionnement** : en utilisant HTTPS pour toutes vos requêtes API, les données échangées entre votre client et les serveurs sont chiffrées, et protégées contre l'interception ou l'altération pendant leur transit.

## Disponibilité du service

L'objectif de disponibilité du service est de 99,99 %, mesuré sur un mois, plages de maintenance incluses.

## Responsabilités

La répartition des responsabilités entre le client et Cloud Temple est détaillée dans la [matrice de responsabilités (RACI) du stockage objet](../../contractual/iaas/raci_s3.md).

## Réversibilité

Vous récupérez vos données à tout moment, de manière autonome, avec les outils S3 standards.

| Opération                   | Description                                                                                  | Coût       |
|-----------------------------|----------------------------------------------------------------------------------------------|------------|
| Récupération des données    | Téléchargement de l'ensemble de vos objets via l'API S3.                                     | Sans frais |
| Transfert sortant           | Aucun frais de sortie lors du transfert de vos données vers un autre fournisseur.            | Sans frais |
| Assistance à la migration   | Support technique sur demande pour les opérations de migration complexes.                    | Sur devis  |

## Prochaines évolutions

Suivez l'évolution du produit sur la [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3A%22Object+Storage%22).

## Tarification

Le service est facturé selon la capacité réellement utilisée, sans frais de sortie. Les tarifs sont publiés sur la page produit du site Cloud Temple :
[Stockage Objet — tarifs](https://www.cloud-temple.com/produits/stockage-objet/).
