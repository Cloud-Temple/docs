---
slug: /dbaas/tutorials/restauration
title: Restaurer une instance PostgreSQL
sidebar_label: Restauration
description: Choisir la date et l’heure
---

import fiche from '@site/docs/dbaas/images/dbaas_fiche_001.png';
import restauration from '@site/docs/dbaas/images/dbaas_restauration_001.png';

# Restaurer PostgreSQL à un instant choisi

La restauration crée une **nouvelle instance** avec toutes les bases dans leur état à l’instant choisi. L’instance source reste disponible et continue de recevoir les écritures de vos applications.

Les identifiants, les adresses et les paramètres de connexion visibles dans les captures sont fictifs. Utilisez ceux de vos instances.

Un import a écrasé votre catalogue de produits à 16 h 59 UTC. Vous voulez retrouver les prix précédents sans interrompre les ventes. Il vous suffit d’une instance existante avec une période de restauration qui couvre l’instant voulu. Choisissez un instant après la dernière modification à conserver et avant l’import.

:::warning[Avant de valider]
La nouvelle instance reprend l’offre, le gabarit et le volume de la source : restaurer une Duo crée une autre Duo. Elle est facturée séparément jusqu’à sa suppression. Si vous souhaitez uniquement récupérer une base, prévoyez un export depuis cette nouvelle instance.

