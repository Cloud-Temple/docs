---
slug: /dbaas/tutorials
title: Administrer une instance PostgreSQL
sidebar_label: Administration
description: Gérer les accès
---

import base from '@site/docs/dbaas/images/dbaas_base_001.png';
import bases from '@site/docs/dbaas/images/dbaas_bases_001.png';
import compte from '@site/docs/dbaas/images/dbaas_compte_001.png';
import comptes from '@site/docs/dbaas/images/dbaas_comptes_001.png';
import rotation from '@site/docs/dbaas/images/dbaas_rotation_001.png';
import metriques from '@site/docs/dbaas/images/dbaas_metriques_001.png';

# Administrer une instance PostgreSQL

Dans **Bases de données → Instances**, ouvrez une instance dont le statut est **En fonctionnement**. Sur une même instance, attendez la fin de chaque opération avant de lancer la suivante. L’onglet **Informations** permet de consulter les **Activités de la console** si vous disposez des droits correspondants.

- [Déployer une instance et se connecter](./quickstart.md)
- [Tester les accès avec psql et Sequelize](./connexion.md)
- [Restaurer une instance à un instant choisi](./restauration.md)

## Créer une base et un compte applicatif {/* #compte */}

Une application doit lire et modifier les données de la base `commandes`. Elle utilise le compte `service_commandes`. Le compte principal reste réservé à la création des objets SQL.

### Ajouter une base

Dans **Bases**, cliquez sur **Nouvelle base**, saisissez `commandes` et confirmez. Attendez la fin de l’activité et vérifiez que la base apparaît dans la liste.

<img src={base} alt="Création de la base commandes" loading="lazy" />

Vérifiez que la base affiche **Prête**. Connectez-vous à `commandes` avec `app_owner` pour créer les schémas et les tables dont votre application a besoin.

<img src={bases} alt="Bases app et commandes prêtes sur la même instance" loading="lazy" />

### Donner accès à la base

Dans **Comptes**, cliquez sur **Nouveau compte** et saisissez `service_commandes`. Sélectionnez la base `commandes` et le profil **Lecture/écriture**. Pour un outil de consultation, choisissez **Lecture**. Cliquez sur **Créer**.

<img src={compte} alt="Attribution du profil Lecture/écriture au compte service_commandes sur la base commandes" loading="lazy" />

Vérifiez que le compte est **Activé** et que seule la base voulue apparaît dans ses droits.

<img src={comptes} alt="Compte principal et compte applicatif avec leurs droits respectifs" loading="lazy" />

Dans le menu **Actions**, sélectionnez **Renouveler le mot de passe** sur la ligne de `service_commandes`. Conservez le mot de passe dès son affichage.

<img src={rotation} alt="Menu Actions du compte applicatif et option de renouvellement du mot de passe" loading="lazy" />

