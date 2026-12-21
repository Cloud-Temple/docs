---
title: Häufige Fragen
description: Hilfe bei Problemen mit Erstellung, Verbindung, SQL-Rechten und Wiederherstellung von PostgreSQL Solo und Duo.
---

# Häufige Fragen zu DBaaS PostgreSQL

## Ich kann keine Instanz erstellen. Was sollte ich prüfen?

Prüfen Sie den ausgewählten Mandanten in der Console. Fehlt der Menüpunkt oder können Sie Instanzen nur anzeigen, lassen Sie die Freischaltung von DBaaS und Ihre [Berechtigungen](../console/iam/concepts.md) von der Administration prüfen. Zum Anzeigen ist `dbaas_read` erforderlich, zum Erstellen `dbaas_write`. Ist ein Angebot ausgegraut, prüfen Sie, ob es für Ihre Organisation verfügbar ist. Schreibrechte allein ermöglichen keinen Zugang zum Pilotbetrieb.

## Was bedeutet „Automatisch“ bei der Verfügbarkeitszone?

**Automatisch** wählt für Solo eine Zone und für Duo zwei verschiedene Zonen aus. Die Umschaltung ist davon unabhängig und erfolgt im Pilotbetrieb manuell.

## Warum ist eine Größe nicht verfügbar?

Die Auswahl im Formular hängt von Organisation, PostgreSQL-Version und Zone ab. Bei Ablehnung wegen Kapazitätsmangels wird keine Instanz erstellt. Wählen Sie eine andere Zone oder Größe.

Bei **Überprüfung läuft** prüfen Sie zuerst Instanzliste und Aktivität. Eine neue Anfrage könnte eine zweite Instanz erzeugen.

## Die Aktivität läuft noch. Soll ich die Anfrage erneut senden? {/* #suivi */}

