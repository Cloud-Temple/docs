---
title: Concepts
description: Distinguez l’instance PostgreSQL Solo, ses bases, les accès SQL et la période de restauration.
---

import Link from '@docusaurus/Link';

# Comprendre une instance PostgreSQL Solo

## Présentation

Une instance PostgreSQL Solo héberge une ou plusieurs bases sur un seul serveur. Elle convient aux environnements de développement et de recette ainsi qu’aux applications qui peuvent tolérer une interruption de service.

## Avantages

Vous choisissez le gabarit et le stockage indépendamment. Les sauvegardes automatiques permettent de retrouver les données à un instant précis, y compris entre deux sauvegardes quotidiennes.

## Fonctionnalités

| Réglage | Portée | Exemple |
| --- | --- | --- |
| Zone de disponibilité | Instance | Choisir une zone proposée ou laisser le placement automatique |
| Gabarit et stockage | Toutes les bases | Deux bases se partagent le volume choisi à la création |
| Sources autorisées | Toutes les connexions à l’instance | Autoriser la sortie Internet de votre application |
| Droits SQL | Compte et base | Accorder la lecture sur une base et la lecture/écriture sur une autre |
| Restauration | Instance entière | Retrouver toutes les bases au même instant dans une nouvelle instance |

## Architecture

Le **gabarit** détermine le nombre de processeurs virtuels et la mémoire du serveur. Le **stockage** détermine l’espace disponible pour l’ensemble des bases. Ajouter une base sur une instance existante ne lui réserve ni mémoire ni volume séparé.

L’offre Solo utilise un seul serveur. Elle ne dispose pas d’un second serveur prêt à prendre le relais. Une interruption du serveur peut donc rendre toutes ses bases indisponibles.

## Régions et zones de disponibilité

Chaque instance Solo réside dans une seule zone de disponibilité. À la création, choisissez une zone parmi celles proposées dans la Console ou sélectionnez **Automatique** pour laisser le service choisir la zone.

## Caractéristiques techniques

### Gabarits PostgreSQL Solo {/* #gabarits */}

Pour les sept gabarits, vous choisissez séparément la taille du volume. Consultez le formulaire de création pour vérifier les gabarits proposés à votre organisation dans la zone souhaitée.

| Gabarit | vCPU | Mémoire |
| --- | --- | --- |
| Solo S | 1 | 2 Gio |
| Solo M | 2 | 4 Gio |
| Solo L | 2 | 8 Gio |
| Solo XL | 4 | 16 Gio |
| Solo 2XL | 8 | 32 Gio |
| Solo 4XL | 16 | 64 Gio |
| Solo 8XL | 32 | 128 Gio |

Pour chaque gabarit, vous pouvez choisir un volume de 5 à 1 024 Gio par pas de 1 Gio. La taille de 32 Gio est exclue.

Si votre application a besoin de plus de mémoire, le gabarit L offre deux fois plus de mémoire que le M avec le même nombre de vCPU. Le gabarit XL est le premier à proposer plus de deux vCPU.

### Sauvegardes et période de restauration

Une sauvegarde automatique est planifiée chaque jour entre **03 h 00 et 03 h 30 UTC**. Une sauvegarde complète est prévue chaque semaine, puis des sauvegardes différentielles les autres jours. La rétention est configurée à **sept jours**.

Entre deux sauvegardes, PostgreSQL enregistre les modifications dans son journal de transactions (WAL). Lors d’une restauration à un instant précis (*Point-in-Time Recovery*, ou PITR), le service repart d’une sauvegarde puis rejoue ce journal jusqu’à l’instant demandé.

La **période de restauration** affichée dans la Console indique les instants que vous pouvez sélectionner. Son début dépend des sauvegardes conservées et sa fin de l’archivage du journal. Une instance récente peut donc proposer moins de sept jours d’historique.

:::tip[Exemple]
Une suppression accidentelle a été validée à 14 h 12. Si la période proposée couvre 14 h 11, vous pouvez restaurer l’instance à 14 h 11, même si la sauvegarde quotidienne a été effectuée plusieurs heures auparavant. La copie conserve les données supprimées et exclut toutes les modifications intervenues après 14 h 11.
:::

Consultez le [tutoriel de restauration](./tutorials/restauration.md).

## Sécurité et conformité

### Trois conditions pour accéder aux données

1. **Réseau.** L’adresse IPv4 publique de sortie du client SQL doit appartenir à une plage autorisée sur l’instance. Si le client passe par une passerelle, c’est l’adresse après traduction d’adresse (NAT) qui compte.
2. **Connexion chiffrée.** Le client vérifie le certificat du serveur et son nom d’hôte avec les paramètres fournis pour l’instance.
3. **Compte SQL.** Le compte doit être actif et disposer des droits nécessaires sur la base demandée.

Les <Link to="/console/iam">permissions de la Console</Link> permettent d’administrer le service. Pour ouvrir une session PostgreSQL, utilisez un compte SQL de l’instance.

### Compte principal et comptes applicatifs

La base initiale s’appelle `app`. Le compte principal `app_owner` permet de créer des schémas, des tables et des index dans les bases gérées de l’instance. Il ne dispose pas des privilèges de superutilisateur PostgreSQL.

Pour l’exécution courante, créez un compte par application et accordez-lui les droits nécessaires sur chaque base. **Lecture** permet de consulter les données. **Lecture/écriture** permet aussi de les insérer, de les modifier et de les supprimer. Ces deux profils ne permettent pas de créer une table.

## Responsabilités

Cloud Temple assure la maintenance du serveur et du moteur PostgreSQL, les sauvegardes automatiques et la remise en service en cas de perte du serveur.

Vous gérez les sources autorisées, les comptes SQL et leurs droits, les schémas, les tables et les données. Surveillez l’espace disponible sur le volume partagé par vos bases.