Dans la configuration de l’application, reprenez l’hôte, le port et les [paramètres TLS](./quickstart.md#connexion) de l’instance. Remplacez la base `app` par `commandes` et le compte `app_owner` par `service_commandes`. Le [tutoriel psql et Sequelize](./connexion.md) montre comment vérifier cet accès.

Pour les noms de bases et de comptes, commencez par une lettre minuscule. Utilisez ensuite des lettres minuscules, des chiffres ou le caractère `_`, dans la limite de 63 caractères. Les préfixes `pg_` et `dbaas_` sont refusés.

### Modifier ou retirer un accès

Dans **Comptes**, sélectionnez **Modifier les droits** sur la ligne du compte. Ajoutez une base, modifiez son profil ou retirez-la de la liste. Vérifiez l’ensemble des attributions avant de valider, car la liste enregistrée remplace la précédente.

Pour suspendre les nouvelles connexions d’un compte, sélectionnez **Désactiver**. Les sessions déjà ouvertes restent actives. Sélectionnez **Réactiver** pour autoriser de nouvelles connexions.

### Renouveler un mot de passe

1. Repérez les applications qui utilisent le compte et préparez la mise à jour de leurs secrets.
2. Dans **Comptes**, sélectionnez **Renouveler le mot de passe** pour ce compte.
3. Confirmez et gardez la fenêtre ouverte. Copiez le mot de passe dans votre gestionnaire de secrets avant de fermer la fenêtre.
4. Mettez à jour les applications concernées et testez une **nouvelle connexion**. Une session ouverte avant le renouvellement peut continuer à fonctionner avec son authentification initiale.

:::warning
En cas de suspicion de compromission, désactivez le compte concerné si cette action est disponible. La désactivation et le renouvellement du mot de passe ne ferment pas les sessions ouvertes. Fermez les connexions que vous contrôlez et contactez immédiatement le support pour les sessions suspectes. Avant de réactiver le compte, renouvelez son mot de passe et vérifiez les accès autorisés.
:::

## Modifier les sources autorisées

Pour déplacer une application vers une nouvelle passerelle sans interrompre ses reconnexions, procédez en deux temps.

1. Dans **Informations → Sources autorisées**, ouvrez **Modifier les sources autorisées**.
2. Conservez les sources nécessaires et ajoutez l’IPv4 publique de sortie de la nouvelle passerelle au format CIDR. Enregistrez la liste et attendez la fin de l’activité.
3. Testez une nouvelle connexion SQL depuis la nouvelle passerelle.
4. Retirez l’ancienne adresse lorsque plus aucune application ne l’utilise. Conservez au moins une source.

La liste enregistrée remplace la liste précédente. Le retrait d’une source laisse les sessions établies ouvertes.

## Suivre l’utilisation de l’instance

Ouvrez **Métriques** et consultez la date de la mesure. Sur une instance récente, certaines courbes peuvent être vides en attendant les premiers relevés. Une mesure absente ne signifie pas que la consommation est nulle.

<img src={metriques} alt="Sélection de la période et premiers indicateurs sur une nouvelle instance" loading="lazy" />

| Observation | Vérification à effectuer |
| --- | --- |
| Le volume PostgreSQL approche de sa capacité | Identifiez les bases, tables et index qui occupent le plus d’espace. Toutes les bases partagent le même volume. S’il est saturé, les écritures échouent. |
| Le nombre de connexions approche de la limite | Comparez le nombre de sessions actives avec la taille des pools de connexions de vos applications. |
| Des sessions attendent un verrou | Recherchez les transactions longues et les opérations concurrentes dans l’application. |
| L’archivage WAL est en échec | Contrôlez la période de restauration dans **Informations**. Si l’alerte persiste, contactez le support. |

## Changer le mode de bascule d’une instance Duo {/* #mode-bascule */}

Le [mode de bascule](../../concepts.md#bascule) se modifie sur une instance existante. Vérifiez d’abord l’état de l’instance. Si elle attend votre ordre après la perte du serveur principal, le passage en mode automatique déclenche aussitôt la bascule lorsqu’elle est possible sans perte. Les connexions en cours sont alors coupées.

Après une bascule, vérifiez aussi que le mode actif est bien celui que vous avez choisi.

Si des écritures risquent d’être perdues, le changement de mode ne déclenche rien. Lisez [Comment reprendre les écritures après une bascule Duo ?](../../faq.md#duo) avant de donner votre accord.

## Supprimer une instance {/* #suppression */}

:::danger[Suppression définitive]
La suppression détruit l’instance, toutes ses bases et ses sauvegardes. Ces données ne peuvent plus être restaurées. Exportez les données à conserver et vérifiez que vous pouvez relire vos exports.
:::

Vérifiez le nom de l’instance, en particulier si une copie restaurée existe. Arrêtez les applications qui l’utilisent et attendez la fin des opérations en cours, y compris les restaurations lancées à partir de cette instance. Sélectionnez **Supprimer l’instance**, confirmez, puis vérifiez que l’activité est terminée et que l’instance a disparu de la liste.
