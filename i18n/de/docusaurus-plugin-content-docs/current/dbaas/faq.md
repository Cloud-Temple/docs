---
title: Häufige Fragen
description: Lösen Sie häufige Probleme bei Erstellung, Verbindung, SQL-Rechten und Wiederherstellung von DBaaS PostgreSQL.
---

# Häufige Fragen zu DBaaS PostgreSQL

## Ich kann keine Instanz erstellen. Was sollte ich prüfen?

Prüfen Sie den ausgewählten Mandanten in der Console. Fehlt der Menüpunkt oder können Sie Instanzen nur anzeigen, lassen Sie die Freischaltung von DBaaS und Ihre [Berechtigungen](../console/iam/concepts.md) von Ihrer Administration prüfen. Zum Anzeigen ist `dbaas_read` erforderlich, zum Erstellen `dbaas_write`. Ein im Formular ausgegrautes Angebot ist nicht bestellbar.

## Wie wähle ich zwischen Solo und Duo?

Wählen Sie **Solo**, wenn Ihre Anwendung für die Dauer einer Wiederherstellung stillstehen kann, zum Beispiel in Entwicklungs- oder Abnahmeumgebungen. Wählen Sie **Duo**, wenn sie den Betrieb wieder aufnehmen muss, ohne auf diese Wiederherstellung zu warten. Das Angebot lässt sich nach der Erstellung nicht ändern. [Angebote vergleichen](./concepts.md#offres).

Exportieren Sie in beiden Fällen die Daten, die Sie länger als sieben Tage aufbewahren müssen. Der zweite Server einer Duo-Instanz ersetzt keine Sicherung: Er übernimmt auch Löschungen.

## Was passiert, wenn ich bei der Verfügbarkeitszone „Automatisch“ wähle?

Der Dienst wählt eine Zone für Solo oder zwei verschiedene Zonen für Duo aus. Diese Zonen ändern sich nach der Erstellung der Instanz nicht.

Bei Duo ist diese Wahl unabhängig vom [Umschaltmodus](./concepts.md#bascule), der automatisch oder manuell sein kann.

## Warum ist eine Größe nicht verfügbar?

Die Verfügbarkeit hängt von Ihrer Organisation und der verfügbaren Kapazität ab. Beachten Sie die Auswahl im Formular. Wird die Erstellung mangels Kapazität abgelehnt, wird keine Instanz erstellt. Versuchen Sie es mit einer kleineren Größe oder einem kleineren Speichervolumen. Wird die Anfrage weiterhin abgelehnt, kontaktieren Sie den [Support](../console/console_quickstart.md#zugriff-auf-den-technischen-support).

Lautet das Ergebnis **Überprüfung läuft**, prüfen Sie zuerst die Instanzliste und die Aktivität. Eine neue Anfrage könnte eine zweite Instanz erzeugen.

## Die Aktivität läuft noch. Soll ich die Anfrage erneut senden? {/* #suivi */}

Aktualisieren Sie die Instanzliste und öffnen Sie die Detailansicht der betreffenden Ressource. Suchen Sie im Anschluss an eine Erstellung oder Wiederherstellung den angeforderten Namen. Wenn die Instanz in Betrieb ist, [testen Sie die Verbindung](./tutorials/postgresql/quickstart.md#connexion) und prüfen Sie die erwarteten Daten. Prüfen Sie bei einer Datenbank oder einem Konto die entsprechende Liste der Instanz.

Wiederholen Sie die Anfrage nicht, solange das Ergebnis unklar ist. Besteht die Abweichung weiter, teilen Sie dem Support den Mandanten, den Instanznamen, die Aktion, die Uhrzeit mit Zeitzone und die Aktivitäts-ID mit, sofern Sie darauf Zugriff haben. Übermitteln Sie weder Passwörter noch Token.

## Warum lehnt das Formular 32 GiB ab?

Der Katalog bietet 32 GiB bei keiner Größe an. Wenn Sie mindestens 32 GiB benötigen, wählen Sie 33 GiB.

## Kann ich Angebot, Größe oder Speicher nach der Erstellung ändern? {/* #capacite */}

Angebot, Größe und Speicher einer bestehenden Instanz sind nicht änderbar. Sie können also eine Solo-Instanz nicht in eine Duo-Instanz umwandeln. Planen Sie bereits bei der Erstellung Platz für die Daten, die Indizes und deren Wachstum ein. Wenn das Volume fast voll ist, schafft eine weitere Datenbank auf derselben Instanz keinen freien Platz.

Um die Konfiguration zu wechseln, [erstellen Sie eine Instanz](./tutorials/postgresql/quickstart.md) mit den benötigten Ressourcen. Planen Sie die Übertragung jeder Datenbank, die Erstellung der SQL-Konten und die Wiederaufnahme der Schreibvorgänge. Die Wiederherstellung zu einem bestimmten Zeitpunkt übernimmt Angebot, Größe und Speichervolumen der Quelle. Für eine andere Konfiguration [übertragen Sie Ihre Datenbanken von der aktiven Instanz](./tutorials/postgresql/restauration.md#transfert).

## Wie verbinde ich eine Anwendung aus einem privaten Netzwerk?

Die Verbindung zu PostgreSQL erfolgt über das Internet mit TLS. Die Instanz hat keinen privaten Endpunkt. Wenn Ihre Anwendung ein NAT-Gateway nutzt, fügen Sie dessen öffentliche Ausgangs-IPv4-Adresse unter **Zugelassene Quellen** hinzu.

## Warum läuft die Verbindung in ein Timeout, obwohl die Instanz bereit ist?

Der Status der Instanz garantiert nicht, dass Ihr Netzwerk die Verbindung zulässt. Prüfen Sie die öffentliche Ausgangsadresse des Rechners, der die SQL-Sitzung öffnet, die **Zugelassenen Quellen** und die ausgehenden Regeln Ihrer Firewall. Verwenden Sie den in der Detailansicht der Instanz angezeigten Port, der vom üblichen PostgreSQL-Port abweichen kann.

## Warum lehnt mein Client das Zertifikat ab?

Übernehmen Sie den Host genau so, wie er unter **Verbindung** angegeben ist. Ein Alias oder eine andere Adresse passt möglicherweise nicht zum Zertifikat. Prüfen Sie anschließend, ob der Client die [richtige Zertifizierungsstelle](./tutorials/postgresql/quickstart.md#connexion) verwendet. Interpretiert der Client `system` als Dateinamen, prüfen Sie seine Version und konfigurieren Sie den von Ihrem Treiber unterstützten Zertifikatsspeicher. Behalten Sie den Prüfmodus bei, den die Console für Ihre Instanz angibt.

## Kann ich ein Passwort erneut anzeigen?

Das Passwort wird nur einmal angezeigt. Wenn Sie das Fenster geschlossen haben, ohne es zu speichern, erneuern Sie das Passwort des betreffenden Kontos und aktualisieren Sie anschließend die Anwendungen, die es verwenden.

## Warum kann mein Konto mit Lese- und Schreibrechten keine Tabelle erstellen?

Das Profil **Lesen/Schreiben** gilt für die Daten. Verwenden Sie `app_owner`, um Tabellen und Schemas in der gewünschten Datenbank zu erstellen. Prüfen Sie auch, ob Sie in Ihrem SQL-Client die richtige Datenbank ausgewählt haben.

## Was passiert bei einem Ausfall oder einer Wartung?

**Solo** — Bei Verlust des Servers stellt Cloud Temple den Dienst aus den Sicherungen wieder her. Während dieses Eingriffs sind alle Datenbanken der Instanz nicht verfügbar. Auch eine Wartung der Datenbanksoftware kann Verbindungen unterbrechen. Sehen Sie in Ihren Anwendungen eine Wiederverbindung vor.

Schreibvorgänge nach dem letzten wiederherstellbaren Zeitpunkt können verloren gehen. Prüfen Sie vor der Wiederaufnahme der Schreibvorgänge die Verbindungsparameter in der Console und die letzten Transaktionen der Anwendung.

**Duo** — Wenn der Primärserver verloren geht und der zweite Server auf dem aktuellen Stand ist, übernimmt der zweite Server, je nach gewähltem Modus automatisch oder auf Ihre Anweisung. Während der Umschaltung werden die Verbindungen getrennt. Ist der zweite Server im Rückstand oder kann sein Zustand nicht bestätigt werden, liegt die Entscheidung bei Ihnen. Siehe [die einzelnen Situationen im Detail](./concepts.md#bascule).

## Wie nehme ich nach einer Duo-Umschaltung Schreibvorgänge wieder auf? {/* #duo */}

:::danger[Wenn Sie einen Datenverlust akzeptiert haben]
Nehmen Sie die Schreibvorgänge nicht sofort wieder auf. Transaktionen, die Ihrer Anwendung bereits bestätigt wurden, können auf dem neuen Primärserver fehlen, zum Beispiel eine Bestellung oder eine Zahlung. Die Rückkehr des bisherigen Servers fügt sie nicht wieder ein.

1. Halten Sie die Prozesse an, die in Ihre Datenbanken schreiben.
2. Vergleichen Sie die vorhandenen Daten mit den Protokollen Ihrer Anwendung und mit Ihren anderen Systemen. Gehen Sie vom letzten bekannten Rückstand aus, falls er angezeigt wird: Er ist ein Richtwert mit Zeitangabe, keine garantierte Obergrenze.
3. Korrigieren Sie die Abweichungen und nehmen Sie die Prozesse dann wieder auf.
:::

Ihre Verbindungsparameter ändern sich nicht. Öffnen Sie neue Sitzungen und erneuern Sie die Verbindungen der Pools, wenn Ihre Anwendung dies nicht selbst übernimmt.

Wurde eine Verbindung während eines Commits getrennt, kann der Schreibvorgang gespeichert worden sein oder nicht. Prüfen Sie, ob er vorhanden ist, bevor Sie ihn wiederholen, um ein Duplikat zu vermeiden.

## Meine Schreibvorgänge warten auf einer Duo-Instanz. Ist das ein Ausfall?

Wenn der zweite Server nicht mehr verfügbar ist, warten die Schreibvorgänge kurzzeitig ohne Fehlermeldung, bevor sie allein auf dem Primärserver fortgesetzt werden. Stellen Sie die Timeouts Ihrer Anwendung so ein, dass sie diese Pause toleriert. Bricht sie einen wartenden Schreibvorgang ab, prüfen Sie das Ergebnis, bevor Sie ihn wiederholen.

Dauert das Warten an, suchen Sie nach einer Sperre oder einer langen Transaktion und kontaktieren Sie dann den [Support](../console/console_quickstart.md#zugriff-auf-den-technischen-support).

## Was wird bei der Wiederherstellung einer Duo-Instanz erstellt?

Es wird eine neue Duo-Instanz mit derselben Größe und demselben Speichervolumen erstellt. Der Dienst wählt zwei verschiedene Zonen. Die Quelle bleibt unverändert. Wie bei Solo hat die neue Instanz eigene Verbindungsparameter und kann ihrerseits nicht wiederhergestellt werden. Prüfen Sie ihren Umschaltmodus, bevor Sie Ihre Anwendungen damit verbinden.

## Kann ich eine Sicherung manuell starten oder die Aufbewahrung verlängern?

Nein. Die Sicherungen erfolgen automatisch, und ihre Aufbewahrung ist auf sieben Tage eingestellt. Um eine Kopie einer Datenbank länger aufzubewahren oder vor einer Änderung zu erstellen, exportieren Sie die Datenbank direkt aus der aktiven Instanz mit `pg_dump` und passen Sie dafür das [Befehlsbeispiel](./tutorials/postgresql/restauration.md#pg-dump) an. Prüfen Sie, ob Sie dieses Archiv in eine leere Testdatenbank importieren können. Dieser Export verlängert das Wiederherstellungsfenster in der Console nicht.

## Eine Sicherung war erfolgreich. Warum ist die Wiederherstellung nicht verfügbar?

Nach der Erstellung einer Instanz kann die erste Sicherung bereits geprüft sein, während die Bestandsübersicht der Sicherungen noch nicht verfügbar ist. Warten Sie, bis das Wiederherstellungsfenster angezeigt wird, bevor Sie einen Zeitpunkt auswählen.

Die letzte Sicherung zeigt an, dass eine Kopie erstellt wurde. Um einen Wiederherstellungszeitpunkt anzubieten, benötigt der Dienst auch das erforderliche Transaktionsprotokoll. Prüfen Sie das **Wiederherstellungsfenster** und die Warnungen zur WAL-Archivierung. Ist das Fenster weiterhin nicht verfügbar, kontaktieren Sie den [Support](../console/console_quickstart.md#zugriff-auf-den-technischen-support).

Eine durch Wiederherstellung erstellte Instanz bietet kein Wiederherstellungsfenster, auch wenn ihre Sicherungen erfolgreich sind. Um zu einem Zeitpunkt vor ihrer Erstellung zurückzukehren, verwenden Sie die ursprüngliche Instanz, sofern sie noch existiert und ihr Fenster diesen Zeitpunkt abdeckt. Siehe [Eine Anwendung mit der Kopie verbinden](./tutorials/postgresql/restauration.md#reconnexion).

## Kann ich genau eine Woche zurückgehen?

Nur wenn der gesuchte Zeitpunkt im angezeigten Fenster liegt. Eine Instanz, die vor weniger als sieben Tagen erstellt wurde, bietet einen kürzeren Verlauf. Das Fenster kann auch fehlen, wenn die Archivierung des Transaktionsprotokolls fehlschlägt oder die Instanz durch Wiederherstellung erstellt wurde.

## Wie stelle ich eine Datenbank wieder her, ohne die anderen zu verändern?

Die Wiederherstellung erstellt eine Kopie der gesamten Instanz. Anschließend können Sie [nur die benötigte Datenbank extrahieren](./tutorials/postgresql/restauration.md#une-base) und separat importieren. Die Anwendungen bleiben mit der Quelle verbunden, solange Sie ihre Konfiguration nicht ändern.

## Warum wird das Löschen einer Datenbank oder eines Kontos abgelehnt?

Schließen Sie die betreffenden Sitzungen und prüfen Sie, ob der vorherige Vorgang abgeschlossen ist. Entziehen Sie bei einer Datenbank die Rechte, die Nebenkonten zugewiesen sind. Prüfen Sie bei einem Konto die Objekte, die ihm gehören, und seine Abhängigkeiten. Die Console schützt die erste Datenbank und das Hauptkonto vor dem einzelnen Löschen.
