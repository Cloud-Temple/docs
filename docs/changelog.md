---
title: Historique de la documentation
displayed_sidebar: docSidebar
---

# Historique de la documentation

### 31 Décembre 2026 : Pare-feu du VPC et IP publiques

- **VPC** : Les pages [Pare-feu](./network/vpc/firewall.md) et [FAQ](./network/vpc/faq.md), le tutoriel [Filtrer les flux avec le pare-feu](./network/vpc/tutorials/firewall_configuration.md) et la [matrice de responsabilités](./contractual/network/raci_vpc.md) précisent que les machines d'un même réseau privé échangent sans filtrage par leurs adresses privées, mais qu'une connexion vers l'IP publique de l'une d'elles est filtrée.

### 23 Décembre 2026 : DBaaS

- Comparez les [offres Solo et Duo](./dbaas/concepts.md#offres), choisissez un [mode de bascule](./dbaas/concepts.md#bascule) et préparez la [reprise des écritures après une bascule](./dbaas/faq.md#duo).
- Retrouvez dans les [concepts DBaaS](./dbaas/concepts.md) les [limites du service](./dbaas/concepts.md#limites), les versions PostgreSQL proposées, l’engagement de disponibilité, la réversibilité et l’hébergement du service.
- Avant de basculer vos applications sur une copie restaurée, lisez [ce que cette copie ne permet pas](./dbaas/tutorials/postgresql/restauration.md#reconnexion) : elle ne peut pas être restaurée à son tour à un instant précis.

### 21 Décembre 2026 : DBaaS

- Consultez les [caractéristiques de PostgreSQL Solo](./dbaas/concepts.md) et la [FAQ](./dbaas/faq.md) pour préparer les accès réseau, anticiper les interruptions de service et conserver une copie de vos données au-delà de sept jours.
- Suivez l’[exemple d’export et d’import](./dbaas/tutorials/postgresql/restauration.md#une-base) pour récupérer une seule base depuis une copie restaurée.
- Découvrez comment [anticiper un besoin de capacité supplémentaire](./dbaas/faq.md#capacite), [contrôler une opération en cours](./dbaas/faq.md#suivi) et [reconnecter une application après restauration](./dbaas/tutorials/postgresql/restauration.md#reconnexion).
- Comparez les [gabarits PostgreSQL](./dbaas/concepts.md#gabarits) et vérifiez les [permissions DBaaS](./console/iam/concepts.md) à attribuer dans votre tenant.

### 16 Décembre 2026 : DBaaS PostgreSQL

- Comparez les sept [gabarits PostgreSQL Solo](./dbaas/concepts.md#gabarits), de S à 8XL, puis [déployez une instance](./dbaas/tutorials/postgresql/quickstart.md) et connectez-vous en TLS.
- Apprenez à [gérer les droits SQL et les sources autorisées](./dbaas/tutorials/postgresql/administration.md), à [tester les lectures et écritures avec psql et Sequelize](./dbaas/tutorials/postgresql/connexion.md) et à [restaurer une instance à un instant précis](./dbaas/tutorials/postgresql/restauration.md).

### 16 Décembre 2026 : Migration des nœuds du VPC

- **VPC** : Nouveau tutoriel [Migrer un nœud du VPC](./network/vpc/tutorials/node_migration.md) : quand migrer un nœud d'un VPC dédié, prérequis, commande depuis la liste des VPC ou depuis IaaS OpenSource, suivi de la commande et contrôles après la migration. La [FAQ](./network/vpc/faq.md) explique comment libérer un pool qui héberge un nœud.

### 15 Décembre 2026 : Importer un disque dans VM Instances

- **VM Instances** : Le tutoriel [Importer un disque depuis le stockage objet](./public_cloud/vm_instances/tutorials/import_disks.md) décrit la préparation des images VHD et VMDK, les autorisations du bucket, l'import dans la Console et la vérification du disque obtenu.

### 11 Décembre 2026 : DNS inverse des IP publiques du VPC

- **VPC** : Le tutoriel [Configuration réseau de la VM](./network/vpc/tutorials/vm_configuration.md) explique comment définir l'enregistrement PTR d'une IP publique dans la Console. La page [Concepts](./network/vpc/concepts.md) et la [FAQ](./network/vpc/faq.md) le mentionnent.

### 10 Décembre 2026 : Pare-feu du VPC

- **VPC** : Nouvelle page [Pare-feu](./network/vpc/firewall.md) : principe de filtrage, services, groupes et politiques, activation et statuts. Le tutoriel [Filtrer les flux avec le pare-feu](./network/vpc/tutorials/firewall_configuration.md) le met en place dans la Console, et la [FAQ](./network/vpc/faq.md) explique pourquoi les machines n'accèdent plus à Internet après l'activation.

### 10 Novembre 2026 : Nouvelle présentation et documentation harmonisée

- **Présentation** : La documentation adopte la charte du site cloud-temple.com : couleurs, police Montserrat, mode sombre par défaut, page d'accueil repensée et recherche traduite dans les cinq langues.
- **Navigation** : Chaque produit présente les mêmes rubriques (Vue d'ensemble, Concepts, Guide de démarrage, Tutoriels, Questions fréquentes) et sa vue d'ensemble renvoie vers chacune d'elles. Les produits managés sont rangés par familles, comme les autres produits.
- **Pages Concepts** : La plupart des pages Concepts des produits suivent désormais une trame commune et sont alignées sur les pages produit du site cloud-temple.com.
- **Nouvelles documentations** : [Anti-DDoS](./network/anti_ddos/anti_ddos.md), [Sovereign SOC](./sovereign_soc/sovereign_soc.md) et [AIOps](./aiops/aiops.md). Un encadré signale les services managés qui ne se commandent pas depuis la Console.
- **GPU** : Les GPU sont documentés au sein des offres qui les embarquent : IaaS VMware, IaaS OpenSource et Bare Metal. PaaS OpenShift propose un worker GPU H100.
- **Console** : Un parcours de démarrage unique, l'[Onboarding](./console/onboarding.md), des libellés alignés sur la Console 5.1 et des captures d'écran de la nouvelle interface.
- **Pages communes** : Nouvelle page [Stockage bloc](./storage/block/block_storage.md) ; la page [Régions et zones de disponibilité](./additional_content/concepts_regional.md) est réorganisée et décrit les zones de disponibilité.
- **API** : Le [guide de l'API](./console/api.md) corrige l'authentification : la clé d'API (Personal Access Token) s'échange contre un jeton JWT, à utiliser ensuite comme jeton Bearer ; prérequis réseau et dépannage précisés.
- **VM Instances** : La [FAQ](./public_cloud/vm_instances/faq.md) explique les quotas (vCPU, RAM, stockage), les opérations refusées quand ils sont atteints, la demande d'augmentation et la différence entre quotas et facturation.
- **Évolutions des produits** : Elles se suivent sur la [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2), filtrée par produit, et ne sont plus annoncées dans les pages.
- **Traductions** : Les versions anglaise, allemande, espagnole et italienne sont resynchronisées avec le français.

### 30 Octobre 2026 : Console v5.1.0

- **Console** : Les [notes de version produits](./changelog_produits.md) présentent les versions 4.53.2 et 5.1.0 : nouveau thème « Système » qui suit le mode clair ou sombre du système d’exploitation, rapport de consommation intégré au Gestionnaire des coûts avec des filtres par produit, SKU et tenant, et menu Commandes déplacé sous le Marketplace.

### 21 Octobre 2026 : Nouvelle console Cloud Temple (v5.0.0)

- **Console** : Les [notes de version produits](./changelog_produits.md) présentent les versions 4.52.2 à 5.0.0, dont la nouvelle console : refonte complète de l’interface avec thème sombre, navigation simplifiée, nouvelle page de détail des machines virtuelles, pages Calcul et Stockage repensées et explorateur de fichiers Object Storage. L’ancienne version de la console reste accessible jusqu’à début décembre 2026 depuis la fenêtre « Nouveautés ».

### 12 Octobre 2026 : Notes de version de la Console jusqu’à la v4.52.0

- **Console** : Les [notes de version produits](./changelog_produits.md) présentent les nouveautés des versions 4.50.0, 4.51.0 et 4.52.0, notamment les évolutions du réseau VPC, du déploiement cloud-init et de la restauration des machines virtuelles.

### 10 Septembre 2026 : Documentation LLMaaS actualisée

- **Choisir et suivre ses modèles** : Accès direct au [catalogue et cycle de vie](https://llmaas.status.cloud-temple.app/lifecycle) pour consulter les modèles disponibles, les échéances de support et les migrations conseillées.
- **Prendre en main le service** : Guides de démarrage et exemples d’intégration actualisés pour faciliter les premiers usages et l’intégration dans vos applications.
- **Comprendre les usages et la facturation** : Documentation clarifiée sur les traitements en lot, la recherche documentaire et les modalités de facturation du reranking.

### 20 Août 2026 : Harmonisation du libellé de maturité des bases de données managées

- **Navigation — Databases** : Suppression du badge **Beta** sur les entrées **MariaDB Managé** et **PostgreSQL Managé** du menu latéral et sur les cartes de la page Databases. Les deux services affichaient simultanément deux libellés de maturité contradictoires : *Beta* dans la navigation, *Preview* sur le titre de leurs pages produit. Seul le badge **Preview** est conservé, comme source unique de vérité sur le niveau de maturité de ces services. Traductions disponibles EN/DE/ES/IT.

### 17 Août 2026 : Actualisation des alertes de sécurité

- **Sécurité** : De nouveaux [avis de sécurité](./console/security/security_alarms.md) sont disponibles pour les environnements VMware, OpenShift, XCP-ng et Dell, afin de vous aider à identifier les produits concernés et les actions recommandées.

### 14 Août 2026 : Clarification de la gestion des accès

- **Console — Gestion des accès** : Le [guide des identités et permissions](./console/iam/concepts.md) distingue les actions à effectuer au niveau de l’organisation et de chaque tenant, pour faciliter l’attribution des accès et la gestion des propriétaires.

### 7 Août 2026 : Guide de la vue organisation

- **Console — Organisation** : Le [guide de démarrage](./console/console_quickstart.md) présente la vue organisation et la gestion des tenants. La documentation précise également le rôle des propriétaires et les démarches pour faire évoluer leurs accès.

### 15 Juillet 2026 : Précision sur le chiffrement Object Storage

- **Object Storage (Sécurité)** : La section sur le chiffrement des données au repos (D@RE) précise désormais que le service utilise un chiffrement AES 256 bits certifié FIPS 140-3, via la bibliothèque logicielle RSA BSAFE Crypto-J en version 7.x.

### 30 Avril 2026 : Précisions sur les performances de stockage

- **Stockage (IaaS VMware, OpenSource, Bare Metal)** : Ajout des plafonds absolus d'IOPS et de bande passante maximum pour toutes les classes de stockage. Ces informations permettent de mieux dimensionner les environnements en fonction des besoins de performance.

### 24 Avril 2026 : Enrichissement de la documentation sauvegarde IaaS OpenSource

- **IaaS OpenSource (Sauvegarde)** : Enrichissement de la section sauvegarde avec des précisions sur l'architecture technique (sauvegarde incrémentale, impact du Thick provisioning sur le stockage), la sécurité (chiffrement AES-256, isolation réseau), le monitoring et les contraintes de planification. Traductions disponibles EN/DE/ES/IT.

### 20 Avril 2026 : Mise à jour du dimensionnement Managed Database

- **Managed MariaDB & PostgreSQL** : Mise à jour des gabarits de dimensionnement maximum disponibles pour les services de bases de données managées.

### 17 Avril 2026 : VM Instances — documentation illustrée, tutoriels et traductions

- **VM Instances — Enrichissement documentaire** : Refonte complète et illustration de la documentation VM Instances. Le guide de démarrage (`quickstart.md`) couvre désormais l'intégralité du parcours utilisateur illustré : accès à la section, liste des VMs, wizard de création en 9 étapes (famille d'instance, zone de disponibilité, template OS, gabarit, nom/sauvegarde, Cloud Init, disques, réseau, sommaire), et gestion des 4 onglets (Informations, Disques, Réseau, Snapshots).
- **VM Instances — Tutoriels** : Création de 3 tutoriels dédiés dans un dossier `tutorials/` : (1) **Créer sa première VM** (wizard complet illustré + Cloud Init + disque additionnel), (2) **Gérer les disques** (ajout depuis la console + partitionnement Linux), (3) **Prendre et gérer les snapshots** (création, restauration, suppression + bonnes pratiques et comparaison snapshot/sauvegarde). La navigation latérale est mise à jour avec 3 entrées individuelles dans la catégorie Tutoriels.

### 17 Avril 2026 : Documents contractuels, traductions et harmonisation terminologique

- **Documents contractuels — Restructuration** : La page `contracts.md` est reorganisée avec la hiérarchie des documents contractuels en haut de page, incluant la liste de priorité des 6 documents (CGVU, Convention SecNumCloud, Convention spécifique ¹, PAS ², CPU, DPA) et un encart de précisions contractuelles.

### 16 Avril 2026 : Refonte de la navigation, documents contractuels et mises à jour

- **Navigation — Compute** : Regroupement de VM Instances (preview), IaaS OpenSource et IaaS VMware sous une unique catégorie **Compute** dans la navigation (PR #277).
- **Navigation — Network** : Regroupement de VPC (preview) et Private Backbone sous une unique catégorie **Network** dans la navigation.
- **Documents contractuels** : Restructuration complète de la documentation contractuelle — création d'une page hub `/contracts` (conditions générales, conditions particulières, conventions de service SecNumCloud, SLA VM instances) et d'une page hub `/shared-responsibility` (matrices RACI par service : IaaS, S3, PaaS, Kubernetes, LLMaaS, Réseau). Le menu latéral contractuel est remplacé par une colonne dédiée **Contractuel** dans le footer. Traductions disponibles EN/DE/ES/IT.
- **VM Instances** : Mise à jour de l'engagement de niveau de service (SLA) de 99,9 % à 99,95 %.
- **IaaS OpenSource** : Ajout d'une note sur la durée maximale de rétention des sauvegardes (24 mois maximum).

### 15 Avril 2026 : Nouvelle documentation VM instances (Cloud Public)

- **VM instances** : Mise en ligne de la documentation initiale du service VM instances (en preview), nouvelle offre de machines virtuelles mutualisées de Cloud Temple. La documentation couvre la vue d'ensemble du service, les concepts techniques (classes de service Development/General Purpose/Performance, gabarits prédéfinis et custom, stockage, réseau VPC, sauvegarde), ainsi qu'un guide de démarrage complet. Le service est organisé sous une nouvelle catégorie **Cloud Public** dans la navigation.

### 15 Avril 2026 : Amélioration de la documentation IaaS VMware — métriques cluster

- **IaaS VMware** : Ajout d'une documentation détaillée sur les métriques affichées dans la vue d'un cluster VMware depuis la Console Cloud Temple. Couvre les trois graphiques de mémoire du cluster : **Mémoire allouée** (quantité totale allouée aux VMs), **Mémoire consommée** (mémoire physique réellement utilisée par les VMs) et **Allocation dans le pire des cas** (projection de consommation maximale simultanée), avec la description précise de ce que chaque indicateur représente pour anticiper les besoins en ressources.

### 15 Avril 2026 : Documentation Managed MariaDB, Managed PostgreSQL

- **Managed MariaDB** : Mise en ligne de la documentation initiale du service Managed MariaDB (en preview) : présentation du service, concepts techniques (architectures StandAlone et Distributed), guide de démarrage. 
- **Managed PostgreSQL** : Mise en ligne de la documentation initiale du service Managed PostgreSQL (en preview) : présentation du service, concepts techniques, guide de démarrage.

### 15 Avril 2026 : Nouveau module Gestionnaire des coûts

- **Console (Gestionnaire des coûts)** : Ajout de la documentation complète du nouveau module de suivi de consommation accessible depuis la Console Cloud Temple. Couvre le tableau de bord, la consommation globale (avec projection de fin de mois), la répartition par produit et par service, les détails de facturation ligne par ligne et le catalogue des prix.

### 26 Mars 2026 : Mise à jour de la liste des sous-traitants (DPA)

- **Contractuel** : Mise à jour de l'Annexe Contractuelle sur les Données à Caractère Personnel (DPA) - révision de la liste des sous-traitants (retrait de Microsoft Azure et Amazon Web Services, modification de l'activité pour Iron Mountain) et ajout de la date d'autorisation.

### 19 Mars 2026 : Améliorations documentation IaaS et Terraform

- **IaaS OpenSource** : Ajout d'un guide complet pour créer une machine virtuelle. Le tutoriel couvre les trois méthodes de déploiement disponibles (modèle, import XVA, Marketplace) avec des instructions pas à pas et des recommandations de bonnes pratiques.
- **IaaS VMware** : Ajout d'une page regroupant l'ensemble des tutoriels disponibles pour faciliter la navigation et la découverte des guides.
- **Terraform** : Nouvelle section expliquant comment recevoir automatiquement les notifications des nouvelles versions du Provider Terraform via GitHub.

### 19 Mars 2026 : Mise à jour DPA et conformité HDS

- **Contractuel** : Mise à jour de l'Annexe Contractuelle sur les Données à Caractère Personnel (DPA) vers la version 1.0. Intégration des dernières exigences de la certification HDS (Hébergeur de Données de Santé) et actualisation de la liste des sous-traitants autorisés. Traduction complète en anglais, allemand, espagnol et italien.

### 21 Février 2026 : Concepts avancés réseau

- **Réseau (Internet)** : Nouvelle page de **concepts avancés** documentant les communautés BGP et le contrôle de la Local Preference sur le backbone Internet Cloud Temple (AS33930). Inclut un guide de configuration avec exemple Bird.
- **LLMaaS** : Mise à jour du catalogue de modèles et ajout du cycle de vie des modèles. Ajout des modèles LTS (Long Term Support).
- **IaaS Bare Metal** : Ajout de précisions sur le volume BFS (Boot from SAN) dans le guide de démarrage : le Volume 1 est dédié à l'installation de l'OS, non partageable au sein d'une même AZ, avec recommandation de stocker les données sur un volume LUN additionnel.
- **Stockage Objet (OSS)** : Ajout d'une page **FAQ** couvrant l'accès S3, les whitelists IP, les liens pré-signés et les scénarios d'usage recommandés.

### 10 Février 2026 : Mise à jour des tarifs LLMaaS

- **LLMaaS** : Mise à jour des conditions tarifaires de l’API. Les tarifs en vigueur sont disponibles dans le [catalogue tarifaire officiel Cloud Temple](https://www.cloud-temple.com/nos-tarifs-publics/).

### 5 Février 2026 : Précisions sur les engagements de service (SLA)

- **Managed Kubernetes** : Mise à jour complète et finalisation des engagements de niveau de service (SLA) pour l'offre Managed Kubernetes.

### 19 Janvier 2026 : Extension Managed Kubernetes et VPC

- **Managed Kubernetes** : Ajout du support pour les nœuds **Bare Metal** et les **GPUs** (NVIDIA).
- **Managed Kubernetes** : Nouveau tutoriel sur l'utilisation des GPUs dans un cluster Kubernetes.
- **Managed Kubernetes** : Remplacement de KubeCost par un guide plus récent sur **OpenCost**.
- **Network (VPC)** : Documentation complète du service Virtual Private Cloud (VPC), incluant les concepts de haute disponibilité (HA), les guides de démarrage et les tutoriels.

### 11 Décembre 2025 : Nouveautés Managed Kubernetes

- **Managed Kubernetes** : Ajout d'un nouveau tutoriel sur l'utilisation de **Gateway API** pour la gestion avancée du trafic.
- **Managed Kubernetes** : Mise à jour de la documentation sur la gestion des quotas (Ceph) et optimisation des outils de gestion des coûts (OpenCost).

### 22 Novembre 2025 : Nouveautés LLMaaS et améliorations globales

- **LLMaaS (OCR)** : Ajout d'une documentation complète pour **DeepSeek-OCR**, notre nouveau modèle spécialisé dans l'analyse de documents (PDF, images), capable d'extraire du texte structuré, des tableaux et des formules mathématiques.

### 20 Novembre 2025 : Mise à jour majeure PaaS OpenShift

- **PaaS OpenShift (PR #194)** : Refonte et mise à jour complète de la documentation OpenShift, incluant de nouvelles captures d'écran et une traduction intégrale en anglais, espagnol, allemand et italien pour accompagner notre expansion internationale.

### 3 Novembre 2025 : Amélioration des tutoriels Kubernetes

- **Managed Kubernetes** : Ajout d'un nouveau tutoriel sur le déploiement continu avec **ArgoCD** et l'approche GitOps.
- **Managed Kubernetes** : Revue et améioration des tutoriels existants. Les guides sur le déploiement, le réseau, la gestion des permissions (Capsule) et la sauvegarde (Kasten) ont été enrichis pour mieux adresser les questions de sécurité, de gouvernance et de coût, en réponse aux attentes des profils RSSI et Acheteur.

### 28 Octobre 2025 : Nouvelle documentation Managed Kubernetes et améliorations diverses

- **Managed Kubernetes (PR #193 & améliorations)**: Ajout d'une documentation complète pour le nouveau service Managed Kubernetes. La section inclut une presentazione del service, i concetti tecnici, un guide di démarrage, un primo tutoriel, e la matrice di responsabilités (RACI). Le contenu a été enrichi pour mieux répondre aux attentes des différents profils d'utilisateurs.
- **Stockage Objet (PR #190, #189)**: Ajout de deux nouveaux tutoriels pour le service de Stockage Objet : un sur la gestion des accès aux buckets S3 et un autre sur l'utilisation de Restic pour les sauvegardes.
- **Contractuel (PR #191)**: Correction et mise à jour du document "Data Processing Agreement" (DPA).

### 18 Octobre 2025 : Maintenance et nouvelles documentations

- **LLMaaS** : Ajout d'une nouvelle question à la FAQ pour présenter la page de statut publique ([llmaas.status.cloud-temple.app](https://llmaas.status.cloud-temple.app/)), permettant de suivre en temps réel la disponibilité et les performances de chaque modèle.
- **Contractuel** : Mise à jour majeure du Data Processing Agreement (DPA v2) pour refléter les dernières exigences légales et de conformité.
- **Console** : Amélioration et clarification de la documentation concernant la gestion des commandes.
- **Marketplace** : Ajout d'un tutoriel détaillé sur la personnalisation des images de machines virtuelles (VM) pour créer des templates réutilisables.
- **LLMaaS** : Ajout d'un guide pour configurer l'extension VSCode CLINE afin d'utiliser les modèles de langage de Cloud Temple directement depuis l'éditeur.
- **Stockage Objet (OSS)** : Ajout de précisions sur la politique de cycle de vie (Lifecycle) pour la suppression des données.
- **Stockage Objet (OSS)** : Ajout d'un guide de dépannage pour les erreurs de checksum (`XAmzContentSHA256Mismatch`) avec AWS CLI et Terraform.
- **LLMaaS** : Mise à jour de la liste des modèles disponibles et retraduction de plus de 50 documents pour assurer la cohérence.

### 14 Août 2025 : Améliorations et corrections

- **LLMaaS** : Mise à jour et clarification des réponses de la FAQ pour mieux adresser les questions techniques et stratégiques. Ajout de la FAQ à la navigation.

### Juillet 2025 : Nouveautés et mises à jour majeures

- **Stockage Objet (OSS)** :
  - Refonte complète de la section tutoriels avec des guides dédiés pour des outils populaires : AWS CLI, Minio Client (`mc mirror`), Cloudberry Explorer, et le SDK Python Boto3.
  - Ajout de précisions sur les concepts de comptes de stockage et le verrouillage d'objets (Object Lock).
- **IaaS OpenSource** :
  - Ajout d'une documentation détaillée sur la gestion de la Haute Disponibilité (HA) pour les pools de ressources et les machines virtuelles.
- **Console** :
  - Mise à jour de la page des alertes de sécurité avec les dernières vulnérabilités.
- **Réseau** :
  - Ajout de nouvelles captures d'écran pour illustrer la configuration de la connectivité IPv6.

### 29 Juin 2025 : finalisation de la documentation LLMaaS

- Validation de la suite de tests complète.
- Correction et validation des pipelines RAG with FAISS et Qdrant.
- Enrichissement des tutoriels avec des explications techniques plus détaillées.
- Ajout d'une section sur la sécurité des prompts et le cycle de vie des modèles dans les concepts.
- Amélioration de la page d'explication du RAG avec schémas et détails sur les modèles d'embedding.
- Mise à jour de la documentation de l'API, du guide de démarrage et de la présentation du service.
- Ajout du princing pour l'endpoint Transcription Audio.
- Ajout du planning prévisionnel de cycle de vie des modeles.
- Ajout de la matrice de responsabilité pour l'offre LLMaaS.
