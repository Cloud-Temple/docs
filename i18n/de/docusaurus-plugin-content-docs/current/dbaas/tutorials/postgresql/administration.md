---
slug: /dbaas/tutorials
title: PostgreSQL-Instanz verwalten
sidebar_label: Verwaltung
description: Zugriffe verwalten
---

import base from '@site/docs/dbaas/images/dbaas_base_001.png';
import bases from '@site/docs/dbaas/images/dbaas_bases_001.png';
import compte from '@site/docs/dbaas/images/dbaas_compte_001.png';
import comptes from '@site/docs/dbaas/images/dbaas_comptes_001.png';
import rotation from '@site/docs/dbaas/images/dbaas_rotation_001.png';
import metriques from '@site/docs/dbaas/images/dbaas_metriques_001.png';

# PostgreSQL-Instanz verwalten

Öffnen Sie unter **Datenbanken → Instanzen** eine Instanz mit dem Status **In Betrieb**. Warten Sie bei derselben Instanz das Ende jedes Vorgangs ab, bevor Sie den nächsten starten. Auf der Registerkarte **Informationen** können Sie die **Console-Aktivitäten** einsehen, wenn Sie über die entsprechenden Rechte verfügen.

- [Instanz bereitstellen und verbinden](./quickstart.md)
- [Zugriffe mit psql und Sequelize testen](./connexion.md)
- [Instanz zu einem gewählten Zeitpunkt wiederherstellen](./restauration.md)

## Datenbank und Anwendungskonto erstellen {/* #compte */}

Eine Anwendung soll die Daten der Datenbank `commandes` lesen und ändern. Sie verwendet das Konto `service_commandes`. Das Hauptkonto bleibt der Erstellung von SQL-Objekten vorbehalten.

### Datenbank hinzufügen

Klicken Sie unter **Datenbanken** auf **Neue Datenbank**, geben Sie `commandes` ein und bestätigen Sie. Warten Sie das Ende der Aktivität ab und prüfen Sie, ob die Datenbank in der Liste erscheint.

<img src={base} alt="Erstellung der Datenbank commandes" loading="lazy" />

Prüfen Sie, ob die Datenbank **Bereit** anzeigt. Verbinden Sie sich mit `app_owner` mit `commandes`, um die Schemas und Tabellen zu erstellen, die Ihre Anwendung benötigt.

<img src={bases} alt="Datenbanken app und commandes auf derselben Instanz bereit" loading="lazy" />

### Zugriff auf die Datenbank gewähren

Klicken Sie unter **Konten** auf **Neues Konto** und geben Sie `service_commandes` ein. Wählen Sie die Datenbank `commandes` und das Profil **Lesen/Schreiben**. Wählen Sie für ein Werkzeug, das nur Daten abfragt, **Lesen**. Klicken Sie auf **Erstellen**.

<img src={compte} alt="Zuweisung des Profils Lesen/Schreiben an das Konto service_commandes für die Datenbank commandes" loading="lazy" />

Prüfen Sie, ob das Konto **Aktiviert** ist und nur die gewünschte Datenbank in seinen Rechten erscheint.

<img src={comptes} alt="Hauptkonto und Anwendungskonto mit ihren jeweiligen Rechten" loading="lazy" />

Wählen Sie im Menü **Aktionen** in der Zeile von `service_commandes` die Option **Passwort erneuern**. Speichern Sie das Passwort, sobald es angezeigt wird.

<img src={rotation} alt="Menü Aktionen des Anwendungskontos mit der Option zur Passworterneuerung" loading="lazy" />

