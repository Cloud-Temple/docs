---
title: Concepts
---
import shivaOnboard_003 from '@site/docs/console/iam/images/shiva_onboard_003.png'
import shivaOnboard_004 from '@site/docs/console/iam/images/shiva_onboard_004.png'
import shivaOnboard_001 from '@site/docs/console/iam/images/shiva_onboard_001.png'
import shivaOnboard_005 from '@site/docs/console/iam/images/shiva_onboard_005.png'
import shivaProfil_012 from '@site/docs/console/iam/images/shiva_profil_012.png'
import shivaProfil_014 from '@site/docs/console/iam/images/shiva_profil_014.png'
import shivaProfil_015 from '@site/docs/console/iam/images/shiva_profil_015.png'
import shivaProfil_016 from '@site/docs/console/iam/images/shiva_profil_016.png'
import shivaProfil_013 from '@site/docs/console/iam/images/shiva_profil_013.png'
import shivaProfil_010 from '@site/docs/console/iam/images/shiva_profil_010.png'
import shivaProfil_009 from '@site/docs/console/iam/images/shiva_profil_009.png'
import shivaProfil_011 from '@site/docs/console/iam/images/shiva_profil_011.png'
import shivaProfil_006 from '@site/docs/console/iam/images/shiva_profil_006.png'
import shivaProfil_007 from '@site/docs/console/iam/images/shiva_profil_007.png'
import shivaTenantRessources_01 from '@site/docs/console/iam/images/shiva_tenant_ressources_01.png'

## Modèle de gestion des accès

La gestion des accès dans la Console repose sur deux niveaux imbriqués :

- l'__[organisation](#organisations)__ : l'entité contractuelle. Elle porte les comptes utilisateurs, la configuration d'authentification et l'ensemble de vos tenants ;
- le __[tenant](#tenant)__ : un regroupement de ressources au sein de l'organisation. Il porte les ressources techniques et les permissions des utilisateurs.

Entre les deux se trouve un __périmètre commun__ : l'identité de l'utilisateur. Un compte est créé une seule fois dans l'organisation, puis utilisé dans tous les tenants auxquels il a accès.

### Qui gère quoi

| Objet géré                                        | Organisation                                      | Tenant                                        |
| ------------------------------------------------- | ------------------------------------------------- | --------------------------------------------- |
| Contrat et facturation                            | Oui                                               | Rapport de consommation par tenant            |
| Mécanisme d'authentification (local, SSO)          | Oui                                               | Non (hérité de l'organisation)                |
| Cycle de vie des comptes (invitation, suppression) | Oui                                               | Non (les comptes sont globaux à l'organisation) |
| __Permissions des utilisateurs__                   | __Non__                                           | __Oui, tenant par tenant__                    |
| __Désignation d'un propriétaire__                  | __Oui__ (propriétaire de l'organisation)          | __Oui__ (propriétaire du tenant)              |
| Ressources techniques (calcul, stockage, réseau)   | Non                                               | Oui                                           |
| Adresses IP autorisées                             | Oui (liste unique de l'organisation)              | Gérable depuis un tenant, mais la liste modifiée est celle de l'organisation |

:::info[À retenir]
Les permissions ne se configurent __jamais__ au niveau de l'organisation : elles sont définies tenant par tenant. Le niveau organisation permet en revanche de désigner un utilisateur comme __propriétaire de l'organisation__.
:::

## Périmètre commun : le compte utilisateur

Les comptes d'accès à la Console sont créés par le compte maitre du commanditaire sur invitation (quelque soit le référentiel d'authentification).
Les informations d'identification sont globales à votre [Organisation](#organisations) : un utilisateur dispose d'un seul compte, quel que soit le nombre de tenants dans lesquels il intervient.

