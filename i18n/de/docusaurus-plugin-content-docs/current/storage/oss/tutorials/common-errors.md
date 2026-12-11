---
title: Häufige Fehler beheben
---

Diese Seite listet die häufigsten Fehlermeldungen beim Objektspeicher auf, mit ihrer Ursache und der zu ergreifenden Maßnahme. Die Einzelheiten zu jedem Thema finden Sie auf der in der letzten Spalte angegebenen Seite.

## Prüfsummenfehler

| Meldung | Ursache | Maßnahme | Details |
|---|---|---|---|
| `InvalidRequest`: `The algorithm type you specified in x-amz-checksum- header is invalid` | Ab Version 2.23.0 berechnet AWS CLI standardmäßig eine `CRC64NVME`-Prüfsumme, die der Dienst nicht unterstützt | `--checksum-algorithm CRC32` zum Befehl hinzufügen | [Prüfsummen der AWS-Tools konfigurieren](./checksum-aws.md) |
| `InvalidRequest`: `Checksum algorithm provided is unsupported. Please try again with any of the valid types: [CRC32, CRC32C, SHA1, SHA256]` | Dieselbe Ursache, bei einem Upload in mehreren Teilen (*Multipart-Upload*) | `--checksum-algorithm CRC32` zum Befehl hinzufügen | [Prüfsummen der AWS-Tools konfigurieren](./checksum-aws.md) |
| `XAmzContentSHA256Mismatch` | Das Tool sendet die Daten als Stream, mit einer am Ende der Anfrage übertragenen Prüfsumme, und der Dienst lehnt diesen Übertragungsmodus ab | `AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED` setzen: Das Tool sendet dann stattdessen den Hash des Inhalts | [Prüfsummen der AWS-Tools konfigurieren](./checksum-aws.md) |

## Authentifizierungs- und Zugriffsfehler

| Meldung | Ursache | Maßnahme | Details |
|---|---|---|---|
| `InvalidAccessKeyId` | Unbekannter Zugriffsschlüssel | Den Zugriffsschlüssel des Speicherkontos prüfen | [Einstiegsguide](../quickstart.md) |
| `SignatureDoesNotMatch` | Falscher geheimer Schlüssel | Den geheimen Schlüssel des Speicherkontos prüfen | [Einstiegsguide](../quickstart.md) |
| `SignatureDoesNotMatch` beim Auflisten, bei einer Massenlöschung oder beim Lesen der Konfiguration eines Buckets | Client für die SigV2-Signatur konfiguriert | Die SigV4-Signatur verwenden, die Standardkonfiguration der AWS-Tools | [Verwendung des Python SDK (Boto3)](./python-boto3.md) |
| `SignatureDoesNotMatch` bei einer vorsignierten URL für eine Bucket-Operation (zum Beispiel Auflisten) | Von Boto3 mit der Region `us-east-1` erzeugte URL, die dann mit SigV2 signiert wird | SigV4 erzwingen: `Config(signature_version="s3v4")` | [Endpunkte und Adressierungsstile](../concepts.md#endpunkte-und-adressierungsstile) |
| `SignatureDoesNotMatch` bei einer vorsignierten URL eines mit Ihrem eigenen Schlüssel verschlüsselten Objekts | Die SSE-C-Header wurden nicht gesendet | Die drei Header `x-amz-server-side-encryption-customer-*` senden | [Ihre Objekte mit Ihrem eigenen Schlüssel verschlüsseln (SSE-C)](./sse-c.md) |
| `AccessDenied` | IP-Adresse für den Bucket nicht erlaubt oder unzureichende Rechte des Speicherkontos | Die IP-Adresse erlauben oder die Rechte anpassen | [Zugriff auf meinen Bucket verwalten](./bucket-access.md), [FAQ](../faq.md) |
| `InvalidCorsRequest` | Browser-Anfrage, deren Origin von der CORS-Konfiguration des Buckets nicht erlaubt ist | Den Origin zur CORS-Konfiguration hinzufügen | [CORS für einen S3-Bucket konfigurieren](./cors.md) |

## Fehler in der Client-Konfiguration

| Meldung | Ursache | Maßnahme | Details |
|---|---|---|---|
| `NoSuchKey` bei einer Bucket-Operation (zum Beispiel Auflisten) | Der konfigurierte Endpunkt enthält den Bucket-Namen | Die URL des *Namespace* ohne den Bucket konfigurieren | [Endpunkte und Adressierungsstile](../concepts.md#endpunkte-und-adressierungsstile) |
| `Could not connect to the endpoint URL: "https://….amazonaws.com/…"` | Das Tool hat den Endpunkt des Dienstes nicht erhalten und wendet sich an AWS | `--endpoint-url` angeben, oder `endpoint_url` auf Profilebene in `~/.aws/config` | [Einstiegsguide](../quickstart.md) |

## Fehler bei der Verschlüsselung mit kundenseitigem Schlüssel (SSE-C)

| Meldung | Ursache | Maßnahme | Details |
|---|---|---|---|
| `aws s3 cp`: `An error occurred (400) when calling the HeadObject operation: Bad Request` | Schlüssel fehlt oder unterscheidet sich von dem beim Schreiben verwendeten | Den richtigen Schlüssel angeben | [Ihre Objekte mit Ihrem eigenen Schlüssel verschlüsseln (SSE-C)](./sse-c.md) |
| `Invalid or no customer provided encryption key` | Schlüssel fehlt oder unterscheidet sich von dem beim Schreiben verwendeten | Den richtigen Schlüssel angeben | [Ihre Objekte mit Ihrem eigenen Schlüssel verschlüsseln (SSE-C)](./sse-c.md) |

## Kopierfehler

| Meldung | Ursache | Maßnahme | Details |
|---|---|---|---|
| `copy failed: … 'TagSet'` | `aws s3 cp` versucht, die Tags eines Objekts von mehr als 8 MB zu kopieren | `--copy-props metadata-directive` hinzufügen | [Ihre Objekte mit Ihrem eigenen Schlüssel verschlüsseln (SSE-C)](./sse-c.md) |