Une instance créée par restauration ne propose pas de période de restauration : vous ne pouvez pas la restaurer à son tour. Si vous comptez y basculer vos applications, lisez d’abord [Reconnecter une application à la copie](#reconnexion).
:::

## Choisir la date de récupération

Sur l’instance source, ouvrez **Informations → Sauvegarde**. Vérifiez la **Période de restauration** et le fuseau horaire affiché.

<img src={fiche} alt="Période de restauration et bouton Restaurer dans la fiche de la source" loading="lazy" />

Cliquez sur **Restaurer**. Sélectionnez une date et une heure dans la période proposée. Si vos journaux sont en UTC, convertissez l’heure de l’incident dans le fuseau du navigateur.

Dans cet exemple, nous restaurons `commandes-exemple` à 16 h 58 UTC, soit 17 h 58 à Paris le 16 décembre. Choisissez un nom inédit pour la copie, par exemple `commandes-copie`. Vérifiez les sources autorisées proposées, en particulier si vous réservez la restauration à une équipe de récupération.

<img src={restauration} alt="Restauration à 17 h 58 à Paris dans une nouvelle instance commandes-copie" loading="lazy" />

Relisez la date, l’heure et le fuseau dans le récapitulatif. Confirmez et suivez l’activité de restauration.

Lorsque la nouvelle instance affiche **En fonctionnement**, ouvrez sa fiche. Utilisez ses propres paramètres de connexion et obtenez le mot de passe de son compte principal depuis **Comptes**.

Sur **la nouvelle instance**, renouvelez le mot de passe de chaque compte SQL secondaire avant de le réutiliser. Vérifiez les données attendues avant de modifier la configuration de vos applications.

Si le service confirme que l’instant choisi ne peut pas être restauré, il supprime automatiquement la nouvelle instance. Son nom reste réservé. Si le résultat est encore en cours de vérification, consultez l’activité et la liste des instances avant de relancer une demande. Si la situation persiste, contactez le support.

## Vérifier la copie

Ouvrez une connexion en lecture sur la copie avec les [paramètres TLS de cette instance](./quickstart.md#connexion). Dans `psql`, utilisez `\conninfo` pour vérifier l’hôte, le port et la base avant toute manipulation.

Dans notre exemple, comparez le prix d’un produit modifié par l’import sur la source et sur la copie. La copie doit afficher l’ancien prix. Vérifiez aussi qu’une modification antérieure à l’instant choisi est présente.

Si vous voulez corriger uniquement les prix, exportez les références et les prix depuis la copie. Vérifiez les changements intervenus depuis l’import avant d’appliquer la correction sur la source.

## Reconnecter une application à la copie {/* #reconnexion */}

Si vous récupérez [une seule base](#une-base), passez directement à la section suivante. Pour utiliser la copie à la place de l’instance d’origine, vérifiez d’abord toutes les bases concernées. Les écritures effectuées sur la source après l’instant choisi ne sont pas transférées automatiquement.

:::warning[La copie ne propose pas de retour à un instant choisi]
La copie est sauvegardée automatiquement, mais vous ne pouvez pas la restaurer à un instant antérieur. Une erreur commise après la bascule ne peut donc pas être annulée par une restauration.

Pour conserver cette possibilité, importez les données récupérées dans l’instance d’origine ou dans une nouvelle instance créée depuis le formulaire. Pour l’instance d’origine, suivez [Récupérer une seule base](#une-base) pour chaque base. Pour une nouvelle instance, suivez [Transférer des données récupérées](#transfert-copie).

Si vous utilisez la copie, exportez régulièrement ses bases avec `pg_dump`. Un export contient uniquement les données présentes au moment où il est réalisé.
:::

1. Vérifiez les sources autorisées et les droits du compte applicatif sur la copie. Depuis le réseau de l’application, ouvrez une nouvelle connexion avec l’hôte, le port, les paramètres TLS et le mot de passe de la copie. Contrôlez les données avec ce compte. Pour une instance Duo, vérifiez aussi le [mode de bascule](../../concepts.md#bascule) de la copie et modifiez-le si nécessaire.
2. Suspendez les écritures sur la source et traitez les modifications à conserver depuis l’instant choisi. Mettez à jour la configuration de chaque application et renouvelez les connexions de ses pools. Avant de reprendre les écritures, vérifiez qu’aucune application n’écrit encore sur la source.

## Récupérer une seule base {/* #une-base */}

Supposons que l’instance héberge `commandes` et `facturation`. Seule la base `commandes` doit revenir à un état antérieur.

:::warning
Avant l’import, vérifiez dans **Métriques** l’espace disponible sur le volume de destination. Prévoyez de la place pour les données, les index et les fichiers temporaires. La taille de l’archive compressée ne suffit pas pour estimer ce besoin. Si l’espace est insuffisant, utilisez une autre instance pour éviter de saturer le volume partagé avec `facturation`.
:::

1. Restaurez l’instance à l’instant voulu et vérifiez le contenu de `commandes` sur la copie.
2. Exportez uniquement cette base avec [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) au format personnalisé.
3. Sur l’instance de destination, créez une base vide sous un autre nom, par exemple `commandes_recuperees`. Importez-y l’archive avec [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) en utilisant le compte principal. Si les rôles d’origine sont absents, utilisez les options `--no-owner` et `--no-acl`, puis attribuez les droits depuis la Console.
4. Vérifiez les données et les droits. Avant la bascule, suspendez les écritures sur la base concernée et reportez les modifications à conserver depuis l’instant restauré.
5. Mettez à jour la configuration des applications et renouvelez leurs connexions. Vérifiez qu’elles utilisent la nouvelle base avant de reprendre les écritures.

La base `facturation` d’origine reste à jour.

### Exemple avec pg_dump et pg_restore {/* #pg-dump */}

Dans cet exemple, vous exportez `commandes` depuis **la copie restaurée**. Vous importez ensuite l’archive dans `commandes_recuperees`, une base vide créée dans la Console sur **l’instance d’origine**. Les deux bases existantes restent en place.

Utilisez les outils clients de la même version majeure que le serveur. Dans un répertoire privé, remplacez les valeurs entre chevrons par les [paramètres de connexion](./quickstart.md#connexion) de chaque instance, y compris le mode SSL : il peut différer entre une Solo et une Duo. Saisissez le mot de passe de son compte principal à l’invite.

```bash
umask 077
pg_dump --format=custom --file=commandes.dump \
  --dbname="host=<copy-host> port=<copy-port> dbname=commandes user=app_owner sslmode=<copy-sslmode> sslrootcert=<copy-ca> channel_binding=require"

pg_restore --single-transaction --no-owner --no-acl \
  --dbname="host=<original-host> port=<original-port> dbname=commandes_recuperees user=app_owner sslmode=<original-sslmode> sslrootcert=<original-ca> channel_binding=require" \
  commandes.dump
```

L’import s’exécute dans une seule transaction. Les objets appartiennent à `app_owner` et les droits d’origine ne sont pas repris. Vérifiez que `commandes_recuperees` contient les valeurs antérieures à l’incident et que `facturation` conserve ses écritures plus récentes. Réattribuez les droits nécessaires avant de connecter l’application. Protégez l’archive, qui contient les données de la base.

Si une colonne utilise une séquence, vérifiez qu’une nouvelle insertion génère un identifiant unique. Après une restauration, la séquence peut avoir avancé au-delà du dernier identifiant présent dans la table. Un écart dans la numérotation ne suffit pas à conclure à une perte de lignes.

## Transférer les bases vers une autre instance {/* #transfert */}

Suivez cette procédure pour changer d’offre, de gabarit ou de volume, ou pour passer de PostgreSQL 17 à PostgreSQL 18. L’export part de **l’instance active**, sans restauration préalable : une copie restaurée ne contient pas les écritures effectuées après l’instant choisi.

1. Créez l’instance de destination avec la configuration voulue. La base `app` y est déjà présente. Créez les autres bases, puis les comptes SQL et leurs droits.
2. Faites un premier essai d’export et d’import sans interrompre vos applications. Importez dans des bases temporaires, sous d’autres noms, pour laisser vides les bases définitives. Vérifiez ainsi les paramètres de connexion des deux instances. Mesurez la durée, vérifiez les données, puis supprimez ces bases temporaires.
3. Suspendez les écritures de toutes les applications sur l’instance active. Vérifiez qu’aucune session n’écrit encore.
4. Exportez chaque base depuis l’instance active et importez-la dans la base vide correspondante, avec les commandes de l’[exemple précédent](#pg-dump). Pour passer de PostgreSQL 17 à 18, utilisez `pg_dump` et `pg_restore` en version 18. La compatibilité d’un export de PostgreSQL 18 avec PostgreSQL 17 n’est pas garantie.
5. Contrôlez les données et testez une connexion avec chaque compte applicatif. Mettez à jour la configuration des applications, renouvelez leurs connexions, puis reprenez les écritures sur la destination.

Conservez l’ancienne instance jusqu’à la fin de vos vérifications. Elle reste facturée jusqu’à sa suppression.

### Transférer des données récupérées {/* #transfert-copie */}

Si vous repartez d’une copie restaurée, préparez la destination et faites l’essai comme aux étapes 1 et 2, en exportant depuis la copie. Procédez ensuite dans cet ordre :

1. Suspendez les écritures sur l’instance que vos applications utilisent, qu’il s’agisse de l’instance d’origine ou de la copie. Vérifiez qu’aucune session n’écrit encore.
2. Exportez les bases depuis la copie et importez-les dans les bases vides de la destination.
3. Si vos applications utilisent encore l’instance d’origine, identifiez les écritures à conserver depuis l’instant choisi et reportez-les sur la destination. La copie ne les contient pas.
4. Contrôlez les données et les droits. Attendez que la période de restauration s’affiche sur la destination.
5. Mettez à jour la configuration des applications, renouvelez leurs connexions, puis reprenez les écritures sur la destination.

## Après la récupération

Si vous avez besoin de revenir à un instant antérieur à la création de la copie, conservez la source et surveillez sa période de restauration. Les instants les plus anciens en sortent progressivement. La source ne contient pas les écritures effectuées sur la copie. Supprimer la source supprime aussi son historique de restauration. Un export ne permet de retrouver que les données qu’il contient.

Si la copie servait uniquement à extraire des données, [supprimez la copie temporaire](./administration.md#suppression) après validation de l’import. Si vos applications utilisent désormais la copie, conservez-la et exportez régulièrement ses bases. Vérifiez le nom de l’instance et les connexions de chaque application avant toute suppression.
