---
title: Use psql and SQLAlchemy
description: Connect a shop to PostgreSQL Solo and record orders from a terminal and Python.
---

# Record orders for a shop

Your shop takes phone and online orders. Enter the first with `psql` and the second from Python into the same table. Check that the shop can see both orders.

## Set up access

On a [test instance](../quickstart.md), [create a database and application account](../tutorials.md#compte). Use an empty database named `commandes`. Grant `service_commandes` **Read/write** on this database only. Have both its password and the `app_owner` password ready.

In a macOS or Linux terminal with `psql` and Python 3.12, use the values under **Information → Connection**. Follow the [TLS instructions](../quickstart.md#connexion) for `PGSSLROOTCERT`. Keep this terminal open throughout.

```bash
export PGHOST="db.example.com"
export PGPORT="5432"
export PGDATABASE="commandes"
export PGSSLMODE="verify-full"
export PGCHANNELBINDING="require"
export PGSSLROOTCERT="/path/to/root.pem"
psql -X -U app_owner -W
```

## Create the table as the primary user

In `psql`, run `\conninfo`. Check database `commandes`, account `app_owner` and TLS before creating the table.

```sql
CREATE TABLE public.commandes_demo (
    numero integer PRIMARY KEY,
    produit text NOT NULL,
    quantite integer NOT NULL CHECK (quantite > 0),
    prix_unitaire numeric(10, 2) NOT NULL,
    statut text NOT NULL
);
```

## Enter a phone order with psql

Exit with `\q`. In the terminal, connect with the shop account and its own password.

```bash
export PGUSER="service_commandes"
psql -X -W
```

A customer orders two notebooks at €4.50 each. Record the order in `psql` and check the €9.00 total.

```sql
INSERT INTO public.commandes_demo
    (numero, produit, quantite, prix_unitaire, statut)
VALUES (101, 'Carnet', 2, 4.50, 'en attente')
RETURNING numero, quantite * prix_unitaire AS montant;
```

## Record an online sale with SQLAlchemy

Exit `psql` with `\q`. In an empty directory, install the SQLAlchemy ORM and Psycopg PostgreSQL driver.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "SQLAlchemy>=2.0,<2.1" "psycopg[binary]>=3.2,<4"
```

Create `boutique.py`. The driver uses the terminal settings. The script prompts for the `service_commandes` password, maps the class to the existing table and inserts an order for three pens. The `session.begin()` block commits the sale or rolls back on error.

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

Run the script once. The primary key prevents reuse of order number 102. Reopen `psql` with the same account to check the sale.

```bash
python boutique.py
psql -X -W
```

## Check both sales

```sql
SELECT numero, produit, quantite * prix_unitaire AS montant, statut
FROM public.commandes_demo
ORDER BY numero;
```

```text
101 | Carnet | 9.00 | en attente
102 | Stylo  | 6.00 | en attente
```

Orders total €15.00 across both channels. Exit with `\q` and run `deactivate` in the terminal. [Delete the instance](../tutorials.md#suppression) if it was only for this exercise.
