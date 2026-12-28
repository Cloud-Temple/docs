---
slug: /dbaas/tutorials/restauration
title: PostgreSQL-Instanz wiederherstellen
sidebar_label: Wiederherstellung
description: Datum und Uhrzeit wählen
---

import fiche from '@site/docs/dbaas/images/dbaas_fiche_001.png';
import restauration from '@site/docs/dbaas/images/dbaas_restauration_001.png';

# PostgreSQL zu einem gewählten Zeitpunkt wiederherstellen

Die Wiederherstellung erstellt eine **neue Instanz** mit allen Datenbanken in ihrem Zustand zum gewählten Zeitpunkt. Die Quellinstanz bleibt verfügbar und nimmt weiterhin die Schreibvorgänge Ihrer Anwendungen entgegen.

Die in den Abbildungen sichtbaren Kennungen, Adressen und Verbindungsparameter sind fiktiv. Verwenden Sie die Werte Ihrer eigenen Instanzen.

Ein Import hat um 16:59 Uhr UTC Ihren Produktkatalog überschrieben. Sie möchten die vorherigen Preise zurückerhalten, ohne den Verkauf zu unterbrechen. Dafür genügt eine bestehende Instanz mit einem Wiederherstellungsfenster, das den gewünschten Zeitpunkt abdeckt. Wählen Sie einen Zeitpunkt nach der letzten Änderung, die erhalten bleiben soll, und vor dem Import.

:::warning[Vor der Bestätigung]
Die neue Instanz übernimmt Angebot, Größe und Speichervolumen der Quelle: Die Wiederherstellung einer Duo-Instanz erstellt eine weitere Duo-Instanz. Sie wird bis zu ihrer Löschung separat abgerechnet. Wenn Sie nur eine Datenbank zurückholen möchten, planen Sie einen Export aus dieser neuen Instanz ein.

