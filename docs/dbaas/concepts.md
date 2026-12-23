---
title: Concepts
description: Architecture, gabarits, limites, sauvegardes et sécurité de DBaaS PostgreSQL, offres Solo et Duo.
---

import Link from '@docusaurus/Link';

## Présentation

**DBaaS** (*Database as a Service*) fournit des instances PostgreSQL que vous créez et administrez depuis la Console Cloud Temple. Le serveur, le moteur et les sauvegardes sont exploités par Cloud Temple. Vous gérez vos bases, vos données et les accès de vos applications.

Le service s’adresse aux équipes qui utilisent PostgreSQL sans vouloir en assurer l’exploitation. L’offre **Solo** convient notamment au développement, à la recette et aux applications qui tolèrent une interruption.

Une **instance** est la ressource que vous créez, configurez et supprimez dans la Console. Elle peut héberger plusieurs bases. L’**offre** définit le nombre de serveurs et leur répartition entre les zones de disponibilité.

## Avantages

| Avantage | Description |
| --- | --- |
| Exploitation prise en charge | La maintenance du serveur et du moteur PostgreSQL est assurée par le service |
| Dimensionnement en deux choix | À la création, vous choisissez le gabarit et le volume de stockage indépendamment l’un de l’autre |
| Retour à un instant précis | Vous retrouvez les données telles qu’elles étaient à un instant choisi, y compris entre deux sauvegardes quotidiennes |
| Accès maîtrisés | Vous choisissez les adresses autorisées à se connecter et les droits de chaque compte sur chaque base |
| Outils standards | Vos clients, pilotes et outils PostgreSQL habituels se connectent sans composant propriétaire |

## Fonctionnalités

Le moteur proposé est **PostgreSQL**. Depuis la Console, vous pouvez :

- créer et supprimer une instance, ses bases et ses comptes SQL ;
- accorder un profil **Lecture** ou **Lecture/écriture** à un compte, base par base ;
- modifier les adresses autorisées à se connecter ;
- restaurer une instance à un instant précis, dans une nouvelle instance ;
- consulter les métriques et les activités de l’instance.

Chaque réglage s’applique à l’instance entière ou à une base :

| Réglage | Portée | Exemple |
| --- | --- | --- |
| Zone de disponibilité | Instance | Une zone pour Solo, deux zones distinctes pour Duo |
| Gabarit et stockage | Toutes les bases | Deux bases se partagent le volume choisi à la création |
| Sources autorisées | Toutes les connexions à l’instance | Autoriser la sortie Internet de votre application |
| Droits SQL | Compte et base | Accorder la lecture sur une base et la lecture/écriture sur une autre |
| Restauration | Instance entière | Retrouver toutes les bases au même instant dans une nouvelle instance |

## Architecture

Une instance Solo repose sur un seul serveur, placé dans une zone de disponibilité. Le **gabarit** détermine le nombre de processeurs virtuels et la mémoire de ce serveur. Le **stockage** détermine l’espace disponible pour l’ensemble des bases. Ajouter une base sur une instance existante ne lui réserve ni mémoire ni volume séparé.

Vos applications se connectent par Internet, en TLS, avec le nom DNS et le port propres à l’instance. Seules les adresses que vous autorisez peuvent ouvrir une connexion.

### Offres PostgreSQL {/* #offres */}

**Solo** héberge vos bases sur un seul serveur. En cas de panne, elles peuvent rester indisponibles pendant la remise en service.

**Duo (pilote)** réunit deux serveurs dans une même instance. Le serveur principal reçoit les écritures et les réplique sur le second serveur. Pendant le pilote, la bascule est manuelle. Si le serveur principal devient indisponible, contactez le support Cloud Temple pour évaluer la bascule avec l’équipe du pilote. Si le second serveur n’est pas à jour, les écritures non répliquées risquent d’être perdues.

Une suppression accidentelle de données est également répliquée. Pour retrouver les données à un instant antérieur, utilisez la restauration à un instant précis lorsque la Console propose une période de restauration.

## Régions et zones de disponibilité

DBaaS PostgreSQL est disponible dans la région **FR1**. Les données sont hébergées en France.

À la création, vous choisissez une zone de disponibilité parmi celles proposées ou vous laissez **Automatique** : le service sélectionne alors une zone pour Solo et deux zones distinctes pour Duo. La zone d’une instance ne change pas après sa création.

Si vous choisissez vous-même les zones d’une Duo, indiquez deux zones différentes proposées dans le catalogue. Le placement automatique détermine où les serveurs sont créés. Pendant le pilote Duo, la bascule reste manuelle.

Consultez les [concepts des régions et des zones de disponibilité](../additional_content/concepts_regional.md).

## Caractéristiques techniques

### Gabarits PostgreSQL Solo et Duo {/* #gabarits */}

Le gabarit fixe les ressources de chaque serveur. Une instance Duo M dispose de deux serveurs de 2 vCPU et 4 Gio chacun. Les requêtes de votre application s’exécutent sur le serveur principal.

| Solo | Duo (pilote) | vCPU par serveur | Mémoire par serveur |
| --- | --- | --- | --- |
| Solo S | — | 1 | 2 Gio |
| Solo M | Duo M | 2 | 4 Gio |
| Solo L | Duo L | 2 | 8 Gio |
| Solo XL | Duo XL | 4 | 16 Gio |
| Solo 2XL | Duo 2XL | 8 | 32 Gio |
| Solo 4XL | Duo 4XL | 16 | 64 Gio |
| Solo 8XL | Duo 8XL | 32 | 128 Gio |

