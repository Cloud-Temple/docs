---
title: Concepts
description: Découvrez DBaaS, les offres PostgreSQL Solo et Duo et les ressources partagées par les bases d’une instance.
---

import Link from '@docusaurus/Link';

# Comprendre une instance DBaaS

## Présentation

Une **instance** est la ressource que vous créez, configurez et supprimez dans la Console. Le **moteur** détermine comment vos applications accèdent aux données. L’**offre** définit le nombre de serveurs et leur répartition entre les zones de disponibilité.

## Avantages

Vous choisissez le gabarit et le stockage indépendamment. Les sauvegardes automatiques permettent de retrouver les données à un instant précis, y compris entre deux sauvegardes quotidiennes.

## Fonctionnalités

Le seul moteur disponible actuellement est **PostgreSQL**. Les réglages ci-dessous s’appliquent à l’instance ou à chacune de ses bases.

| Réglage | Portée | Exemple |
| --- | --- | --- |
| Zone de disponibilité | Instance | Une zone pour Solo, deux zones distinctes pour Duo |
| Gabarit et stockage | Toutes les bases | Deux bases se partagent le volume choisi à la création |
| Sources autorisées | Toutes les connexions à l’instance | Autoriser la sortie Internet de votre application |
| Droits SQL | Compte et base | Accorder la lecture sur une base et la lecture/écriture sur une autre |
| Restauration | Instance entière | Retrouver toutes les bases au même instant dans une nouvelle instance |

## Architecture

Le **gabarit** détermine le nombre de processeurs virtuels et la mémoire du serveur. Le **stockage** détermine l’espace disponible pour l’ensemble des bases. Ajouter une base sur une instance existante ne lui réserve ni mémoire ni volume séparé.

### Offres PostgreSQL {/* #offres */}

**Solo** héberge vos bases sur un seul serveur. En cas de panne, elles peuvent rester indisponibles pendant la remise en service. Cette offre convient notamment au développement, à la recette et aux applications qui tolèrent une interruption.

**Duo (pilote)** réunit deux serveurs dans une même instance. Le serveur principal reçoit les écritures et les réplique sur le second serveur. Pendant le pilote, la bascule est manuelle. Si le serveur principal devient indisponible, contactez le support Cloud Temple pour évaluer la bascule avec l’équipe du pilote. Si le second serveur n’est pas à jour, les écritures non répliquées risquent d’être perdues.

Une suppression accidentelle de données est également répliquée. Pour retrouver les données à un instant antérieur, utilisez la restauration à un instant précis lorsque la Console propose une période de restauration.

## Régions et zones de disponibilité

Avec le placement automatique, le service choisit une zone pour Solo et deux zones distinctes pour Duo. Si vous choisissez vous-même les zones d’une Duo, indiquez deux zones différentes proposées dans le catalogue. Le placement automatique détermine où les serveurs sont créés. Pendant le pilote Duo, la bascule reste manuelle.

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

Vous choisissez le volume indépendamment du gabarit. Sur une Duo de 100 Gio, chaque serveur conserve une copie des mêmes données. Vous disposez de 100 Gio pour vos bases. Vérifiez les offres accessibles à votre organisation dans le catalogue.

Pour chaque gabarit, vous pouvez choisir un volume de 5 à 1 024 Gio par pas de 1 Gio. La taille de 32 Gio est exclue.

Si votre application a besoin de plus de mémoire, le gabarit L offre deux fois plus de mémoire que le M avec le même nombre de vCPU. Le gabarit XL est le premier à proposer plus de deux vCPU.

### Sauvegardes et période de restauration (PostgreSQL Solo)

Une sauvegarde automatique est planifiée chaque jour entre **03 h 00 et 03 h 30 UTC**. Une sauvegarde complète est prévue chaque semaine, puis des sauvegardes différentielles les autres jours. La rétention est configurée à **sept jours**.

Entre deux sauvegardes, PostgreSQL enregistre les modifications dans son journal de transactions (WAL). Lors d’une restauration à un instant précis (*Point-in-Time Recovery*, ou PITR), le service repart d’une sauvegarde puis rejoue ce journal jusqu’à l’instant demandé.

La **période de restauration** affichée dans la Console indique les instants que vous pouvez sélectionner. Son début dépend des sauvegardes conservées et sa fin de l’archivage du journal. Une instance récente peut donc proposer moins de sept jours d’historique.

:::tip[Exemple]
Une suppression accidentelle a été validée à 14 h 12. Si la période proposée couvre 14 h 11, vous pouvez restaurer l’instance à 14 h 11, même si la sauvegarde quotidienne a été effectuée plusieurs heures auparavant. La copie conserve les données supprimées et exclut toutes les modifications intervenues après 14 h 11.
:::

Consultez le [tutoriel de restauration](./tutorials/postgresql/restauration.md).

## Sécurité et conformité

### Trois conditions pour accéder aux données

1. **Réseau.** L’adresse IPv4 publique de sortie du client SQL doit appartenir à une plage autorisée sur l’instance. Si le client passe par une passerelle, c’est l’adresse après traduction d’adresse (NAT) qui compte.
2. **Connexion chiffrée.** Utilisez l’hôte, le port, l’autorité de certification et le mode TLS indiqués pour votre instance.
3. **Compte SQL.** Le compte doit être actif et disposer des droits nécessaires sur la base demandée.

Les <Link to="/console/iam/concepts">permissions de la Console</Link> permettent d’administrer le service. Pour ouvrir une session PostgreSQL, utilisez un compte SQL de l’instance.

### Compte principal et comptes applicatifs (PostgreSQL)

La base initiale s’appelle `app`. Le compte principal `app_owner` permet de créer des schémas, des tables et des index dans les bases gérées de l’instance. Il ne dispose pas des privilèges de superutilisateur PostgreSQL.

Pour l’exécution courante, créez un compte par application et accordez-lui les droits nécessaires sur chaque base. **Lecture** permet de consulter les données. **Lecture/écriture** permet aussi de les insérer, de les modifier et de les supprimer. Ces deux profils ne permettent pas de créer une table.

Les droits s’appliquent aussi aux tables que `app_owner` crée ensuite dans la base concernée, aussi bien dans `public` que dans les schémas créés par `app_owner`. Le profil **Lecture/écriture** permet également d’utiliser les séquences créées par ce compte, par exemple pour générer un identifiant lors d’une insertion.

## Responsabilités

Cloud Temple assure la maintenance du serveur et du moteur PostgreSQL, les sauvegardes automatiques et la remise en service en cas de perte du serveur.

Vous gérez les sources autorisées, les comptes SQL et leurs droits, les schémas, les tables et les données. Surveillez l’espace disponible sur le volume partagé par vos bases.
