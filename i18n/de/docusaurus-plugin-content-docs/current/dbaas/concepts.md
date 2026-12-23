---
title: Konzepte
description: Architektur, Größen, Grenzwerte, Sicherungen und Sicherheit von DBaaS PostgreSQL mit den Angeboten Solo und Duo.
---

import Link from '@docusaurus/Link';

## Einführung

**DBaaS** (*Database as a Service*) stellt PostgreSQL-Instanzen bereit, die Sie in der Cloud Temple-Console erstellen und verwalten. Cloud Temple betreibt den Server, die Datenbanksoftware und die Sicherungen. Sie verwalten Ihre Datenbanken, Ihre Daten und die Zugriffe Ihrer Anwendungen.

Der Dienst richtet sich an Teams, die PostgreSQL nutzen, den Betrieb aber nicht selbst übernehmen möchten. Das Angebot **Solo** eignet sich insbesondere für Entwicklung, Abnahmetests und Anwendungen, die eine Unterbrechung verkraften. Das Angebot **Duo** richtet sich an Anwendungen, die bei Verlust eines Servers nicht auf eine Wiederherstellung warten können.

Eine **Instanz** ist die Ressource, die Sie in der Console erstellen, konfigurieren und löschen. Sie kann mehrere Datenbanken enthalten. Das **Angebot** legt die Anzahl der Server der Instanz und deren Verteilung auf die Verfügbarkeitszonen fest.

## Vorteile

| Vorteil | Beschreibung |
| --- | --- |
| Betrieb inbegriffen | Der Dienst übernimmt die Wartung des Servers und der PostgreSQL-Datenbanksoftware |
| Dimensionierung über zwei Parameter | Bei der Erstellung wählen Sie Größe und Speichervolumen unabhängig voneinander |
| Kontinuität nach Bedarf | Sie wählen für jede Instanz Solo oder Duo, je nach Kritikalität der Anwendung |
| Rückkehr zu einem bestimmten Zeitpunkt | Sie erhalten die Daten in dem Zustand, den sie zu einem gewählten Zeitpunkt hatten, auch zwischen zwei täglichen Sicherungen |
| Kontrollierte Zugriffe | Sie legen fest, welche Adressen sich verbinden dürfen und welche Rechte jedes Konto an jeder Datenbank hat |
| Standardwerkzeuge | Ihre gewohnten PostgreSQL-Clients, -Treiber und -Werkzeuge verbinden sich ohne proprietäre Komponente |

## Funktionen

Als Datenbanksystem wird **PostgreSQL** angeboten. In der Console können Sie:

- eine Instanz, ihre Datenbanken und ihre SQL-Konten erstellen und löschen;
- einem Konto für jede Datenbank einzeln das Profil **Lesen** oder **Lesen/Schreiben** zuweisen;
- die Adressen ändern, die sich verbinden dürfen;
- eine Instanz zu einem bestimmten Zeitpunkt in einer neuen Instanz wiederherstellen;
- den Umschaltmodus einer Duo-Instanz wählen;
- die Metriken und Aktivitäten der Instanz einsehen.

Jede Einstellung gilt für die gesamte Instanz oder für eine Datenbank:

| Einstellung | Geltungsbereich | Beispiel |
| --- | --- | --- |
| Verfügbarkeitszone | Instanz | Eine Zone für Solo oder zwei verschiedene Zonen für Duo wählen oder die Wahl dem Dienst überlassen |
| Größe und Speicher | Alle Datenbanken | Zwei Datenbanken teilen sich das bei der Erstellung gewählte Volume |
| Zugelassene Quellen | Alle Verbindungen zur Instanz | Die Internet-Ausgangsadresse Ihrer Anwendung zulassen |
| SQL-Rechte | Konto und Datenbank | Leserechte für eine Datenbank und Lese- und Schreibrechte für eine andere vergeben |
| Wiederherstellung | Gesamte Instanz | Alle Datenbanken zum selben Zeitpunkt in einer neuen Instanz wiederherstellen |

## Architektur

Eine Solo-Instanz läuft auf einem Server in einer Verfügbarkeitszone. Eine Duo-Instanz läuft auf zwei Servern in zwei verschiedenen Zonen. Die **Größe** bestimmt die Anzahl der virtuellen Prozessoren und den Arbeitsspeicher jedes Servers. Der **Speicher** bestimmt den Platz, der für alle Datenbanken zusammen verfügbar ist. Wenn Sie einer bestehenden Instanz eine Datenbank hinzufügen, wird für diese weder Arbeitsspeicher noch ein eigenes Volume reserviert.

