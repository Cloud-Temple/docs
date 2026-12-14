---
title: Konzepte
sidebar_position: 2
---

<a id="concepts-du-stockage-objet-oss"></a>

## Überblick

Der **Objektspeicher** ist ein verteilter, skalierbarer und kosteneffizienter Speicherdienst für unstrukturierte Daten. Kompatibel mit dem S3-Protokoll, repliziert er Daten automatisch über drei Verfügbarkeitszonen und berechnet keine Gebühren für ausgehende Übertragungen. Er eignet sich für Archivierung, Backup und den Speicher anwendungsspezifischer Daten in einer souveränen Umgebung.

### Zielgruppen und Anwendungsfälle

- **Anwendungsentwickler** : Speicher für Cloud-native-Anwendungen und Microservices.
- **DevOps-Teams** : Backup und Archivierung kritischer Daten.
- **Große Datenmengen** : kosteneffiziente Verwaltung großer Volumina.
- **Rich Content** : Bilder, Videos und Dokumente.
- **Öffentlicher Sektor** : Langzeitarchivierung gemäß Souveränitätsanforderungen.

## Vorteile

| Vorteil                  | Beschreibung                                                                          |
|---------------------------|--------------------------------------------------------------------------------------|
| Skalierbarkeit               | Die horizontale Architektur passt sich dem Wachstum Ihrer Daten an.                  |
| Dauerhaftigkeit und Redundanz  | Die Daten werden automatisch über drei Verfügbarkeitszonen verteilt.         |
| Keine Ausgangsgebühren    | Die ausgehende Übertragung Ihrer Daten ist kostenlos.                                     |
| S3-Kompatibilität          | Bestehende S3-Tools und SDKs können ohne Anpassung verwendet werden.                         |

## Funktionen

| Funktion           | Beschreibung                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| S3-kompatible API        | Zugriff über die S3-API, zu 97 % mit AWS S3 kompatibel.                          |
| Bucket-Typ           | Nur ein Typ: „Performance". |
| Replikation über 3 Zonen  | Automatische Redundanz über drei Verfügbarkeitszonen.                    |
| Erasure Coding           | EC 12+4-Schutz.                                                         |
| Verschlüsselung im Ruhezustand     | Serverseitige Verschlüsselung, auf *Namespace*-Ebene aktiviert.                  |
| Vorab signierte Anfragen     | Temporäre, sichere URLs.                                                |
| Netzwerkzugriffsmodi     | Steuerung der Netzwerkaussetzung der Buckets (öffentlich, privat, benutzerdefiniert).  |
| Universelle Clients       | AWS-CLI, S3CMD, minio-CLI, MC CLI.                                          |

### Hauptkomponenten

- **Objekte** : die grundlegenden Daten, die im Dienst gespeichert werden. Ein Objekt besteht aus Daten (die Datei selbst) und Metadaten (deskriptive Informationen zum Objekt).
- **Buckets (Container)** : Objekte werden in Buckets organisiert. Ein Bucket ist ein Container für Objekte, und sein Name muss innerhalb des Dienstes eindeutig sein.
- **Schlüssel** : Jedes Objekt in einem Bucket wird eindeutig durch einen Schlüssel (einen Dateinamen) identifiziert.
- **Endpoints** : die regionalen URLs, die Sie für den Zugriff auf die API des Dienstes verwenden.

### Endpunkte und Adressierungsstile

Der Endpunkt (*Endpoint*) eines Kontos ist die URL seines *Namespace*: `https://IHR_NAMESPACE.s3.fr1.cloud-temple.com`. Die Region `fr1` ist die einzige verfügbare. Ein Bucket kann auf zwei Arten adressiert werden:

| Stil | URL-Format |
|---|---|
| *Path-style* | `https://IHR_NAMESPACE.s3.fr1.cloud-temple.com/IHR_BUCKET/objekt` |
| *Virtual-hosted* (*host-style*) | `https://IHR_BUCKET.IHR_NAMESPACE.s3.fr1.cloud-temple.com/objekt` |

