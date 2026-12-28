---
title: Concepts
description: Architecture, gabarits, limites, sauvegardes et sécurité de DBaaS PostgreSQL, offres Solo et Duo.
---

import Link from '@docusaurus/Link';

## Présentation

**DBaaS** (*Database as a Service*) fournit des instances PostgreSQL que vous créez et administrez depuis la Console Cloud Temple. Le serveur, le moteur et les sauvegardes sont exploités par Cloud Temple. Vous gérez vos bases, vos données et les accès de vos applications.

Le service s’adresse aux équipes qui utilisent PostgreSQL sans vouloir en assurer l’exploitation. L’offre **Solo** convient notamment au développement, à la recette et aux applications qui tolèrent une interruption. L’offre **Duo** s’adresse aux applications qui ne peuvent pas attendre une restauration en cas de perte d’un serveur.

Une **instance** est la ressource que vous créez, configurez et supprimez dans la Console. Elle peut héberger plusieurs bases. L’**offre** détermine le nombre de serveurs de l’instance et leur répartition entre les zones de disponibilité.

## Avantages

| Avantage | Description |
| --- | --- |
| Exploitation prise en charge | La maintenance du serveur et du moteur PostgreSQL est assurée par le service |
| Dimensionnement en deux choix | À la création, vous choisissez le gabarit et le volume de stockage indépendamment l’un de l’autre |
| Continuité au choix | Vous choisissez Solo ou Duo pour chaque instance, selon la criticité de l’application |
| Retour à un instant précis | Vous retrouvez les données telles qu’elles étaient à un instant choisi, y compris entre deux sauvegardes quotidiennes |
| Accès maîtrisés | Vous choisissez les adresses autorisées à se connecter et les droits de chaque compte sur chaque base |
| Outils standards | Vos clients, pilotes et outils PostgreSQL habituels se connectent sans composant propriétaire |

## Fonctionnalités

Le moteur proposé est **PostgreSQL**. Depuis la Console, vous pouvez :

- créer et supprimer une instance, ses bases et ses comptes SQL ;
- accorder un profil **Lecture** ou **Lecture/écriture** à un compte, base par base ;
- modifier les adresses autorisées à se connecter ;
- restaurer une instance à un instant précis, dans une nouvelle instance ;
- choisir le mode de bascule d’une instance Duo ;
- consulter les métriques et les activités de l’instance.

Chaque réglage s’applique à l’instance entière ou à une base :

| Réglage | Portée | Exemple |
| --- | --- | --- |
| Zone de disponibilité | Instance | Choisir une zone pour Solo, deux zones distinctes pour Duo, ou laisser le service choisir |
| Gabarit et stockage | Toutes les bases | Deux bases se partagent le volume choisi à la création |
| Sources autorisées | Toutes les connexions à l’instance | Autoriser la sortie Internet de votre application |
| Droits SQL | Compte et base | Accorder la lecture sur une base et la lecture/écriture sur une autre |
| Restauration | Instance entière | Retrouver toutes les bases au même instant dans une nouvelle instance |

## Architecture

Une instance Solo repose sur un serveur, placé dans une zone de disponibilité. Une instance Duo repose sur deux serveurs, placés dans deux zones distinctes. Le **gabarit** détermine le nombre de processeurs virtuels et la mémoire de chaque serveur. Le **stockage** détermine l’espace disponible pour l’ensemble des bases. Ajouter une base sur une instance existante ne lui réserve ni mémoire ni volume séparé.

Vos applications se connectent par Internet, en TLS, avec l’hôte et le port propres à l’instance. Seules les adresses que vous autorisez peuvent ouvrir une connexion.

### Offres Solo et Duo {/* #offres */}

| | Solo | Duo |
| --- | --- | --- |
| Serveurs | Un serveur, dans une zone | Deux serveurs, dans deux zones |
| Copies des données | Une copie | Deux copies, avec réplication synchrone |
| Perte du serveur principal | Remise en service à partir des sauvegardes | Bascule vers le second serveur, selon son état et le mode choisi |
| Gabarits | S à 8XL | M à 8XL |
| Sauvegardes automatiques et restauration à un instant précis | Oui | Oui |

