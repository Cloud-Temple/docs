---
title: Häufige Fragen
description: Hilfe bei Problemen mit Erstellung, Verbindung, SQL-Rechten und Wiederherstellung von PostgreSQL Solo.
---

# Häufige Fragen zu DBaaS PostgreSQL

## Was bedeutet „Automatisch“ bei der Verfügbarkeitszone?

Der Dienst wählt bei der Erstellung eine Zone aus. Sie finden sie unter **Informationen**. Solo bleibt in einer Zone. **Automatisch** aktiviert keine zonenübergreifende Replikation.

## Warum ist eine Größe nicht verfügbar?

Die Auswahl im Formular hängt von Organisation, PostgreSQL-Version und Zone ab. Bei Ablehnung wegen Kapazitätsmangels wird keine Instanz erstellt. Wählen Sie eine andere Zone oder Größe.

Bei **Überprüfung läuft** prüfen Sie zuerst Instanzliste und Aktivität. Eine neue Anfrage könnte eine zweite Instanz erzeugen.

## Warum sind 32 GiB nicht zulässig?

Der Katalog kann einzelne Werte ausschließen, etwa 32 GiB im Bereich 5–1.024 GiB. Wenn Sie mindestens 32 GiB brauchen, wählen Sie nach Möglichkeit 33 GiB.

## Wie verbinde ich eine Anwendung aus einem privaten Netzwerk?

Die Verbindung zu PostgreSQL erfolgt über das Internet mit TLS. Die Instanz hat keinen privaten Endpunkt. Wenn Ihre Anwendung ein NAT-Gateway nutzt, geben Sie dessen öffentliche ausgehende IPv4-Adresse als zulässige Quelle an.

## Warum läuft die Verbindung trotz bereiter Instanz in ein Timeout?

Prüfen Sie die öffentliche Ausgangs-IP des SQL-Clients, **Zugelassene Quellen** und ausgehende Firewallregeln. Der auf der Instanzseite angegebene Port kann vom PostgreSQL-Standard abweichen.

## Warum wird das Zertifikat abgelehnt?

Verwenden Sie den DNS-Namen unter **Verbindung**. IP oder Alias passen eventuell nicht zum Zertifikat. Prüfen Sie die [Zertifizierungsstelle](./quickstart.md#connexion). Liest der Client `system` als Datei, prüfen Sie seine Version und richten Sie einen unterstützten Zertifikatsspeicher ein. Lassen Sie `verify-full` aktiviert.

## Kann ich ein Passwort erneut anzeigen?

Passwörter erscheinen nur einmal. Haben Sie das Fenster vor dem Speichern geschlossen, erneuern Sie das Passwort und aktualisieren Sie alle betroffenen Anwendungen.

## Warum kann ein Lese-/Schreibkonto keine Tabellen anlegen?

**Lesen/Schreiben** gilt für Daten. Prüfen Sie die gewählte Datenbank im SQL-Client und erstellen Sie Tabellen und Schemas mit `app_owner`.

## Was passiert bei einem Ausfall oder während der Wartung?

Bei Verlust des Solo-Servers stellt Cloud Temple den Dienst aus Sicherungen wieder her. Währenddessen sind alle Datenbanken der Instanz nicht verfügbar. Auch Wartungsarbeiten an PostgreSQL können Verbindungen unterbrechen. Richten Sie Ihre Anwendungen so ein, dass sie die Verbindung wiederherstellen.

## Kann ich eine Sicherung manuell starten oder die Aufbewahrungsfrist verlängern?

Sicherungen erfolgen automatisch und werden sieben Tage lang aufbewahrt. Wenn Sie eine Kopie einer Datenbank länger aufbewahren oder vor einer Änderung erstellen möchten, [exportieren Sie die Datenbank mit `pg_dump`](./tutorials/restauration.md#une-base). Der Export verlängert das Wiederherstellungsfenster in der Konsole nicht.

## Warum ist trotz erfolgreicher Sicherung keine Wiederherstellung möglich?

Bei einer neuen Instanz kann die erste Sicherung bereits geprüft sein, während das Sicherungsverzeichnis noch nicht verfügbar ist. Warten Sie, bis das Wiederherstellungsfenster angezeigt wird, bevor Sie einen Zeitpunkt auswählen.

Die Sicherung bestätigt eine Kopie. Zur Wiederherstellung ist auch das Transaktionsprotokoll erforderlich. Prüfen Sie das **Wiederherstellungsfenster** und WAL-Archivierungswarnungen. Fehlt das Fenster weiterhin, kontaktieren Sie den Support.

## Kann ich genau eine Woche zurückgehen?

Nur innerhalb des angezeigten Fensters. Sieben Tage Aufbewahrung garantieren keine sieben vollen Tage. Der Beginn hängt von der Instanzerstellung und den vorhandenen Sicherungen ab.

## Wie stelle ich eine einzelne Datenbank wieder her?

Stellen Sie die gesamte Instanz als Kopie wieder her. [Exportieren Sie die gewünschte Datenbank](./tutorials/restauration.md#une-base) und importieren Sie sie separat. Anwendungen bleiben bis zur Umstellung mit der Quelle verbunden.

## Warum kann ich eine Datenbank oder ein Konto nicht löschen?

Schließen Sie die Sitzungen und warten Sie laufende Vorgänge ab. Entziehen Sie Nebenkonten die Rechte an der Datenbank. Prüfen Sie vor der Kontolöschung eigene Objekte und Abhängigkeiten. Anfangsdatenbank und Hauptkonto lassen sich nicht einzeln löschen.