*__Nota :__ [La fédération d'identité se gère au niveau de l'organisation](#mécanismes-dauthentification)*

Les actions décrites ci-dessous relèvent du compte lui-même, indépendamment du tenant dans lequel vous êtes connecté.

### Mettre à jour son profil

Cette action n'est disponible que pour un compte local (non SSO).

Sélectionnez dans votre __'Profil'__, en haut à droite de l'écran puis __'Paramètre utilisateur'__ et sélectionnez l'action __'Mettre à jour votre profil'__.

Rendez-vous ensuite dans votre boite mail et cliquez sur le lien généré par la Console. Suivez simplement les étapes pour mettre à jour votre profil.

__Warning__: Assurez vous de bien être à l'origine de la demande de mise à jour du profil. Merci de signaler toutes demandes qui ne vient pas de vous via un ticket de support.

<img src={shivaProfil_014} />

### Réinitialisation du mot de passe

Cette action n'est disponible que pour un compte local (non SSO).

Sélectionnez dans votre __'Profil'__, en haut à droite de l'écran puis __'Paramètre utilisateur'__ et sélectionnez l'action __'Réinitialiser mot de passe'__.

Rendez-vous ensuite dans votre boite mail et cliquez sur le lien généré par la Console. Suivez simplement les étapes pour mettre à jour votre mot de passe.

__Warning__: Assurez vous de bien être à l'origine de la demande de réinitialisation de votre mot de passe. Merci de signaler toutes demandes qui ne vient pas de vous via un ticket de support.

<img src={shivaProfil_015} />

### Réinitialisation du double facteur d'authentification

Cette action n'est disponible que pour un compte local (non SSO).

Sélectionnez dans votre __'Profil'__, en haut à droite de l'écran puis __'Paramètre utilisateur'__ et sélectionnez l'action __'Réinitialiser MFA'__.

Rendez-vous ensuite dans votre boite mail et cliquez sur le lien généré par la Console. Suivez simplement les étapes pour mettre à jour votre double facteur d'authentification.

__Warning__: Assurez vous de bien être à l'origine de la demande de réinitialiser de votre double facteur d'authentification. Merci de signaler toutes demandes qui ne vient pas de vous via un ticket de support.

<img src={shivaProfil_016} />

### Changer la langue d'un utilisateur

Le changement de langue d'un utilisateur est à réaliser dans son __'Profil'__, en haut à droite de l'écran, dans les __'Paramètres utilisateur'__.

<img src={shivaProfil_006} />

La configuration est faite pour chaque tenant [Tenant](#tenant).

### Abonnement aux notifications thématiques

La gestion des abonnements permet de recevoir les e-mails relatifs aux thématiques activées qui seront automatiquement envoyés lors de la survenue d'événements correspondants.

Elle est accessible dans le profil utilisateur, dans l'onglet "Mes abonnements" :

<img src={shivaProfil_007} />

 Par exemple, en cas d'incident, des notifications par e-mail spécifiques à cette thématique seront générées.

La liste des thématiques disponibles est susceptible d'évoluer et de s'enrichir progressivement pour s'adapter aux besoins et aux changements dans notre environnement opérationnel.

### Se déconnecter

La déconnexion d'un utilisateur est à réaliser dans son __'Profil'__, en haut à droite de l'écran, puis __'Déconnecter'__.

<img src={shivaProfil_009} />
<img src={shivaProfil_011} />

Une déconnexion automatique est réalisée lors de l'expiration du jeton (JWT Token) de session.

## Organisations

L'organisation est liée à votre __compte commanditaire__ et au __contrat Cloud Temple associé__. Elle représente votre entité (société, département, équipe, ...) qui porte la relation contractuelle entre Cloud Temple et vous.

### Principe d'une organisation

L'organisation a quatre grands rôles :

- Elle représente __l'entité contractuelle__ pour les aspects de suivi et de facturation,
- Elle définit __la configuration globale du mécanisme d'authentification__ : l'authentification peut être locale au niveau de la Console ou distante via un service de fédération d'identité,
- Elle porte l'ensemble des __comptes utilisateurs__,
- Elle __fédère les tenants__ (Production, Préproduction, Dev, Application 1, Application 2, ...) que vous définissez pour les besoins de votre architecture Cloud.

### Ce qui se gère au niveau de l'organisation

Le périmètre organisation couvre :

- le __mécanisme d'authentification__ commun à tous les comptes,
- le __cycle de vie des comptes utilisateurs__ : invitation, réinscription, suppression,
- la __désignation des propriétaires de l'organisation__,
- la __liste des tenants__ de votre architecture,
- les __adresses IP autorisées__ à joindre la Console, une liste unique valable pour tous les tenants.

:::warning[Les permissions ne se gèrent pas ici]
La page __'Utilisateurs'__ de l'organisation permet de créer, désigner propriétaire et supprimer un compte. Elle ne permet __pas__ d'attribuer de permissions : celles-ci sont propres à chaque tenant et se configurent depuis le tenant concerné (voir [Affectation des permissions dans un tenant](#affectation-des-permissions-dans-un-tenant)).
:::

### Mécanismes d'authentification

La Console permet au niveau de l'organisation __le paramétrage du mécanisme d'authentification__. Vous pouvez
utiliser le référentiel local d'authentification de la Console ou bien accoster votre organisation à l'un
de vos référentiels d'authentification.

Les référentiels externes suivants sont supportés :

- Référentiels compatibles __OpenID Connect__,
- Référentiels compatibles __SAML__,
- __Microsoft ADFS__
- __Microsoft EntraID__ (Microsoft Azure Active Directory)
- Amazon AWS Cognito
- Okta
- Auth0
- KeyCloak

:::info[Important]
Une adresse e-mail est requise pour tous les comptes issus d'une fédération d'identité. Les comptes créés sans adresse e-mail ne pourront pas se connecter et sont susceptibles d'être supprimés automatiquement.
:::

### Création d'un compte utilisateur dans votre organisation

La création d'un compte utilisateur dans votre organisation se fait par invitation. Pour inviter un utilisateur dans une [Organisation](#organisations), aller dans le menu __'Administration'__ à gauche de votre écran sur le bandeau vert puis dans le sous menu __'Utilisateurs'__.

Cliquez sur le bouton __'Nouvel Utilisateur'__ depuis la page des utilisateurs.

<img src={shivaOnboard_003} />

Indiquez ensuite l'adresse de messagerie de l'utilisateur

<img src={shivaOnboard_004} />

L'utilisateur va alors recevoir un mail de vérification.

<img src={shivaOnboard_001} />

Une fois la vérification terminée, l'utilisateur pourra se connecter sur la console.

Par défaut, __un utilisateur nouvellement créé n'a aucun droit__. Il est donc nécessaire de lui octroyer ensuite les permissions nécessaires à son activité, __dans chaque tenant__ où il doit intervenir.

### Gestion des propriétaires de l'organisation

Le __propriétaire de l'organisation__ est le seul rôle attribuable au niveau de l'organisation. Il est distinct du [propriétaire de tenant](#gestion-des-propriétaires-sur-un-tenant).

- La désignation se fait depuis la page __'Utilisateurs'__ du volet Administration, via le menu d'action de la ligne de l'utilisateur.
- Ce rôle donne accès à la __vue organisation__ : suivi contractuel, liste des tenants, gestion des comptes.
- Il ne s'agit pas d'une permission granulaire : il n'y a aucune permission de type `read` / `write` à attribuer au niveau de l'organisation.
- Un utilisateur __'Propriétaire'__ ne peut pas être supprimé.

### Réinscription d'un utilisateur

Lorsqu'un utilisateur a été provisionné mais n'a pas validé son inscription dans le délai d'expiration du mail envoyé par la Console, il ne peut plus confirmer son inscription. Il est alors possible de lui renvoyer un lien afin qu'il renouvelle sa première inscription.

La réinscription d'un utilisateur est à réaliser dans l'onglet __'Utilisateur'__ du volet Administration, en bas à gauche de l'écran.

Sélectionnez l'utilisateur que vous souhaitez réinscrire, puis cliquer sur le bouton d'action au bout de la ligne puis __'Réinscription'__.

__Warning__: Assurez vous de bien être à l'origine de la demande de réinscription de votre compte utilisateur. Merci de signaler toutes demandes qui ne vient pas de vous via un ticket de support.

<img src={shivaProfil_012} />

### Suppression d'un utilisateur

La suppression d'un utilisateur est à réaliser dans l'onglet __'Utilisateur'__ du volet Administration, en bas à gauche de l'écran.

Sélectionnez l'utilisateur que vous souhaitez supprimer, puis cliquez sur le bouton d'action au bout de la ligne puis __'Supprimer'__.

<img src={shivaProfil_013} />
<img src={shivaProfil_010} />

Note: Vous ne pouvez pas vous supprimer vous même et vous ne pouvez pas supprimer un utilisateur __'Propriétaire'__.

## Tenant

Le tenant est un __regroupement de ressources au sein d'une organisation__. Une [Organisation](#organisations) a au minimum un tenant (appelé __tenant par défaut__, pouvant être renommé). Généralement, plusieurs tenants sont utilisés pour segmenter les responsabilités ou les périmètres techniques.

Par exemple :

- Un tenant __Production__
- Un tenant __Préproduction__
- Un tenant __Recette__
- Un tenant __Qualification__

Mais il est aussi possible d'organiser les choses avec une __vue applicative__ ou par __criticité__ :

- Un tenant __Application 1__ ou __Criticité 1__
- Un tenant __Application 2__ ou __Criticité 2__
- ...

Les ressources techniques commandées sont affectées à un tenant précis et ne sont pas partagées avec les autres tenants. Par exemple, un cluster d'Hyperviseur et les réseaux L2 associées ne sont disponibles que dans 1 tenant.
Concernant les réseaux, il est possible de demander des réseaux __'cross tenant'__ afin d'assurer la continuité réseau entre les tenants.

Il est possible de faire évoluer l'architecture en ajoutant ou supprimant des tenants.

Aucun produit n'est activé d'office. Vous choisissez les produits du tenant __dès le formulaire de création__, et vous faites évoluer ce périmètre à tout moment via __'Modifier les produits'__.

Les produits d'infrastructure historiques (IaaS) restent, eux, commandés par référence :

| Référence de commande                                        | Unité    | SKU                     |
|--------------------------------------------------------------|----------|-------------------------|
| TENANT - *(REGION)* - Activation d'un tenant                 | 1 tenant | csp:tenant:v1           |
| TENANT - *(REGION)* - Activation d'une zone de disponibilité | 1 tenant | csp:(region):iaas:az:v1 |

### Ce qui se gère au niveau du tenant

Le périmètre tenant couvre :

- les __ressources techniques__ commandées et déployées,
- les __permissions des utilisateurs__ sur ces ressources,
- la __désignation des propriétaires du tenant__,
- la __gestion des adresses IP autorisées__, dont la portée est l'organisation,
- le __suivi de consommation__ des ressources.

Les permissions des utilisateurs sont à définir dans chaque tenant. Un compte peut ainsi être autorisé à commander des ressources dans un tenant, mais pas dans un autre. Chaque organisation doit donc bien réfléchir aux tenants souhaités : ce point est généralement abordé en atelier d'initialisation, au moment de la création de l'organisation.

### Affectation des permissions dans un tenant

La gestion des droits d'un utilisateur se fait depuis la page des utilisateurs, __tenant par tenant__.

<img src={shivaOnboard_003} />

Par défaut, un utilisateur n'a pas de droit. Il est donc nécessaire que l'administrateur ayant fait l'invitation lui octroie les droits nécessaires à son activité. Il suffit de cliquer sur le menu __'Actions'__ de l'utilisateur et de choisir l'option __'Modifier'__.

Le menu d'activation des droits apparait alors :

<img src={shivaOnboard_005} />

La configuration des permissions est à refaire pour chaque [Tenant](#tenant) de l'[Organisation](#organisations) dans lequel l'utilisateur doit intervenir : il n'existe pas d'attribution globale au niveau de l'organisation.

La liste des permissions et leur définition est accessible [ici](#permissions).

### Gestion des propriétaires sur un tenant

Chaque tenant possède au moins un propriétaire, garantissant ainsi une responsabilité claire et une gestion efficace des ressources associées. De plus, il est possible de déclarer plusieurs propriétaires sur un même tenant, permettant une collaboration et une prise de décision partagée. Ci-dessous, vous trouverez des informations importantes à prendre en compte lors de la gestion de ces propriétaires.

Le propriétaire de tenant est un rôle distinct du [propriétaire de l'organisation](#gestion-des-propriétaires-de-lorganisation) : il porte la responsabilité d'un périmètre de ressources, pas de la relation contractuelle.

#### Informations importantes sur la gestion des propriétaires

#### 1. Nombre de propriétaires

- Il n'y a pas de limite technique quant au nombre de propriétaires pouvant être définis sur le tenant.

- L'interface de gestion (IHM) émet un avertissement lorsqu'il y a plus de 3 propriétaires, afin d'inciter à limiter le nombre de propriétaires pour des raisons de sécurité et de gestion optimale des accès.

#### 2. Ajout d'un nouveau propriétaire

- Lors de l'ajout d'un nouveau propriétaire, la mise à jour de ses permissions peut nécessiter un délai allant jusqu'à 60 minutes.

- Ce temps de propagation est normal et permet de s'assurer que les droits d'accès sont correctement appliqués à l'ensemble des services et ressources associés.

#### 3. Permissions d'un propriétaire

- Un propriétaire se verra attribuer l'ensemble des permissions liées aux produits activés sur son tenant.

- Il n'est pas possible de modifier les permissions d'un propriétaire.

#### 4. Retrait d'un propriétaire

- Pour retirer un propriétaire du tenant, l'utilisateur doit soumettre une demande au support.

- Cette procédure permet de garantir que les modifications des droits d'accès sont effectuées de manière sécurisée et conforme aux bonnes pratiques de gestion des accès.

### Autorisation d'accès à la Console : IP autorisées

L'accès à la console de gestion cloud est strictement limité aux adresses IP préalablement autorisées, en conformité avec les exigences de la qualification SecNumCloud. Cette restriction garantit un niveau de sécurité renforcé en ne permettant l'accès qu'aux utilisateurs provenant de plages d'IP spécifiées, minimisant ainsi les risques d'accès non autorisés et protégeant l'infrastructure cloud selon les standards de sécurité les plus élevés.

Note : *Les adresses IP autorisées s'ajoutent et se suppriment depuis __'Administration > Accès'__, où leur description se modifie également : voir [Ajouter une adresse IP](../onboarding.md#ajouter-une-adresse-ip).*

### Consommation de ressource au sein d'un tenant

Il est possible de visualiser les ressources cloud consommées au sein d'un tenant, offrant ainsi une vue détaillée de l'utilisation des différents services déployés. Cette fonctionnalité permet aux utilisateurs de suivre en temps réel la consommation de leurs ressources, d'identifier les services les plus sollicités et d'optimiser leur utilisation en fonction des besoins.

Dans le menu **Gestionnaire des coûts**, ouvrez l'onglet "Rapport de consommation" puis sélectionnez la période de temps souhaitée. Vous pourrez ainsi visualiser en détail la consommation des ressources cloud sur la période définie, ce qui vous permettra d’analyser l’utilisation des services et d’optimiser votre gestion en conséquence :

<img src={shivaTenantRessources_01} />

## Permissions

La Console permet une gestion fine des droits des utilisateurs d'une organisation, avec une __ségrégation par tenant__.
Initialement, c'est le compte principal du commanditaire qui permet la configuration initiale des comptes et des permissions associées.
Par la suite, la permission `iam_write` permet à un compte d'administrer les permissions des autres utilisateurs, dans le tenant où elle lui a été accordée.

### Permissions disponibles pour les utilisateurs de votre organisation

Lorsqu'un utilisateur est créé, il ne possède aucune permission. Les permissions s'attribuent une par une, pour chaque utilisateur et pour chaque tenant de votre organisation.

Elles s'appliquent en conjonction : pour effectuer une action, un utilisateur doit disposer de toutes les permissions qu'elle requiert. Chaque permission couvre ses propres actions, sans chevauchement avec les autres, sauf exception signalée. Par exemple, les actions sur les snapshots d'une machine virtuelle sont ouvertes à la fois par la permission de type `snapshot` et par la permission de type `management` de la même offre.

__Ce sont des permissions, pas des rôles.__ Pour modifier une configuration, il faut donc à la fois la permission de type `read` et la permission de type `write` correspondantes.

Les principaux types de permission se reconnaissent au suffixe de leur nom :

| Type                    | Ce que la permission autorise                                                                                                                                         |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `read`                  | Consultation des ressources, sans possibilité de modification                                                                                                         |
| `write`                 | Modification des configurations                                                                                                                                       |
| `management`            | Gestion avancée des ressources                                                                                                                                        |
| `console_access`        | Connexion à la console des ressources (accès de type PMAD)                                                                                                            |
| `virtual_machine_power` | Gestion de l'alimentation d'une machine virtuelle                                                                                                                     |
| `snapshot`              | Création, suppression et restauration des snapshots d'une machine virtuelle, et modification de leur nom et de leur description sur les offres IaaS VMware et OpenIaaS |

Une permission de type `snapshot` ne donne aucun droit sur la machine virtuelle elle-même. La consultation des snapshots relève de la permission de type `read`.

:::warning[Restauration d'un snapshot]
Restaurer un snapshot ramène la machine virtuelle à l'état du snapshot : les données écrites depuis sont perdues. Une permission de type `snapshot` reste donc un droit sensible.
:::

Dernière mise à jour le: 22/12/2026

| Nom de la permission                          | Description de la permission                                                                                                           |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| activity_read                                 | Consultation des journaux et des activités                                                                                             |
| activity_write                                | Gestion des journaux et des activités                                                                                                  |
| backup_iaas_opensource_read                   | Offre OpenIaaS - Consultation des ressources de sauvegarde                                                                             |
| backup_iaas_opensource_write                  | Offre OpenIaaS - Modification des ressources de sauvegarde                                                                             |
| backup_iaas_spp_read                          | Offre VMware - Consultation des ressources de sauvegarde                                                                               |
| backup_iaas_spp_write                         | Offre VMware - Modification des ressources de sauvegarde                                                                               |
| baremetal_console_access                      | Offre Bare Metal - Ouverture de la console d'un serveur Bare Metal                                                                     |
| baremetal_management                          | Offre Bare Metal - Gestion des serveurs Bare Metal                                                                                     |
| baremetal_read                                | Offre Bare Metal - Consultation des serveurs Bare Metal                                                                                |
| bastion_console_access                        | Offre Bastion - Accès à la console (SSH, RDP) d'une ressource protégée par une appliance Bastion                                       |
| bastion_read                                  | Offre Bastion - Consultation des ressources Bastion                                                                                    |
| bastion_write                                 | Offre Bastion - Gestion des ressources Bastion (appliances, sessions, etc.)                                                            |
| billing_read                                  | Consultation des tableaux de bord de consommation                                                                                      |
| compute_iaas_opensource_console_access        | Offre OpenIaaS - Ouverture de la console d'une machine virtuelle                                                                       |
| compute_iaas_opensource_infrastructure_read   | Offre OpenIaaS - Consultation des données avancées des ressources Xen Orchestra                                                        |
| compute_iaas_opensource_infrastructure_write  | Offre OpenIaaS - Gestion avancée des ressources Xen Orchestra                                                                          |
| compute_iaas_opensource_management            | Offre OpenIaaS - Gestion des machines virtuelles, y compris leurs snapshots                                                            |
| compute_iaas_opensource_read                  | Offre OpenIaaS - Consultation des machines virtuelles                                                                                  |
| compute_iaas_opensource_replication_recover   | Offre OpenIaaS - Gestion de la réplication                                                                                             |
| compute_iaas_opensource_snapshot              | Offre OpenIaaS - Création, modification, suppression et restauration des snapshots d'une machine virtuelle                             |
| compute_iaas_opensource_virtual_machine_power | Offre OpenIaaS - Gestion de l'alimentation d'une machine virtuelle                                                                     |
| compute_iaas_vmware_console_access            | Offre VMware - Ouverture de la console d'une machine virtuelle                                                                         |
| compute_iaas_vmware_infrastructure_read       | Offre VMware - Consultation des données avancées des ressources VMware (règles d'affinité et d'anti-affinité, configuration DRS, etc.) |
| compute_iaas_vmware_infrastructure_write      | Offre VMware - Gestion avancée des ressources VMware                                                                                   |
| compute_iaas_vmware_management                | Offre VMware - Gestion des machines virtuelles, y compris leurs snapshots et leur chiffrement                                          |
| compute_iaas_vmware_read                      | Offre VMware - Consultation des machines virtuelles                                                                                    |
| compute_iaas_vmware_snapshot                  | Offre VMware - Création, modification, suppression et restauration des snapshots d'une machine virtuelle                               |
| compute_iaas_vmware_virtual_machine_power     | Offre VMware - Gestion de l'alimentation d'une machine virtuelle                                                                       |
| console_public_access_read                    | Consultation des adresses IP autorisées à accéder à la Console                                                                         |
| console_public_access_write                   | Ajout d'adresses IP autorisées à accéder à la Console                                                                                  |
| dbaas_read                                    | DBaaS - Consultation du catalogue, des instances, des bases, des comptes SQL et des métriques |
| dbaas_write                                   | DBaaS - Gestion des instances, des bases, des accès réseau et des comptes SQL, y compris la remise des mots de passe |
| documentation_read                            | Consultation de la documentation hébergée sur Confluence                                                                               |
| housing_read                                  | Consultation des ressources de colocation                                                                                              |
| iam_offline_access                            | Création et suppression des jetons d'accès personnels (PAT)                                                                            |
| iam_read                                      | Consultation des droits des utilisateurs                                                                                               |
| iam_write                                     | Gestion des droits des utilisateurs                                                                                                    |
| incident_management                           | Gestion des incidents                                                                                                                  |
| incident_read                                 | Consultation des incidents                                                                                                             |
| intervention_read                             | Consultation des changements et des mises en production prévus sur la plateforme                                                       |
| inventory_read                                | Consultation de l'inventaire                                                                                                           |
| inventory_write                               | Gestion de l'inventaire                                                                                                                |
| metric_read                                   | Consultation des données de santé des machines virtuelles et des hôtes                                                                 |
| monitoring_read                               | Consultation du monitoring                                                                                                             |
| monitoring_write                              | Gestion du monitoring                                                                                                                  |
| network_read                                  | Consultation des ressources réseau                                                                                                     |
| network_write                                 | Gestion des ressources réseau                                                                                                          |
| object-storage_iam_management                 | Offre Object Storage - Gestion des comptes de stockage S3                                                                              |
| object-storage_read                           | Offre Object Storage - Consultation des buckets et de leur configuration                                                               |
| object-storage_write                          | Offre Object Storage - Modification des buckets et de leur configuration                                                               |
| openshift_management                          | Offre OpenShift - Connexion aux plateformes OpenShift du tenant                                                                        |
| order_read                                    | Consultation des commandes d'infrastructure                                                                                            |
| order_write                                   | Création de commandes d'infrastructure                                                                                                 |
| public_cloud_vm_instances_console_access      | Offre VM Instances - Ouverture de la console d'une machine virtuelle                                                                   |
| public_cloud_vm_instances_management          | Offre VM Instances - Gestion des machines virtuelles, y compris leurs snapshots                                                        |
| public_cloud_vm_instances_read                | Offre VM Instances - Consultation des machines virtuelles                                                                              |
| public_cloud_vm_instances_snapshot            | Offre VM Instances - Création, suppression et restauration des snapshots d'une machine virtuelle                                       |
| support_assistant_management                  | Mon Assistant - Consultation des conversations de tous les utilisateurs du tenant, en complément de support_assistant_read             |
| support_assistant_read                        | Mon Assistant - Consultation de Mon Assistant et de ses propres conversations                                                          |
| support_assistant_write                       | Mon Assistant - Envoi de messages à l'assistant et au support, ajout de pièces jointes, organisation de ses conversations              |
| support_management                            | Consultation de l'ensemble des tickets de support du tenant                                                                            |
| support_read                                  | Consultation de ses propres tickets de support sur le tenant                                                                           |
| support_write                                 | Création d'un ticket de support sur le tenant                                                                                          |
| tag_read                                      | Consultation des tags, hors tags RTMS                                                                                                  |
| tag_write                                     | Gestion des tags, hors tags RTMS                                                                                                       |
| ticket_comment_read                           | Consultation des commentaires des tickets                                                                                              |
| ticket_comment_write                          | Gestion des commentaires des tickets                                                                                                   |
| ticket_read                                   | Consultation des tickets                                                                                                               |
| ticket_write                                  | Gestion des tickets                                                                                                                    |
| vpc_read                                      | Offre VPC - Consultation des ressources réseau VPC                                                                                     |
| vpc_write                                     | Offre VPC - Gestion des ressources réseau VPC                                                                                          |
