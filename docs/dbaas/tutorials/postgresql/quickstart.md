---
slug: /dbaas/quickstart
title: Déployer une instance PostgreSQL
sidebar_label: Déploiement
description: Créer une instance Solo ou Duo
---

import Link from '@docusaurus/Link';

import creation from '@site/docs/dbaas/images/dbaas_creation_001.png';
import placement from '@site/docs/dbaas/images/dbaas_placement_001.png';
import configuration from '@site/docs/dbaas/images/dbaas_configuration_001.png';
import acces from '@site/docs/dbaas/images/dbaas_acces_001.png';
import recap from '@site/docs/dbaas/images/dbaas_recap_001.png';
import suivi from '@site/docs/dbaas/images/dbaas_suivi_001.png';

# Créer une instance et se connecter à PostgreSQL

À la fin de ce guide, vous aurez ouvert une session sur la base initiale `app` depuis une machine autorisée.

## Avant de commencer

- Sélectionnez le tenant sur lequel le service est activé. Vérifiez que vous disposez des permissions `dbaas_read` et `dbaas_write`.
- Identifiez l’adresse IPv4 publique de sortie de la machine qui exécutera le client SQL. Votre navigateur peut utiliser une autre adresse.
- Préparez un client PostgreSQL compatible avec les paramètres TLS de l’instance, par exemple `psql` avec libpq 16 ou une version ultérieure.

## 1. Créer l’instance

**Étape 1.** Dans la Console, ouvrez **Bases de données → Instances**, puis **Nouvelle instance**.

**Étape 2.** Donnez un nom à l’instance, par exemple `commandes-exemple`. Sélectionnez **PostgreSQL** et une version proposée. Le nom d’une instance supprimée reste réservé.

<img src={creation} alt="Nom de la nouvelle instance et choix de PostgreSQL dans la Console" loading="lazy" />

**Étape 3.** Si votre application ne dépend pas d’une zone précise, laissez **Automatique**. Le service choisit une zone de disponibilité pour une instance Solo, ou deux zones distinctes pour une instance Duo. Pour choisir vous-même, sélectionnez une zone pour Solo ou deux zones différentes pour Duo.

<img src={placement} alt="Placement automatique et zones de disponibilité proposées" loading="lazy" />

**Étape 4.** Dans **Configuration**, indiquez le stockage souhaité, sélectionnez le type **Solo** ou **Duo**, puis choisissez un gabarit. Duo est proposé à partir du gabarit M. Le formulaire précise les limites applicables au gabarit. [Comparer les offres](../../concepts.md#offres) et [les gabarits](../../concepts.md#gabarits).

Pour une instance Duo, choisissez aussi le [mode de bascule](../../concepts.md#bascule). Laissez **Automatique**, sauf si vous voulez décider vous-même de la bascule en cas de perte du serveur principal.

<img src={configuration} alt="Choix du gabarit Solo S parmi les gabarits proposés" loading="lazy" />

**Étape 5.** Dans **Accès**, ajoutez au moins une source autorisée au format CIDR. Pour une seule adresse, utilisez le suffixe `/32`. L’exemple fictif `203.0.113.42/32` doit être remplacé par votre adresse de sortie.

<img src={acces} alt="Ajout d’une seule adresse IPv4 fictive avec le suffixe /32" loading="lazy" />

**Étape 6.** Dans **Sommaire**, vérifiez l’offre, le gabarit, le stockage, les sources et le coût estimé. Cliquez ensuite sur **Créer**.

<img src={recap} alt="Sommaire de la commande avant validation" loading="lazy" />

Dans la liste, repérez le nom que vous avez choisi. Suivez l’activité de création et attendez que son statut passe à **En fonctionnement**. Si la demande est en cours de vérification, consultez son état avant de créer une autre instance.

<img src={suivi} alt="Liste des instances pendant la création d’une instance de test" loading="lazy" />

## 2. Obtenir le mot de passe du compte principal

Ouvrez l’instance, puis l’onglet **Comptes**. Sur la ligne de `app_owner`, sélectionnez **Renouveler le mot de passe** et confirmez. Gardez la fenêtre ouverte jusqu’à la remise du mot de passe et enregistrez-le dans un gestionnaire de secrets avant de fermer la fenêtre.

:::warning[Affichage unique]
Cette action remplace le mot de passe du compte. Sur une instance déjà utilisée, les applications qui utilisent ce compte devront recevoir le nouveau mot de passe pour se reconnecter.
:::

## 3. Configurer le client SQL {/* #connexion */}

Dans **Informations → Connexion**, relevez les paramètres de l’instance. Vous pouvez copier l’**URI de connexion** si votre client la prend en charge. Elle ne contient pas le mot de passe.

| Paramètre | Valeur à utiliser |
| --- | --- |
| Hôte | Hôte affiché dans la Console, conservé tel quel pour la vérification du certificat |
| Port | Port indiqué pour cette instance |
| Base | `app` |
| Compte | `app_owner` pour cette première connexion |
| Mode SSL | Mode affiché dans la Console pour cette instance. `verify-full` vérifie l’autorité de certification et le nom du serveur. `verify-ca` vérifie l’autorité seulement |
| Liaison au canal TLS | `channel_binding=require` |

Dans l’URI affichée par la Console, `sslrootcert=system` indique une autorité publique. Si ce paramètre est absent, l’URI seule ne précise pas le certificat à utiliser. Vérifiez le champ `trust` de la réponse à `GET /v1/instances/{id}/connection` dans l’<Link to="/console/api">API de la Console</Link> ou demandez cette information à votre administrateur. Ne désactivez pas la vérification du certificat.

- **Autorité publique** (`public-ca`). Avec libpq 16 ou une version ultérieure, `sslrootcert=system` utilise le magasin de confiance du système.
- **Autorité DBaaS** (`dbaas-ca`). Téléchargez le [certificat racine DBaaS](https://pki.dbaas.cloud-temple.app/pki/ca/root.pem). Indiquez le chemin de ce fichier dans le paramètre `sslrootcert` du client.

Conservez le mode de vérification indiqué par la Console. N’utilisez pas `verify-ca` avec une autorité publique : tout certificat émis par cette autorité serait accepté. Consultez la [documentation TLS de PostgreSQL](https://www.postgresql.org/docs/current/libpq-ssl.html) si votre client demande une configuration particulière.

## 4. Vérifier la connexion

Depuis la machine autorisée, ouvrez un terminal. Remplacez les valeurs entre chevrons par les paramètres de l’instance, y compris le mode SSL affiché dans la Console. Pour une instance utilisant l’autorité DBaaS, utilisez le chemin du fichier téléchargé à l’étape précédente.

```bash
psql "host=<hôte> port=<port> dbname=app user=app_owner sslmode=<mode-ssl> sslrootcert=<chemin-du-certificat> channel_binding=require" -W
```

Pour une autorité publique avec libpq 16 ou plus récent, remplacez `sslrootcert=<chemin-du-certificat>` par `sslrootcert=system`. Saisissez le mot de passe à l’invite du client. Évitez de le placer dans la commande ou dans l’URI.

Dans `psql`, saisissez `\conninfo`. Vérifiez que la connexion utilise TLS, que la base est `app` et que le compte est `app_owner`. Pour changer de base ou de compte, quittez avec `\q` et reprenez la commande en adaptant `dbname` et `user`.

Vous pouvez maintenant [tester les accès avec psql et Sequelize](./connexion.md). Si vous avez créé l’instance uniquement pour cet essai, pensez à [la supprimer](./administration.md#suppression) après vos vérifications.