- Die Region ist die der URL. Der Regionsparameter der AWS-Tools (`region`, `region_name`) hat keine Auswirkung auf den Dienst: Jeder Wert wird akzeptiert, einschließlich `us-east-1`, dem Standardwert vieler Tools.
  Der Dienst akzeptiert alle Werte auf dieselbe Weise; nur das Verhalten einiger Tools ändert sich:
  - Mit `us-east-1` erzeugt Boto3 vorsignierte URLs mit SigV2-Signatur (mit den anderen Werten mit SigV4); die URLs für Operationen auf einem Bucket, etwa das Auflisten, werden dann abgelehnt (`SignatureDoesNotMatch`). Um vorsignierte URLs zu erzeugen, erzwingen Sie SigV4 mit `Config(signature_version="s3v4")`;
  - Beim Anlegen eines Buckets übermittelt AWS CLI die Region (`LocationConstraint`), außer bei `us-east-1`; der Bucket wird in jedem Fall angelegt.
- Geben Sie in den Tools (AWS CLI, SDK, Rclone, Restic…) immer die URL des *Namespace* an, ohne den Bucket-Namen: Mit einem Endpunkt, der den Bucket enthält, schlagen die Anfragen fehl (`NoSuchKey`).
- Mit diesem Endpunkt verwenden AWS CLI und Boto3 standardmäßig *path-style*. Um auf *virtual-hosted* umzustellen, fügen Sie `addressing_style = virtual` unter `s3 =` im Profil von `~/.aws/config` hinzu, oder `Config(s3={"addressing_style": "virtual"})` in Boto3.
- *Virtual-hosted* setzt einen DNS-kompatiblen Bucket-Namen voraus; andernfalls ist nur *path-style* möglich. Die Konsole zeigt an, ob das TLS-Zertifikat Ihres *Namespace* für *virtual-hosted* verfügbar ist.

<a id="architecture-technique"></a>

## Architektur

Der Dienst basiert auf einer verteilten Architektur, die eine hohe Dauerhaftigkeit und hohe Verfügbarkeit der Daten gewährleistet. Die Objekte werden redundant auf mehreren Speicherknoten gespeichert, die über drei Verfügbarkeitszonen verteilt sind.

- **Erasure Coding EC 12+4** : Die Daten werden in 12 Segmente aufgeteilt und durch 4 Paritätssegmente ergänzt.
- **Verteilung** : Die Segmente werden auf verschiedenen Knoten und Racks verteilt.
- **Netzwerk** : Hochleistungsnetzwerk, bis zu 100 Gb/s.

Der Zugriff auf den Dienst erfolgt über eine standardisierte RESTful-API, die mit dem S3-Protokoll kompatibel ist, wodurch eine breite Palette bestehender Tools und SDKs verwendet werden kann. Der Dienst wird in die Cloud Temple Console integriert und lässt sich auch als Infrastructure as Code mit Terraform steuern.

## Regionen und Verfügbarkeitszonen

Der Objektspeicher ist in der Region FR1 verfügbar. Die Daten werden über drei Verfügbarkeitszonen verteilt.

## Technische Merkmale

| Parameter             | Wert                                |
|-----------------------|---------------------------------------|
| Kompatibilität         | 97 % AWS S3                           |
| Dauerhaftigkeit eines Objekts | 99,9999999 % (neun Neunen) pro Jahr, innerhalb einer Region |
| Erasure Coding        | EC 12+4                               |
| Netzwerkperformance    | 1 Gbps garantiert, bis zu 100 Gb/s      |
| Verschlüsselung           | TLS 1.2 / 1.3 im Transit, AES-256 im Ruhezustand |

Die Dauerhaftigkeit bezieht sich auf die Aufbewahrung jedes gespeicherten Objekts, bei einer Nutzung des Dienstes gemäß bewährten Praktiken und geltenden Standards. Sie umfasst keine von Ihnen vorgenommenen Änderungen oder Löschungen, ob beabsichtigt oder versehentlich, noch eine Nutzung des Dienstes im Blockmodus, beispielsweise über FUSE, die nicht zulässig ist.

