---
title: DBaaS im Überblick
description: Erfahren Sie mehr über DBaaS, die PostgreSQL-Angebote Solo und Duo und die gemeinsam genutzten Ressourcen einer Instanz.
---

import Link from '@docusaurus/Link';

# DBaaS

Mit **DBaaS** (*Database as a Service*) erstellen und verwalten Sie Datenbankinstanzen in der Cloud Temple-Console. Cloud Temple betreibt die Server, wartet die Datenbanksoftware und führt Sicherungen durch. Sie verwalten Ihre Datenbanken, Ihre Daten und die Zugriffe Ihrer Anwendungen.

**PostgreSQL** ist derzeit das einzige angebotene Datenbanksystem. **Solo** ist bestellbar. **Duo** ist den am Pilotprojekt teilnehmenden Organisationen vorbehalten. [Solo und Duo vergleichen](./concepts.md#offres).

Die Tutorials behandeln **PostgreSQL Solo** unter **Datenbanken → Instanzen**. Für PostgreSQL auf Kubernetes siehe <Link to="/managed_postgresql">Managed PostgreSQL</Link>.

## Welche Datenbanken gehören auf dieselbe Instanz?

Eine PostgreSQL-Instanz kann mehrere Datenbanken enthalten. Diese teilen sich Rechenressourcen, Speicher und zugelassene Netzwerkquellen. Sie können für jede Datenbank eigene SQL-Rechte vergeben.

**Die Wiederherstellung umfasst alle Datenbanken der Instanz.** Verwenden Sie getrennte Instanzen bei unterschiedlichen Anforderungen an Wiederherstellung oder Netzwerkzugriff.

## Einstieg

| Ziel | Anleitung |
| --- | --- |
| Größen von Solo und Duo vergleichen | [Konzepte](./concepts.md#gabarits) |
| Solo bereitstellen und verschlüsselt verbinden | [Schnellstart](./tutorials/postgresql/quickstart.md) |
| Datenbank hinzufügen, Rechte und Zugriffe verwalten oder Daten wiederherstellen | [Tutorials](./tutorials/postgresql/administration.md) |
| Verbindungsprobleme lösen oder eine einzelne Datenbank wiederherstellen | [Häufige Fragen](./faq.md) |
| Umschaltung oder Wiederherstellung von Duo vorbereiten | [FAQ](./faq.md#duo) |

## Verbrauch verfolgen

Das Formular schätzt die Kosten Ihrer Konfiguration. Eine Wiederherstellung erzeugt eine zweite, separat abgerechnete Instanz. Details finden Sie in der [Preisliste](https://www.cloud-temple.com/nos-tarifs-publics/).
