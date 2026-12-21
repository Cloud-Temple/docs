---
slug: /dbaas/tutorials
title: PostgreSQL Solo verwalten
description: Verwalten Sie SQL-Konten und Netzwerk, prüfen Sie Metriken und stellen Sie PostgreSQL Solo zu einem bestimmten Zeitpunkt wieder her.
---

import base from '@site/docs/dbaas/images/dbaas_base_001.png';
import bases from '@site/docs/dbaas/images/dbaas_bases_001.png';
import compte from '@site/docs/dbaas/images/dbaas_compte_001.png';
import comptes from '@site/docs/dbaas/images/dbaas_comptes_001.png';
import rotation from '@site/docs/dbaas/images/dbaas_rotation_001.png';
import metriques from '@site/docs/dbaas/images/dbaas_metriques_001.png';

# PostgreSQL Solo verwalten

Öffnen Sie unter **Datenbanken → Instanzen** eine Instanz mit Status **In Betrieb**. Warten Sie vor jedem weiteren Vorgang auf dessen Vorgänger. Mit entsprechenden Rechten finden Sie die **Console-Aktivitäten** unter **Informationen**.

- [Instanz bereitstellen und verbinden](./quickstart.md)
- [Zugriff mit psql und Sequelize prüfen](./connexion.md)
- [Instanz zu einem bestimmten Zeitpunkt wiederherstellen](./restauration.md)

## Datenbank und Anwendungskonto erstellen {/* #compte */}

Die Anwendung liest und ändert `commandes` mit `service_commandes`. Nutzen Sie das Hauptkonto nur für die Erstellung von SQL-Objekten.

### Datenbank hinzufügen

Klicken Sie unter **Datenbanken** auf **Neue Datenbank**, geben Sie `commandes` ein und bestätigen Sie. Prüfen Sie nach Abschluss der Aktivität die Liste.

<img src={base} alt="Datenbank commandes erstellen" loading="lazy" />

Prüfen Sie den Status **Bereit**. Erstellen Sie Schemas und Tabellen in `commandes` mit `app_owner`.

<img src={bases} alt="app und commandes auf derselben Instanz bereit" loading="lazy" />

### Zugriff gewähren

Wählen Sie unter **Konten** die Option **Neues Konto** und geben Sie `service_commandes` ein. Wählen Sie `commandes` und **Lesen/Schreiben**. Für Berichte genügt **Lesen**. Klicken Sie auf **Erstellen**.

<img src={compte} alt="Lese- und Schreibrechte für service_commandes auf commandes" loading="lazy" />

Prüfen Sie den Status **Aktiviert** und den Zugriff nur auf die gewünschte Datenbank.

<img src={comptes} alt="Rechte von Haupt- und Anwendungskonto" loading="lazy" />

Wählen Sie unter **Aktionen** für `service_commandes` die Option **Passwort erneuern**. Speichern Sie es sofort.

<img src={rotation} alt="Menü für die Passworterneuerung" loading="lazy" />

Nutzen Sie Host, Port und [TLS-Einstellungen](./quickstart.md#connexion) der Instanz. Ersetzen Sie in der Anwendung `app` durch `commandes` und `app_owner` durch `service_commandes`. Testen Sie den Zugriff im [Tutorial zu psql und Sequelize](./connexion.md).

Datenbank- und Kontonamen beginnen mit einem Kleinbuchstaben. Erlaubt sind bis zu 63 Kleinbuchstaben, Ziffern oder `_`.

### Zugriff ändern oder entziehen

Wählen Sie unter **Konten** die Option **Rechte bearbeiten**. Fügen Sie Datenbanken hinzu, ändern Sie Profile oder entfernen Sie Einträge. Prüfen Sie alle Rechte. Die neue Liste ersetzt die bisherige.

**Deaktivieren** verhindert neue Verbindungen. Offene Sitzungen bleiben bestehen. **Reaktivieren** erlaubt wieder neue Verbindungen.

### Passwort erneuern

1. Ermitteln Sie betroffene Anwendungen und bereiten Sie die Passwortänderung vor.
2. Wählen Sie unter **Konten** für dieses Konto **Passwort erneuern**.
3. Bestätigen Sie. Speichern Sie das Passwort vor dem Schließen im Passwortmanager.
4. Aktualisieren Sie die Anwendungen und testen Sie eine **neue Verbindung**. Bestehende Sitzungen können weiterhin funktionieren.

:::warning
Deaktivieren Sie bei Verdacht auf Missbrauch das betroffene Konto, sofern diese Aktion verfügbar ist. Weder die Deaktivierung noch ein Passwortwechsel beendet laufende Sitzungen. Schließen Sie die von Ihnen kontrollierten Verbindungen und melden Sie verdächtige Sitzungen umgehend dem Support. Ändern Sie vor der Reaktivierung das Passwort und prüfen Sie die Zugriffsrechte.
:::

## Zugelassene Quellen ändern

So wechseln Sie das Gateway ohne Unterbrechung der Wiederverbindungen.

1. Wählen Sie unter **Informationen → Zugelassene Quellen** die Option **Zugelassene Quellen bearbeiten**.
2. Behalten Sie benötigte Quellen bei. Ergänzen Sie die öffentliche IPv4-Ausgangsadresse des neuen Gateways im CIDR-Format. Speichern Sie und warten Sie den Abschluss ab.
3. Testen Sie eine neue SQL-Verbindung über das neue Gateway.
4. Entfernen Sie die alte Adresse, sobald sie ungenutzt ist. Behalten Sie mindestens eine Quelle.

Speichern ersetzt die Liste. Offene Sitzungen bleiben beim Entfernen einer Quelle bestehen.

## Nutzung überwachen

Öffnen Sie **Metriken** und prüfen Sie die Messzeit. Bei neuen Instanzen fehlen anfangs eventuell Messwerte. Fehlende Werte bedeuten keinen Nullverbrauch.

<img src={metriques} alt="Zeitraum und erste Metriken" loading="lazy" />

| Beobachtung | Prüfung |
| --- | --- |
| Volume fast voll | Ermitteln Sie die größten Datenbanken, Tabellen und Indizes. Alle Datenbanken teilen den Speicher. |
| Verbindungslimit fast erreicht | Vergleichen Sie aktive Sitzungen mit der Größe der Verbindungspools. |
| Sitzungen warten auf Sperren | Prüfen Sie lange Transaktionen und parallele Vorgänge. |
| WAL-Archivierung fehlgeschlagen | Prüfen Sie das Wiederherstellungsfenster unter **Informationen**. Bei anhaltender Warnung kontaktieren Sie den Support. |

## Instanz löschen {/* #suppression */}

:::danger[Endgültige Löschung]
Nach dem Löschen ist keine Wiederherstellung in der Console möglich. Exportieren Sie benötigte Daten und prüfen Sie die Lesbarkeit.
:::

Prüfen Sie den Namen, besonders bei vorhandener Kopie. Stoppen Sie die Anwendungen und warten Sie laufende Vorgänge ab. Wählen und bestätigen Sie **Instanz löschen**. Prüfen Sie den Abschluss der Aktivität und das Verschwinden aus der Liste.
