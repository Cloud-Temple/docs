---
slug: /dbaas/tutorials/connexion
title: Accedere a PostgreSQL con psql e Sequelize
description: Verifica i privilegi applicativi e prova letture e scritture PostgreSQL dalla riga di comando e da Node.js.
---

# Accedere a PostgreSQL con psql e Sequelize

Prima di collegare un’applicazione verifica che il suo account possa leggere e scrivere nel database di destinazione. Crea la tabella di prova con l’account principale, poi usa solo quello applicativo. Le latenze sono fittizie.

## Preparare la connessione

Su un’[istanza di prova](./quickstart.md), [crea un database e un account dedicato](./administration.md#compte). Gli esempi usano `commandes` e `service_commandes` come nelle immagini. Concedi **Lettura/scrittura** solo su questo database.

In un terminale macOS o Linux con `psql` usa host e porta da **Informazioni → Connessione**. Imposta `PGSSLROOTCERT` sul percorso del [certificato radice DBaaS](./quickstart.md#connexion) o su `system` per una CA pubblica con libpq 16 o successiva. Mantieni aperto il terminale.

```bash
export PGHOST="<host>"
export PGPORT="<port>"
export PGDATABASE="commandes"
export PGSSLMODE="verify-full"
export PGCHANNELBINDING="require"
export PGSSLROOTCERT="/path/to/root.pem"
psql -X -U app_owner -W
```

## Creare la tabella con l’account principale

In `psql` esegui `\conninfo`. Controlla database, account e TLS. Usa un nome di tabella libero nel database di prova.

```sql
CREATE TABLE public.mesures_demo (
    source text PRIMARY KEY,
    latence_ms integer NOT NULL CHECK (latence_ms >= 0)
);
```

## Verificare i privilegi con psql

Esci con `\q`. Nel terminale apri una sessione con la password dell’account applicativo.

```bash
export PGUSER="service_commandes"
psql -X -W
```

Verifica l’identità della sessione e i privilegi sulla tabella prima di inserire una misura.

```sql
SELECT current_database(), current_user,
       has_table_privilege('public.mesures_demo', 'SELECT') AS lecture,
       has_table_privilege('public.mesures_demo', 'INSERT') AS insertion,
       has_table_privilege('public.mesures_demo', 'UPDATE') AS modification;
```

I tre privilegi devono restituire `t`. In caso di rifiuto verifica database e profilo in **Account** prima di continuare con lo stesso account.

```sql
INSERT INTO public.mesures_demo (source, latence_ms)
VALUES ('cli', 12)
ON CONFLICT (source) DO UPDATE SET latence_ms = EXCLUDED.latence_ms
RETURNING source, latence_ms;
```

La query restituisce `cli | 12`. Puoi ripetere le scritture. Ogni origine conserva solo l’ultimo valore.

## Accedere alla stessa tabella con Sequelize

Esci da `psql` con `\q`. Con Node.js 22 o successiva installa Sequelize 6, il driver PostgreSQL e la libreria per l’inserimento mascherato in una cartella vuota.

```bash
npm init -y
npm install sequelize@6 pg@8 pg-hstore@2 @inquirer/prompts@7
```

Crea `mesures.mjs`. Il modello usa la tabella esistente. Qui `psql` richiede il binding del canale TLS. Il driver Node.js lo usa se disponibile, senza imporlo. Con `system` Node.js usa le sue autorità di fiducia predefinite. La password viene richiesta all’avvio.

```js
import { readFileSync } from 'node:fs';
import { password } from '@inquirer/prompts';
import pg from 'pg';
import { DataTypes, Sequelize } from 'sequelize';

const { PGHOST, PGPORT, PGDATABASE, PGUSER, PGSSLROOTCERT } = process.env;
const ssl = { rejectUnauthorized: true };
if (PGSSLROOTCERT !== 'system') {
  ssl.ca = readFileSync(PGSSLROOTCERT, 'utf8');
}

class Client extends pg.Client {
  constructor(options) {
    super({ ...options, enableChannelBinding: true });
  }
}

const db = new Sequelize(PGDATABASE, PGUSER, await password({ message: PGUSER }), {
  dialect: 'postgres',
  dialectModule: { ...pg, Client },
  host: PGHOST,
  port: Number(PGPORT),
  dialectOptions: { ssl },
  logging: false,
});

const Mesure = db.define('Mesure', {
  source: { type: DataTypes.TEXT, primaryKey: true },
  latence_ms: DataTypes.INTEGER,
}, { schema: 'public', tableName: 'mesures_demo', timestamps: false });

try {
  await Mesure.upsert({ source: 'node', latence_ms: 18 });
  const mesures = await Mesure.findAll({ order: [['source', 'ASC']], raw: true });
  console.table(mesures);
} finally {
  await db.close();
}
```

Esegui lo script con lo stesso account. Verifica che compaiano la riga `cli` e la nuova riga `node`.

```bash
node mesures.mjs
```

## Verificare le scritture da una nuova sessione

```bash
psql -X -W -c "SELECT source, latence_ms FROM public.mesures_demo ORDER BY source"
```

```text
 source | latence_ms
--------+------------
 cli    |         12
 node   |         18
```

La seconda riga conferma che un’altra sessione vede la scrittura dell’applicazione. Se mantieni il database elimina solo la tabella di prova con `app_owner`. Se l’istanza serviva solo per il test, [elimina l’istanza](./administration.md#suppression).

```bash
psql -X -U app_owner -W -c "DROP TABLE public.mesures_demo"
```