### Grenzwerte

- 999 Buckets pro Tenant.
- 10 Buckets pro Speicherkonto zugänglich.
- 5 To pro Objekt.

<a id="sécurité-et-chiffrement"></a>

## Sicherheit und Konformität

Der Objektspeicher ist HDS- und ISO 27001-zertifiziert, C5-konform und SecNumCloud-zertifiziert.

Die Sicherheit Ihrer Daten hat höchste Priorität. Der Dienst integriert Verschlüsselungsmechanismen zum Schutz Ihrer Daten, sowohl im Ruhezustand als auch während des Transits über das Netzwerk.

### Verschlüsselung gespeicherter Daten (Data at Rest Encryption - D@RE)

Zum Schutz Ihrer gespeicherten Daten verwendet der Dienst serverseitige Verschlüsselung.

- **Aktivierung** : Die D@RE-Verschlüsselung wird auf *Namespace*-Ebene (Namensraum) aktiviert.
- **Algorithmus** : Verschlüsselung **AES 256 Bit**, zertifiziert nach **FIPS 140-3**, über die Softwarebibliothek **RSA BSAFE Crypto-J** in Version **7.x**.
- **Funktionsweise** : Wenn Sie ein Objekt in einem Bucket schreiben, in dem D@RE aktiviert ist, verschlüsselt der Dienst Ihre Daten automatisch, bevor sie auf die Festplatten geschrieben werden. Beim Lesen wird das Objekt transparent entschlüsselt. Die Verwaltung der Verschlüsselungsschlüssel wird vollständig vom Dienst übernommen.

### Verschlüsselung von Daten im Transit

Alle Kommunikation mit der API des Dienstes, sei es zum Hochladen, Herunterladen oder Verwalten Ihrer Daten, muss abgesichert sein.

- **Protokoll** : Die Verwendung des Protokolls **TLS (Transport Layer Security)**, Versionen **1.2 und 1.3**, ist vorgeschrieben.
- **Funktionsweise** : Durch die Verwendung von HTTPS für alle API-Anfragen werden die zwischen Ihrem Client und den Servern ausgetauschten Daten verschlüsselt und vor Abfangen oder Manipulation während des Transits geschützt.

## Verfügbarkeit des Dienstes

Das Verfügbarkeitsziel des Dienstes beträgt 99,99 %, gemessen über einen Monat, einschließlich Wartungsfenster.

## Verantwortlichkeiten

Die Aufteilung der Verantwortlichkeiten zwischen dem Kunden und Cloud Temple ist in der [Verantwortlichkeitsmatrix (RACI) des Objektspeichers](../../contractual/iaas/raci_s3.md) detailliert beschrieben.

## Reversibilität

Sie können Ihre Daten jederzeit eigenständig mit den Standard-S3-Tools zurückgewinnen.

| Operation                   | Beschreibung                                                                                  | Kosten       |
|-----------------------------|----------------------------------------------------------------------------------------------|------------|
| Datenrückgewinnung    | Herunterladen aller Ihrer Objekte über die S3-API.                                     | Kostenlos |
| Ausgehende Übertragung           | Keine Ausgangsgebühren bei der Übertragung Ihrer Daten zu einem anderen Anbieter.            | Kostenlos |
| Migrationsunterstützung   | Technischer Support auf Anfrage für komplexe Migrationsoperationen.                    | Auf Anfrage  |

## Künftige Entwicklungen

Verfolgen Sie die Produktentwicklung auf der [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3A%22Object+Storage%22).

## Preismodell

Der Dienst wird nach tatsächlich genutzter Kapazität abgerechnet, ohne Ausgangsgebühren. Die Preise sind auf der Produktseite der Cloud Temple-Website veröffentlicht:
[Objektspeicher — Preise](https://www.cloud-temple.com/produits/stockage-objet/).
