---
title: Utiliser psql et SQLAlchemy
description: Connectez une boutique à PostgreSQL Solo et enregistrez une commande depuis un terminal puis une autre depuis Python.
---

# Enregistrer les commandes d’une boutique

Votre boutique accepte des commandes par téléphone et en ligne. Vous saisirez la première avec `psql`, puis votre application Python enregistrera la seconde dans la même table. Vous vérifierez que les deux commandes apparaissent dans le carnet de la boutique.

## Préparer les accès

Sur une [instance de test](../quickstart.md), [créez la base et le compte applicatif](../tutorials.md#compte). Utilisez une base vide nommée `commandes`. Accordez à `service_commandes` le profil **Lecture/écriture** uniquement sur cette base. Préparez les mots de passe de ce compte et de `app_owner`.

Dans un terminal macOS ou Linux avec `psql` et Python 3.12, adaptez ces valeurs à **Informations → Connexion**. Pour `PGSSLROOTCERT`, suivez les [instructions TLS](../quickstart.md#connexion). Gardez ce terminal pour tout le tutoriel.

```bash
export PGHOST="db.example.com"
export PGPORT="5432"
export PGDATABASE="commandes"
export PGSSLMODE="verify-full"
export PGCHANNELBINDING="require"
export PGSSLROOTCERT="/path/to/root.pem"
psql -X -U app_owner -W
```

## Créer la table avec le compte principal

Dans `psql`, tapez `\conninfo`. Vérifiez la base `commandes`, le compte `app_owner` et la connexion TLS avant de créer la table.

```sql
CREATE TABLE public.commandes_demo (
    numero integer PRIMARY KEY,
    produit text NOT NULL,
    quantite integer NOT NULL CHECK (quantite > 0),
    prix_unitaire numeric(10, 2) NOT NULL,
    statut text NOT NULL
);
```

## Saisir une commande par téléphone avec psql

Quittez la session avec `\q`. Dans le terminal, connectez-vous avec le compte de la boutique. Utilisez son propre mot de passe.

```bash
export PGUSER="service_commandes"
psql -X -W
```

Un client commande deux carnets à 4,50 € pièce. Dans `psql`, enregistrez la commande et vérifiez le total de 9,00 €.

```sql
INSERT INTO public.commandes_demo
    (numero, produit, quantite, prix_unitaire, statut)
VALUES (101, 'Carnet', 2, 4.50, 'en attente')
RETURNING numero, quantite * prix_unitaire AS montant;
```

## Enregistrer une vente en ligne avec SQLAlchemy

Quittez `psql` avec `\q`. Dans un répertoire vide, installez l’ORM SQLAlchemy et le pilote PostgreSQL Psycopg.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "SQLAlchemy>=2.0,<2.1" "psycopg[binary]>=3.2,<4"
```

Créez `boutique.py`. Le pilote reprend les paramètres du terminal. Le programme demande le mot de passe de `service_commandes`, associe la classe Python à la table existante et insère une commande de trois stylos. Le bloc `session.begin()` valide la vente ou annule la transaction en cas d’erreur.

```python
from decimal import Decimal
from getpass import getpass

from sqlalchemy import Table, create_engine
from sqlalchemy.orm import DeclarativeBase, Session

engine = create_engine(
    "postgresql+psycopg://",
    connect_args={"password": getpass("Password: ")},
    hide_parameters=True,
)


class Base(DeclarativeBase):
    pass


class Commande(Base):
    __table__ = Table("commandes_demo", Base.metadata, schema="public", autoload_with=engine)


with Session(engine) as session:
    with session.begin():
        session.add(Commande(
            numero=102,
            produit="Stylo",
            quantite=3,
            prix_unitaire=Decimal("2.00"),
            statut="en attente",
        ))
```

Exécutez le script une seule fois. La clé primaire empêche de réutiliser le numéro 102. Rouvrez ensuite `psql` avec le même compte pour vérifier que la vente est enregistrée.

```bash
python boutique.py
psql -X -W
```

## Vérifier les deux ventes

```sql
SELECT numero, produit, quantite * prix_unitaire AS montant, statut
FROM public.commandes_demo
ORDER BY numero;
```

```text
101 | Carnet | 9.00 | en attente
102 | Stylo  | 6.00 | en attente
```

Les deux canaux ont enregistré 15,00 € de commandes. Quittez avec `\q`, puis tapez `deactivate` dans le terminal. Si cette instance était réservée à l’exercice, [supprimez-la](../tutorials.md#suppression).
