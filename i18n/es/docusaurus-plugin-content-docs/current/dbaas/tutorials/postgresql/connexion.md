---
slug: /dbaas/tutorials/connexion
title: Acceder a PostgreSQL con psql y Sequelize
description: Verifique permisos de aplicación y pruebe lecturas y escrituras en PostgreSQL desde la línea de comandos y Node.js.
---

# Acceder a PostgreSQL con psql y Sequelize

Antes de conectar una aplicación, compruebe que su cuenta pueda leer y escribir en la base de destino. Cree la tabla de prueba con la cuenta principal y después use solo la cuenta de aplicación. Las latencias son ficticias.

## Preparar la conexión

En una [instancia de prueba](./quickstart.md), [cree una base y una cuenta dedicada](./administration.md#compte). Usamos `commandes` y `service_commandes` como en las capturas. Conceda **Lectura/escritura** solo en esa base.

En un terminal macOS o Linux con `psql`, use el host y puerto de **Información → Conexión**. En `PGSSLROOTCERT` indique la ruta del [certificado raíz DBaaS](./quickstart.md#connexion) o `system` para una autoridad pública con libpq 16 o posterior. Mantenga el terminal abierto.

```bash
export PGHOST="<host>"
export PGPORT="<port>"
export PGDATABASE="commandes"
export PGSSLMODE="verify-full"
export PGCHANNELBINDING="require"
export PGSSLROOTCERT="/path/to/root.pem"
psql -X -U app_owner -W
```

## Crear la tabla con la cuenta principal

En `psql` ejecute `\conninfo`. Compruebe base, cuenta y TLS. Use un nombre de tabla libre en la base de prueba.

```sql
CREATE TABLE public.mesures_demo (
    source text PRIMARY KEY,
    latence_ms integer NOT NULL CHECK (latence_ms >= 0)
);
```

## Probar permisos con psql

Salga con `\q`. En el terminal abra una sesión con la contraseña de la cuenta de aplicación.

```bash
export PGUSER="service_commandes"
psql -X -W
```

Verifique la identidad de la sesión y los permisos sobre la tabla antes de insertar una medida.

```sql
SELECT current_database(), current_user,
       has_table_privilege('public.mesures_demo', 'SELECT') AS lecture,
       has_table_privilege('public.mesures_demo', 'INSERT') AS insertion,
       has_table_privilege('public.mesures_demo', 'UPDATE') AS modification;
```

Los tres permisos deben devolver `t`. En caso de rechazo, revise la base y el perfil en **Cuentas** antes de continuar con la misma cuenta.

```sql
INSERT INTO public.mesures_demo (source, latence_ms)
VALUES ('cli', 12)
ON CONFLICT (source) DO UPDATE SET latence_ms = EXCLUDED.latence_ms
RETURNING source, latence_ms;
```

La consulta devuelve `cli | 12`. Puede repetir las escrituras. Cada origen conserva solo el último valor.

## Acceder a la misma tabla con Sequelize

Salga de `psql` con `\q`. Con Node.js 22 o posterior, instale Sequelize 6, el controlador PostgreSQL y la biblioteca de entrada oculta en un directorio vacío.

```bash
npm init -y
npm install sequelize@6 pg@8 pg-hstore@2 @inquirer/prompts@7
```

Cree `mesures.mjs`. El modelo usa la tabla existente. Aquí `psql` exige la vinculación de canal TLS. El controlador Node.js la utiliza si está disponible, pero no la exige. Con `system`, Node.js usa sus autoridades de confianza predeterminadas. Se solicita la contraseña al inicio.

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

Ejecute el script con la misma cuenta. Verifique que aparezcan la fila `cli` y la nueva fila `node`.

```bash
node mesures.mjs
```

## Verificar las escrituras desde otra sesión

```bash
psql -X -W -c "SELECT source, latence_ms FROM public.mesures_demo ORDER BY source"
```

```text
 source | latence_ms
--------+------------
 cli    |         12
 node   |         18
```

La segunda fila confirma que otra sesión ve la escritura de la aplicación. Si conserva la base, elimine solo la tabla de prueba con `app_owner`. Si la instancia era solo de prueba, [elimine la instancia](./administration.md#suppression).

```bash
psql -X -U app_owner -W -c "DROP TABLE public.mesures_demo"
```
