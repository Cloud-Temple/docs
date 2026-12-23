---
slug: /dbaas/quickstart
title: PostgreSQL-Instanz bereitstellen
sidebar_label: Bereitstellung
description: Solo- oder Duo-Instanz erstellen
---

import Link from '@docusaurus/Link';

import creation from '@site/docs/dbaas/images/dbaas_creation_001.png';
import placement from '@site/docs/dbaas/images/dbaas_placement_001.png';
import configuration from '@site/docs/dbaas/images/dbaas_configuration_001.png';
import acces from '@site/docs/dbaas/images/dbaas_acces_001.png';
import recap from '@site/docs/dbaas/images/dbaas_recap_001.png';
import suivi from '@site/docs/dbaas/images/dbaas_suivi_001.png';

# Instanz erstellen und mit PostgreSQL verbinden

Am Ende dieser Anleitung haben Sie von einem zugelassenen Rechner aus eine Sitzung in der ersten Datenbank `app` geöffnet.

## Voraussetzungen

- Wählen Sie den Mandanten, für den der Dienst aktiviert ist. Prüfen Sie, ob Sie über die Berechtigungen `dbaas_read` und `dbaas_write` verfügen.
- Ermitteln Sie die öffentliche Ausgangs-IPv4-Adresse des Rechners, auf dem der SQL-Client laufen wird. Ihr Browser kann eine andere Adresse verwenden.
- Halten Sie einen PostgreSQL-Client bereit, der mit den TLS-Parametern der Instanz kompatibel ist, zum Beispiel `psql` mit libpq ab Version 16.

## 1. Instanz erstellen

**Schritt 1.** Öffnen Sie in der Console **Datenbanken → Instanzen** und dann **Neue Instanz**.

**Schritt 2.** Geben Sie der Instanz einen Namen, zum Beispiel `commandes-exemple`. Wählen Sie **PostgreSQL** und eine angebotene Version. Der Name einer gelöschten Instanz bleibt reserviert.

<img src={creation} alt="Name der neuen Instanz und Auswahl von PostgreSQL in der Console" loading="lazy" />

**Schritt 3.** Wenn Ihre Anwendung nicht von einer bestimmten Zone abhängt, behalten Sie **Automatisch** bei. Der Dienst wählt eine Verfügbarkeitszone für eine Solo-Instanz oder zwei verschiedene Zonen für eine Duo-Instanz. Um selbst zu wählen, geben Sie eine Zone für Solo oder zwei unterschiedliche Zonen für Duo an.

<img src={placement} alt="Automatische Platzierung und angebotene Verfügbarkeitszonen" loading="lazy" />

