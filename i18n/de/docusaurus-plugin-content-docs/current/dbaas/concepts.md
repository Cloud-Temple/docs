---
title: Konzepte
description: Erfahren Sie mehr über DBaaS, die PostgreSQL-Angebote Solo und Duo und die gemeinsam genutzten Ressourcen einer Instanz.
---

import Link from '@docusaurus/Link';

# DBaaS-Instanzen verstehen

## Einführung

Eine **Instanz** ist die Ressource, die Sie in der Console erstellen, konfigurieren und löschen. Das **Datenbanksystem** bestimmt, wie Ihre Anwendungen auf die Daten zugreifen. Das **Angebot** legt die Anzahl der Server und deren Verteilung auf die Verfügbarkeitszonen fest.

## Vorteile

Sie wählen die Instanzgröße und den Speicherplatz unabhängig voneinander. Automatische Sicherungen ermöglichen die Wiederherstellung zu einem bestimmten Zeitpunkt, auch zwischen zwei täglichen Sicherungen.

## Funktionen

Aktuell steht nur **PostgreSQL** zur Verfügung. Die folgenden Einstellungen gelten für die Instanz oder für einzelne Datenbanken.

| Einstellung | Geltungsbereich | Beispiel |
| --- | --- | --- |
| Verfügbarkeitszone | Instanz | Eine angebotene Zone oder die automatische Platzierung wählen (Solo) |
| Größe und Speicherplatz | Alle Datenbanken | Zwei Datenbanken teilen sich das beim Erstellen gewählte Volume |
| Zugelassene Quellen | Alle Verbindungen zur Instanz | Die öffentliche Ausgangs-IP der Anwendung zulassen |
| SQL-Rechte | Konto und Datenbank | Leserechte für eine Datenbank und Lese- und Schreibrechte für eine andere vergeben |
| Wiederherstellung | Gesamte Instanz | Alle Datenbanken zum selben Zeitpunkt auf einer neuen Instanz wiederherstellen |

## Architektur

Die **Instanzgröße** bestimmt die Anzahl der vCPUs und den Arbeitsspeicher. Der **Speicherplatz** steht allen Datenbanken gemeinsam zur Verfügung. Eine zusätzliche Datenbank erhält weder eigenen Arbeitsspeicher noch ein eigenes Volume.

### PostgreSQL-Angebote {/* #offres */}

**Solo** stellt Ihre Datenbanken auf einem Server bereit. Bei einem Ausfall können sie bis zur Wiederherstellung des Dienstes nicht verfügbar sein. Solo eignet sich für Entwicklung, Tests und Anwendungen, die Unterbrechungen verkraften.

**Duo (Pilotbetrieb)** umfasst zwei Server in einer Instanz. Der Primärserver nimmt Schreibvorgänge entgegen und repliziert sie auf den zweiten Server. Im Pilotbetrieb erfolgt die Umschaltung manuell. Fällt der Primärserver aus, wenden Sie sich an den Cloud Temple-Support, um die Umschaltung mit dem Pilotteam zu prüfen. Ist der zweite Server nicht auf dem aktuellen Stand, können noch nicht replizierte Schreibvorgänge verloren gehen.

Auch versehentliche Löschungen werden repliziert. Um frühere Daten wiederherzustellen, verwenden Sie die zeitpunktbezogene Wiederherstellung, sofern die Console ein Wiederherstellungsfenster anzeigt.

Die Größe einer Duo-Instanz gilt für jeden der beiden Server. Im Pilotbetrieb sind die Größen M bis 8XL vorgesehen. Die verfügbaren Konfigurationen finden Sie im Katalog Ihrer Organisation.

## Regionen und Verfügbarkeitszonen

Bei **Solo** befindet sich der Server in einer Zone. Bei **Duo** befinden sich die beiden Server in unterschiedlichen Zonen. Wählen Sie für Solo bei der Erstellung eine Zone oder überlassen Sie die Auswahl mit **Automatisch** dem Dienst.

## Technische Spezifikationen

### PostgreSQL Solo – Größen {/* #gabarits */}

Bei allen sieben Größen wählen Sie den Speicherplatz separat. Das Erstellungsformular zeigt, welche Größen Ihrer Organisation in der gewünschten Zone zur Verfügung stehen.

