---
title: Concepts (Core) de Managed Kubernetes
sidebar_label: Concepts (Core)
---
import archi_overview from '@site/docs/managed_kubernetes/images/archi_overview.png'

:::info[Service managé, hors Console]

Managed Core Kubernetes se souscrit auprès des équipes Cloud Temple. Il ne se commande pas depuis la Console Cloud Temple, qui ne propose pour ce service ni vue ni API.

:::

## Présentation

Managed Core Kubernetes est un socle d'orchestration de conteneurs managé, basé sur des standards open source validés par la CNCF. Chaque cluster est déployé dans un environnement dédié au client et réparti sur trois zones de disponibilité. Cloud Temple gère les fondations de Kubernetes (OS, plan de contrôle, réseau, load balancer) et vous laisse libre de construire votre plateforme avec vos propres outils de déploiement continu, d'observabilité, de sauvegarde ou de sécurité.

Pour une plateforme livrée prête à l'emploi, avec ces outils déjà intégrés, voir l'offre [Managed Kubernetes](../managed_kubernetes/concepts.md), qui compare aussi les deux offres composant par composant.

### Publics et cas d'usage

Managed Core Kubernetes s'adresse aux équipes qui maîtrisent Kubernetes et l'écosystème cloud-native : équipes plateforme, architectes cloud, organisations dotées d'une stack technique propre et entreprises réglementées. Cas d'usage typiques :

- **Plateformes internes (IDP)** : construction d'une plateforme sur mesure pour les développeurs.
- **Applications cloud-native** : architectures microservices avec une stack personnalisée.
- **Environnements multiples** : séparation développement, test et production.
- **Conformité réglementaire** : déploiements sur un socle souverain et maîtrisé.

## Avantages

| Avantage               | Description                                                                                                        |
|------------------------|--------------------------------------------------------------------------------------------------------------------|
| Fondations managées    | L'infrastructure, l'OS et les composants du socle sont gérés pour vous.                                            |
| Liberté de construction | Vous installez et configurez votre propre stack (observabilité, CI/CD, sécurité…).                                |
| Haute disponibilité    | Le cluster est réparti sur trois zones de disponibilité.                                                           |
| Sécurité by design     | OS minimaliste et immuable, géré uniquement par API, sans shell ni accès SSH.                                      |
| Compatible CNCF        | Les standards open source évitent la dépendance technologique et garantissent la portabilité de vos applications. |

## Fonctionnalités

