---
title: Konzepte
description: Erfahren Sie, wie eine PostgreSQL-Solo-Instanz, ihre Datenbanken, SQL-Zugriffe und das Wiederherstellungsfenster zusammenhängen.
---

import Link from '@docusaurus/Link';

# PostgreSQL-Solo-Instanzen verstehen

## Server, Speicher und Datenbanken

Die **Instanzgröße** bestimmt die Anzahl der vCPUs und den Arbeitsspeicher. Der **Speicherplatz** steht allen Datenbanken gemeinsam zur Verfügung. Eine zusätzliche Datenbank erhält weder eigenen Arbeitsspeicher noch ein eigenes Volume.

Solo nutzt einen Server ohne Ersatzserver. Bei einem Ausfall können alle Datenbanken der Instanz ausfallen.

| Einstellung | Geltungsbereich | Beispiel |
| --- | --- | --- |
| Verfügbarkeitszone | Instanz | Eine angebotene Zone oder die automatische Platzierung wählen |
| Größe und Speicherplatz | Alle Datenbanken | Zwei Datenbanken teilen sich das beim Erstellen gewählte Volume |
| Zugelassene Quellen | Alle Verbindungen zur Instanz | Die öffentliche Ausgangs-IP der Anwendung zulassen |
| SQL-Rechte | Konto und Datenbank | Leserechte für eine Datenbank und Lese- und Schreibrechte für eine andere vergeben |
| Wiederherstellung | Gesamte Instanz | Alle Datenbanken zum selben Zeitpunkt auf einer neuen Instanz wiederherstellen |

## Drei Voraussetzungen für den Datenzugriff

1. **Netzwerk.** Die öffentliche Ausgangs-IPv4-Adresse des SQL-Clients muss in einem zugelassenen Bereich liegen. Bei einem Gateway zählt die Adresse nach der Netzwerkadressübersetzung (NAT).
2. **Verschlüsselte Verbindung.** Der Client prüft Serverzertifikat und Hostnamen mit den Verbindungsdaten der Instanz.
3. **SQL-Konto.** Das Konto muss aktiv sein und die erforderlichen Rechte für die Datenbank besitzen.

Mit den <Link to="/console/iam">Console-Berechtigungen</Link> verwalten Sie den Dienst. Melden Sie sich mit einem SQL-Konto der Instanz bei PostgreSQL an.

## Hauptkonto und Anwendungskonten

Die erste Datenbank heißt `app`. Mit dem Hauptkonto `app_owner` können Sie Schemas, Tabellen und Indizes in den verwalteten Datenbanken der Instanz erstellen. Es hat keine PostgreSQL-Superuser-Rechte.

Erstellen Sie für jede Anwendung ein Konto und vergeben Sie nur die erforderlichen Rechte je Datenbank. **Lesen** erlaubt Abfragen. **Lesen/Schreiben** erlaubt zusätzlich das Einfügen, Ändern und Löschen von Daten. Mit keinem der Profile können Sie Tabellen erstellen.

## Sicherungen und Wiederherstellungsfenster

Automatische Sicherungen sind täglich zwischen **03:00 und 03:30 Uhr UTC** geplant. Einmal pro Woche erfolgt eine Vollsicherung, an den übrigen Tagen eine differenzielle Sicherung. Die Aufbewahrungsfrist beträgt **sieben Tage**.

Zwischen den Sicherungen protokolliert PostgreSQL Änderungen im Write-Ahead Log (WAL). Zur zeitpunktbezogenen Wiederherstellung (PITR) lädt der Dienst eine Sicherung und spielt die Änderungen bis zum gewünschten Zeitpunkt ein.

Das **Wiederherstellungsfenster** in der Console zeigt die wählbaren Zeitpunkte. Der Beginn hängt von den aufbewahrten Sicherungen ab, das Ende von der WAL-Archivierung. Bei neuen Instanzen kann der Zeitraum kürzer als sieben Tage sein.

:::tip[Beispiel]
Eine Löschung wurde versehentlich um 14:12 Uhr bestätigt. Liegt 14:11 Uhr im Fenster, können Sie diesen Zeitpunkt wählen, auch wenn die tägliche Sicherung Stunden zurückliegt. Auch alle anderen Änderungen nach 14:11 Uhr fehlen auf der neuen Instanz.
:::

Siehe [Anleitung zur Wiederherstellung](./tutorials/restauration.md).
