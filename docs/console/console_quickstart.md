---
title: Visite de la Console
---
import shivaProfil_006 from '@site/docs/console/images/shiva_profil_006.png'
import shivaSupport from '@site/docs/console/images/shiva_support.png'
import shivaSupport_01 from '@site/docs/console/images/shiva_support_01.png'
import shivaSupport_02 from '@site/docs/console/images/shiva_support_02.png'
import shivaSupport_03 from '@site/docs/console/images/shiva_support_03.png'
import shivaOnboard_007 from '@site/docs/console/images/shiva_onboard_007.png'
import shivaLogs from '@site/docs/console/images/shiva_logs.png'
import shivaLogsDetail from '@site/docs/console/images/shiva_logs_detail.png'
import shivaOnboard_009 from '@site/docs/console/images/shiva_onboard_009.png'
import shivaSupportCriticities from '@site/docs/console/images/shiva_incident_criticities.png'
import imgSelector from '@site/docs/console/images/shiva_org_selector.png'
import imgDashboard from '@site/docs/console/images/shiva_org_dashboard.png'
import imgTenants from '@site/docs/console/images/shiva_org_tenants.png'
import imgUsers from '@site/docs/console/images/shiva_org_users.png'
import imgCostsOverview from '@site/docs/console/images/shiva_org_costs_overview.png'
import imgCostsConsumption from '@site/docs/console/images/shiva_org_costs_consumption.png'

Cette page fait le tour de l'interface de la Console Cloud Temple : où trouver chaque fonction et ce qu'elle permet.

:::tip[Vous débutez ?]
La création de votre organisation, la connexion, le double facteur, les adresses IP autorisées, la création d'un tenant, l'invitation de vos collaborateurs, l'activation des produits et l'accès à l'API sont décrits, dans l'ordre, dans [Onboarding](./onboarding.md).
:::

## Prérequis

