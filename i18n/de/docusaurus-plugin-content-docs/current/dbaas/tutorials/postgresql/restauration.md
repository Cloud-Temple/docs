---
slug: /dbaas/tutorials/restauration
title: PostgreSQL-Instanz wiederherstellen
description: Wählen Sie den Zeitpunkt, vergleichen Sie Kopie und Quelle und holen Sie die benötigten Daten zurück.
---

import fiche from '@site/docs/dbaas/images/dbaas_fiche_001.png';
import restauration from '@site/docs/dbaas/images/dbaas_restauration_001.png';

# PostgreSQL zu einem bestimmten Zeitpunkt wiederherstellen

Die Wiederherstellung erzeugt eine **neue Instanz** mit allen Datenbanken zum gewählten Zeitpunkt. Die Quelle bleibt verfügbar und nimmt weiterhin Schreibzugriffe an.

Kennungen, Adressen und Verbindungsdaten in den Abbildungen sind fiktiv. Nutzen Sie Ihre eigenen Werte.

Ein Import hat um 16:59 UTC Ihren Produktkatalog überschrieben. Sie möchten die alten Preise bei laufendem Verkauf abrufen. Verwenden Sie eine bestehende Instanz mit passendem Wiederherstellungsfenster. Wählen Sie einen Zeitpunkt nach der letzten gewünschten Änderung und vor dem Import.

:::warning[Vor der Bestätigung]
Die neue Instanz übernimmt Größe und Speicher der Quelle. Sie wird bis zur Löschung separat berechnet. Für eine einzelne Datenbank planen Sie einen Export aus dieser Instanz ein.
:::

## Zeitpunkt wählen

Öffnen Sie auf der Quelle **Informationen → Sicherung**. Prüfen Sie **Wiederherstellungsfenster** und Zeitzone.

<img src={fiche} alt="Wiederherstellungsfenster und Schaltfläche auf der Quelle" loading="lazy" />

Klicken Sie auf **Wiederherstellen**. Wählen Sie Datum und Uhrzeit im Fenster. Rechnen Sie UTC-Protokollzeiten in die Browserzeitzone um.

Wir stellen `commandes-exemple` zum 16. Dezember um 16:58 UTC wieder her, also 17:58 Uhr in Paris. Wählen Sie einen unbenutzten Namen wie `commandes-copie`. Prüfen Sie die Quellen, besonders bei Zugriff nur durch das Wiederherstellungsteam.

<img src={restauration} alt="Wiederherstellung um 17:58 Uhr Pariser Zeit auf commandes-copie" loading="lazy" />

Prüfen Sie Datum, Uhrzeit und Zeitzone in der Übersicht. Bestätigen und verfolgen Sie die Aktivität.

Öffnen Sie die neue Instanz im Status **In Betrieb**. Verwenden Sie deren Verbindungsdaten und holen Sie das Passwort des Hauptkontos unter **Konten** ab.

Erneuern Sie auf der **neuen Instanz** vor der Nutzung die Passwörter aller SQL-Nebenkonten. Prüfen Sie die Daten vor der Anwendungsumstellung.

Scheitert die Wiederherstellung zum gewählten Zeitpunkt, löscht der Dienst die neue Instanz automatisch. Ihr Name bleibt reserviert.

## Kopie prüfen