Ihre Anwendungen verbinden sich über das Internet per TLS mit dem Host und dem Port der jeweiligen Instanz. Nur die von Ihnen zugelassenen Adressen können eine Verbindung öffnen.

### Angebote Solo und Duo {/* #offres */}

| | Solo | Duo |
| --- | --- | --- |
| Server | Ein Server in einer Zone | Zwei Server in zwei Zonen |
| Kopien der Daten | Eine Kopie | Zwei Kopien mit synchroner Replikation |
| Verlust des Primärservers | Wiederinbetriebnahme aus den Sicherungen | Umschaltung auf den zweiten Server, abhängig von dessen Zustand und dem gewählten Modus |
| Größen | S bis 8XL | M bis 8XL |
| Automatische Sicherungen und Wiederherstellung zu einem bestimmten Zeitpunkt | Ja | Ja |

Bei einer Duo-Instanz verwenden Ihre Anwendungen einen einzigen Verbindungspunkt, der zum **Primärserver** führt. Der **zweite Server** hält eine Kopie der Daten und ist nicht für Lesezugriffe erreichbar. Wenn beide Server synchron sind, wartet jeder Schreibvorgang auf die Bestätigung des zweiten Servers und ist daher etwas langsamer als bei einer Solo-Instanz.

Duo schützt Ihre Datenbanken vor dem Verlust eines Servers. Löschungen und Eingabefehler werden ebenfalls repliziert. Um zu einem früheren Stand zurückzukehren, verwenden Sie die [Wiederherstellung zu einem bestimmten Zeitpunkt](#sauvegardes).

## Regionen und Verfügbarkeitszonen

DBaaS PostgreSQL ist in der Region **FR1** verfügbar. Die Daten werden in Frankreich gehostet.

Bei der Erstellung wählen Sie eine Verfügbarkeitszone für Solo oder zwei verschiedene Zonen für Duo. Sie können auch **Automatisch** beibehalten. Dann trifft der Dienst diese Wahl für Sie. Die Zonen einer Instanz ändern sich nach der Erstellung nicht.

Siehe [Konzepte der Regionen und Verfügbarkeitszonen](../additional_content/concepts_regional.md).

## Technische Spezifikationen

### Größen {/* #gabarits */}

| Solo | Duo | vCPU je Server | Arbeitsspeicher je Server |
| --- | --- | --- | --- |
| Solo S | — | 1 | 2 GiB |
| Solo M | Duo M | 2 | 4 GiB |
| Solo L | Duo L | 2 | 8 GiB |
| Solo XL | Duo XL | 4 | 16 GiB |
| Solo 2XL | Duo 2XL | 8 | 32 GiB |
| Solo 4XL | Duo 4XL | 16 | 64 GiB |
| Solo 8XL | Duo 8XL | 32 | 128 GiB |

Die Abfragen Ihrer Anwendungen werden auf dem Primärserver ausgeführt. Eine Duo-M-Instanz bietet Ihren Datenbanken daher dieselbe Rechenleistung wie eine Solo-M-Instanz.

Wenn Ihre Anwendung mehr Arbeitsspeicher benötigt, bietet die Größe L doppelt so viel Arbeitsspeicher wie M bei gleicher vCPU-Anzahl. XL ist die kleinste Größe mit mehr als zwei vCPU.

### Speicher

Sie wählen das Volumen unabhängig von der Größe. Der Katalog bietet 5 bis 1.024 GiB in Schritten von 1 GiB, mit Ausnahme von 32 GiB. Die Erstellung wird abgelehnt, wenn die verfügbare Kapazität zum Zeitpunkt der Anfrage nicht ausreicht.

Bei einer Duo-Instanz hält jeder Server eine vollständige Kopie der Daten. Wenn Sie 100 GiB wählen, stehen Ihren Datenbanken 100 GiB zur Verfügung.

### Grenzwerte

| Element | Grenzwert |
| --- | --- |
| Angebot, Größe, Speicher, Zonen und Hauptversion | Nach der Erstellung der Instanz nicht änderbar |
| Zugelassene Quellen | 1 bis 16 IPv4-Bereiche im CIDR-Format je Instanz. IPv6 und `0.0.0.0/0` werden nicht akzeptiert |
| Netzwerkzugriff | Nur über das Internet, ohne privaten Endpunkt |
| Gleichzeitige Verbindungen | Begrenzte Anzahl je Instanz: Bemessen Sie die Verbindungspools Ihrer Anwendungen möglichst genau nach dem tatsächlichen Bedarf |
| Name einer Instanz | Höchstens 128 Zeichen. Der Name einer gelöschten Instanz bleibt reserviert |
| Name einer Datenbank oder eines Kontos | Höchstens 63 Zeichen. Die Präfixe `pg_` und `dbaas_` werden abgelehnt |
| Rechte eines Nebenkontos | Höchstens 16 Datenbanken |
| Sicherungen | Nur automatisch, mit einer auf sieben Tage eingestellten Aufbewahrung |
| Durch Wiederherstellung erstellte Instanz | Kann ihrerseits nicht zu einem bestimmten Zeitpunkt wiederhergestellt werden |
| Zweiter Server einer Duo-Instanz | Kein Lesezugriff |
| `UNLOGGED`-Tabellen auf einer Duo-Instanz | Inhalt wird nicht repliziert und geht bei einer Umschaltung verloren |
| PostgreSQL-Privilegien | Kein Superuser-Konto |

Wenn Sie Angebot, Größe oder Speichervolumen wechseln möchten, lesen Sie die [FAQ](./faq.md#capacite).

## Sicherheit und Compliance

DBaaS PostgreSQL wird auf einer Infrastruktur gehostet, die nach SecNumCloud qualifiziert sowie nach HDS und ISO 27001 zertifiziert ist. Der Dienst DBaaS selbst ist nicht nach SecNumCloud qualifiziert.

### Drei Voraussetzungen für den Datenzugriff

1. **Netzwerk.** Die öffentliche Ausgangs-IPv4-Adresse des SQL-Clients muss in einem für die Instanz zugelassenen Bereich liegen. Nutzt der Client ein Gateway, zählt die Adresse nach der Netzwerkadressübersetzung (NAT).
2. **Verschlüsselte Verbindung.** Verwenden Sie den Host, den Port, die Zertifizierungsstelle und den TLS-Modus, die für Ihre Instanz angegeben sind.
3. **SQL-Konto.** Das Konto muss aktiv sein und die erforderlichen Rechte für die angeforderte Datenbank besitzen.

Mit den <Link to="/console/iam/concepts">Console-Berechtigungen</Link> verwalten Sie den Dienst. Um eine PostgreSQL-Sitzung zu öffnen, verwenden Sie ein SQL-Konto der Instanz.

### Hauptkonto und Anwendungskonten

Die erste Datenbank heißt `app`. Mit dem Hauptkonto `app_owner` können Sie Schemas, Tabellen und Indizes in den verwalteten Datenbanken der Instanz erstellen. Es hat keine PostgreSQL-Superuser-Rechte.

Erstellen Sie für den laufenden Betrieb ein Konto je Anwendung und vergeben Sie die erforderlichen Rechte für jede Datenbank. **Lesen** erlaubt das Abfragen der Daten. **Lesen/Schreiben** erlaubt zusätzlich das Einfügen, Ändern und Löschen von Daten. Mit keinem der beiden Profile können Sie eine Tabelle erstellen oder mit `TRUNCATE` leeren.

Die Rechte gelten auch für Tabellen, die `app_owner` später in der betreffenden Datenbank erstellt, sowohl in `public` als auch in den von `app_owner` erstellten Schemas. Das Profil **Lesen/Schreiben** erlaubt auch die Nutzung der von diesem Konto erstellten Sequenzen, etwa um beim Einfügen eine ID zu erzeugen.

## Sicherung und Kontinuität

### Sicherungen und Wiederherstellungsfenster {/* #sauvegardes */}

Eine automatische Sicherung ist täglich zwischen **03:00 und 03:30 Uhr UTC** geplant. Wird ein Termin verpasst, kann die Sicherung später außerhalb dieses Zeitraums ausgeführt werden. Einmal pro Woche ist eine Vollsicherung vorgesehen, an den übrigen Tagen differenzielle Sicherungen. Die Aufbewahrung ist auf **sieben Tage** eingestellt.

Zwischen zwei Sicherungen zeichnet PostgreSQL die Änderungen in seinem Transaktionsprotokoll (WAL) auf. Bei einer Wiederherstellung zu einem bestimmten Zeitpunkt (*Point-in-Time Recovery*, PITR) geht der Dienst von einer Sicherung aus und spielt dieses Protokoll bis zum gewünschten Zeitpunkt ein.

Das in der Console angezeigte **Wiederherstellungsfenster** gibt die Zeitpunkte an, die Sie auswählen können. Der Beginn hängt von den aufbewahrten Sicherungen ab, das Ende von der Archivierung des Protokolls. Eine erst kürzlich erstellte Instanz bietet daher einen Verlauf von weniger als sieben Tagen.

Die Wiederherstellung erstellt eine neue Instanz mit dem Angebot, der Größe, dem Speichervolumen und der Hauptversion der Quelle. Diese neue Instanz wird automatisch gesichert, bietet aber kein Wiederherstellungsfenster.

:::tip[Beispiel]
Eine versehentliche Löschung wurde um 14:12 Uhr per Commit festgeschrieben. Wenn das angebotene Fenster 14:11 Uhr abdeckt, können Sie die Instanz auf den Stand von 14:11 Uhr wiederherstellen, auch wenn die tägliche Sicherung mehrere Stunden zuvor erfolgt ist. Die Kopie enthält die gelöschten Daten und keine der Änderungen, die nach 14:11 Uhr erfolgt sind.
:::

Siehe [Tutorial zur Wiederherstellung](./tutorials/postgresql/restauration.md).

### Verlust des Servers oder Wartung einer Solo-Instanz {/* #panne-solo */}

Bei Verlust des Servers wird der Dienst aus den Sicherungen wiederhergestellt. Während dieses Eingriffs sind alle Datenbanken der Instanz nicht verfügbar, und Schreibvorgänge nach dem letzten wiederherstellbaren Zeitpunkt können verloren gehen. Auch eine Wartung der Datenbanksoftware kann Verbindungen unterbrechen. Sehen Sie daher in Ihren Anwendungen eine automatische Wiederverbindung vor.

### Umschaltung einer Duo-Instanz {/* #bascule */}

Bei einer **Umschaltung** wird der zweite Server zum Primärserver. Sie wählen den Umschaltmodus:

- **Automatisch** (Standard). Wenn der Primärserver verloren geht und der zweite Server auf dem aktuellen Stand ist, übernimmt der zweite Server ohne Eingriff.
- **Manuell**. Bei Verlust des Primärservers wartet die Umschaltung auf Ihre Anweisung. Bis dahin sind Ihre Datenbanken nicht verfügbar. Cloud Temple kann die Instanz jedoch ohne Datenverlust umschalten, entweder bei einer angekündigten Wartung oder zu ihrem Schutz, wenn ihr Volume fast voll ist.

| Situation | Folge |
| --- | --- |
| Der Primärserver ist verloren, der zweite Server ist auf dem aktuellen Stand | Der zweite Server übernimmt, je nach gewähltem Modus automatisch oder auf Ihre Anweisung. Die bestätigten Schreibvorgänge bleiben erhalten. Kehrt der bisherige Primärserver nicht zurück, erstellt Cloud Temple ihn neu |
| Der Primärserver ist verloren, der zweite Server ist im Rückstand oder sein Zustand kann nicht bestätigt werden | Keine automatische Umschaltung, unabhängig vom Modus. Sie entscheiden: auf die Rückkehr des Primärservers warten oder umschalten und dabei den Verlust bereits bestätigter Schreibvorgänge akzeptieren. Ihre Datenbanken sind bis zu Ihrer Entscheidung oder bis zur Rückkehr des Servers nicht verfügbar |
| Der zweite Server ist verloren | Die Schreibvorgänge werden kurzzeitig ausgesetzt und dann allein auf dem Primärserver fortgesetzt. Cloud Temple erstellt den zweiten Server neu |
| Die Zone, über die der Netzwerkzugriff auf die Datenbanken läuft, ist verloren | Cloud Temple stellt den Zugriff durch einen manuellen Eingriff wieder her. Bis dahin sind Ihre Datenbanken nicht erreichbar. Die bereits replizierten Daten bleiben in der anderen Zone erhalten. Ist auch der Primärserver verloren, gelten die oben genannten Umschaltregeln |
| Beide Server sind verloren | Der Dienst wird wie bei einer Solo-Instanz aus den Sicherungen wiederhergestellt |

Nach dem Verlust eines Servers arbeitet die Instanz mit nur einer Kopie der Daten, bis wieder ein zweiter Server vorhanden ist. Bei einem weiteren Ausfall in diesem Zeitraum ist keine Umschaltung möglich.

Nach einer Umschaltung oder einem Eingriff kann der aktive Modus vorübergehend von dem Modus abweichen, den Sie gewählt haben. Wenn Sie den manuellen Modus verwenden, prüfen Sie, ob er wieder aktiv ist. Bis dahin kann ein weiterer Ausfall eine automatische Umschaltung ohne Datenverlust auslösen.

Eine Umschaltung trennt die laufenden Verbindungen. Ihre Anwendungen verbinden sich mit denselben Parametern erneut. Sehen Sie eine automatische Wiederverbindung vor und prüfen Sie die Transaktionen, deren Ergebnis unbekannt geblieben ist.

:::warning[Modus während eines Ausfalls wechseln]
Wenn Ihre Instanz auf Ihre Anweisung wartet und die Umschaltung ohne Datenverlust möglich ist, löst der Wechsel in den automatischen Modus sie sofort aus. Wenn Schreibvorgänge verloren gehen könnten, reicht ein Moduswechsel nicht aus: Ihre ausdrückliche Zustimmung bleibt erforderlich.
:::

:::warning[Garantie für Schreibvorgänge beibehalten]
Eine Sitzung, die `synchronous_commit` auf `local` oder `off` setzt, wartet nicht mehr auf die Bestätigung des zweiten Servers. Ihre letzten Schreibvorgänge können bei einer Umschaltung verloren gehen, auch wenn PostgreSQL sie bestätigt hat. Behalten Sie für wichtige Daten die Standardeinstellung bei.
:::

In den [FAQ](./faq.md#duo) erfahren Sie, wie Sie Schreibvorgänge nach einer Umschaltung wieder aufnehmen.

## Versionen und Lebenszyklus

Sie wählen die Hauptversion von PostgreSQL bei der Erstellung: **18** oder **17**. Das Formular zeigt die für das gewählte Angebot verfügbaren Versionen. Bei der Wiederherstellung bleibt die Hauptversion der Quelle erhalten. Um von PostgreSQL 17 auf PostgreSQL 18 zu wechseln, erstellen Sie eine Instanz mit Version 18 und [übertragen Sie Ihre Datenbanken dorthin](./tutorials/postgresql/restauration.md#transfert).

## Dienstverfügbarkeit

Cloud Temple verpflichtet sich für die Angebote Solo und Duo zu einer Verfügbarkeit von 99,5 % pro Kalendermonat. Die Messmethode und die Ausschlüsse sind in Ihren Vertragsbedingungen festgelegt.

## Verantwortlichkeiten

Cloud Temple übernimmt die Wartung des Servers und der PostgreSQL-Datenbanksoftware, die automatischen Sicherungen und die Wiederinbetriebnahme bei Verlust eines Servers. Bei einer Duo-Instanz erstellt Cloud Temple auch den verlorenen Server neu.

Sie wählen den Umschaltmodus einer Duo-Instanz und entscheiden über eine Umschaltung, bei der Schreibvorgänge verloren gehen würden. Sie verwalten die zugelassenen Quellen, die SQL-Konten und deren Rechte, die Schemas, die Tabellen und die Daten. Überwachen Sie den verfügbaren Platz auf dem Volume, das sich Ihre Datenbanken teilen.

## Reversibilität

Sie exportieren Ihre Datenbanken jederzeit selbstständig mit den Standardwerkzeugen von PostgreSQL und ohne proprietäres Format. Das Tutorial [Datenbanken auf eine andere Instanz übertragen](./tutorials/postgresql/restauration.md#transfert) beschreibt das Vorgehen mit `pg_dump` und `pg_restore`. SQL-Konten und ihre Passwörter sind nicht Teil des Exports einer Datenbank: Legen Sie sie auf der Zielinstanz neu an.

Beim Löschen einer Instanz werden auch ihre Sicherungen vernichtet. Exportieren Sie Ihre Daten und prüfen Sie Ihre Exporte, bevor Sie die Löschung anfordern.

## Preise

Der Dienst wird stundenweise abgerechnet; jede angefangene Stunde ist zu bezahlen. Der Speicher einer Duo-Instanz wird nur einmal berechnet, beide Kopien inbegriffen. Bei beiden Angeboten sind die Sicherungen bis zum Doppelten des zugewiesenen Speichers inbegriffen, gemessen nach der Komprimierung. Das darüber hinausgehende Volumen wird separat abgerechnet. Die Preise finden Sie auf der Produktseite der Cloud Temple-Website:
[DBaaS PostgreSQL — Preise](https://www.cloud-temple.com/produits/database-as-a-service-postgresql/).