| Größe | vCPU | Arbeitsspeicher |
| --- | --- | --- |
| Solo S | 1 | 2 GiB |
| Solo M | 2 | 4 GiB |
| Solo L | 2 | 8 GiB |
| Solo XL | 4 | 16 GiB |
| Solo 2XL | 8 | 32 GiB |
| Solo 4XL | 16 | 64 GiB |
| Solo 8XL | 32 | 128 GiB |

Für jede Größe können Sie ein Volume von 5 bis 1.024 GiB in Schritten von 1 GiB wählen. Ausgenommen sind 32 GiB.

Bei hohem Arbeitsspeicherbedarf bietet L gegenüber M doppelt so viel Arbeitsspeicher bei gleicher vCPU-Anzahl. XL ist die kleinste Größe mit mehr als zwei vCPUs.

### Sicherungen und Wiederherstellungsfenster (PostgreSQL Solo)

Automatische Sicherungen sind täglich zwischen **03:00 und 03:30 Uhr UTC** geplant. Einmal pro Woche erfolgt eine Vollsicherung, an den übrigen Tagen eine differenzielle Sicherung. Die Aufbewahrungsfrist beträgt **sieben Tage**.

Zwischen den Sicherungen protokolliert PostgreSQL Änderungen im Write-Ahead Log (WAL). Zur zeitpunktbezogenen Wiederherstellung (PITR) lädt der Dienst eine Sicherung und spielt die Änderungen bis zum gewünschten Zeitpunkt ein.

Das **Wiederherstellungsfenster** in der Console zeigt die wählbaren Zeitpunkte. Der Beginn hängt von den aufbewahrten Sicherungen ab, das Ende von der WAL-Archivierung. Bei neuen Instanzen kann der Zeitraum kürzer als sieben Tage sein.

:::tip[Beispiel]
Eine Löschung wurde versehentlich um 14:12 Uhr bestätigt. Liegt 14:11 Uhr im Fenster, können Sie diesen Zeitpunkt wählen, auch wenn die tägliche Sicherung Stunden zurückliegt. Die Kopie enthält die gelöschten Daten und keine Änderungen nach 14:11 Uhr.
:::

Siehe [Anleitung zur Wiederherstellung](./tutorials/postgresql/restauration.md).

## Sicherheit und Compliance

### Drei Voraussetzungen für den Datenzugriff

1. **Netzwerk.** Die öffentliche Ausgangs-IPv4-Adresse des SQL-Clients muss in einem zugelassenen Bereich liegen. Bei einem Gateway zählt die Adresse nach der Netzwerkadressübersetzung (NAT).
2. **Verschlüsselte Verbindung.** Der Client prüft Serverzertifikat und Hostnamen mit den Verbindungsdaten der Instanz.
3. **SQL-Konto.** Das Konto muss aktiv sein und die erforderlichen Rechte für die Datenbank besitzen.

Mit den <Link to="/console/iam">Console-Berechtigungen</Link> verwalten Sie den Dienst. Melden Sie sich mit einem SQL-Konto der Instanz bei PostgreSQL an.

### Hauptkonto und Anwendungskonten (PostgreSQL)

Die erste Datenbank heißt `app`. Mit dem Hauptkonto `app_owner` können Sie Schemas, Tabellen und Indizes in den verwalteten Datenbanken der Instanz erstellen. Es hat keine PostgreSQL-Superuser-Rechte.

Erstellen Sie für jede Anwendung ein Konto und vergeben Sie nur die erforderlichen Rechte je Datenbank. **Lesen** erlaubt Abfragen. **Lesen/Schreiben** erlaubt zusätzlich das Einfügen, Ändern und Löschen von Daten. Mit keinem der Profile können Sie Tabellen erstellen.

Die Rechte gelten auch für Tabellen, die `app_owner` später in dieser Datenbank sowohl im Schema `public` als auch in den von `app_owner` erstellten Schemas erstellt. Das Profil **Lesen/Schreiben** erlaubt auch die Nutzung der von diesem Konto erstellten Sequenzen, etwa um beim Einfügen einer Zeile eine ID zu erzeugen.

## Verantwortlichkeiten

Cloud Temple wartet den Server und die PostgreSQL-Datenbanksoftware, führt automatische Sicherungen durch und stellt den Dienst bei Verlust des Servers wieder her.

Sie verwalten die zulässigen Quellen, SQL-Konten und deren Rechte, Schemas, Tabellen und Daten. Überwachen Sie den freien Speicherplatz auf dem gemeinsam genutzten Volume Ihrer Datenbanken.
