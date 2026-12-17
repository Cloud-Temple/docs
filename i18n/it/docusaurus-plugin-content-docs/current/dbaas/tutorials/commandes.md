---
title: Usare psql e SQLAlchemy
description: Collega un negozio a PostgreSQL Solo e registra ordini da terminale e Python.
---

# Registrare gli ordini di un negozio

Il negozio riceve ordini telefonici e online. Inserisci il primo con `psql` e il secondo da Python nella stessa tabella. Verifica che compaiano entrambi.

## Preparare l’accesso

Su un’[istanza di prova](../quickstart.md), [crea il database e l’account applicativo](../tutorials.md#compte). Usa un database vuoto chiamato `commandes`. Concedi a `service_commandes` **Lettura/scrittura** solo su questo database. Prepara la sua password e quella di `app_owner`.

In un terminale macOS o Linux con `psql` e Python 3.12 usa i valori di **Informazioni → Connessione**. Segui le [istruzioni TLS](../quickstart.md#connexion) per `PGSSLROOTCERT`. Mantieni aperto il terminale.

```bash
export PGHOST="db.example.com"
export PGPORT="5432"
export PGDATABASE="commandes"
export PGSSLMODE="verify-full"
export PGCHANNELBINDING="require"
export PGSSLROOTCERT="/path/to/root.pem"
psql -X -U app_owner -W
```

## Creare la tabella con l’account principale

In `psql` digita `\conninfo`. Verifica database `commandes`, account `app_owner` e TLS prima di creare la tabella.

```sql
CREATE TABLE public.commandes_demo (
    numero integer PRIMARY KEY,
    produit text NOT NULL,
    quantite integer NOT NULL CHECK (quantite > 0),
    prix_unitaire numeric(10, 2) NOT NULL,
    statut text NOT NULL
);
```

## Inserire un ordine telefonico con psql

Esci con `\q`. Nel terminale collegati con l’account del negozio e la relativa password.

```bash
export PGUSER="service_commandes"
psql -X -W
```

Un cliente ordina due taccuini da 4,50 € ciascuno. Registra l’ordine in `psql` e verifica il totale di 9,00 €.

```sql
INSERT INTO public.commandes_demo
    (numero, produit, quantite, prix_unitaire, statut)
VALUES (101, 'Carnet', 2, 4.50, 'en attente')
RETURNING numero, quantite * prix_unitaire AS montant;
```

## Registrare una vendita online con SQLAlchemy

Esci da `psql` con `\q`. In una cartella vuota installa l’ORM SQLAlchemy e il driver PostgreSQL Psycopg.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "SQLAlchemy>=2.0,<2.1" "psycopg[binary]>=3.2,<4"
```

Crea `boutique.py`. Il driver usa le impostazioni del terminale. Lo script chiede la password di `service_commandes`, associa la classe alla tabella esistente e inserisce un ordine di tre penne. Il blocco `session.begin()` conferma la vendita o annulla la transazione in caso di errore.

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

Esegui lo script una sola volta. La chiave primaria impedisce di riutilizzare il numero 102. Riapri `psql` con lo stesso account per verificare la vendita.

```bash
python boutique.py
psql -X -W
```

## Verificare entrambe le vendite

```sql
SELECT numero, produit, quantite * prix_unitaire AS montant, statut
FROM public.commandes_demo
ORDER BY numero;
```

```text
101 | Carnet | 9.00 | en attente
102 | Stylo  | 6.00 | en attente
```

Gli ordini totalizzano 15,00 €. Esci con `\q` ed esegui `deactivate` nel terminale. [Elimina l’istanza](../tutorials.md#suppression) se serviva solo per l’esercizio.
