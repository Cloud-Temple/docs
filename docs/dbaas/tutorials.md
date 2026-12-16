---
title: Tutoriels
description: Gérez les comptes SQL et le réseau, suivez les métriques et restaurez une instance PostgreSQL Solo à un instant précis.
---

# Administrer une instance PostgreSQL Solo

Dans **Bases de données → Instances**, ouvrez une instance **Prête**. Sur une même instance, attendez la fin de chaque opération avant de lancer la suivante. L’onglet **Informations** permet de consulter les **Activités de la console** si vous disposez des droits correspondants.

## Créer une base et un compte applicatif {/* #compte */}

Dans cet exemple, une application doit lire et modifier les données de la base `commandes`. Elle utilise le compte `service_commandes`. Le compte principal reste réservé à la création des objets SQL.

1. Dans **Bases**, cliquez sur **Nouvelle base**, saisissez `commandes` et confirmez. Attendez la fin de l’activité et vérifiez que la base apparaît dans la liste.
2. Connectez-vous à `commandes` avec `app_owner` pour créer les schémas et les tables dont votre application a besoin.
3. Dans **Comptes**, cliquez sur **Nouveau compte** et saisissez `service_commandes`.
4. Sélectionnez la base `commandes` et le profil **Lecture/écriture**. Pour un outil de consultation, choisissez **Lecture**. Cliquez sur **Créer**.
5. Une fois la création terminée, sélectionnez **Renouveler le mot de passe** sur la ligne de `service_commandes`. Conservez le mot de passe dès son affichage.
6. Dans la configuration de l’application, reprenez l’hôte, le port et les [paramètres TLS](./quickstart.md#connexion) de l’instance. Remplacez la base `app` par `commandes` et le compte `app_owner` par `service_commandes`. Vérifiez l’accès à une table depuis l’application.

Pour les noms de bases et de comptes, commencez par une lettre minuscule. Utilisez ensuite des lettres minuscules, des chiffres ou le caractère `_`, dans la limite de 63 caractères.

### Modifier ou retirer un accès

Dans **Comptes**, sélectionnez **Modifier les droits** sur la ligne du compte. Ajoutez une base, modifiez son profil ou retirez-la de la liste. Vérifiez l’ensemble des attributions avant de valider, car la liste enregistrée remplace la précédente.

Pour suspendre les nouvelles connexions d’un compte, sélectionnez **Désactiver**. Les sessions déjà ouvertes restent actives. Sélectionnez **Réactiver** pour autoriser de nouvelles connexions.

### Renouveler un mot de passe

1. Repérez les applications qui utilisent le compte et préparez la mise à jour de leurs secrets.
2. Dans **Comptes**, sélectionnez **Renouveler le mot de passe** pour ce compte.
3. Confirmez et gardez la fenêtre ouverte. Copiez le mot de passe dans votre gestionnaire de secrets avant de fermer la fenêtre.
4. Mettez à jour les applications concernées et testez une **nouvelle connexion**. Une session ouverte avant le renouvellement peut continuer à fonctionner avec son authentification initiale.

## Modifier les sources autorisées

Pour déplacer une application vers une nouvelle passerelle sans interrompre ses reconnexions, procédez en deux temps.

1. Dans **Informations → Sources autorisées**, ouvrez **Modifier les sources autorisées**.
2. Conservez les sources nécessaires et ajoutez l’IPv4 publique de sortie de la nouvelle passerelle au format CIDR. Enregistrez la liste et attendez la fin de l’activité.
3. Testez une nouvelle connexion SQL depuis la nouvelle passerelle.
4. Retirez l’ancienne adresse lorsque plus aucune application ne l’utilise. Conservez au moins une source.

La liste enregistrée remplace la liste précédente. Le retrait d’une source laisse les sessions établies ouvertes.

## Suivre l’utilisation de l’instance

Ouvrez **Métriques** et consultez la date de la mesure. Une valeur indisponible ne signifie pas que la consommation est nulle.

| Observation | Vérification à effectuer |
| --- | --- |
| Le volume PostgreSQL approche de sa capacité | Identifiez les bases, tables et index qui occupent le plus d’espace. Toutes les bases partagent le même volume. |
| Le nombre de connexions approche de la limite | Comparez le nombre de sessions actives avec la taille des pools de connexions de vos applications. |
| Des sessions attendent un verrou | Recherchez les transactions longues et les opérations concurrentes dans l’application. |
| L’archivage WAL est en échec | Contrôlez la période de restauration dans **Informations**. Si l’alerte persiste, contactez le support. |

## Restaurer à une date et une heure {/* #restaurer */}

La restauration crée une **nouvelle instance** avec toutes les bases dans leur état à l’instant choisi. L’instance source reste disponible et continue de recevoir les écritures de vos applications.

:::warning[Avant de valider]
La nouvelle instance reprend le gabarit et le volume de la source. Elle est facturée séparément jusqu’à sa suppression. Si vous souhaitez uniquement récupérer une base, prévoyez un export depuis cette nouvelle instance.
:::

1. Sur l’instance source, ouvrez **Informations → Sauvegarde**. Vérifiez la **Période de restauration** et le fuseau horaire affiché.
2. Cliquez sur **Restaurer**. Sélectionnez une date et une heure dans la période proposée. Si vos journaux sont en UTC, convertissez l’heure de l’incident dans le fuseau du navigateur.
3. Donnez un nom inédit à la nouvelle instance. Vérifiez les sources autorisées proposées, en particulier si vous réservez la restauration à une équipe de récupération.
4. Relisez la date, l’heure et le fuseau dans le récapitulatif. Confirmez et suivez l’activité de restauration.
5. Lorsque la nouvelle instance est **Prête**, ouvrez sa fiche. Utilisez ses propres paramètres de connexion et obtenez le mot de passe de son compte principal depuis **Comptes**.
6. Sur **la nouvelle instance**, renouvelez le mot de passe de chaque compte SQL secondaire avant de le réutiliser. Vérifiez les données attendues avant de modifier la configuration de vos applications.

Si le service ne peut pas restaurer l’instant choisi, il supprime automatiquement la nouvelle instance. Son nom reste réservé.

### Récupérer une seule base {/* #une-base */}

Supposons que l’instance héberge `commandes` et `facturation`. Seule la base `commandes` doit revenir à un état antérieur.

1. Restaurez l’instance à l’instant voulu et vérifiez le contenu de `commandes` sur la copie.
2. Exportez uniquement cette base avec [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) au format personnalisé.
3. Sur l’instance de destination, créez une base vide sous un autre nom, par exemple `commandes_recuperees`. Importez-y l’archive avec [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) en utilisant le compte principal. Si les rôles d’origine sont absents, utilisez les options `--no-owner` et `--no-acl`, puis attribuez les droits depuis la Console.
4. Vérifiez les données et les droits. Décidez du traitement des écritures intervenues depuis l’instant restauré avant de rediriger l’application.

La base `facturation` d’origine reste à jour. Lorsque vous n’avez plus besoin de la copie temporaire, supprimez-la.

## Supprimer une instance {/* #suppression */}

:::danger[Suppression définitive]
Après suppression, vous ne pourrez plus restaurer l’instance depuis la Console. Exportez les données à conserver et vérifiez que vous pouvez relire vos exports.
:::

Vérifiez le nom de l’instance, en particulier si une copie restaurée existe. Arrêtez les applications qui l’utilisent et attendez la fin des opérations en cours. Sélectionnez **Supprimer l’instance**, confirmez, puis vérifiez que l’activité est terminée et que l’instance a disparu de la liste.