Verbinden Sie sich lesend mit den [TLS-Einstellungen der Kopie](./quickstart.md#connexion). Prüfen Sie zuerst in `psql` mit `\conninfo` Host, Port und Datenbank.

Vergleichen Sie ein betroffenes Produkt auf beiden Instanzen. Die Kopie sollte den alten Preis zeigen. Prüfen Sie auch eine Änderung vor dem gewählten Zeitpunkt.

Exportieren Sie für eine reine Preiskorrektur Artikelnummern und Preise aus der Kopie. Prüfen Sie Änderungen seit dem Import vor der Korrektur der Quelle.

## Eine Anwendung mit der wiederhergestellten Kopie verbinden {/* #reconnexion */}

Wenn Sie [nur eine Datenbank](#une-base) wiederherstellen, fahren Sie mit dem nächsten Abschnitt fort. Prüfen Sie vor dem Wechsel zur Kopie alle betroffenen Datenbanken. Spätere Schreibvorgänge auf der Quelle werden nicht automatisch übertragen.

1. Prüfen Sie die zugelassenen Quellen und die Rechte des Anwendungskontos auf der Kopie. Stellen Sie aus dem Anwendungsnetz eine neue Verbindung mit Host, Port, TLS-Einstellungen und Passwort der Kopie her. Prüfen Sie die Daten mit diesem Konto.
2. Halten Sie Schreibvorgänge auf der Quelle an und übernehmen Sie die Änderungen seit dem gewählten Zeitpunkt, die erhalten bleiben sollen. Aktualisieren Sie die Konfiguration jeder Anwendung und erneuern Sie die Verbindungen in den Pools. Stellen Sie vor der Wiederaufnahme sicher, dass keine Anwendung mehr auf die Quelle schreibt.

## Eine einzelne Datenbank wiederherstellen {/* #une-base */}

Ihre Instanz enthält `commandes` und `facturation`. Nur `commandes` soll wiederhergestellt werden.

:::warning
Prüfen Sie vor dem Import unter **Metriken** den freien Platz auf dem Zielvolume. Planen Sie Platz für Daten, Indizes und temporäre Dateien ein. Die Größe des komprimierten Archivs allein reicht zur Schätzung nicht aus. Verwenden Sie bei Platzmangel eine andere Instanz, damit das mit `facturation` geteilte Volume nicht vollläuft.
:::

1. Stellen Sie die Instanz zum gewählten Zeitpunkt wieder her und prüfen Sie `commandes` auf der Kopie.
2. Exportieren Sie nur diese Datenbank mit [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) im Custom-Format.
3. Erstellen Sie am Ziel eine leere Datenbank wie `commandes_recuperees`. Importieren Sie mit [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) als Hauptbenutzer. Fehlen ursprüngliche Rollen, verwenden Sie `--no-owner` und `--no-acl` und vergeben Sie Rechte in der Console.
4. Prüfen Sie Daten und Rechte. Klären Sie vor der Umstellung den Umgang mit späteren Schreibvorgängen.

Die ursprüngliche Datenbank `facturation` bleibt aktuell.

### Beispiel mit pg_dump und pg_restore

Exportieren Sie in diesem Beispiel `commandes` aus **der wiederhergestellten Kopie**. Importieren Sie das Archiv in `commandes_recuperees`, eine leere Datenbank, die Sie in der Console auf **der ursprünglichen Instanz** erstellt haben. Beide vorhandenen Datenbanken bleiben erhalten.

Verwenden Sie Clientprogramme mit derselben Hauptversion wie der Server. Arbeiten Sie in einem privaten Verzeichnis und ersetzen Sie die Platzhalter in spitzen Klammern durch die [Verbindungsparameter](./quickstart.md#connexion) der jeweiligen Instanz. Geben Sie auf Aufforderung das Passwort des jeweiligen Hauptkontos ein.

```bash
umask 077
pg_dump --format=custom --file=commandes.dump \
  --dbname="host=<copy-host> port=<copy-port> dbname=commandes user=app_owner sslmode=verify-full sslrootcert=<copy-ca> channel_binding=require"

pg_restore --single-transaction --no-owner --no-acl \
  --dbname="host=<original-host> port=<original-port> dbname=commandes_recuperees user=app_owner sslmode=verify-full sslrootcert=<original-ca> channel_binding=require" \
  commandes.dump
```

Der Import erfolgt in einer einzigen Transaktion. Die Objekte gehören `app_owner`. Die ursprünglichen Berechtigungen werden nicht übernommen. Prüfen Sie, ob `commandes_recuperees` die Werte vor dem Vorfall enthält und die neueren Änderungen in `facturation` erhalten sind. Vergeben Sie die erforderlichen Rechte, bevor Sie die Anwendung verbinden. Schützen Sie das Archiv, da es die Daten der Datenbank enthält.

Verwendet eine Spalte eine Sequenz, prüfen Sie, ob beim Einfügen einer neuen Zeile eine eindeutige ID erzeugt wird. Nach der Wiederherstellung kann die Sequenz über die letzte ID in der Tabelle hinaus fortgeschritten sein. Eine Lücke in der Nummerierung allein ist kein Beleg für fehlende Zeilen.

## Nach der Wiederherstellung

Wenn Sie einen Zeitpunkt vor der Erstellung der Kopie benötigen, behalten Sie die Quelle und überwachen Sie deren Wiederherstellungsfenster. Mit der Quelle löschen Sie auch ihren Wiederherstellungsverlauf. Ein Export enthält nur die zum Exportzeitpunkt gesicherten Daten.

Wenn Sie die Kopie nur zum Datenexport verwendet haben, [löschen Sie die temporäre Kopie](./administration.md#suppression) nach Prüfung des Imports. Behalten Sie die Kopie, falls Ihre Anwendungen sie jetzt nutzen. Prüfen Sie vor dem Löschen den Instanznamen und die Verbindungen aller Anwendungen.
