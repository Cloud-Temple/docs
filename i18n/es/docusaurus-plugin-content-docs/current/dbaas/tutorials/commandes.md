---
title: Usar psql y SQLAlchemy
description: Conecte una tienda a PostgreSQL Solo y registre pedidos desde un terminal y Python.
---

# Registrar pedidos de una tienda

Su tienda recibe pedidos por teléfono e Internet. Registre el primero con `psql` y el segundo desde Python en la misma tabla. Compruebe que aparecen ambos.

## Preparar el acceso

En una [instancia de prueba](../quickstart.md), [cree la base y la cuenta de aplicación](../tutorials.md#compte). Use una base vacía llamada `commandes`. Conceda a `service_commandes` **Lectura/escritura** solo en esa base. Tenga a mano su contraseña y la de `app_owner`.

En un terminal macOS o Linux con `psql` y Python 3.12, use los valores de **Información → Conexión**. Siga las [instrucciones TLS](../quickstart.md#connexion) para `PGSSLROOTCERT`. Mantenga abierto el terminal.

```bash
export PGHOST="db.example.com"
export PGPORT="5432"
export PGDATABASE="commandes"
export PGSSLMODE="verify-full"
export PGCHANNELBINDING="require"
export PGSSLROOTCERT="/path/to/root.pem"
psql -X -U app_owner -W
```

## Crear la tabla con la cuenta principal

Ejecute `\conninfo` en `psql`. Verifique la base `commandes`, la cuenta `app_owner` y TLS antes de crear la tabla.

```sql
CREATE TABLE public.commandes_demo (
    numero integer PRIMARY KEY,
    produit text NOT NULL,
    quantite integer NOT NULL CHECK (quantite > 0),
    prix_unitaire numeric(10, 2) NOT NULL,
    statut text NOT NULL
);
```

## Registrar un pedido telefónico con psql

Salga con `\q`. En el terminal, conéctese con la cuenta de la tienda y su contraseña.

```bash
export PGUSER="service_commandes"
psql -X -W
```

Un cliente pide dos cuadernos a 4,50 € cada uno. Registre el pedido en `psql` y compruebe el total de 9,00 €.

```sql
INSERT INTO public.commandes_demo
    (numero, produit, quantite, prix_unitaire, statut)
VALUES (101, 'Carnet', 2, 4.50, 'en attente')
RETURNING numero, quantite * prix_unitaire AS montant;
```

## Registrar una venta en línea con SQLAlchemy

Salga de `psql` con `\q`. Instale el ORM SQLAlchemy y el controlador PostgreSQL Psycopg en un directorio vacío.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install "SQLAlchemy>=2.0,<2.1" "psycopg[binary]>=3.2,<4"
```

Cree `boutique.py`. El controlador usa la configuración del terminal. El programa pide la contraseña de `service_commandes`, vincula la clase a la tabla existente e inserta un pedido de tres bolígrafos. El bloque `session.begin()` confirma la venta o revierte la transacción si falla.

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

Ejecute el script una vez. La clave primaria impide repetir el número 102. Vuelva a abrir `psql` con la misma cuenta para comprobar la venta.

```bash
python boutique.py
psql -X -W
```

## Comprobar ambas ventas

```sql
SELECT numero, produit, quantite * prix_unitaire AS montant, statut
FROM public.commandes_demo
ORDER BY numero;
```

```text
101 | Carnet | 9.00 | en attente
102 | Stylo  | 6.00 | en attente
```

Los pedidos suman 15,00 €. Salga con `\q` y ejecute `deactivate` en el terminal. [Elimine la instancia](../tutorials.md#suppression) si solo era para este ejercicio.