Aktualisieren Sie die Instanzliste und öffnen Sie die Detailansicht. Suchen Sie nach der Erstellung oder Wiederherstellung nach dem angegebenen Namen. Wenn die Instanz läuft, [testen Sie die Verbindung](./tutorials/postgresql/quickstart.md#connexion) und prüfen Sie die erwarteten Daten. Prüfen Sie bei Datenbanken oder Konten die entsprechende Liste der Instanz.

Wiederholen Sie die Anfrage nicht, solange das Ergebnis unklar ist. Teilen Sie dem Support bei anhaltenden Abweichungen den Mandanten, den Instanznamen, die Aktion, die Uhrzeit mit Zeitzone und gegebenenfalls die Aktivitäts-ID mit. Übermitteln Sie keine Passwörter oder Token.

## Warum sind 32 GiB nicht zulässig?

Der Katalog kann einzelne Werte ausschließen, etwa 32 GiB im Bereich 5–1.024 GiB. Wenn Sie mindestens 32 GiB brauchen, wählen Sie nach Möglichkeit 33 GiB.

## Kann ich nach der Erstellung den Speicher erweitern oder die Instanzgröße ändern? {/* #capacite */}

Die Console unterstützt diese Änderungen an bestehenden Instanzen derzeit nicht. Planen Sie bei PostgreSQL Solo Platz für Daten, Indizes und deren Wachstum ein. Eine weitere Datenbank auf derselben Instanz schafft keinen zusätzlichen Speicherplatz.

[Erstellen Sie eine Instanz](./tutorials/postgresql/quickstart.md) mit den benötigten Ressourcen. Planen Sie die Übertragung jeder Datenbank und die Wiederaufnahme der Schreibvorgänge. Die zeitpunktbezogene Wiederherstellung übernimmt die ursprüngliche Instanz- und Volumegröße. Für eine andere Größe verwenden Sie [Export und Import](./tutorials/postgresql/restauration.md#une-base).

## Wie verbinde ich eine Anwendung aus einem privaten Netzwerk?

Die Verbindung zu PostgreSQL erfolgt über das Internet mit TLS. Die Instanz hat keinen privaten Endpunkt. Wenn Ihre Anwendung ein NAT-Gateway nutzt, geben Sie dessen öffentliche ausgehende IPv4-Adresse als zulässige Quelle an.

## Warum läuft die Verbindung trotz bereiter Instanz in ein Timeout?

Prüfen Sie die öffentliche Ausgangs-IP des SQL-Clients, **Zugelassene Quellen** und ausgehende Firewallregeln. Der auf der Instanzseite angegebene Port kann vom PostgreSQL-Standard abweichen.

## Warum wird das Zertifikat abgelehnt?

**Solo** — Verwenden Sie den DNS-Namen unter **Verbindung**. IP oder Alias passen eventuell nicht zum Zertifikat. Prüfen Sie die [Zertifizierungsstelle](./tutorials/postgresql/quickstart.md#connexion). Liest der Client `system` als Datei, prüfen Sie seine Version und richten Sie einen unterstützten Zertifikatsspeicher ein. Lassen Sie `verify-full` aktiviert.

Verwenden Sie im Duo-Pilotbetrieb die Verbindungsdaten der jeweiligen Instanz. Der Modus `verify-ca` prüft die Zertifikatskette ohne Abgleich des Hostnamens. Falls Ihre Anwendung `verify-full` benötigt, klären Sie die Kompatibilität vor der Bereitstellung mit dem Support.

## Kann ich ein Passwort erneut anzeigen?

Passwörter erscheinen nur einmal. Haben Sie das Fenster vor dem Speichern geschlossen, erneuern Sie das Passwort und aktualisieren Sie alle betroffenen Anwendungen.

## Warum kann ein Lese-/Schreibkonto keine Tabellen anlegen?

**Lesen/Schreiben** gilt für Daten. Prüfen Sie die gewählte Datenbank im SQL-Client und erstellen Sie Tabellen und Schemas mit `app_owner`.

## Was passiert bei einem Ausfall oder während der Wartung?

Bei Verlust des Solo-Servers stellt Cloud Temple den Dienst aus Sicherungen wieder her. Währenddessen sind alle Datenbanken der Instanz nicht verfügbar. Auch Wartungsarbeiten an PostgreSQL können Verbindungen unterbrechen. Richten Sie Ihre Anwendungen so ein, dass sie die Verbindung wiederherstellen.

Bei Verlust des Servers können Schreibvorgänge nach dem letzten wiederherstellbaren Zeitpunkt verloren gehen. Prüfen Sie vor der Wiederaufnahme die Verbindungsparameter in der Console und die letzten Transaktionen Ihrer Anwendung.

**Duo** — Wenden Sie sich im Pilotbetrieb bei Ausfall des Primärservers an den Support. Prüfen Sie vor der manuellen Umschaltung gemeinsam, ob das Replikat aktuell ist. Andernfalls können die letzten Schreibvorgänge verloren gehen.

## Wie nehme ich nach einer Duo-Umschaltung Schreibzugriffe wieder auf? {/* #duo */}

Bei einer Umschaltung wechselt der Primärserver. SQL-Sitzungen können abbrechen. Prüfen Sie nach bestätigter Umschaltung die Verbindungsdaten der Instanz und öffnen Sie neue Sitzungen. Prüfen Sie die zuletzt bestätigten Transaktionen, bevor Sie einen Schreibvorgang mit unklarem Ergebnis wiederholen.

## Was passiert bei der Wiederherstellung einer Duo-Instanz?

Wenn die Wiederherstellung für Ihre Duo-Instanz verfügbar ist, entsteht eine neue Duo-Instanz gleicher Größe und Speicherkapazität. Der Dienst wählt automatisch zwei verschiedene Zonen. Die Quelle bleibt unverändert. Verwenden Sie für die Kopie deren eigene Verbindungsdaten.

## Kann ich eine Sicherung manuell starten oder die Aufbewahrungsfrist verlängern?

Sicherungen erfolgen automatisch und werden sieben Tage lang aufbewahrt. Wenn Sie eine Kopie einer Datenbank länger aufbewahren oder vor einer Änderung erstellen möchten, [exportieren Sie die Datenbank mit `pg_dump`](./tutorials/postgresql/restauration.md#une-base). Der Export verlängert das Wiederherstellungsfenster in der Console nicht.

## Warum ist trotz erfolgreicher Sicherung keine Wiederherstellung möglich?

Bei einer neuen Instanz kann die erste Sicherung bereits geprüft sein, während das Sicherungsverzeichnis noch nicht verfügbar ist. Warten Sie, bis das Wiederherstellungsfenster angezeigt wird, bevor Sie einen Zeitpunkt auswählen.

Die Sicherung bestätigt eine Kopie. Zur Wiederherstellung ist auch das Transaktionsprotokoll erforderlich. Prüfen Sie das **Wiederherstellungsfenster** und WAL-Archivierungswarnungen. Fehlt das Fenster weiterhin, kontaktieren Sie den Support.

## Kann ich genau eine Woche zurückgehen?

Nur innerhalb des angezeigten Fensters. Sieben Tage Aufbewahrung garantieren keine sieben vollen Tage. Der Beginn hängt von der Instanzerstellung und den vorhandenen Sicherungen ab.

## Wie stelle ich eine einzelne Datenbank wieder her?

Stellen Sie die gesamte Instanz als Kopie wieder her. [Exportieren Sie die gewünschte Datenbank](./tutorials/postgresql/restauration.md#une-base) und importieren Sie sie separat. Anwendungen bleiben bis zur Umstellung mit der Quelle verbunden.

## Warum kann ich eine Datenbank oder ein Konto nicht löschen?

Schließen Sie die Sitzungen und warten Sie laufende Vorgänge ab. Entziehen Sie Nebenkonten die Rechte an der Datenbank. Prüfen Sie vor der Kontolöschung eigene Objekte und Abhängigkeiten. Anfangsdatenbank und Hauptkonto lassen sich nicht einzeln löschen.
