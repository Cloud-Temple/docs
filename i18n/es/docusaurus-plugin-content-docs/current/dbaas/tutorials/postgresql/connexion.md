---
slug: /dbaas/tutorials/connexion
title: Acceder a PostgreSQL con psql y Sequelize
sidebar_label: Conexión SQL
description: Con psql y Sequelize
---

# Acceder a PostgreSQL con psql y Sequelize

Antes de conectar una aplicación, compruebe que su cuenta puede leer y escribir en la base de destino. Cree una tabla de prueba con la cuenta principal y, después, utilice únicamente la cuenta de aplicación. Los valores de latencia son ficticios.

## Preparar la conexión

En una [instancia de prueba](./quickstart.md), [cree una base y una cuenta dedicada](./administration.md#compte). Los ejemplos utilizan los nombres de las capturas, `commandes` y `service_commandes`. Conceda **Lectura/escritura** únicamente en esta base.

En un terminal de macOS o Linux con `psql`, utilice el host, el puerto y el modo SSL que aparecen en **Información → Conexión**. En `PGSSLROOTCERT`, indique la ruta del [certificado raíz de DBaaS](./quickstart.md#connexion) o `system` para una autoridad pública con libpq 16 o posterior. Conserve este terminal para los pasos siguientes.

```bash
export PGHOST="<host>"
export PGPORT="<port>"
export PGDATABASE="commandes"
export PGSSLMODE="<sslmode>"
export PGCHANNELBINDING="require"
export PGSSLROOTCERT="/path/to/root.pem"
psql -X -U app_owner -W
```

## Crear la tabla con la cuenta principal

En `psql`, ejecute `\conninfo`. Compruebe la base, la cuenta y TLS. Utilice un nombre de tabla libre en su base de prueba.

```sql
CREATE TABLE public.mesures_demo (
    source text PRIMARY KEY,
    latence_ms integer NOT NULL CHECK (latence_ms >= 0)
);
```

## Probar los permisos con psql

Salga con `\q`. En el terminal, abra una nueva sesión con la contraseña de la cuenta de aplicación.

```bash
export PGUSER="service_commandes"
psql -X -W
```

Compruebe la identidad de la sesión y los permisos sobre la tabla antes de insertar una primera medición.

```sql
SELECT current_database(), current_user,
       has_table_privilege('public.mesures_demo', 'SELECT') AS lecture,
       has_table_privilege('public.mesures_demo', 'INSERT') AS insertion,
       has_table_privilege('public.mesures_demo', 'UPDATE') AS modification;
```

Los tres permisos deben tener el valor `t`. En caso de rechazo, compruebe la base y el perfil en **Cuentas** antes de continuar con la misma cuenta.

```sql
INSERT INTO public.mesures_demo (source, latence_ms)
VALUES ('cli', 12)
ON CONFLICT (source) DO UPDATE SET latence_ms = EXCLUDED.latence_ms
RETURNING source, latence_ms;
```

La consulta devuelve `cli | 12`. Puede repetir las escrituras de este ejemplo. Cada origen conserva únicamente su último valor.

## Acceder a la misma tabla con Sequelize

Salga de `psql` con `\q`. Con Node.js 22 o posterior, instale Sequelize 6, el controlador de PostgreSQL y la biblioteca de entrada oculta en un directorio vacío.

```bash
npm init -y
npm install sequelize@6 pg@8 pg-hstore@2 @inquirer/prompts@7
```

Cree `mesures.mjs`. El modelo utiliza la tabla existente. Aquí, `psql` exige la vinculación de canal TLS. El controlador de Node.js la utiliza si el servidor la ofrece, pero no la impone. Con `system`, Node.js utiliza sus autoridades de confianza predeterminadas. La contraseña se solicita al iniciar.

El script utiliza el modo SSL de su terminal. Con `verify-ca` y el certificado raíz de DBaaS, verifica la autoridad de certificación sin comprobar el nombre del servidor. En todos los demás casos, comprueba ambos.

```js
import { readFileSync } from 'node:fs';
import { password } from '@inquirer/prompts';
import pg from 'pg';
import { DataTypes, Sequelize } from 'sequelize';

const { PGHOST, PGPORT, PGDATABASE, PGUSER, PGSSLMODE, PGSSLROOTCERT } = process.env;
const ssl = { rejectUnauthorized: true };
if (PGSSLROOTCERT !== 'system') {
  ssl.ca = readFileSync(PGSSLROOTCERT, 'utf8');
  if (PGSSLMODE === 'verify-ca') {
    ssl.checkServerIdentity = () => undefined;
  }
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

Ejecute el script con la misma cuenta. Compruebe que la tabla mostrada contiene la fila `cli` y la nueva fila `node`.

```bash
node mesures.mjs
```

## Comprobar las escrituras desde una nueva sesión

```bash
psql -X -W -c "SELECT source, latence_ms FROM public.mesures_demo ORDER BY source"
```

```text
 source | latence_ms
--------+------------
 cli    |         12
 node   |         18
```

La segunda fila confirma que la escritura de la aplicación es visible desde otra sesión. Si conserva la base, elimine únicamente la tabla creada para este ejercicio con `app_owner`. Si la instancia estaba reservada a la prueba, [elimine la instancia](./administration.md#suppression).

```bash
psql -X -U app_owner -W -c "DROP TABLE public.mesures_demo"
```
