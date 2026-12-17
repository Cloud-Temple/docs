---
title: psql und SQLAlchemy verwenden
description: Verbinden Sie einen Shop mit PostgreSQL Solo und erfassen Sie Bestellungen per Terminal und Python.
---

# Bestellungen im Shop erfassen

Ihr Shop nimmt Bestellungen telefonisch und online an. Erfassen Sie die erste mit `psql` und die zweite per Python in derselben Tabelle. Prüfen Sie anschließend beide Bestellungen.

## Zugang vorbereiten

[Erstellen Sie eine Testinstanz](../quickstart.md) und [richten Sie Datenbank und Anwendungskonto ein](../tutorials.md#compte). Verwenden Sie die leere Datenbank `commandes`. Gewähren Sie `service_commandes` nur dort **Lesen/Schreiben**. Halten Sie beide Passwörter für dieses Konto und `app_owner` bereit.

Nutzen Sie unter macOS oder Linux ein Terminal mit `psql` und Python 3.12. Übernehmen Sie die Werte aus **Informationen → Verbindung**. Beachten Sie die [TLS-Anleitung](../quickstart.md#connexion) für `PGSSLROOTCERT`. Lassen Sie das Terminal geöffnet.

```bash
export PGHOST="db.example.com"
export PGPORT="5432"
export PGDATABASE="commandes"
export PGSSLMODE="verify-full"
export PGCHANNELBINDING="require"
export PGSSLROOTCERT="/path/to/root.pem"
psql -X -U app_owner -W
```

## Tabelle mit dem Hauptkonto erstellen

Prüfen Sie in `psql` mit `\conninfo` Datenbank `commandes`, Konto `app_owner` und TLS vor der Tabellenerstellung.

```sql
CREATE TABLE public.commandes_demo (
    numero integer PRIMARY KEY,
    produit text NOT NULL,
    quantite integer NOT NULL CHECK (quantite > 0),
    prix_unitaire numeric(10, 2) NOT NULL,
    statut text NOT NULL
);
```

## Telefonbestellung mit psql erfassen

Beenden Sie die Sitzung mit `\q`. Verbinden Sie sich im Terminal mit dem Shopkonto und dessen Passwort.

```bash
export PGUSER="service_commandes"
psql -X -W
```

Ein Kunde bestellt zwei Notizbücher zu je 4,50 €. Erfassen Sie die Bestellung in `psql` und prüfen Sie die Summe von 9,00 €.

```sql
INSERT INTO public.commandes_demo
    (numero, produit, quantite, prix_unitaire, statut)
VALUES (101, 'Carnet', 2, 4.50, 'en attente')
RETURNING numero, quantite * prix_unitaire AS montant;
```

## Onlineverkauf mit SQLAlchemy erfassen

Beenden Sie `psql` mit `\q`. Installieren Sie in einem leeren Verzeichnis das ORM SQLAlchemy und den PostgreSQL-Treiber Psycopg.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "SQLAlchemy>=2.0,<2.1" "psycopg[binary]>=3.2,<4"
```

Erstellen Sie `boutique.py`. Der Treiber nutzt die Terminaleinstellungen. Das Skript fragt nach dem Passwort für `service_commandes`, ordnet die Klasse der Tabelle zu und erfasst drei Stifte. Der Block `session.begin()` bestätigt den Verkauf oder rollt ihn bei Fehlern zurück.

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

Führen Sie das Skript einmal aus. Der Primärschlüssel verhindert eine doppelte Nummer 102. Öffnen Sie `psql` mit demselben Konto zur Kontrolle.

```bash
python boutique.py
psql -X -W
```

## Beide Verkäufe prüfen

```sql
SELECT numero, produit, quantite * prix_unitaire AS montant, statut
FROM public.commandes_demo
ORDER BY numero;
```

```text
101 | Carnet | 9.00 | en attente
102 | Stylo  | 6.00 | en attente
```

Beide Bestellungen ergeben 15,00 €. Beenden Sie die Sitzung mit `\q` und führen Sie `deactivate` im Terminal aus. [Löschen Sie die Instanz](../tutorials.md#suppression), falls sie nur für diese Übung bestimmt war.
