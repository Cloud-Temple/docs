---
title: Utiliser psql
description: Créez une table PostgreSQL, insérez deux commandes avec un compte applicatif et préparez un test de restauration.
---

# Enregistrer et modifier des commandes avec PostgreSQL

Ce tutoriel utilise `psql`. Si vous préférez Python, choisissez le [parcours SQLAlchemy](./sqlalchemy.md) sur une base vide.

Vous allez enregistrer deux commandes fictives, calculer le montant de chacune et modifier le statut de la première. Vous pourrez ensuite vérifier qu’une restauration permet de retrouver son statut initial.

Utilisez une instance de test [prête à accepter les connexions](../quickstart.md#connexion). Dans la Console, [créez la base et le compte applicatif](../tutorials.md#compte) en utilisant les noms `commandes` et `service_commandes`. Accordez à ce compte le profil **Lecture/écriture** sur cette seule base.

## Créer la table avec le compte principal

Connectez-vous à la base `commandes` avec `app_owner`. Vérifiez la base et le compte avant de créer la table.

```sql
SELECT current_database(), current_user;
```

Si le résultat indique `app`, changez de base avant de continuer. Utilisez une base vide réservée à cet exercice.

```sql
CREATE TABLE public.commandes_demo (
    numero integer PRIMARY KEY,
    produit text NOT NULL,
    quantite integer NOT NULL CHECK (quantite > 0),
    prix_unitaire numeric(10, 2) NOT NULL,
    statut text NOT NULL
);
```

## Enregistrer deux commandes avec le compte applicatif

Ouvrez une nouvelle connexion à la même base avec `service_commandes`. Utilisez la validation automatique des transactions. Avec `psql`, elle est activée par défaut.

```sql
INSERT INTO public.commandes_demo
    (numero, produit, quantite, prix_unitaire, statut)
VALUES
    (101, 'Carnet', 2, 4.50, 'en attente'),
    (102, 'Stylo', 3, 2.00, 'en attente');
```

Calculez le montant de chaque commande.

```sql
SELECT numero, produit, quantite * prix_unitaire AS montant, statut
FROM public.commandes_demo
ORDER BY numero;
```

| Numéro | Produit | Montant | Statut |
| --- | --- | --- | --- |
| 101 | Carnet | 9.00 | en attente |
| 102 | Stylo | 6.00 | en attente |

## Choisir un instant avant la modification

Si vous voulez tester la restauration, attendez que la Console indique une période de restauration pour cette instance. Une fois les deux lignes enregistrées, relevez l’heure du serveur.

```sql
SELECT clock_timestamp() AT TIME ZONE 'UTC' AS heure_utc;
```

Notez la minute entière suivante. Par exemple, pour une lecture à 16 h 57 min 53 s UTC, retenez 16 h 58 UTC. Attendez que cette minute soit passée avant de modifier la commande. Vous aurez ainsi un instant sélectionnable entre les deux écritures.

## Modifier une seule commande

```sql
UPDATE public.commandes_demo
SET statut = 'expédiée'
WHERE numero = 101
RETURNING numero, statut;
```

La commande 101 passe à **expédiée**. Relancez la requête de lecture pour vérifier que la commande 102 reste **en attente**.

Passez au [tutoriel de restauration](./restauration.md) pour retrouver la version antérieure des données dans une nouvelle instance.
