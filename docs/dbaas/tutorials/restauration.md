---
title: Restaurer une instance
description: Choisissez un instant de restauration, comparez la copie à la source et récupérez les données utiles.
---

import fiche from '@site/docs/dbaas/images/dbaas_fiche_001.png';
import restauration from '@site/docs/dbaas/images/dbaas_restauration_001.png';

# Restaurer PostgreSQL à un instant choisi

La restauration crée une **nouvelle instance** avec toutes les bases dans leur état à l’instant choisi. L’instance source reste disponible et continue de recevoir les écritures de vos applications.

Les identifiants, les adresses et les paramètres de connexion visibles dans les captures sont fictifs. Utilisez ceux de vos instances.

Un import a écrasé votre catalogue de produits à 16 h 59 UTC. Vous voulez retrouver les prix précédents sans interrompre les ventes. Il vous suffit d’une instance existante avec une période de restauration qui couvre l’instant voulu. Choisissez un instant après la dernière modification à conserver et avant l’import.

:::warning[Avant de valider]
La nouvelle instance reprend le gabarit et le volume de la source. Elle est facturée séparément jusqu’à sa suppression. Si vous souhaitez uniquement récupérer une base, prévoyez un export depuis cette nouvelle instance.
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

Si le service ne peut pas restaurer l’instant choisi, il supprime automatiquement la nouvelle instance. Son nom reste réservé.

## Vérifier la copie

Ouvrez une connexion en lecture sur la copie avec les [paramètres TLS de cette instance](../quickstart.md#connexion). Dans `psql`, utilisez `\conninfo` pour vérifier l’hôte, le port et la base avant toute manipulation.

Dans notre exemple, comparez le prix d’un produit modifié par l’import sur la source et sur la copie. La copie doit afficher l’ancien prix. Vérifiez aussi qu’une modification antérieure à l’instant choisi est présente.

Si vous voulez corriger uniquement les prix, exportez les références et les prix depuis la copie. Vérifiez les changements intervenus depuis l’import avant d’appliquer la correction sur la source. [Supprimez la copie](../tutorials.md#suppression) après validation.

## Récupérer une seule base {/* #une-base */}

Supposons que l’instance héberge `commandes` et `facturation`. Seule la base `commandes` doit revenir à un état antérieur.

1. Restaurez l’instance à l’instant voulu et vérifiez le contenu de `commandes` sur la copie.
2. Exportez uniquement cette base avec [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) au format personnalisé.
3. Sur l’instance de destination, créez une base vide sous un autre nom, par exemple `commandes_recuperees`. Importez-y l’archive avec [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) en utilisant le compte principal. Si les rôles d’origine sont absents, utilisez les options `--no-owner` et `--no-acl`, puis attribuez les droits depuis la Console.
4. Vérifiez les données et les droits. Décidez du traitement des écritures intervenues depuis l’instant restauré avant de rediriger l’application.

La base `facturation` d’origine reste à jour. Lorsque vous n’avez plus besoin de la copie temporaire, supprimez-la.
