---
title: Utiliser Python et SQLAlchemy
description: Créez une table avec SQLAlchemy 2 puis utilisez un compte applicatif pour enregistrer et modifier deux commandes PostgreSQL.
---

# Manipuler des commandes avec SQLAlchemy

Cet exercice reprend le [parcours en ligne de commande](./commandes.md) dans une application Python. Choisissez une seule méthode par base. Elles utilisent la même table et les mêmes numéros de commande.

## Préparer le projet

Utilisez Python 3.12 avec un environnement virtuel. Sur macOS ou Linux, exécutez les commandes suivantes dans un répertoire vide.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "SQLAlchemy>=2.0,<2.1" "psycopg[binary]>=3.2,<4"
```

Dans la Console, [créez une base et un compte dédié](../tutorials.md#compte). Pour cet exemple, utilisez `commandes` et `service_commandes` avec le profil **Lecture/écriture**. Le compte principal crée la table une seule fois.

Adaptez ces variables à la fiche **Informations → Connexion** de votre instance. Pour `PGSSLROOTCERT`, indiquez le chemin du [certificat racine](../quickstart.md#connexion) ou `system` si l’instance utilise une autorité publique et que votre client prend en charge cette option.

```bash
export PGHOST="db.example.com"
export PGPORT="5432"
export PGDATABASE="commandes"
export PGSSLROOTCERT="/chemin/vers/root.pem"
```

## Définir le modèle et la connexion

Enregistrez le code suivant dans `boutique.py`. Le pilote demande le mot de passe à chaque exécution. Le programme construit l’URL de connexion avec [URL.create](https://docs.sqlalchemy.org/en/20/core/engines.html#creating-urls-programmatically), ce qui évite de concaténer le mot de passe avec l’adresse du serveur.

```python
import os
from argparse import ArgumentParser
from decimal import Decimal
from getpass import getpass

from sqlalchemy import CheckConstraint, Numeric, Text, URL, create_engine, func, select
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column


class Base(DeclarativeBase):
    pass


class Commande(Base):
    __tablename__ = "commandes_demo"
    __table_args__ = (CheckConstraint("quantite > 0"), {"schema": "public"})

    numero: Mapped[int] = mapped_column(primary_key=True, autoincrement=False)
    produit: Mapped[str] = mapped_column(Text)
    quantite: Mapped[int]
    prix_unitaire: Mapped[Decimal] = mapped_column(Numeric(10, 2))
    statut: Mapped[str] = mapped_column(Text)


def connexion():
    utilisateur = os.environ["PGUSER"]
    url = URL.create(
        "postgresql+psycopg",
        username=utilisateur,
        password=getpass(f"Mot de passe de {utilisateur} : "),
        host=os.environ["PGHOST"],
        port=int(os.environ["PGPORT"]),
        database=os.environ["PGDATABASE"],
        query={
            "sslmode": "verify-full",
            "sslrootcert": os.environ["PGSSLROOTCERT"],
            "channel_binding": "require",
        },
    )
    return create_engine(url, hide_parameters=True)


def enregistrer(session):
    session.add_all([
        Commande(numero=101, produit="Carnet", quantite=2,
                 prix_unitaire=Decimal("4.50"), statut="en attente"),
        Commande(numero=102, produit="Stylo", quantite=3,
                 prix_unitaire=Decimal("2.00"), statut="en attente"),
    ])


def expedier(session):
    commande = session.get(Commande, 101)
    if commande is None:
        raise ValueError("Commande 101 introuvable")
    commande.statut = "expédiée"


def afficher(session):
    requete = select(Commande).order_by(Commande.numero)
    for ligne in session.scalars(requete):
        montant = ligne.quantite * ligne.prix_unitaire
        print(ligne.numero, ligne.produit, montant, ligne.statut)


def main():
    parser = ArgumentParser()
    parser.add_argument("action", choices=["initialiser", "inserer", "expedier", "lire"])
    action = parser.parse_args().action
    moteur = connexion()
    if action == "initialiser":
        Base.metadata.create_all(moteur)
        return

    with Session(moteur) as session:
        with session.begin():
            if action == "inserer":
                enregistrer(session)
            elif action == "expedier":
                expedier(session)
        afficher(session)
        print("Heure UTC", session.scalar(select(func.timezone("UTC", func.clock_timestamp()))))


if __name__ == "__main__":
    main()
```

## Exécuter le scénario

Créez la table avec le compte principal. Le réglage de `PGUSER` ci-dessous ne s’applique qu’à cette commande.

```bash
PGUSER=app_owner python boutique.py initialiser
```

Passez au compte applicatif et insérez les deux commandes. Exécutez `inserer` une seule fois pour éviter un doublon de clé primaire. Pour revoir les données, utilisez `lire`.

```bash
export PGUSER="service_commandes"
python boutique.py inserer
```

```text
101 Carnet 9.00 en attente
102 Stylo 6.00 en attente
```

Notez la minute entière qui suit l’heure UTC affichée. Attendez que cette minute soit passée avant d’expédier la commande 101. Vous pourrez alors choisir cet instant pour la restauration.

```bash
python boutique.py expedier
python boutique.py lire
```

```text
101 Carnet 9.00 expédiée
102 Stylo 6.00 en attente
```

Le bloc `session.begin()` valide les écritures à sa sortie ou les annule en cas d’exception. Les méthodes de l’[ORM SQLAlchemy](https://docs.sqlalchemy.org/en/20/orm/quickstart.html) transmettent les valeurs séparément des instructions SQL. Gardez le compte principal hors de votre application.

Passez à la [restauration à un instant choisi](./restauration.md). Sur la copie, adaptez les paramètres de connexion et exécutez uniquement `python boutique.py lire`.