**Schritt 4.** Geben Sie unter **Konfiguration** den gewünschten Speicher an, wählen Sie den Typ **Solo** oder **Duo** und anschließend eine Größe. Duo wird ab der Größe M angeboten. Das Formular nennt die für die Größe geltenden Grenzen. [Angebote](../../concepts.md#offres) und [Größen](../../concepts.md#gabarits) vergleichen.

Wählen Sie bei einer Duo-Instanz auch den [Umschaltmodus](../../concepts.md#bascule). Behalten Sie **Automatisch** bei, es sei denn, Sie möchten bei Verlust des Primärservers selbst über die Umschaltung entscheiden.

<img src={configuration} alt="Auswahl der Größe Solo S unter den angebotenen Größen" loading="lazy" />

**Schritt 5.** Fügen Sie unter **Zugriff** mindestens eine zugelassene Quelle im CIDR-Format hinzu. Verwenden Sie für eine einzelne Adresse das Suffix `/32`. Ersetzen Sie das fiktive Beispiel `203.0.113.42/32` durch Ihre Ausgangsadresse.

<img src={acces} alt="Hinzufügen einer einzelnen fiktiven IPv4-Adresse mit dem Suffix /32" loading="lazy" />

**Schritt 6.** Prüfen Sie unter **Zusammenfassung** das Angebot, die Größe, den Speicher, die Quellen und die geschätzten Kosten. Klicken Sie anschließend auf **Erstellen**.

<img src={recap} alt="Zusammenfassung der Bestellung vor der Bestätigung" loading="lazy" />

Suchen Sie in der Liste den von Ihnen gewählten Namen. Verfolgen Sie die Erstellungsaktivität und warten Sie, bis der Status zu **In Betrieb** wechselt. Wird die Anfrage noch überprüft, sehen Sie sich ihren Status an, bevor Sie eine weitere Instanz erstellen.

<img src={suivi} alt="Instanzliste während der Erstellung einer Testinstanz" loading="lazy" />

## 2. Passwort des Hauptkontos abrufen

Öffnen Sie die Instanz und dann die Registerkarte **Konten**. Wählen Sie in der Zeile von `app_owner` **Passwort erneuern** und bestätigen Sie. Lassen Sie das Fenster geöffnet, bis das Passwort ausgegeben wird, und speichern Sie es in einem Passwortmanager, bevor Sie das Fenster schließen.

:::warning[Einmalige Anzeige]
Diese Aktion ersetzt das Passwort des Kontos. Bei einer bereits genutzten Instanz benötigen die Anwendungen, die dieses Konto verwenden, das neue Passwort, um sich erneut zu verbinden.
:::

## 3. SQL-Client konfigurieren {/* #connexion */}

Unter **Informationen → Verbindung** finden Sie die Parameter der Instanz. Sie können die **Verbindungs-URI** kopieren, wenn Ihr Client sie unterstützt. Sie enthält das Passwort nicht.

| Parameter | Zu verwendender Wert |
| --- | --- |
| Host | In der Console angezeigter Host, für die Zertifikatsprüfung unverändert übernommen |
| Port | Für diese Instanz angegebener Port |
| Datenbank | `app` |
| Konto | `app_owner` für diese erste Verbindung |
| SSL-Modus | In der Console für diese Instanz angezeigter Modus. `verify-full` prüft die Zertifizierungsstelle und den Servernamen. `verify-ca` prüft nur die Zertifizierungsstelle |
| TLS-Kanalbindung | `channel_binding=require` |

In der von der Console angezeigten URI weist `sslrootcert=system` auf eine öffentliche Zertifizierungsstelle hin. Fehlt dieser Parameter, geht aus der URI allein nicht hervor, welches Zertifikat zu verwenden ist. Prüfen Sie das Feld `trust` in der Antwort auf `GET /v1/instances/{id}/connection` in der <Link to="/console/api">Console-API</Link> oder fragen Sie Ihre Administration danach. Deaktivieren Sie die Zertifikatsprüfung nicht.

- **Öffentliche Zertifizierungsstelle** (`public-ca`). Ab libpq 16 nutzt `sslrootcert=system` den Zertifikatsspeicher des Systems.
- **DBaaS-Zertifizierungsstelle** (`dbaas-ca`). Laden Sie das [DBaaS-Stammzertifikat](https://pki.dbaas.cloud-temple.app/pki/ca/root.pem) herunter. Geben Sie den Pfad dieser Datei im Parameter `sslrootcert` des Clients an.

Behalten Sie den von der Console angegebenen Prüfmodus bei. Verwenden Sie `verify-ca` nicht mit einer öffentlichen Zertifizierungsstelle: Jedes von dieser Stelle ausgestellte Zertifikat würde akzeptiert. Lesen Sie die [TLS-Dokumentation von PostgreSQL](https://www.postgresql.org/docs/current/libpq-ssl.html), wenn Ihr Client eine besondere Konfiguration erfordert.

## 4. Verbindung prüfen

Öffnen Sie auf dem zugelassenen Rechner ein Terminal. Ersetzen Sie die Werte in spitzen Klammern durch die Parameter der Instanz, einschließlich des in der Console angezeigten SSL-Modus. Verwenden Sie bei einer Instanz mit der DBaaS-Zertifizierungsstelle den Pfad der im vorherigen Schritt heruntergeladenen Datei.

```bash
psql "host=<host> port=<port> dbname=app user=app_owner sslmode=<ssl-mode> sslrootcert=<root-ca-path> channel_binding=require" -W
```

Ersetzen Sie bei einer öffentlichen Zertifizierungsstelle mit libpq ab Version 16 `sslrootcert=<root-ca-path>` durch `sslrootcert=system`. Geben Sie das Passwort nach Aufforderung durch den Client ein. Vermeiden Sie es, das Passwort in den Befehl oder in die URI zu schreiben.

Geben Sie in `psql` den Befehl `\conninfo` ein. Prüfen Sie, ob die Verbindung TLS verwendet, die Datenbank `app` ist und das Konto `app_owner` lautet. Um die Datenbank oder das Konto zu wechseln, beenden Sie die Sitzung mit `\q` und führen Sie den Befehl mit angepassten Werten für `dbname` und `user` erneut aus.

Jetzt können Sie [die Zugriffe mit psql und Sequelize testen](./connexion.md). Wenn Sie die Instanz nur für diesen Test erstellt haben, denken Sie daran, [sie nach Ihren Prüfungen zu löschen](./administration.md#suppression).
