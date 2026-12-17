---
title: DBaaS PostgreSQL im Überblick
description: Erstellen Sie eine PostgreSQL Solo-Instanz in der Cloud Temple Console, verbinden Sie Anwendungen und stellen Sie Daten zu einem gewählten Zeitpunkt wieder her.
---

import Link from '@docusaurus/Link';

# DBaaS PostgreSQL

Mit **DBaaS PostgreSQL** erstellen Sie eine Instanz in der Cloud Temple Console und greifen per PostgreSQL-Client darauf zu. Cloud Temple betreibt den Server, installiert PostgreSQL und erstellt Sicherungen. Sie regeln den Netzwerkzugriff, erstellen Datenbanken und SQL-Konten und verwalten Ihre Anwendungsdaten.

Dieser Leitfaden behandelt **Solo** unter **Datenbanken → Instanzen**. Für PostgreSQL auf Kubernetes siehe <Link to="/managed_postgresql">Managed PostgreSQL</Link>.

## Welche Datenbanken gehören auf dieselbe Instanz?

Eine Solo-Instanz betreibt einen PostgreSQL-Server in einer Verfügbarkeitszone. Mehrere Datenbanken können Serverressourcen, Speicher und zugelassene Netzwerkquellen gemeinsam nutzen. SQL-Rechte vergeben Sie je Datenbank.

**Die Wiederherstellung umfasst alle Datenbanken der Instanz.** Verwenden Sie getrennte Instanzen bei unterschiedlichen Anforderungen an Wiederherstellung oder Netzwerkzugriff.

## Einstieg

| Ziel | Anleitung |
| --- | --- |
| Größe wählen und gemeinsame Ressourcen verstehen | [Konzepte](./concepts.md) |
| Solo bereitstellen und verschlüsselt verbinden | [Schnellstart](./quickstart.md) |
| Datenbank hinzufügen, Rechte und Zugriffe verwalten oder Daten wiederherstellen | [Tutorials](./tutorials.md) |
| Verbindungsprobleme lösen oder eine einzelne Datenbank wiederherstellen | [Häufige Fragen](./faq.md) |

## Verbrauch verfolgen

Das Formular schätzt die Kosten Ihrer Konfiguration. Eine Wiederherstellung erzeugt eine zweite, separat abgerechnete Instanz. Details finden Sie in der [Preisliste](https://www.cloud-temple.com/nos-tarifs-publics/).
