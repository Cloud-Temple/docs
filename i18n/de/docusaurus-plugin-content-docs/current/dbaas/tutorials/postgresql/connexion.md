---
slug: /dbaas/tutorials/connexion
title: Mit psql und Sequelize auf PostgreSQL zugreifen
sidebar_label: SQL-Zugriff
description: Mit psql und Sequelize
---

# Mit psql und Sequelize auf PostgreSQL zugreifen

Prüfen Sie vor der Anbindung einer Anwendung, ob ihr Konto in der Zieldatenbank lesen und schreiben kann. Erstellen Sie eine Testtabelle mit dem Hauptkonto und verwenden Sie danach nur das Anwendungskonto. Die Latenzwerte sind fiktiv.

## Verbindung vorbereiten

[Erstellen Sie eine Datenbank und ein eigenes Konto](./administration.md#compte) auf einer [Testinstanz](./quickstart.md). Die Beispiele übernehmen die Namen aus den Abbildungen, `commandes` und `service_commandes`. Gewähren Sie **Lesen/Schreiben** nur für diese Datenbank.

Übernehmen Sie in einem macOS- oder Linux-Terminal mit `psql` den Host, den Port und den SSL-Modus, die unter **Informationen → Verbindung** angezeigt werden. Setzen Sie `PGSSLROOTCERT` auf den Pfad zum [DBaaS-Stammzertifikat](./quickstart.md#connexion) oder bei einer öffentlichen Zertifizierungsstelle mit libpq ab Version 16 auf `system`. Lassen Sie dieses Terminal für die weiteren Schritte geöffnet.

```bash
export PGHOST="<host>"
export PGPORT="<port>"
export PGDATABASE="commandes"
export PGSSLMODE="<ssl-mode>"
export PGCHANNELBINDING="require"
export PGSSLROOTCERT="/path/to/root.pem"
psql -X -U app_owner -W
```

## Tabelle mit dem Hauptkonto erstellen

Führen Sie in `psql` den Befehl `\conninfo` aus. Prüfen Sie Datenbank, Konto und TLS. Verwenden Sie einen in Ihrer Testdatenbank noch freien Tabellennamen.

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

Prüfen Sie die Identität der Sitzung und die Rechte an der Tabelle, bevor Sie einen ersten Messwert einfügen.

```sql
SELECT current_database(), current_user,
       has_table_privilege('public.mesures_demo', 'SELECT') AS lecture,
       has_table_privilege('public.mesures_demo', 'INSERT') AS insertion,
       has_table_privilege('public.mesures_demo', 'UPDATE') AS modification;
```

Alle drei Rechte müssen `t` ergeben. Prüfen Sie bei einer Ablehnung Datenbank und Profil unter **Konten**, bevor Sie mit demselben Konto fortfahren.

```sql
INSERT INTO public.mesures_demo (source, latence_ms)
VALUES ('cli', 12)
ON CONFLICT (source) DO UPDATE SET latence_ms = EXCLUDED.latence_ms
RETURNING source, latence_ms;
```

Die Abfrage liefert `cli | 12`. Sie können die Schreibvorgänge dieses Beispiels wiederholen. Jede Quelle behält nur ihren letzten Wert.

## Mit Sequelize auf dieselbe Tabelle zugreifen

Beenden Sie `psql` mit `\q`. Installieren Sie mit Node.js ab Version 22 in einem leeren Verzeichnis Sequelize 6, den PostgreSQL-Treiber und die Bibliothek zur verdeckten Eingabe.

```bash
npm init -y
npm install sequelize@6 pg@8 pg-hstore@2 @inquirer/prompts@7
```

Erstellen Sie `mesures.mjs`. Das Modell nutzt die bestehende Tabelle. Hier verlangt `psql` eine TLS-Kanalbindung. Der Node.js-Treiber nutzt sie, wenn der Server sie anbietet, erzwingt sie aber nicht. Bei `system` nutzt Node.js seine standardmäßig vertrauenswürdigen Zertifizierungsstellen. Das Passwort wird beim Start abgefragt.

Das Skript übernimmt den SSL-Modus Ihres Terminals. Mit `verify-ca` und dem DBaaS-Stammzertifikat prüft es die Zertifizierungsstelle, ohne den Servernamen zu kontrollieren. In allen anderen Fällen kontrolliert es beides.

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

Führen Sie das Skript mit demselben Konto aus. Prüfen Sie, ob die ausgegebene Tabelle die Zeile `cli` und die neue Zeile `node` enthält.

```bash
node mesures.mjs
```

## Schreibvorgänge in einer neuen Sitzung prüfen

```bash
psql -X -W -c "SELECT source, latence_ms FROM public.mesures_demo ORDER BY source"
```

```text
 source | latence_ms
--------+------------
 cli    |         12
 node   |         18
```

Die zweite Zeile bestätigt, dass der Schreibvorgang der Anwendung in einer anderen Sitzung sichtbar ist. Wenn Sie die Datenbank behalten, löschen Sie mit `app_owner` nur die für diese Übung erstellte Tabelle. Wenn die Instanz nur für den Test bestimmt war, [löschen Sie die Instanz](./administration.md#suppression).

```bash
psql -X -U app_owner -W -c "DROP TABLE public.mesures_demo"
```
