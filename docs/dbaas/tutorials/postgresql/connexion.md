---
slug: /dbaas/tutorials/connexion
title: Accéder à PostgreSQL avec psql et Sequelize
sidebar_label: Connexion SQL
description: Avec psql et Sequelize
---

# Accéder à PostgreSQL avec psql et Sequelize

Avant de raccorder une application, vérifiez que son compte peut lire et écrire dans la base cible. Créez une table de test avec le compte principal, puis utilisez uniquement le compte applicatif. Les valeurs de latence sont fictives.

## Préparer la connexion

Sur une [instance de test](./quickstart.md), [créez une base et un compte dédié](./administration.md#compte). Les exemples reprennent les noms des captures, `commandes` et `service_commandes`. Accordez **Lecture/écriture** sur cette seule base.

Dans un terminal macOS ou Linux avec `psql`, reprenez l’hôte, le port et le mode SSL affichés sous **Informations → Connexion**. Pour `PGSSLROOTCERT`, indiquez le chemin du [certificat racine DBaaS](./quickstart.md#connexion) ou `system` pour une autorité publique avec libpq 16 ou plus récent. Conservez ce terminal pour la suite.

```bash
export PGHOST="<host>"
export PGPORT="<port>"
export PGDATABASE="commandes"
export PGSSLMODE="<mode-ssl>"
export PGCHANNELBINDING="require"
export PGSSLROOTCERT="/path/to/root.pem"
psql -X -U app_owner -W
```

## Créer la table avec le compte principal

Dans `psql`, exécutez `\conninfo`. Vérifiez la base, le compte et TLS. Utilisez un nom de table libre dans votre base de test.

```sql
CREATE TABLE public.mesures_demo (
    source text PRIMARY KEY,
    latence_ms integer NOT NULL CHECK (latence_ms >= 0)
);
```

## Tester les droits avec psql

Quittez avec `\q`. Dans le terminal, ouvrez une nouvelle session avec le mot de passe du compte applicatif.

```bash
export PGUSER="service_commandes"
psql -X -W
```

Vérifiez l’identité de la session et les droits sur la table avant d’insérer une première mesure.

```sql
SELECT current_database(), current_user,
       has_table_privilege('public.mesures_demo', 'SELECT') AS lecture,
       has_table_privilege('public.mesures_demo', 'INSERT') AS insertion,
       has_table_privilege('public.mesures_demo', 'UPDATE') AS modification;
```

Les trois droits doivent valoir `t`. En cas de refus, vérifiez la base et le profil dans **Comptes** avant de continuer avec le même compte.

```sql
INSERT INTO public.mesures_demo (source, latence_ms)
VALUES ('cli', 12)
ON CONFLICT (source) DO UPDATE SET latence_ms = EXCLUDED.latence_ms
RETURNING source, latence_ms;
```

La requête renvoie `cli | 12`. Vous pouvez rejouer les écritures de cet exemple. Chaque source conserve uniquement sa dernière valeur.

## Accéder à la même table avec Sequelize

Quittez `psql` avec `\q`. Avec Node.js 22 ou plus récent, installez Sequelize 6, le pilote PostgreSQL et la bibliothèque de saisie masquée dans un répertoire vide.

```bash
npm init -y
npm install sequelize@6 pg@8 pg-hstore@2 @inquirer/prompts@7
```

Créez `mesures.mjs`. Le modèle reprend la table existante. Ici, `psql` exige la liaison au canal TLS. Le pilote Node.js l’utilise si le serveur la propose, mais ne l’impose pas. Avec `system`, Node.js utilise ses autorités de confiance par défaut. Le mot de passe est demandé au lancement.

Le script reprend le mode SSL de votre terminal. Avec `verify-ca` et le certificat racine DBaaS, il vérifie l’autorité de certification sans contrôler le nom du serveur. Dans tous les autres cas, il contrôle les deux.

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

Exécutez le script avec le même compte. Vérifiez que le tableau contient la ligne `cli` et la nouvelle ligne `node`.

```bash
node mesures.mjs
```

## Contrôler les écritures depuis une nouvelle session

```bash
psql -X -W -c "SELECT source, latence_ms FROM public.mesures_demo ORDER BY source"
```

```text
 source | latence_ms
--------+------------
 cli    |         12
 node   |         18
```

La seconde ligne confirme que l’écriture de l’application est visible depuis une autre session. Si vous conservez la base, supprimez uniquement la table créée pour cet exercice avec `app_owner`. Si l’instance était réservée au test, [supprimez l’instance](./administration.md#suppression).

```bash
psql -X -U app_owner -W -c "DROP TABLE public.mesures_demo"
```
