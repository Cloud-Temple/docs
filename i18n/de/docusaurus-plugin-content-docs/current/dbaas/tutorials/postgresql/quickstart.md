---
slug: /dbaas/quickstart
title: PostgreSQL-Instanz bereitstellen
description: Erstellen Sie PostgreSQL Solo in der Console und testen Sie die TLS-Verbindung zu app.
---

import Link from '@docusaurus/Link';

import creation from '@site/docs/dbaas/images/dbaas_creation_001.png';
import placement from '@site/docs/dbaas/images/dbaas_placement_001.png';
import configuration from '@site/docs/dbaas/images/dbaas_configuration_001.png';
import acces from '@site/docs/dbaas/images/dbaas_acces_001.png';
import recap from '@site/docs/dbaas/images/dbaas_recap_001.png';
import suivi from '@site/docs/dbaas/images/dbaas_suivi_001.png';

# Instanz erstellen und mit PostgreSQL verbinden

Sie verbinden sich von einem zugelassenen Rechner mit der initialen Datenbank `app`.

## Voraussetzungen

- Wählen Sie den Mandanten mit aktiviertem Dienst. Prüfen Sie Ihre Rechte `dbaas_read` und `dbaas_write`.
- Ermitteln Sie die öffentliche IPv4-Ausgangsadresse des SQL-Clients. Ihr Browser kann eine andere verwenden.
- Verwenden Sie einen TLS-kompatiblen PostgreSQL-Client wie `psql` mit libpq ab Version 16.

## 1. Instanz erstellen

**Schritt 1.** Öffnen Sie in der Console **Datenbanken → Instanzen** und dann **Neue Instanz**.

**Schritt 2.** Geben Sie einen Namen wie `commandes-exemple` ein. Wählen Sie **PostgreSQL** und eine verfügbare Version. Namen gelöschter Instanzen bleiben reserviert.

<img src={creation} alt="Instanzname und PostgreSQL-Auswahl" loading="lazy" />

**Schritt 3.** Belassen Sie **Automatisch**, wenn Ihre Anwendung keine bestimmte Zone erfordert. Der Dienst wählt bei der Erstellung eine der angebotenen Verfügbarkeitszonen. Müssen Anwendung und Datenbank in derselben Zone liegen, wählen Sie diese aus der Liste.

<img src={placement} alt="Automatische Platzierung und verfügbare Zonen" loading="lazy" />

**Schritt 4.** Wählen Sie unter **Konfiguration** bei mehreren Angeboten **Solo**. Wählen Sie die Größe und geben Sie den Speicher innerhalb der angezeigten Grenzen an. [Größen vergleichen](../../concepts.md#gabarits).

<img src={configuration} alt="PostgreSQL Solo S mit 5 GiB Speicher" loading="lazy" />

**Schritt 5.** Fügen Sie unter **Zugriff** mindestens eine Quelle im CIDR-Format hinzu. Für eine Adresse gilt `/32`. Ersetzen Sie `203.0.113.42/32` durch Ihre Ausgangs-IP mit Präfix.

<img src={acces} alt="Beispieladresse mit /32" loading="lazy" />

**Schritt 6.** Prüfen Sie unter **Zusammenfassung** Größe, Speicher, Quellen und geschätzte Kosten. Klicken Sie auf **Erstellen**.

<img src={recap} alt="Bestellübersicht vor Bestätigung" loading="lazy" />

Suchen Sie die Instanz in der Liste. Verfolgen Sie die Aktivität bis zum Status **In Betrieb**. Warten Sie bei laufender Prüfung das Ergebnis ab, bevor Sie erneut bestellen.

<img src={suivi} alt="Instanzliste während der Erstellung" loading="lazy" />

## 2. Passwort des Hauptkontos abrufen

Öffnen Sie **Konten** in der Instanz. Wählen Sie **Passwort erneuern** für `app_owner` und bestätigen Sie. Warten Sie auf das Passwort und speichern Sie es vor dem Schließen im Passwortmanager.

:::warning[Einmalige Anzeige]
Das bisherige Passwort wird ersetzt. Anwendungen mit diesem Konto benötigen zur erneuten Verbindung das neue Passwort.
:::

## 3. SQL-Client konfigurieren {/* #connexion */}

Unter **Informationen → Verbindung** finden Sie die Einstellungen. Kopieren Sie bei Bedarf die **Verbindungs-URI**. Sie enthält kein Passwort.

| Parameter | Wert |
| --- | --- |
| Host | Exakter DNS-Name aus der Console zur Zertifikatsprüfung |
| Port | Port der Instanz |
| Datenbank | `app` |
| Konto | `app_owner` für die erste Verbindung |
| SSL-Modus | `verify-full` prüft Zertifikatskette und Hostnamen |
| TLS-Kanalbindung | `channel_binding=require` |

In der URI der Console weist `sslrootcert=system` auf eine öffentliche Zertifizierungsstelle hin. Fehlt der Parameter, ist das benötigte Zertifikat aus der URI allein nicht ersichtlich. Prüfen Sie das Feld `trust` in der Antwort auf `GET /v1/instances/{id}/connection` über die <Link to="/console/api">Console-API</Link> oder fragen Sie Ihre Administration. Lassen Sie die Zertifikatsprüfung aktiviert.

- **Öffentliche CA** (`public-ca`). Ab libpq 16 nutzt `sslrootcert=system` den Zertifikatsspeicher des Systems.
- **DBaaS-CA** (`dbaas-ca`). Laden Sie das [DBaaS-Stammzertifikat](https://pki.dbaas.cloud-temple.app/pki/ca/root.pem) herunter und setzen Sie `sslrootcert` auf dessen Pfad.

Lassen Sie die Hostnamenprüfung aktiviert. Siehe [PostgreSQL-TLS-Dokumentation](https://www.postgresql.org/docs/current/libpq-ssl.html) für weitere Einstellungen.

## 4. Verbindung prüfen

Öffnen Sie ein Terminal auf dem zugelassenen Rechner. Ersetzen Sie die Platzhalter in spitzen Klammern durch die Instanzwerte. Verwenden Sie für die DBaaS-CA den Pfad zur heruntergeladenen Datei.

```bash
psql "host=<host> port=<port> dbname=app user=app_owner sslmode=verify-full sslrootcert=<root-ca-path> channel_binding=require" -W
```

Bei öffentlicher CA und libpq ab 16 ersetzen Sie `sslrootcert=<root-ca-path>` durch `sslrootcert=system`. Geben Sie das Passwort nur auf Nachfrage ein. Vermeiden Sie es in Befehlen und URIs.

Führen Sie in `psql` den Befehl `\conninfo` aus. Prüfen Sie TLS, Datenbank `app` und Konto `app_owner`. Zum Wechsel mit `\q` beenden und `dbname` und `user` anpassen.

Jetzt können Sie [den Zugriff mit psql und Sequelize prüfen](./connexion.md). [Löschen Sie die Testinstanz](./administration.md#suppression) nach der Prüfung, wenn sie nur für diesen Test bestimmt war.
