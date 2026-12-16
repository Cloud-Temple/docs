---
title: Guide de démarrage
description: Déployez PostgreSQL Solo dans la Console et vérifiez une première connexion TLS à la base app.
---

import Link from '@docusaurus/Link';

# Créer une instance et se connecter à PostgreSQL

À la fin de ce guide, vous aurez ouvert une session sur la base initiale `app` depuis une machine autorisée.

## Avant de commencer

- Sélectionnez le tenant sur lequel le service est activé. Vérifiez que vous disposez des permissions `dbaas_read` et `dbaas_write`.
- Identifiez l’adresse IPv4 publique de sortie de la machine qui exécutera le client SQL. Votre navigateur peut utiliser une autre adresse.
- Préparez un client PostgreSQL compatible avec les paramètres TLS de l’instance, par exemple `psql` avec libpq 16 ou une version ultérieure.

## 1. Créer l’instance

1. Dans la Console, ouvrez **Bases de données → Instances**, puis **Nouvelle instance**.
2. Donnez un nom à l’instance, par exemple `commandes-test`. Sélectionnez **PostgreSQL** et une version proposée. Le nom d’une instance supprimée reste réservé.
3. Laissez **Automatique** pour la zone de disponibilité ou sélectionnez une zone proposée.
4. Dans **Configuration**, sélectionnez **Solo** si plusieurs offres sont proposées. Choisissez un gabarit et indiquez le stockage souhaité. Le formulaire précise les limites applicables au gabarit.
5. Dans **Accès**, ajoutez au moins une source autorisée au format CIDR. Pour une seule adresse, utilisez le suffixe `/32`. L’exemple fictif `203.0.113.42/32` doit être remplacé par votre adresse de sortie.
6. Vérifiez le récapitulatif et l’estimation, puis cliquez sur **Créer**.

Suivez l’activité de création et attendez que l’instance soit **Prête**. Si la demande est en cours de vérification, consultez son état avant de créer une autre instance.

## 2. Obtenir le mot de passe du compte principal

Ouvrez l’instance, puis l’onglet **Comptes**. Sur la ligne de `app_owner`, sélectionnez **Renouveler le mot de passe** et confirmez. Gardez la fenêtre ouverte jusqu’à la remise du mot de passe et enregistrez-le dans un gestionnaire de secrets avant de fermer la fenêtre.

:::warning[Affichage unique]
Cette action remplace le mot de passe du compte. Sur une instance déjà utilisée, les applications qui utilisent ce compte devront recevoir le nouveau mot de passe pour se reconnecter.
:::

## 3. Configurer le client SQL {/* #connexion */}

Dans **Informations → Connexion**, relevez les paramètres de l’instance. Vous pouvez copier l’**URI de connexion** si votre client la prend en charge. Elle ne contient pas le mot de passe.

| Paramètre | Valeur à utiliser |
| --- | --- |
| Hôte | Nom DNS affiché dans la Console, conservé tel quel pour la vérification du certificat |
| Port | Port indiqué pour cette instance |
| Base | `app` |
| Compte | `app_owner` pour cette première connexion |
| Mode SSL | `verify-full` pour vérifier la chaîne de certification et le nom du serveur |
| Liaison au canal TLS | `channel_binding=require` |

Pour identifier l’autorité de certification, consultez le champ `trust` de la réponse à `GET /v1/instances/{id}/connection` dans l’<Link to="/console/api">API de la Console</Link>. Cette opération de lecture ne renvoie aucun mot de passe.

- **Autorité publique** (`public-ca`). Avec libpq 16 ou une version ultérieure, `sslrootcert=system` utilise le magasin de confiance du système.
- **Autorité DBaaS** (`dbaas-ca`). Téléchargez le [certificat racine DBaaS](https://pki.dbaas.cloud-temple.app/pki/ca/root.pem). Indiquez le chemin de ce fichier dans le paramètre `sslrootcert` du client.

Conservez la vérification du nom du serveur. Consultez la [documentation TLS de PostgreSQL](https://www.postgresql.org/docs/current/libpq-ssl.html) si votre client demande une configuration particulière.

## 4. Vérifier la connexion

Depuis la machine autorisée, ouvrez la connexion et saisissez le mot de passe à l’invite du client. Vérifiez dans les propriétés de la session que la base est `app`, le compte `app_owner` et la connexion chiffrée.

Vous pouvez maintenant [créer une base et un compte dédié à votre application](./tutorials.md#compte). Si vous avez créé l’instance uniquement pour cet essai, pensez à [la supprimer](./tutorials.md#suppression) après vos vérifications.