Eine durch Wiederherstellung erstellte Instanz bietet kein Wiederherstellungsfenster: Sie können sie ihrerseits nicht wiederherstellen. Wenn Sie Ihre Anwendungen darauf umstellen möchten, lesen Sie zuerst [Eine Anwendung mit der Kopie verbinden](#reconnexion).
:::

## Wiederherstellungszeitpunkt wählen

Öffnen Sie auf der Quellinstanz **Informationen → Sicherung**. Prüfen Sie das **Wiederherstellungsfenster** und die angezeigte Zeitzone.

<img src={fiche} alt="Wiederherstellungsfenster und Schaltfläche Wiederherstellen in der Detailansicht der Quelle" loading="lazy" />

Klicken Sie auf **Wiederherstellen**. Wählen Sie Datum und Uhrzeit innerhalb des angebotenen Fensters. Wenn Ihre Protokolle in UTC geführt werden, rechnen Sie die Uhrzeit des Vorfalls in die Zeitzone des Browsers um.

In diesem Beispiel stellen wir `commandes-exemple` auf den Stand von 16:58 Uhr UTC wieder her, also 17:58 Uhr in Paris am 16. Dezember. Wählen Sie für die Kopie einen noch nie verwendeten Namen, zum Beispiel `commandes-copie`. Prüfen Sie die vorgeschlagenen zugelassenen Quellen, insbesondere wenn die Wiederherstellung einem Wiederherstellungsteam vorbehalten sein soll.

<img src={restauration} alt="Wiederherstellung auf den Stand von 17:58 Uhr in Paris in einer neuen Instanz commandes-copie" loading="lazy" />

Prüfen Sie Datum, Uhrzeit und Zeitzone in der Zusammenfassung noch einmal. Bestätigen Sie und verfolgen Sie die Wiederherstellungsaktivität.

Sobald die neue Instanz **In Betrieb** anzeigt, öffnen Sie ihre Detailansicht. Verwenden Sie ihre eigenen Verbindungsparameter und rufen Sie das Passwort ihres Hauptkontos unter **Konten** ab.

Erneuern Sie auf **der neuen Instanz** das Passwort jedes SQL-Nebenkontos, bevor Sie es wieder verwenden. Prüfen Sie die erwarteten Daten, bevor Sie die Konfiguration Ihrer Anwendungen ändern.

Wenn der Dienst bestätigt, dass der gewählte Zeitpunkt nicht wiederhergestellt werden kann, löscht er die neue Instanz automatisch. Ihr Name bleibt reserviert. Wird das Ergebnis noch überprüft, sehen Sie sich die Aktivität und die Instanzliste an, bevor Sie eine Anfrage erneut starten. Besteht die Situation weiter, kontaktieren Sie den Support.

## Kopie prüfen

Öffnen Sie eine lesende Verbindung zur Kopie mit den [TLS-Parametern dieser Instanz](./quickstart.md#connexion). Prüfen Sie in `psql` mit `\conninfo` Host, Port und Datenbank, bevor Sie irgendetwas ausführen.

Vergleichen Sie in unserem Beispiel den Preis eines durch den Import geänderten Produkts auf der Quelle und auf der Kopie. Die Kopie muss den alten Preis anzeigen. Prüfen Sie auch, ob eine Änderung vorhanden ist, die vor dem gewählten Zeitpunkt erfolgt ist.

Wenn Sie nur die Preise korrigieren möchten, exportieren Sie Artikelnummern und Preise aus der Kopie. Prüfen Sie die seit dem Import erfolgten Änderungen, bevor Sie die Korrektur auf der Quelle anwenden.

## Eine Anwendung mit der Kopie verbinden {/* #reconnexion */}

Wenn Sie [nur eine Datenbank](#une-base) zurückholen, gehen Sie direkt zum nächsten Abschnitt. Um die Kopie anstelle der ursprünglichen Instanz zu verwenden, prüfen Sie zuerst alle betroffenen Datenbanken. Schreibvorgänge, die nach dem gewählten Zeitpunkt auf der Quelle erfolgt sind, werden nicht automatisch übertragen.

:::warning[Die Kopie bietet keine Rückkehr zu einem gewählten Zeitpunkt]
Die Kopie wird automatisch gesichert, aber Sie können sie nicht auf den Stand eines früheren Zeitpunkts wiederherstellen. Ein Fehler nach der Umstellung kann daher nicht durch eine Wiederherstellung rückgängig gemacht werden.

Um diese Möglichkeit zu behalten, importieren Sie die zurückgeholten Daten in die ursprüngliche Instanz oder in eine neue, über das Formular erstellte Instanz. Folgen Sie für die ursprüngliche Instanz dem Abschnitt [Eine einzelne Datenbank zurückholen](#une-base) für jede Datenbank. Folgen Sie für eine neue Instanz dem Abschnitt [Zurückgeholte Daten übertragen](#transfert-copie).

Wenn Sie die Kopie verwenden, exportieren Sie ihre Datenbanken regelmäßig mit `pg_dump`. Ein Export enthält nur die Daten, die zum Zeitpunkt seiner Erstellung vorhanden sind.
:::

1. Prüfen Sie die zugelassenen Quellen und die Rechte des Anwendungskontos auf der Kopie. Öffnen Sie aus dem Netzwerk der Anwendung eine neue Verbindung mit dem Host, dem Port, den TLS-Parametern und dem Passwort der Kopie. Kontrollieren Sie die Daten mit diesem Konto. Prüfen Sie bei einer Duo-Instanz auch den [Umschaltmodus](../../concepts.md#bascule) der Kopie und ändern Sie ihn bei Bedarf.
2. Halten Sie die Schreibvorgänge auf der Quelle an und verarbeiten Sie die seit dem gewählten Zeitpunkt erfolgten Änderungen, die erhalten bleiben sollen. Aktualisieren Sie die Konfiguration jeder Anwendung und erneuern Sie die Verbindungen ihrer Pools. Vergewissern Sie sich vor der Wiederaufnahme der Schreibvorgänge, dass keine Anwendung mehr auf die Quelle schreibt.

## Eine einzelne Datenbank zurückholen {/* #une-base */}

Angenommen, die Instanz enthält `commandes` und `facturation`. Nur die Datenbank `commandes` soll in einen früheren Zustand zurückversetzt werden.

:::warning
Prüfen Sie vor dem Import unter **Metriken** den verfügbaren Platz auf dem Zielvolume. Planen Sie Platz für die Daten, die Indizes und temporäre Dateien ein. Die Größe des komprimierten Archivs reicht nicht aus, um diesen Bedarf abzuschätzen. Reicht der Platz nicht aus, verwenden Sie eine andere Instanz, damit das mit `facturation` geteilte Volume nicht vollläuft.
:::

1. Stellen Sie die Instanz zum gewünschten Zeitpunkt wieder her und prüfen Sie den Inhalt von `commandes` auf der Kopie.
2. Exportieren Sie nur diese Datenbank mit [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) im Custom-Format.
3. Erstellen Sie auf der Zielinstanz eine leere Datenbank unter einem anderen Namen, zum Beispiel `commandes_recuperees`. Importieren Sie das Archiv dort mit [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) unter Verwendung des Hauptkontos. Fehlen die ursprünglichen Rollen, verwenden Sie die Optionen `--no-owner` und `--no-acl` und weisen Sie anschließend die Rechte in der Console zu.
4. Prüfen Sie die Daten und die Rechte. Halten Sie vor der Umstellung die Schreibvorgänge auf der betreffenden Datenbank an und übertragen Sie die seit dem wiederhergestellten Zeitpunkt erfolgten Änderungen, die erhalten bleiben sollen.
5. Aktualisieren Sie die Konfiguration der Anwendungen und erneuern Sie ihre Verbindungen. Prüfen Sie, ob sie die neue Datenbank verwenden, bevor Sie die Schreibvorgänge wieder aufnehmen.

Die ursprüngliche Datenbank `facturation` bleibt aktuell.

### Beispiel mit pg_dump und pg_restore {/* #pg-dump */}

In diesem Beispiel exportieren Sie `commandes` aus **der wiederhergestellten Kopie**. Anschließend importieren Sie das Archiv in `commandes_recuperees`, eine leere Datenbank, die in der Console auf **der ursprünglichen Instanz** erstellt wurde. Die beiden vorhandenen Datenbanken bleiben bestehen.

Verwenden Sie Clientprogramme mit derselben Hauptversion wie der Server. Ersetzen Sie in einem privaten Verzeichnis die Werte in spitzen Klammern durch die [Verbindungsparameter](./quickstart.md#connexion) der jeweiligen Instanz, einschließlich des SSL-Modus: Er kann sich zwischen Solo und Duo unterscheiden. Geben Sie nach Aufforderung das Passwort des jeweiligen Hauptkontos ein.

```bash
umask 077
pg_dump --format=custom --file=commandes.dump \
  --dbname="host=<copy-host> port=<copy-port> dbname=commandes user=app_owner sslmode=<copy-sslmode> sslrootcert=<copy-ca> channel_binding=require"

pg_restore --single-transaction --no-owner --no-acl \
  --dbname="host=<original-host> port=<original-port> dbname=commandes_recuperees user=app_owner sslmode=<original-sslmode> sslrootcert=<original-ca> channel_binding=require" \
  commandes.dump
```

Der Import erfolgt in einer einzigen Transaktion. Die Objekte gehören `app_owner`, und die ursprünglichen Rechte werden nicht übernommen. Prüfen Sie, ob `commandes_recuperees` die Werte vor dem Vorfall enthält und `facturation` ihre neueren Schreibvorgänge behalten hat. Weisen Sie die erforderlichen Rechte neu zu, bevor Sie die Anwendung verbinden. Schützen Sie das Archiv, da es die Daten der Datenbank enthält.

Verwendet eine Spalte eine Sequenz, prüfen Sie, ob beim Einfügen einer neuen Zeile eine eindeutige ID erzeugt wird. Nach einer Wiederherstellung kann die Sequenz über die letzte in der Tabelle vorhandene ID hinaus fortgeschritten sein. Eine Lücke in der Nummerierung allein lässt nicht auf einen Verlust von Zeilen schließen.

## Datenbanken auf eine andere Instanz übertragen {/* #transfert */}

Gehen Sie so vor, um Angebot, Größe oder Speichervolumen zu wechseln oder um von PostgreSQL 17 auf PostgreSQL 18 umzusteigen. Der Export erfolgt aus **der aktiven Instanz**, ohne vorherige Wiederherstellung: Eine wiederhergestellte Kopie enthält die nach dem gewählten Zeitpunkt erfolgten Schreibvorgänge nicht.

1. Erstellen Sie die Zielinstanz mit der gewünschten Konfiguration. Die Datenbank `app` ist dort bereits vorhanden. Erstellen Sie die anderen Datenbanken und anschließend die SQL-Konten mit ihren Rechten.
2. Führen Sie einen ersten Export- und Importtest durch, ohne Ihre Anwendungen zu unterbrechen. Importieren Sie in temporäre Datenbanken mit anderen Namen, damit die endgültigen Datenbanken leer bleiben. So prüfen Sie die Verbindungsparameter beider Instanzen. Messen Sie die Dauer, prüfen Sie die Daten und löschen Sie anschließend diese temporären Datenbanken.
3. Halten Sie die Schreibvorgänge aller Anwendungen auf der aktiven Instanz an. Vergewissern Sie sich, dass keine Sitzung mehr schreibt.
4. Exportieren Sie jede Datenbank aus der aktiven Instanz und importieren Sie sie mit den Befehlen aus dem [vorherigen Beispiel](#pg-dump) in die entsprechende leere Datenbank. Verwenden Sie für den Wechsel von PostgreSQL 17 auf 18 `pg_dump` und `pg_restore` in Version 18. Die Kompatibilität eines Exports aus PostgreSQL 18 mit PostgreSQL 17 ist nicht garantiert.
5. Kontrollieren Sie die Daten und testen Sie eine Verbindung mit jedem Anwendungskonto. Aktualisieren Sie die Konfiguration der Anwendungen, erneuern Sie ihre Verbindungen und nehmen Sie dann die Schreibvorgänge auf der Zielinstanz wieder auf.

Behalten Sie die alte Instanz bis zum Ende Ihrer Prüfungen. Sie wird bis zu ihrer Löschung weiter abgerechnet.

### Zurückgeholte Daten übertragen {/* #transfert-copie */}

Wenn Sie von einer wiederhergestellten Kopie ausgehen, bereiten Sie das Ziel vor und führen Sie den Test wie in den Schritten 1 und 2 durch, exportieren Sie dabei jedoch aus der Kopie. Gehen Sie anschließend in dieser Reihenfolge vor:

1. Halten Sie die Schreibvorgänge auf der Instanz an, die Ihre Anwendungen verwenden, sei es die ursprüngliche Instanz oder die Kopie. Vergewissern Sie sich, dass keine Sitzung mehr schreibt.
2. Exportieren Sie die Datenbanken aus der Kopie und importieren Sie sie in die leeren Datenbanken des Ziels.
3. Wenn Ihre Anwendungen noch die ursprüngliche Instanz verwenden, ermitteln Sie die seit dem gewählten Zeitpunkt erfolgten Schreibvorgänge, die erhalten bleiben sollen, und übertragen Sie sie auf das Ziel. Die Kopie enthält sie nicht.
4. Kontrollieren Sie die Daten und die Rechte. Warten Sie, bis das Wiederherstellungsfenster auf der Zielinstanz angezeigt wird.
5. Aktualisieren Sie die Konfiguration der Anwendungen, erneuern Sie ihre Verbindungen und nehmen Sie dann die Schreibvorgänge auf der Zielinstanz wieder auf.

## Nach der Wiederherstellung

Wenn Sie zu einem Zeitpunkt vor der Erstellung der Kopie zurückkehren müssen, behalten Sie die Quelle und überwachen Sie ihr Wiederherstellungsfenster. Die ältesten Zeitpunkte fallen nach und nach heraus. Die Quelle enthält die auf der Kopie erfolgten Schreibvorgänge nicht. Wenn Sie die Quelle löschen, löschen Sie auch ihren Wiederherstellungsverlauf. Aus einem Export lassen sich nur die Daten zurückholen, die er enthält.

Wenn die Kopie nur zum Extrahieren von Daten diente, [löschen Sie die temporäre Kopie](./administration.md#suppression) nach erfolgreicher Prüfung des Imports. Wenn Ihre Anwendungen nun die Kopie verwenden, behalten Sie sie und exportieren Sie ihre Datenbanken regelmäßig. Prüfen Sie vor jeder Löschung den Namen der Instanz und die Verbindungen jeder Anwendung.