Sur une instance Duo, vos applications utilisent un seul point de connexion, qui mène au **serveur principal**. Le **second serveur** conserve une copie des données et n’est pas accessible en lecture. Lorsque les deux serveurs sont synchronisés, chaque écriture attend la confirmation du second : elle est donc un peu plus lente que sur une instance Solo.

Duo protège vos bases contre la perte d’un serveur. Les suppressions et les erreurs de saisie sont répliquées elles aussi : pour revenir en arrière, utilisez la [restauration à un instant précis](#sauvegardes).

## Régions et zones de disponibilité

DBaaS PostgreSQL est disponible dans la région **FR1**. Les données sont hébergées en France.

À la création, vous choisissez une zone de disponibilité pour Solo ou deux zones distinctes pour Duo. Vous pouvez aussi laisser **Automatique** : le service fait alors ce choix pour vous. Les zones d’une instance ne changent pas après sa création.

Consultez les [concepts des régions et des zones de disponibilité](../additional_content/concepts_regional.md).

## Caractéristiques techniques

### Gabarits {/* #gabarits */}

| Solo | Duo | vCPU par serveur | Mémoire par serveur |
| --- | --- | --- | --- |
| Solo S | — | 1 | 2 Gio |
| Solo M | Duo M | 2 | 4 Gio |
| Solo L | Duo L | 2 | 8 Gio |
| Solo XL | Duo XL | 4 | 16 Gio |
| Solo 2XL | Duo 2XL | 8 | 32 Gio |
| Solo 4XL | Duo 4XL | 16 | 64 Gio |
| Solo 8XL | Duo 8XL | 32 | 128 Gio |

Les requêtes de vos applications s’exécutent sur le serveur principal : une instance Duo M offre donc à vos bases la même puissance de calcul qu’une instance Solo M.

Si votre application a besoin de plus de mémoire, le gabarit L offre deux fois plus de mémoire que le M avec le même nombre de vCPU. Le gabarit XL est le premier à proposer plus de deux vCPU.

### Stockage

Vous choisissez le volume indépendamment du gabarit. Le catalogue propose de 5 à 1 024 Gio, par pas de 1 Gio, à l’exception de 32 Gio. La création est refusée si la capacité disponible est insuffisante au moment de la demande.

Sur une instance Duo, chaque serveur conserve une copie complète des données. Si vous choisissez 100 Gio, vous disposez de 100 Gio pour vos bases.

### Limites

| Élément | Limite |
| --- | --- |
| Offre, gabarit, stockage, zones et version majeure | Non modifiables après la création de l’instance |
| Sources autorisées | De 1 à 16 plages IPv4 au format CIDR par instance. IPv6 et `0.0.0.0/0` ne sont pas acceptés |
| Accès réseau | Par Internet uniquement, sans point d’accès privé |
| Connexions simultanées | Nombre limité par instance : dimensionnez les pools de connexions de vos applications au plus juste |
| Nom d’une instance | 128 caractères au plus. Le nom d’une instance supprimée reste réservé |
| Nom d’une base ou d’un compte | 63 caractères au plus. Les préfixes `pg_` et `dbaas_` sont refusés |
| Droits d’un compte secondaire | 16 bases au plus |
| Sauvegardes | Automatiques uniquement, avec une rétention configurée à sept jours |
| Instance créée par restauration | Ne peut pas être restaurée à son tour à un instant précis |
| Second serveur d’une instance Duo | Pas d’accès en lecture |
| Tables `UNLOGGED` sur une instance Duo | Contenu non répliqué, perdu lors d’une bascule |
| Privilèges PostgreSQL | Pas de compte superutilisateur |

Pour changer d’offre, de gabarit ou de volume, consultez la [FAQ](./faq.md#capacite).

## Sécurité et conformité

DBaaS PostgreSQL est hébergé sur une infrastructure qualifiée SecNumCloud, certifiée HDS et ISO 27001. Le service DBaaS lui-même n’est pas qualifié SecNumCloud.

### Trois conditions pour accéder aux données

1. **Réseau.** L’adresse IPv4 publique de sortie du client SQL doit appartenir à une plage autorisée sur l’instance. Si le client passe par une passerelle, c’est l’adresse après traduction d’adresse (NAT) qui compte.
2. **Connexion chiffrée.** Utilisez l’hôte, le port, l’autorité de certification et le mode TLS indiqués pour votre instance.
3. **Compte SQL.** Le compte doit être actif et disposer des droits nécessaires sur la base demandée.

Les <Link to="/console/iam/concepts">permissions de la Console</Link> permettent d’administrer le service. Pour ouvrir une session PostgreSQL, utilisez un compte SQL de l’instance.

### Compte principal et comptes applicatifs

La base initiale s’appelle `app`. Le compte principal `app_owner` permet de créer des schémas, des tables et des index dans les bases gérées de l’instance. Il ne dispose pas des privilèges de superutilisateur PostgreSQL.

Pour l’exécution courante, créez un compte par application et accordez-lui les droits nécessaires sur chaque base. **Lecture** permet de consulter les données. **Lecture/écriture** permet aussi de les insérer, de les modifier et de les supprimer. Ces deux profils ne permettent ni de créer une table ni de la vider avec `TRUNCATE`.

Les droits s’appliquent aussi aux tables que `app_owner` crée ensuite dans la base concernée, aussi bien dans `public` que dans les schémas créés par `app_owner`. Le profil **Lecture/écriture** permet également d’utiliser les séquences créées par ce compte, par exemple pour générer un identifiant lors d’une insertion.

## Sauvegarde et continuité

### Sauvegardes et période de restauration {/* #sauvegardes */}

Une sauvegarde automatique est programmée chaque jour entre **03 h 00 et 03 h 30 UTC**. Si une échéance est manquée, la sauvegarde peut être exécutée plus tard, en dehors de cette plage. Une sauvegarde complète est prévue chaque semaine, puis des sauvegardes différentielles les autres jours. La rétention est configurée à **sept jours**.

Entre deux sauvegardes, PostgreSQL enregistre les modifications dans son journal de transactions (WAL). Lors d’une restauration à un instant précis (*Point-in-Time Recovery*, ou PITR), le service repart d’une sauvegarde puis rejoue ce journal jusqu’à l’instant demandé.

La **période de restauration** affichée dans la Console indique les instants que vous pouvez sélectionner. Son début dépend des sauvegardes conservées et sa fin de l’archivage du journal. Une instance récente propose donc moins de sept jours d’historique.

La restauration crée une nouvelle instance avec l’offre, le gabarit, le volume et la version majeure de la source. Cette nouvelle instance est sauvegardée automatiquement, mais elle ne propose pas de période de restauration.

:::tip[Exemple]
Une suppression accidentelle a été validée à 14 h 12. Si la période proposée couvre 14 h 11, vous pouvez restaurer l’instance à 14 h 11, même si la sauvegarde quotidienne a été effectuée plusieurs heures auparavant. La copie conserve les données supprimées et exclut toutes les modifications intervenues après 14 h 11.
:::

Consultez le [tutoriel de restauration](./tutorials/postgresql/restauration.md).

### Perte du serveur ou maintenance d’une instance Solo {/* #panne-solo */}

En cas de perte du serveur, le service est rétabli à partir des sauvegardes. Toutes les bases de l’instance restent indisponibles pendant cette intervention, et les écritures postérieures au dernier instant récupérable peuvent être perdues. Une maintenance du moteur peut également interrompre les connexions : prévoyez la reconnexion automatique de vos applications.

### Bascule d’une instance Duo {/* #bascule */}

Lors d’une **bascule**, le second serveur devient le serveur principal. Vous choisissez le mode de bascule :

- **Automatique** (par défaut). Si le serveur principal est perdu et que le second est à jour, le second prend le relais sans intervention.
- **Manuelle**. En cas de perte du serveur principal, la bascule attend votre ordre. Vos bases restent indisponibles jusque-là. Cloud Temple peut toutefois basculer l’instance sans perte lors d’une maintenance annoncée, ou pour la protéger si son volume approche de la saturation.

| Situation | Conséquence |
| --- | --- |
| Le serveur principal est perdu, le second est à jour | Le second prend le relais, automatiquement ou sur votre ordre selon le mode choisi. Les écritures confirmées sont conservées. Si l’ancien serveur principal ne revient pas, Cloud Temple le recrée |
| Le serveur principal est perdu, le second est en retard ou son état ne peut pas être confirmé | Aucune bascule automatique, quel que soit le mode. Vous choisissez : attendre le retour du serveur principal, ou basculer en acceptant de perdre des écritures déjà confirmées. Vos bases restent indisponibles jusqu’à votre décision ou au retour du serveur |
| Le second serveur est perdu | Les écritures sont suspendues un court moment, puis reprennent sur le serveur principal seul. Cloud Temple recrée le second serveur |
| La zone qui porte l’accès réseau aux bases est perdue | Cloud Temple rétablit l’accès par une intervention manuelle. Vos bases restent inaccessibles jusque-là. Les données déjà répliquées sont conservées dans l’autre zone. Si le serveur principal est perdu lui aussi, les règles de bascule ci-dessus s’appliquent |
| Les deux serveurs sont perdus | Le service est rétabli à partir des sauvegardes, comme pour une instance Solo |

Après la perte d’un serveur, l’instance fonctionne avec une seule copie des données jusqu’au retour du second. Une nouvelle panne pendant cette période ne permet pas de bascule.

Après une bascule ou une intervention, le mode actif peut différer temporairement du mode que vous avez choisi. Si vous utilisez le mode manuel, vérifiez qu’il est de nouveau actif : d’ici là, une nouvelle panne peut déclencher une bascule automatique sans perte.

Une bascule coupe les connexions en cours. Vos applications se reconnectent avec les mêmes paramètres : prévoyez une reconnexion automatique et contrôlez les transactions dont le résultat est resté inconnu.

:::warning[Changer de mode pendant une panne]
Si votre instance attend votre ordre et que la bascule est possible sans perte, le passage en mode automatique la déclenche immédiatement. Si des écritures risquent d’être perdues, changer de mode ne suffit pas : votre accord explicite reste nécessaire.
:::

:::warning[Conserver la garantie sur les écritures]
Une session qui règle `synchronous_commit` sur `local` ou `off` n’attend plus la confirmation du second serveur. Ses dernières écritures peuvent être perdues lors d’une bascule, même si PostgreSQL les a confirmées. Conservez le réglage par défaut pour les données importantes.
:::

Consultez la [FAQ](./faq.md#duo) pour savoir comment reprendre les écritures après une bascule.

## Versions et cycle de vie

Vous choisissez la version majeure de PostgreSQL à la création : **18** ou **17**. Le formulaire affiche les versions proposées pour l’offre choisie. La restauration conserve la version majeure de la source. Pour passer de PostgreSQL 17 à PostgreSQL 18, créez une instance en version 18, puis [transférez-y vos bases](./tutorials/postgresql/restauration.md#transfert).

## Disponibilité du service

Cloud Temple s’engage sur une disponibilité de 99,5 % par mois civil, pour les offres Solo et Duo. Les modalités de mesure et les exclusions sont précisées dans vos conditions contractuelles.

## Responsabilités

Cloud Temple assure la maintenance du serveur et du moteur PostgreSQL, les sauvegardes automatiques et la remise en service en cas de perte d’un serveur. Sur une instance Duo, Cloud Temple recrée aussi le serveur perdu.

Vous choisissez le mode de bascule d’une instance Duo et décidez d’une bascule qui entraînerait une perte d’écritures. Vous gérez les sources autorisées, les comptes SQL et leurs droits, les schémas, les tables et les données. Surveillez l’espace disponible sur le volume partagé par vos bases.

## Réversibilité

Vous exportez vos bases à tout moment, de manière autonome, avec les outils standards de PostgreSQL et sans format propriétaire. Le tutoriel [Transférer les bases vers une autre instance](./tutorials/postgresql/restauration.md#transfert) décrit la procédure avec `pg_dump` et `pg_restore`. Les comptes SQL et leurs mots de passe ne font pas partie de l’export d’une base : recréez-les sur l’instance de destination.

La suppression d’une instance détruit aussi ses sauvegardes. Exportez vos données et vérifiez vos exports avant de la demander.

## Tarification

Le service est facturé à l’heure ; toute heure entamée est due. Le stockage d’une instance Duo est compté une seule fois, ses deux copies comprises. Pour les deux offres, les sauvegardes sont incluses jusqu’à deux fois le stockage alloué, après compression. Le volume supplémentaire est facturé séparément. Les tarifs sont publiés sur la page produit du site Cloud Temple :
[DBaaS PostgreSQL — tarifs](https://www.cloud-temple.com/produits/database-as-a-service-postgresql/).