Übernehmen Sie in der Konfiguration der Anwendung den Host, den Port und die [TLS-Parameter](./quickstart.md#connexion) der Instanz. Ersetzen Sie die Datenbank `app` durch `commandes` und das Konto `app_owner` durch `service_commandes`. Das [Tutorial zu psql und Sequelize](./connexion.md) zeigt, wie Sie diesen Zugriff prüfen.

Beginnen Sie Datenbank- und Kontonamen mit einem Kleinbuchstaben. Verwenden Sie danach Kleinbuchstaben, Ziffern oder das Zeichen `_`, insgesamt höchstens 63 Zeichen. Die Präfixe `pg_` und `dbaas_` werden abgelehnt.

### Zugriff ändern oder entziehen

Wählen Sie unter **Konten** in der Zeile des Kontos **Rechte bearbeiten**. Fügen Sie eine Datenbank hinzu, ändern Sie ihr Profil oder entfernen Sie sie aus der Liste. Prüfen Sie vor der Bestätigung alle Zuweisungen, denn die gespeicherte Liste ersetzt die vorherige.

Um neue Verbindungen eines Kontos auszusetzen, wählen Sie **Deaktivieren**. Bereits geöffnete Sitzungen bleiben aktiv. Wählen Sie **Reaktivieren**, um neue Verbindungen zuzulassen.

### Passwort erneuern

1. Ermitteln Sie die Anwendungen, die das Konto verwenden, und bereiten Sie die Aktualisierung ihrer Zugangsdaten vor.
2. Wählen Sie unter **Konten** für dieses Konto **Passwort erneuern**.
3. Bestätigen Sie und lassen Sie das Fenster geöffnet. Kopieren Sie das Passwort in Ihren Passwortmanager, bevor Sie das Fenster schließen.
4. Aktualisieren Sie die betroffenen Anwendungen und testen Sie eine **neue Verbindung**. Eine vor der Erneuerung geöffnete Sitzung kann mit ihrer ursprünglichen Authentifizierung weiter funktionieren.

:::warning
Deaktivieren Sie bei Verdacht auf Kompromittierung das betroffene Konto, sofern diese Aktion verfügbar ist. Weder die Deaktivierung noch die Erneuerung des Passworts schließt geöffnete Sitzungen. Schließen Sie die von Ihnen kontrollierten Verbindungen und kontaktieren Sie bei verdächtigen Sitzungen sofort den Support. Erneuern Sie vor der Reaktivierung des Kontos sein Passwort und prüfen Sie die zugelassenen Zugriffe.
:::

## Zugelassene Quellen ändern

Um eine Anwendung auf ein neues Gateway umzustellen, ohne ihre Wiederverbindungen zu unterbrechen, gehen Sie in zwei Phasen vor.

1. Öffnen Sie unter **Informationen → Zugelassene Quellen** die Option **Zugelassene Quellen bearbeiten**.
2. Behalten Sie die benötigten Quellen bei und fügen Sie die öffentliche Ausgangs-IPv4-Adresse des neuen Gateways im CIDR-Format hinzu. Speichern Sie die Liste und warten Sie das Ende der Aktivität ab.
3. Testen Sie eine neue SQL-Verbindung über das neue Gateway.
4. Entfernen Sie die alte Adresse, sobald keine Anwendung sie mehr verwendet. Behalten Sie mindestens eine Quelle bei.

Die gespeicherte Liste ersetzt die vorherige. Beim Entfernen einer Quelle bleiben bestehende Sitzungen geöffnet.

## Nutzung der Instanz überwachen

Öffnen Sie **Metriken** und beachten Sie das Datum der Messung. Bei einer erst kürzlich erstellten Instanz können einige Kurven leer sein, bis die ersten Messwerte vorliegen. Ein fehlender Messwert bedeutet nicht, dass der Verbrauch null ist.

<img src={metriques} alt="Auswahl des Zeitraums und erste Kennzahlen einer neuen Instanz" loading="lazy" />

| Beobachtung | Durchzuführende Prüfung |
| --- | --- |
| Das PostgreSQL-Volume ist fast voll | Ermitteln Sie die Datenbanken, Tabellen und Indizes, die den meisten Platz belegen. Alle Datenbanken teilen sich dasselbe Volume. Ist es voll, schlagen Schreibvorgänge fehl. |
| Die Anzahl der Verbindungen nähert sich dem Limit | Vergleichen Sie die Anzahl der aktiven Sitzungen mit der Größe der Verbindungspools Ihrer Anwendungen. |
| Sitzungen warten auf eine Sperre | Suchen Sie in der Anwendung nach langen Transaktionen und konkurrierenden Vorgängen. |
| Die WAL-Archivierung schlägt fehl | Prüfen Sie das Wiederherstellungsfenster unter **Informationen**. Bleibt die Warnung bestehen, kontaktieren Sie den Support. |

## Umschaltmodus einer Duo-Instanz ändern {/* #mode-bascule */}

Der [Umschaltmodus](../../concepts.md#bascule) lässt sich bei einer bestehenden Instanz ändern. Prüfen Sie zuerst den Zustand der Instanz. Wartet sie nach dem Verlust des Primärservers auf Ihre Anweisung, löst der Wechsel in den automatischen Modus die Umschaltung sofort aus, wenn sie ohne Datenverlust möglich ist. Die laufenden Verbindungen werden dann getrennt.

Prüfen Sie nach einer Umschaltung auch, ob der aktive Modus tatsächlich der von Ihnen gewählte ist.

Wenn Schreibvorgänge verloren gehen könnten, löst der Moduswechsel nichts aus. Lesen Sie [Wie nehme ich nach einer Duo-Umschaltung Schreibvorgänge wieder auf?](../../faq.md#duo), bevor Sie Ihre Zustimmung geben.

## Instanz löschen {/* #suppression */}

:::danger[Endgültige Löschung]
Beim Löschen werden die Instanz, alle ihre Datenbanken und ihre Sicherungen vernichtet. Diese Daten können nicht mehr wiederhergestellt werden. Exportieren Sie die Daten, die Sie behalten möchten, und prüfen Sie, ob Sie Ihre Exporte wieder einlesen können.
:::

Prüfen Sie den Namen der Instanz, insbesondere wenn eine wiederhergestellte Kopie existiert. Stoppen Sie die Anwendungen, die sie verwenden, und warten Sie das Ende der laufenden Vorgänge ab, einschließlich der von dieser Instanz aus gestarteten Wiederherstellungen. Wählen Sie **Instanz löschen**, bestätigen Sie und prüfen Sie anschließend, ob die Aktivität abgeschlossen und die Instanz aus der Liste verschwunden ist.