Sur une Duo de 100 Gio, chaque serveur conserve une copie des mêmes données. Vous disposez de 100 Gio pour vos bases. Vérifiez les offres accessibles à votre organisation dans le catalogue.

Si votre application a besoin de plus de mémoire, le gabarit L offre deux fois plus de mémoire que le M avec le même nombre de vCPU. Le gabarit XL est le premier à proposer plus de deux vCPU.

### Stockage

Vous choisissez le volume indépendamment du gabarit. Le catalogue propose de 5 à 1 024 Gio, par pas de 1 Gio, à l’exception de 32 Gio. La création est refusée si la capacité disponible est insuffisante au moment de la demande.

### Limites

| Élément | Limite |
| --- | --- |
| Gabarit, stockage, zone et version majeure | Non modifiables après la création de l’instance |
| Sources autorisées | De 1 à 16 plages IPv4 au format CIDR par instance. IPv6 et `0.0.0.0/0` ne sont pas acceptés |
| Accès réseau | Par Internet uniquement, sans point d’accès privé |
| Connexions simultanées | Nombre limité par instance : dimensionnez les pools de connexions de vos applications au plus juste |
| Nom d’une instance | 128 caractères au plus. Le nom d’une instance supprimée reste réservé |
| Nom d’une base ou d’un compte | 63 caractères au plus. Les préfixes `pg_` et `dbaas_` sont refusés |
| Droits d’un compte secondaire | 16 bases au plus |
| Sauvegardes | Automatiques uniquement, avec une rétention configurée à sept jours |
| Instance créée par restauration | Ne peut pas être restaurée à son tour à un instant précis |
| Privilèges PostgreSQL | Pas de compte superutilisateur |

Pour changer de gabarit ou de volume, consultez la [FAQ](./faq.md#capacite).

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

### Sauvegardes et période de restauration (PostgreSQL Solo)

Une sauvegarde automatique démarre chaque jour entre **03 h 00 et 03 h 30 UTC**. Une sauvegarde complète est prévue chaque semaine, puis des sauvegardes différentielles les autres jours. La rétention est configurée à **sept jours**.

Entre deux sauvegardes, PostgreSQL enregistre les modifications dans son journal de transactions (WAL). Lors d’une restauration à un instant précis (*Point-in-Time Recovery*, ou PITR), le service repart d’une sauvegarde puis rejoue ce journal jusqu’à l’instant demandé.

La **période de restauration** affichée dans la Console indique les instants que vous pouvez sélectionner. Son début dépend des sauvegardes conservées et sa fin de l’archivage du journal. Une instance récente propose donc moins de sept jours d’historique.

La restauration crée une nouvelle instance avec le gabarit, le volume et la version majeure de la source. Cette nouvelle instance est sauvegardée automatiquement, mais elle ne propose pas de période de restauration.

:::tip[Exemple]
Une suppression accidentelle a été validée à 14 h 12. Si la période proposée couvre 14 h 11, vous pouvez restaurer l’instance à 14 h 11, même si la sauvegarde quotidienne a été effectuée plusieurs heures auparavant. La copie conserve les données supprimées et exclut toutes les modifications intervenues après 14 h 11.
:::

Consultez le [tutoriel de restauration](./tutorials/postgresql/restauration.md).

### Perte du serveur ou maintenance

En cas de perte du serveur d’une instance Solo, le service est rétabli à partir des sauvegardes. Toutes les bases de l’instance restent indisponibles pendant cette intervention, et les écritures postérieures au dernier instant récupérable peuvent être perdues. Une maintenance du moteur peut également interrompre les connexions : prévoyez la reconnexion automatique de vos applications.

## Versions et cycle de vie

Vous choisissez la version majeure de PostgreSQL à la création : **18** ou **17**. La restauration conserve la version majeure de la source. Pour changer de version majeure, créez une instance dans la version voulue et transférez-y vos données par [export et import](./tutorials/postgresql/restauration.md#une-base).

## Disponibilité du service

L’objectif de disponibilité de l’offre Solo est de 99,5 %, mesuré sur un mois civil.

## Responsabilités

Cloud Temple assure la maintenance du serveur et du moteur PostgreSQL, les sauvegardes automatiques et la remise en service en cas de perte du serveur.

Vous gérez les sources autorisées, les comptes SQL et leurs droits, les schémas, les tables et les données. Surveillez l’espace disponible sur le volume partagé par vos bases.

## Réversibilité

Vous exportez vos bases à tout moment, de manière autonome, avec les outils standards de PostgreSQL et sans format propriétaire. Le tutoriel [Récupérer une seule base](./tutorials/postgresql/restauration.md#une-base) donne un exemple avec `pg_dump` et `pg_restore`. Les comptes SQL et leurs mots de passe ne font pas partie de l’export d’une base : recréez-les sur l’instance de destination.

La suppression d’une instance détruit aussi ses sauvegardes. Exportez vos données et vérifiez vos exports avant de la demander.

## Tarification

Le service est facturé à l’heure ; toute heure entamée est due. Les tarifs sont publiés sur la page produit du site Cloud Temple :
[DBaaS PostgreSQL — tarifs](https://www.cloud-temple.com/produits/database-as-a-service-postgresql/).
