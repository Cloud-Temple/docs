---
title: Restaurer une instance
description: Choisissez un instant de restauration, comparez la copie à la source et récupérez les données utiles.
---

import fiche from '@site/docs/dbaas/images/dbaas_fiche_001.png';
import restauration from '@site/docs/dbaas/images/dbaas_restauration_001.png';

# Restaurer PostgreSQL à un instant choisi

La restauration crée une **nouvelle instance** avec toutes les bases dans leur état à l’instant choisi. L’instance source reste disponible et continue de recevoir les écritures de vos applications.

Les identifiants, les adresses et les paramètres de connexion visibles dans les captures sont fictifs. Utilisez ceux de vos instances.

Pour reproduire cet exercice, utilisez la table créée avec [psql](./commandes.md) ou [SQLAlchemy](./sqlalchemy.md). Vous allez récupérer la commande 101 telle qu’elle était avant son expédition. Si vous travaillez sur vos propres données, choisissez un instant après la dernière écriture à conserver et avant la première écriture à annuler.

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

## Comparer la source et la copie

### Avec psql

Ouvrez deux sessions distinctes sur la base `commandes`, une par instance. Utilisez l’hôte et le port affichés sur chaque fiche et les [paramètres TLS du guide de démarrage](../quickstart.md#connexion). Contrôlez la destination de chaque session avec `\conninfo` dans `psql`.

Exécutez cette requête dans les deux sessions.

```sql
SELECT numero, statut
FROM public.commandes_demo
ORDER BY numero;
```

### Avec SQLAlchemy

Dans deux terminaux, activez l’environnement virtuel du [tutoriel Python](./sqlalchemy.md). Configurez les variables de connexion de la source dans le premier terminal et celles de la copie dans le second. Utilisez le mot de passe du compte `service_commandes` correspondant à chaque instance.

```bash
python boutique.py lire
```

### Résultat attendu

Si vous avez choisi un instant entre l’insertion et la modification, vous devez obtenir les états suivants.

| Commande | Instance source | Instance restaurée |
| --- | --- | --- |
| 101 | expédiée | en attente |
| 102 | en attente | en attente |

Si la commande 101 est déjà expédiée sur la copie, vérifiez l’instant choisi et le fuseau horaire. Si les deux commandes sont absentes, vérifiez la base de connexion et la date de validation de l’insertion.

Pour terminer l’exercice sans conserver les données, [supprimez la copie et l’instance de test](../tutorials.md#suppression). Si vous devez récupérer une seule base, gardez la copie le temps de l’export.

## Récupérer une seule base {/* #une-base */}

Supposons que l’instance héberge `commandes` et `facturation`. Seule la base `commandes` doit revenir à un état antérieur.

1. Restaurez l’instance à l’instant voulu et vérifiez le contenu de `commandes` sur la copie.
2. Exportez uniquement cette base avec [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) au format personnalisé.
3. Sur l’instance de destination, créez une base vide sous un autre nom, par exemple `commandes_recuperees`. Importez-y l’archive avec [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) en utilisant le compte principal. Si les rôles d’origine sont absents, utilisez les options `--no-owner` et `--no-acl`, puis attribuez les droits depuis la Console.
4. Vérifiez les données et les droits. Décidez du traitement des écritures intervenues depuis l’instant restauré avant de rediriger l’application.

La base `facturation` d’origine reste à jour. Lorsque vous n’avez plus besoin de la copie temporaire, supprimez-la.