- Avoir un accès à la Console : voir [Onboarding](./onboarding.md).
- Se connecter depuis une adresse IP publique autorisée : voir [Ajouter une adresse IP](./onboarding.md#ajouter-une-adresse-ip).

<a id="connexion-à-votre-tenant-cloud-temple"></a>

## Vue organisation

:::info
La **vue organisation** est réservée aux **propriétaires de l'organisation**.
:::

La **vue organisation** regroupe les fonctions de pilotage de votre entité dans la Console Cloud Temple : gestion des tenants, des utilisateurs et de leurs permissions, contrôle des accès et suivi de la consommation. Une organisation fédère un ou plusieurs **tenants** (environnements cloud cloisonnés) et les permissions des utilisateurs font l'objet d'une **ségrégation par tenant**.

:::info
Cette section décrit l'**interface**. Les procédures sont dans [Onboarding](./onboarding.md) ; la documentation de **référence** du modèle organisation / tenant et des permissions se trouve dans le module [IAM](iam/concepts.md).
:::

### Bandeau et sélection du tenant de travail

En haut de la Console, le **sélecteur de tenant** affiche votre organisation et, lorsque vous travaillez dans un tenant, ce tenant. Son menu présente l'organisation puis, en dessous, la liste de vos **tenants**, d'où vous choisissez votre tenant de travail : voir [Choisir votre tenant de travail](./onboarding.md#choisir-votre-tenant-de-travail).

<img src={imgSelector} />

### Tableau de bord

Le **Tableau de bord** est la page d'accueil de l'organisation. Il présente une synthèse transverse :

- l'état des **dossiers de support** (ouverts, réponses requises, validation client, incidents) ;
- le **nombre de tenants** de l'organisation ;
- un **aperçu des coûts** (coût du mois en cours, répartition par tenant et par service).

<img src={imgDashboard} />

### Administration de l'organisation

Le volet **Administration** de la navigation gauche regroupe les pages de gouvernance de l'organisation.

| Page | Rôle | Pour agir |
|---|---|---|
| **Tenants** | Créer et faire évoluer les tenants | [Créer un environnement](./onboarding.md#créer-un-nouvel-environnement), [activer un produit](./onboarding.md#activer-un-produit) |
| **Utilisateurs** | Gérer les comptes et leurs permissions | [Inviter vos collaborateurs](./onboarding.md#étape-4-inviter-vos-collaborateurs) |
| **Accès** | Liste des IP publiques autorisées | [Ajouter une adresse IP](./onboarding.md#ajouter-une-adresse-ip) |
| **Logs** | Journal des activités (traçabilité) | [Journalisation](#journalisation---suivi-des-activités) |
| **Support** | Tickets de l'organisation | [Support technique](#accès-au-support-technique) |

Le **Gestionnaire des coûts** (hors volet Administration) fournit le suivi de consommation.

### Tenants

La page **Tenants** liste l'ensemble des tenants de l'organisation. Une barre de recherche et la pagination facilitent la navigation lorsque les tenants sont nombreux. Le bouton **« Nouveau tenant »** crée un environnement : voir [Créer un nouvel environnement](./onboarding.md#créer-un-nouvel-environnement).

#### Actions sur un tenant

Le menu d'actions de chaque ligne propose :

- **Se connecter au tenant** — définit ce tenant comme tenant de travail ;
- **Modifier les produits** — active ou désactive des produits sur le tenant, pour faire évoluer son périmètre ;
- **Copier UUID** — copie l'identifiant technique du tenant (utile pour l'API ou un ticket de support).

Chaque tenant a au moins un propriétaire. Les règles (nombre recommandé, délai de propagation, retrait sur demande de support, permissions d'un propriétaire) sont détaillées dans le module [IAM](iam/concepts.md#gestion-des-propriétaires-sur-un-tenant).

:::info
Les opérations sur les tenants sont tracées dans la page **Logs** (par exemple « *Creating tenant…* » ou « *Updating features on tenant…* »).
:::

<img src={imgTenants} />

### Utilisateurs et permissions

La page **Utilisateurs** liste les comptes de l'organisation. Les identifiants sont **globaux à l'organisation** ; les permissions, elles, se définissent **par tenant**. Le bouton **« Nouvel utilisateur »** invite un collaborateur : voir [Inviter vos collaborateurs](./onboarding.md#étape-4-inviter-vos-collaborateurs).

Pour chaque compte sont affichés le **nom**, l'**e-mail**, le **type** de compte — **Compte fédéré** (référentiel d'identité externe) ou **Compte local** — et des repères visuels : **Propriétaire de l'organisation**, **Moi**, ou **Email non vérifié** (compte non finalisé).

#### Outils de la page

- **Filtres** : par **Propriétaires de l'organisation**, **Type**, **Source** et **Statut**.
- **Exporter CSV** : export de la liste des utilisateurs et de leurs accès, utile pour l'audit.

#### Actions sur un compte

Le menu d'actions propose, selon l'état du compte :

- **Ajouter en tant que propriétaire d'organisation** ;
- **Réinscription** — renvoie l'invitation à un compte non finalisé ;
- **Copier UUID** ;
- **Supprimer**.

:::note
Vous ne pouvez pas vous supprimer vous-même.
:::

#### Propriétaire d'organisation et propriétaire de tenant

Ce sont deux notions distinctes :

- le **propriétaire de l'organisation** s'ajoute depuis la page **Utilisateurs** (action « Ajouter en tant que propriétaire d'organisation ») ; son **retrait s'effectue sur demande de support** ;
- le **propriétaire de tenant** relève du périmètre d'un tenant ; ses règles sont décrites dans le module [IAM](iam/concepts.md#gestion-des-propriétaires-sur-un-tenant).

:::info
En tant que **propriétaire de l'organisation**, vous êtes par défaut **propriétaire de tous les tenants** de l'organisation. À ce titre, vous disposez de l'ensemble des permissions sur chacun de ces tenants. À l'inverse, si ce rôle vous est retiré, vous **ne perdez pas** ces permissions : elles restent acquises sur les tenants concernés.
:::

<img src={imgUsers} />

<a id="accès--whitelist-ip"></a>

### Rapport de consommation — Gestionnaire des coûts

Le **Gestionnaire des coûts** offre une vue de la consommation de l'organisation, ventilée par tenant. Il propose deux onglets.

#### Onglet « Aperçu »

Vue synthétique du mois en cours :

- indicateurs clés : **coût du mois en cours**, **coût de l'année en cours**, **nombre de produits actifs** ;
- **Coût par tenant** — répartition des coûts entre les tenants ;
- **Coût actuel par service** et **Coût actuel par produit** — principaux postes de consommation.

#### Onglet « Consommation »

Rapport détaillé et historisé :

- sélection de la **période** (mois de début et de fin) et de l'axe **« Afficher par »** ;
- vues **Consommation mensuelle**, **Total**, **Prévision** et **Tendance** ;
- tableau dépliable par **Mois / Tenant / Service / Produit / Montant**, avec la **tendance** par rapport au mois précédent.

:::info
Le montant du mois en cours est **prévisionnel** : il est estimé à partir des jours déjà consommés.
:::

<img src={imgCostsOverview} />

<img src={imgCostsConsumption} />

### Journalisation et support

- **Logs** — la page **Activités** retrace les opérations de lecture et d'écriture de l'organisation (onglets **Récents** / **Archivés**, filtres, export CSV) à des fins de traçabilité. Voir la section [Journalisation — Suivi des Activités](#journalisation---suivi-des-activités) ci-dessous.
- **Support** — la page **Support** centralise les **tickets de l'organisation** (indicateurs, création de ticket, filtres, export). La création et le suivi des demandes sont décrits dans la section [Accès au support technique](#accès-au-support-technique) ci-dessous.

## Accès aux fonctionnalités utilisateur via l'interface web

L'ensemble des fonctionnalités accessibles à votre utilisateur (en fonction de ses droits) est situé à gauche de l'écran, dans le bandeau vert.
Les fonctionnalités sont regroupés par module. Cela regroupe principalement :

- L'__inventaire__ de vos ressources,
- Le __suivi des opérations__,
- Le __pilotage des ressources IaaS__ (Calcul, stockage, réseau, ...)
- Le __pilotage des ressources OpenIaaS__ (Calcul, stockage, réseau, ...)
- L'accès aux __services annexes__ (Bastion, monitoring, ...)
- L'__administration de votre organisation__ (Gestion des tenants, des droits, ...)

L'activation d'un module pour un utilisateur dépend des droits de l'utilisateur. Par exemple le module __'Commande'__ ne sera pas disponible si l'utilisateur ne dispose pas du droit __'ORDER'__.

Voici une présentation des différents modules disponibles. De nouveaux modules viennent enrichir la console régulièrement :
<div style={{display: 'flex'}}>
<img src={shivaOnboard_007} style={{'margin-right': 20}}/>
<div>
- __Tableau de Bord__ : permet d'avoir rapidement une vue sur le __total des ressources de calcul et de stockage__, les statistiques de la __sauvegarde__ et une __synthèse des dossiers de support__,
- __Inventaire__ : permet d'avoir une vue de l'ensemble de vos ressources de type __'machines virtuelles'__. Si les __tags__ sont utilisés, il permet d'avoir une vue par __tag__ (par exemple, vue métier, vue applicatif, ...),
- __Infogérance__ : donne accès au suivi de vos __demandes de support__ et à la __métrologie des services__,
- __IaaS__ : permet le __pilotage des infrastructures IaaS VMware__ (Machines virtuelles, clusters, hyperviseurs, réplications, sauvegarde, ...),
- __OpenIaaS__ : permet le __pilotage des ressources Xen Orchestra__ (Machines virtuelles, sauvegarde, ...),
- __OpenShift__ : permet le pilotage de votre **architecture PaaS RedHat OpenShift** et le management de vos containers sur les 3 zones de disponibilité de la plateforme.
- __Bastion__ : Permet de déployer et de piloter des appliances bastion SSH/RDP dans vos réseaux,
- __Réseau__ : permet le pilotage des __réseaux de niveau 2 et 3__, des __IP publiques__ et de vos __circuits télécoms__,
- __Colocation__ : Offre la vue sur les équipements situés en zone de __collocation mutualisée ou dédiée__,
- __Commande__ : Permet la commande de ressources et le suivi des déploiements,
- __Administration__ : Regroupe les fonctions d'administration des utilisateurs et des tenants ainsi que l'accès à la journalisation globale.
</div>
</div>

## Gestion de la langue

La console est disponible en __francais__, __anglais__. Vous pouvez changer la langue de fonctionnement grâce à l'icône __langue__ situé en haut à droite de l'écran.

Le changement de langue d'un utilisateur est à réaliser dans son __'Profil'__, en haut à droite de l'écran, dans les __'Paramètres utilisateur'__.

<img src={shivaProfil_006} />

La configuration est faite pour chaque tenant [tenant](iam/concepts.md#tenant).

## Accès au support technique

À tout moment, vous pouvez contacter __l'équipe de support Cloud Temple__ via __l'icône 'bouée'__ située en haut à droite de l'écran. Selon votre tenant, elle ouvre :

- **Mon Assistant**, sur les tenants où il est activé : voir [Mon Assistant](#mon-assistant) ;
- le **formulaire de demande de support** sur les autres tenants : voir [Formulaire de demande de support](#formulaire-de-demande-de-support).

### Mon Assistant (bêta) {/* #mon-assistant */}

:::info[Fonctionnalité en bêta]
Mon Assistant est en bêta. Il remplace la page **Support** sur les tenants où il est activé. Les autres tenants conservent le [formulaire de demande de support](#formulaire-de-demande-de-support).
:::

Mon Assistant réunit dans une même interface un assistant IA et vos échanges avec l'équipe de support Cloud Temple :

- l'assistant IA répond en direct à vos questions sur la Console et sur vos ressources. Il fonctionne en **lecture seule** : il ne modifie pas vos ressources ;
- si l'assistant ne peut pas régler votre demande, il ouvre un ticket au support. La conversation devient alors le fil de ce ticket : les réponses de l'équipe y arrivent et vous y répondez directement.

Toutes vos demandes de support passent par Mon Assistant sur les tenants où il est activé. Une visite guidée est disponible dans la page **Tutoriels** : **Visite guidée de Mon Assistant**.

#### Ouvrir Mon Assistant

- **Icône bouée**, en haut à droite : entrées **Nouvelle conversation** et **Mes conversations**. Un badge indique le nombre de conversations qui attendent une action de votre part.
- **Menu latéral** : entrée **Mon Assistant** du groupe **Administration**, pour les utilisateurs qui ont accès à ce groupe.
- **Boutons « Contacter le support »** des messages d'erreur de la Console : ils ouvrent une conversation sans quitter la page en cours.

Une conversation reste ouverte quand vous changez de page : vous la retrouvez dans les onglets en bas à droite de l'écran, d'où vous pouvez aussi l'ouvrir en pleine page.

Lorsque vous ouvrez une conversation depuis une page de la Console, l'assistant connaît la page d'où vous venez. Le premier message se termine par un bloc **Contexte transmis par la console** : la page, le produit, les identifiants de ressource présents dans l'adresse de la page et, le cas échéant, la dernière requête en échec.

#### Démarrer une conversation

L'écran d'accueil, **Comment pouvons-nous vous aider ?**, vous propose de saisir directement votre question ou de partir d'un modèle :

- **J'ai un incident**
- **Je n'arrive pas à accéder à…**
- **Performances dégradées**
- **Comment faire… dans la console ?**
- **J'ai un feedback** : votre avis sur la Console.

Un modèle vous pose quelques questions (produit, ressource, depuis quand, impact sur la production…). Vos réponses composent le premier message de la conversation.

L'écran d'accueil affiche aussi vos contacts Cloud Temple. Hors heures ouvrées, il affiche le numéro de l'**astreinte technique**, à utiliser pour un incident qui impacte votre production.

Dans une conversation :

- un message compte au plus 10 000 caractères ;
- vous pouvez dicter votre message : relisez la transcription avant de l'envoyer ;
- vous pouvez joindre **un fichier par message**, accompagné d'un texte. Taille maximale : 10 Mo. Formats acceptés : `txt`, `md`, `csv`, `json`, `pdf`, `png`, `jpg`, `jpeg`, `webp`, `gif`.

Pour un incident de sécurité, précisez dans votre message son niveau de criticité, de P1 à P5 : voir les [niveaux de criticité](#niveaux-de-criticité).

#### Suivre un ticket depuis la conversation

Un ticket est ouvert dans deux cas :

- **par l'assistant**, s'il ne peut pas régler votre demande : la conversation affiche **Ticket #… créé.** ;
- **à votre initiative**, si l'assistant ne peut pas répondre. Il vous propose alors d'ouvrir une demande auprès du support : choisissez **Créer une demande de support** ou **Déclarer un incident**, puis décrivez votre demande. Votre message devient la description du ticket.

Une fois le ticket ouvert :

- vos messages sont transmis à l'équipe de support comme commentaires du ticket. Le bandeau de saisie l'indique : **Vous écrivez au support Cloud Temple · commentaire du ticket #… · IA en pause** ;
- les réponses de l'équipe arrivent dans la conversation, signées **Support Cloud Temple** ;
- la carte **Contexte du ticket** affiche l'objet, le statut du ticket et la partie dont une action est attendue ;
- le bouton **Fermer le ticket** reste disponible à tout moment ;
- le lien des courriels de suivi du ticket ouvre directement la conversation.

Lorsque l'équipe de support vous demande de valider la résolution, la conversation affiche **Le problème est-il résolu ?**. Si vous confirmez, une note de satisfaction de 1 à 4 est demandée, accompagnée d'un motif si la note est inférieure à 3.

Une conversation fermée reste consultable, avec l'historique de son ticket.

#### Retrouver et organiser vos conversations

La page **Mon Assistant** classe vos conversations en trois sections : **Épinglées**, **Dossiers** et **Récentes**. Leur titre est généré automatiquement.

- **Rechercher** : recherche d'une conversation par son titre.
- **Filtres** : type (**Assistant IA** ou **Support**), statut du ticket, nature (**Incident** ou **Demande**), produit et priorité. L'interrupteur **Conversations fermées** affiche ou masque les conversations fermées.
- **Épingler** : garde en tête de liste les conversations que vous suivez.
- **Dossiers** : jusqu'à 10 dossiers pour classer vos conversations. Une conversation appartient au plus à un dossier. Supprimer un dossier ne supprime pas ses conversations : elles restent dans les récentes.

Vos conversations et vos dossiers vous sont propres : les autres utilisateurs du tenant ne les voient pas.

#### Permissions

Mon Assistant utilise ses propres permissions, distinctes de celles du formulaire de demande de support :

| Permission | Accès |
|---|---|
| `support_assistant_read` | Consulter Mon Assistant et vos conversations |
| `support_assistant_write` | Écrire à l'assistant et au support, joindre des fichiers, organiser vos conversations |

Sans la permission `support_assistant_write`, Mon Assistant s'affiche en lecture seule. Les permissions s'attribuent par tenant : voir [Permissions disponibles](iam/concepts.md#permissions-disponibles-pour-les-utilisateurs-de-votre-organisation).

### Formulaire de demande de support {/* #formulaire-de-demande-de-support */}

Sur les tenants où Mon Assistant n'est pas activé, l'icône bouée ouvre le formulaire de demande de support.

<img src={shivaSupport} />

Vous serez guidé pendant tout le processus de demande de support.

La première étape est l'identification du type de demande de support :

- Demander un conseil sur l'utilisation d'un produit (hors incident),
- Demander une assistance en lien avec votre compte client,
- Déclarer un incident ou demander un support technique.
- Demander l'assistance d'un service professionnel (mise à disposition d'un ingénieur Cloud Temple sur une problématique).

<img src={shivaSupport_01} />

Vous avez ensuite la possibilité de donner des précisions et d'inclure des fichiers (image ou journaux par exemple).

Dans le cas d'un incident de sécurité, le commanditaire peut également préciser un niveau de criticité (P1 à P5) dans la description du ticket, selon les niveaux ci-dessous.

#### Niveaux de criticité {/* #niveaux-de-criticité */}

<img src={shivaSupportCriticities} />

__CRITIQUE (P1)__:

- Suspicion de fuite de données sensibles
- Détection d'un accès non autorisé à vos données
- Compromission de vos identifiants d'administration
- Indisponibilité totale de vos services critiques
- Comportements anormaux sur des données sensibles
- Violation de données à caractère personnel

__HAUTE (P2)__:

- Dysfonctionnement des accès utilisateurs
- Anomalie dans le chiffrement de vos données
- Perte d'accès à certaines fonctionnalités critiques
- Incohérence dans les données
- Lenteurs majeures impactant l'activité

__MOYENNE (P3)__:

- Problème de performance localisé
- Incident sur une fonction non critique
- Erreur de configuration avec impact limité
- Difficulté d'accès ponctuelle

__BASSE (P4)__:

- Demande d'investigation
- Anomalie sans impact direct
- Question de conformité
- Besoin de clarification technique

__SERVICE OPÉRATIONNEL (P5)__:

- Service opérationnel sans risque immédiat

<img src={shivaSupport_02} />

Une fois votre demande effectuée, il est possible de retrouver vos demandes via __l'icône 'bouée'__ situé en haut à droite de l'écran :

<img src={shivaSupport_03} />

## Journalisation - Suivi des Activités

La page des activités est destinée à fournir une visibilité complète sur toutes les opérations de lecture et d'écriture réalisées au sein de la console, assurant ainsi une traçabilité et une sécurité accrues. Elle met en évidence les deux onglets principaux : Récents et Archivés.

<img src={shivaLogs} />

Il est possible d'ouvrir le détail d'un log en dépliant sa ligne.

<img src={shivaLogsDetail} />

### __Structure de la Page__

#### __Onglets__

- __Récents__

- Opérations récentes
- Suivi en temps réel

- __Archivés__

- Opérations sur une période plus longue
- Opérations archivées pour traçabilité et conformité

#### __Informations Affichées__

- Date et Heure

- Type d'opération
  - L'état
- Utilisateur
- Description de l'opération

#### __Fonctionnalité__

- Recherche/Filtrage pour opérations spécifiques

### __Utilisation__

- __Accès :__ permission `activity_read`
- __Navigation :__
  - Sélectionnez l'onglet "Récents" pour les opérations en temps réel.
  - Choisissez "Archivés" pour consulter l'historique.
  - Utilisez les fonctionnalités de recherche et de filtrage pour localiser des opérations spécifiques.

#### __Note de Conformité__

Une fois l'opération terminée, une activité passe dans l'onglet "Archivés" entre 24 et 30 heures après sa création. Les activités archivées sont conservées __558 jours__ (environ 18 mois), au-delà du minimum de 6 mois associé à la qualification SecNumCloud de la Console. Voir [Activités](./concepts.md#activités).

## Consultation des dernières mises à jour

Cliquez en bas à gauche du bandeau vert sur l'icône __'Nouveautés'__. Vous aurez le détail des modifications pour chaque version de la console Cloud Temple.

<img src={shivaOnboard_009} />

<a id="accès-aux-fonctionnalités-utilisateur-via-lapi"></a>
<a id="provider-terraform"></a>

## Automatiser

L'API de la Console et le provider Terraform sont présentés dans [Onboarding](./onboarding.md#étape-6-automatiser), et détaillés dans la [documentation de l'API](./api.md) et dans [Terraform Provider](/terraform).
