---
slug: /dbaas/tutorials/connexion
title: Mit psql und Sequelize auf PostgreSQL zugreifen
description: Prüfen Sie Anwendungsrechte und testen Sie PostgreSQL-Lese- und Schreibzugriffe per Kommandozeile und Node.js.
---

# Mit psql und Sequelize auf PostgreSQL zugreifen

Prüfen Sie vor der Anbindung die Lese- und Schreibrechte des Anwendungskontos in der Zieldatenbank. Erstellen Sie die Testtabelle mit dem Hauptkonto und nutzen Sie danach nur das Anwendungskonto. Die Latenzen sind Beispielwerte.

## Verbindung vorbereiten

[Erstellen Sie eine Testinstanz](./quickstart.md) und [richten Sie Datenbank und Anwendungskonto ein](./administration.md#compte). Wie in den Abbildungen verwenden wir `commandes` und `service_commandes`. Gewähren Sie **Lesen/Schreiben** nur für diese Datenbank.

Übernehmen Sie in einem macOS- oder Linux-Terminal mit `psql` Host und Port aus **Informationen → Verbindung**. Setzen Sie `PGSSLROOTCERT` auf den Pfad zum [DBaaS-Stammzertifikat](./quickstart.md#connexion) oder bei öffentlicher CA ab libpq 16 auf `system`. Lassen Sie das Terminal geöffnet.

```bash
export PGHOST="<host>"
export PGPORT="<port>"
export PGDATABASE="commandes"
export PGSSLMODE="verify-full"
export PGCHANNELBINDING="require"
export PGSSLROOTCERT="/path/to/root.pem"
psql -X -U app_owner -W
```

## Tabelle mit dem Hauptkonto erstellen

Führen Sie in `psql` den Befehl `\conninfo` aus. Prüfen Sie Datenbank, Konto und TLS. Wählen Sie einen freien Tabellennamen in der Testdatenbank.

```sql
CREATE TABLE public.mesures_demo (
    source text PRIMARY KEY,
    latence_ms integer NOT NULL CHECK (latence_ms >= 0)
);
```

## Rechte mit psql prüfen

Beenden Sie die Sitzung mit `\q`. Öffnen Sie im Terminal eine neue Sitzung mit dem Passwort des Anwendungskontos.

```bash
export PGUSER="service_commandes"
psql -X -W
```

Prüfen Sie vor dem Einfügen die Sitzungsidentität und Tabellenrechte.

```sql
SELECT current_database(), current_user,
       has_table_privilege('public.mesures_demo', 'SELECT') AS lecture,
       has_table_privilege('public.mesures_demo', 'INSERT') AS insertion,
       has_table_privilege('public.mesures_demo', 'UPDATE') AS modification;
```

Alle drei Rechte sollten `t` ergeben. Prüfen Sie bei Ablehnung Datenbank und Profil unter **Konten**, bevor Sie mit demselben Konto fortfahren.

```sql
INSERT INTO public.mesures_demo (source, latence_ms)
VALUES ('cli', 12)
ON CONFLICT (source) DO UPDATE SET latence_ms = EXCLUDED.latence_ms
RETURNING source, latence_ms;
```

Die Abfrage liefert `cli | 12`. Sie können die Schreibvorgänge wiederholen. Pro Quelle bleibt nur der letzte Wert erhalten.

## Mit Sequelize auf dieselbe Tabelle zugreifen

Beenden Sie `psql` mit `\q`. Installieren Sie mit Node.js ab 22 in einem leeren Verzeichnis Sequelize 6, den PostgreSQL-Treiber und die Bibliothek zur verdeckten Eingabe.

```bash
npm init -y
npm install sequelize@6 pg@8 pg-hstore@2 @inquirer/prompts@7
```

Erstellen Sie `mesures.mjs`. Das Modell nutzt die bestehende Tabelle. Hier verlangt `psql` eine TLS-Kanalbindung. Der Node.js-Treiber nutzt sie, wenn verfügbar, erzwingt sie aber nicht. Bei `system` nutzt Node.js seine Standardzertifizierungsstellen. Geben Sie das Passwort beim Start ein.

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

Führen Sie das Skript mit demselben Konto aus. Prüfen Sie, ob die Ausgabe `cli` und die neue Zeile `node` enthält.

```bash
node mesures.mjs
```

## Schreibvorgänge in neuer Sitzung prüfen

```bash
psql -X -W -c "SELECT source, latence_ms FROM public.mesures_demo ORDER BY source"
```

```text
 source | latence_ms
--------+------------
 cli    |         12
 node   |         18
```

Die zweite Zeile bestätigt, dass die Änderung in einer anderen Sitzung sichtbar ist. Behalten Sie die Datenbank, löschen Sie mit `app_owner` nur die Testtabelle. Bei einer reinen Testinstanz [löschen Sie die Instanz](./administration.md#suppression).

```bash
psql -X -U app_owner -W -c "DROP TABLE public.mesures_demo"
```