Les clusters reposent sur Talos Linux ([https://www.talos.dev/](https://www.talos.dev/)), un système d'exploitation dédié à Kubernetes, léger et sécurisé. Il est immuable, sans shell ni accès SSH, et configuré uniquement de manière déclarative via une API gRPC.

| Composant                   | Description                                                                                                   |
|-----------------------------|---------------------------------------------------------------------------------------------------------------|
| CNI Cilium                  | Mise en réseau des conteneurs et politiques réseau.                                                           |
| MetalLB                     | Load balancer pour exposer des services en interne ou sur des IP publiques.                                   |
| Stockage distribué Rook-Ceph (optionnel) | Installé à la livraison, puis exploité par vous (cycle de vie, maintenance, extension de capacité). Volumes persistants répliqués, bloc et fichier. |
| Stockage local TopoLVM | Installé à la livraison, puis exploité par vous. Stockage local aux Worker Nodes, non répliqué, pour les applications qui répliquent elles-mêmes leurs données. Sans Ceph, c'est le seul stockage persistant du cluster. |

Les composants applicatifs (ingress, observabilité, sauvegarde, gestion des certificats, gouvernance) ne sont pas inclus : vous les choisissez et les opérez.

## Architecture

### Production (multi-zonal)

<img src={archi_overview} />

Le cluster de production est réparti sur trois zones de disponibilité :

- **Control Plane** : trois nœuds, un par zone ;
- **nœuds de stockage** (si Ceph est retenu) : trois nœuds Rook-Ceph dédiés, un par zone, avec des données répliquées sur les trois zones ;
- **nœuds Worker** : au moins trois, un par zone, ajustables selon vos besoins ;
- **nœuds Worker Bare Metal** (optionnel) : serveurs physiques, avec ou sans GPU, ajoutés par groupes de trois ;
- **Git Runner** : un nœud pour les pipelines CI/CD ;
- **pare-feu managé** : une paire de pare-feu en haute disponibilité (actif-passif), un membre par zone, qui filtre les IP publiques de l'API Kubernetes. Si le membre actif tombe, l'autre reprend ses adresses, ses sessions et son routage en quelques secondes. Un pare-feu existant du client peut être réutilisé.

Un cluster peut aussi porter plusieurs **pools de nœuds dédiés**, chacun avec son dimensionnement et ses labels et taints Kubernetes. Les nœuds étant provisionnés par Cloud Temple, toute évolution des pools passe par une demande.

Un environnement de **préproduction** équivalent à la production est fortement recommandé, sans être obligatoire : il permet de valider chaque mise à jour du socle (Talos, Kubernetes, Cilium, MetalLB) avant la production.

### Intégrations

- **Fournisseurs d'identité** : intégration optionnelle via OIDC.
- **IaaS Cloud Temple** : interconnexion des clusters avec des ressources virtualisées, comme des bases de données ou des composants middleware.

## Régions et zones de disponibilité

Managed Core Kubernetes est disponible dans la région FR1. Chaque cluster est réparti sur trois zones de disponibilité. Les données sont hébergées en France.

## Caractéristiques techniques

### Nœuds d'un cluster de production

| **Machine**         | **Nombre**  | **vCores** | **RAM** | **Stockage local**                                 |
| ------------------- | ----------- | ---------- | ------- | -------------------------------------------------- |
| Git Runner          | 1           | 4          | 8 Go    | OS: 30 Go                                          |
| Control Plane       | 3 (1 par AZ) | 8         | 12 Go   | OS: 128 Go                                         |
| Storage Node (si Ceph) | 3 (1 par AZ) | 12     | 24 Go   | OS: 128 Go + Ceph 500 Go minimum                   |
| Worker Node         | 3 et plus (1 par AZ minimum) | 12 et plus | 24 Go et plus | OS: 128 Go + données 100 Go (TopoLVM) |

### Gabarits minimaux

En dessous du gabarit par défaut, un cluster peut descendre jusqu'à l'un de ces deux gabarits :

| Rôle | Nombre | Taille minimale |
| --- | --- | --- |
| Control Plane | 3 | 4 vCPU, 8 Go de RAM |
| Nœud Ceph (si Ceph) | 3 | 6 vCPU, 16 Go de RAM |
| Worker Node | 3 | 4 vCPU, 8 Go de RAM |

Avec Ceph, le total est de 9 nœuds, 42 vCPU et 96 Go de RAM ; sans Ceph, de 6 nœuds, 24 vCPU et 48 Go de RAM. La plateforme occupe moins de 1 vCPU et 2 Go de RAM par Worker Node.

### Limites

| Paramètre                        | Valeur                              |
|----------------------------------|-------------------------------------|
| Nombre de Worker Nodes           | 3 minimum (1 par zone), 100 maximum recommandé |
| Pods par Worker Node             | 110 par défaut                      |

## Sécurité et conformité

Managed Core Kubernetes est certifié HDS et ISO 27001, et disponible sur des services qualifiés SecNumCloud et conformes C5.

- **OS immuable** : sans shell ni accès SSH, géré uniquement par API.
- **Chiffrement** : données chiffrées au repos et en transit, chiffrement physique des liens entre zones de disponibilité.
- **Accès** : vous disposez d'un accès administrateur complet (`cluster-admin`) sur tous vos environnements. Aucune politique n'est imposée par Cloud Temple ; vous êtes responsable des erreurs de configuration qui compromettraient la stabilité du cluster, par exemple un webhook défectueux qui bloque l'API.
- **Chiffrement du trafic entre nœuds** : le plan de contrôle et etcd sont toujours protégés par TLS. Le trafic entre pods de nœuds différents peut en outre être chiffré par WireGuard, porté par Cilium. Cette option est désactivée par défaut et s'active par cluster, sur demande à Cloud Temple.
- **Traçabilité** : journal d'audit complet.
- **Résidence des données** : France (FR1), dans des formats Kubernetes standards.

## Versions et cycle de vie

Versions de référence (novembre 2026) : **Kubernetes** v1.36.6, **Talos** v1.14.6. Les versions exactes déployées figurent dans le dossier d'architecture technique (DAT) de chaque cluster.

- **Kubernetes supporté :** N-2, avec une nouvelle release supportée environ tous les quatre mois.
- **Mises à jour :** Cloud Temple gère le patching de Talos et les montées de version de Kubernetes. Ces opérations sont planifiées en coordination avec vous, afin de limiter leur impact sur vos opérations.
  - **majeures** (Kubernetes, Talos OS) : planifiées trois fois par an, en rolling upgrade ;
  - **mineures et patchs de sécurité** : appliqués automatiquement dans un délai de 30 à 60 jours.
- **Dépréciation :** la version N-3 est dépréciée 90 jours après la sortie de la version N.

## Disponibilité du service

L'objectif de disponibilité d'un cluster de production (API Kubernetes) est de 99,95 %, mesuré sur un mois.

## Responsabilités

La répartition des responsabilités est détaillée dans la [matrice de responsabilités (RACI) Managed Kubernetes](../contractual/kubernetes/raci.md). Pour l'offre Core :

- **Cloud Temple** est responsable du socle : infrastructure, OS Talos, plan de contrôle Kubernetes et sauvegarde d'etcd, Cilium et MetalLB, et leurs mises à jour. Une modification de la configuration de Cilium ou de MetalLB passe par une demande à Cloud Temple. Le support de niveaux 1, 2 et 3 est inclus pour ce périmètre ; les délais de prise en charge dépendent de la sévérité de l'incident (P1 à P4).
- **Le client** est entièrement autonome et responsable de ce qu'il déploie sur le socle : applications, opérateurs, ingress, outils de supervision, de sauvegarde et de sécurité. Il assure aussi le cycle de vie de Rook-Ceph et de TopoLVM après leur installation, y compris la récupération d'un OSD Ceph après le remplacement d'un disque par Cloud Temple.

## Réversibilité

Les clusters reposent sur des standards open source et des formats Kubernetes standards, ce qui garantit la portabilité de vos applications.

| Opération                 | Livrable                   | Délai       | Coût       |
|---------------------------|----------------------------|-------------|------------|
| Export des applications   | Manifestes YAML Kubernetes | 15 jours    | Sans frais |
| Assistance à la migration | Support technique          | Sur demande | Sur devis  |

## Tarification

Le service managé est facturé mensuellement, par cluster ; l'infrastructure IaaS sous-jacente (compute, stockage, réseau) est facturée en complément, selon le dimensionnement. Les tarifs sont publiés sur la page produit du site Cloud Temple :
[Managed Kubernetes — tarifs](https://www.cloud-temple.com/produits/managed-kubernetes/).
