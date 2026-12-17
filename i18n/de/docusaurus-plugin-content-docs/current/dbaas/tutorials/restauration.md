---
title: Instanz wiederherstellen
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

Verbinden Sie sich lesend mit den [TLS-Einstellungen der Kopie](../quickstart.md#connexion). Prüfen Sie zuerst in `psql` mit `\conninfo` Host, Port und Datenbank.

Vergleichen Sie ein betroffenes Produkt auf beiden Instanzen. Die Kopie sollte den alten Preis zeigen. Prüfen Sie auch eine Änderung vor dem gewählten Zeitpunkt.

Exportieren Sie für eine reine Preiskorrektur Artikelnummern und Preise aus der Kopie. Prüfen Sie Änderungen seit dem Import vor der Korrektur der Quelle. [Löschen Sie die Kopie](../tutorials.md#suppression) nach der Kontrolle.

## Eine einzelne Datenbank wiederherstellen {/* #une-base */}

Ihre Instanz enthält `commandes` und `facturation`. Nur `commandes` soll wiederhergestellt werden.

1. Stellen Sie die Instanz zum gewählten Zeitpunkt wieder her und prüfen Sie `commandes` auf der Kopie.
2. Exportieren Sie nur diese Datenbank mit [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) im Custom-Format.
3. Erstellen Sie am Ziel eine leere Datenbank wie `commandes_recuperees`. Importieren Sie mit [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) als Hauptbenutzer. Fehlen ursprüngliche Rollen, verwenden Sie `--no-owner` und `--no-acl` und vergeben Sie Rechte in der Console.
4. Prüfen Sie Daten und Rechte. Klären Sie vor der Umstellung den Umgang mit späteren Schreibvorgängen.

Die ursprüngliche Datenbank `facturation` bleibt aktuell. Löschen Sie anschließend die temporäre Kopie.
