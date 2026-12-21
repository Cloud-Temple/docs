---
slug: /dbaas/tutorials/connexion
title: Access PostgreSQL with psql and Sequelize
description: Check application privileges and test PostgreSQL reads and writes from the command line and Node.js.
---

# Access PostgreSQL with psql and Sequelize

Before connecting an application, check that its account can read and write in the target database. Create a test table with the primary account, then use only the application account. Latency values are illustrative.

## Prepare the connection

On a [test instance](./quickstart.md), [create a database and dedicated account](./administration.md#compte). The examples use `commandes` and `service_commandes` as in the screenshots. Grant **Read/write** on this database only.

In a macOS or Linux terminal with `psql`, use the host and port under **Information → Connection**. Set `PGSSLROOTCERT` to the [DBaaS root certificate](./quickstart.md#connexion) path or use `system` for a public CA with libpq 16 or later. Keep this terminal open.

```bash
export PGHOST="<host>"
export PGPORT="<port>"
export PGDATABASE="commandes"
export PGSSLMODE="verify-full"
export PGCHANNELBINDING="require"
export PGSSLROOTCERT="/path/to/root.pem"
psql -X -U app_owner -W
```

## Create the table with the primary account

In `psql`, run `\conninfo`. Check database, account and TLS. Use an unused table name in your test database.

```sql
CREATE TABLE public.mesures_demo (
    source text PRIMARY KEY,
    latence_ms integer NOT NULL CHECK (latence_ms >= 0)
);
```

## Test privileges with psql

Exit with `\q`. In the terminal, start a new session with the application account’s password.

```bash
export PGUSER="service_commandes"
psql -X -W
```

Check the session identity and table privileges before inserting a measurement.

```sql
SELECT current_database(), current_user,
       has_table_privilege('public.mesures_demo', 'SELECT') AS lecture,
       has_table_privilege('public.mesures_demo', 'INSERT') AS insertion,
       has_table_privilege('public.mesures_demo', 'UPDATE') AS modification;
```

All three privileges should return `t`. If denied, check the database and profile in **Accounts** before continuing with the same account.

```sql
INSERT INTO public.mesures_demo (source, latence_ms)
VALUES ('cli', 12)
ON CONFLICT (source) DO UPDATE SET latence_ms = EXCLUDED.latence_ms
RETURNING source, latence_ms;
```

The query returns `cli | 12`. You can repeat these writes. Each source retains only its latest value.

## Access the same table with Sequelize

Exit `psql` with `\q`. With Node.js 22 or later, install Sequelize 6, the PostgreSQL driver and the masked input library in an empty directory.

```bash
npm init -y
npm install sequelize@6 pg@8 pg-hstore@2 @inquirer/prompts@7
```

Create `mesures.mjs`. The model maps to the existing table. Here `psql` requires TLS channel binding. The Node.js driver uses it when offered but does not enforce it. With `system`, Node.js uses its default trusted CAs. Enter the password when prompted.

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

Run the script with the same account. Check that the output includes both `cli` and the new `node` row.

```bash
node mesures.mjs
```

## Verify writes from a new session

```bash
psql -X -W -c "SELECT source, latence_ms FROM public.mesures_demo ORDER BY source"
```

```text
 source | latence_ms
--------+------------
 cli    |         12
 node   |         18
```

The second row confirms that another session can see the application write. If keeping the database, use `app_owner` to drop only the test table. If the instance was for testing only, [delete the instance](./administration.md#suppression).

```bash
psql -X -U app_owner -W -c "DROP TABLE public.mesures_demo"
```
