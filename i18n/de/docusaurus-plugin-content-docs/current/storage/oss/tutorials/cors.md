---
title: CORS für einen S3-Bucket konfigurieren
---

**CORS** (*Cross-Origin Resource Sharing*) ist der Mechanismus, mit dem ein Browser den Objektspeicher um die Erlaubnis bittet, einen Bucket von einer Webseite aus aufzurufen, die auf einer anderen Domain gehostet wird. Er betrifft nur Anfragen mit einem `Origin`-Header: solche, die von einem Browser gesendet werden, oder von einem Proxy, der diesen Header weiterleitet. Zugriffe über SDK, CLI, Backup-Tool oder Skript ohne `Origin`-Header unterliegen niemals CORS.

Diese Seite beschreibt die CORS-Konfiguration, die Cloud Temple auf Ihre Buckets anwendet, was passiert, wenn eine Anfrage abgelehnt wird, und wie Sie diese Konfiguration selbst verwalten.

## Warum CORS erforderlich ist

Wenn Sie eine Datei über die Cloud Temple-Konsole hochladen oder herunterladen, ruft Ihr Browser den Bucket **direkt** auf, mit einer von der Konsole erzeugten vorsignierten URL. Der Objektspeicher sieht also eine Anfrage vom Origin `https://IHR_TENANT.shiva.cloud-temple.com`, und der Browser verlangt, dass der Bucket diesen ausdrücklich erlaubt: Das ist die Aufgabe der CORS-Konfiguration.

Dasselbe gilt für jede Webanwendung, die einen Bucket aus dem Browser ihrer Benutzer aufruft: Der Origin dieser Anwendung muss von der CORS-Konfiguration des Buckets akzeptiert werden.

:::caution[Private- und Custom-Buckets]
Bei einem **Private**- oder **Custom**-Bucket reicht die CORS-Konfiguration nicht aus: Die Anfrage geht vom Browser des Benutzers aus, also von der **öffentlichen Ausgangs-IP-Adresse** seines Arbeitsplatzes (auch hinter NAT, Proxy oder VPN). Diese Adresse muss ebenfalls zu den erlaubten Adressen des Buckets gehören. Siehe [Zugriff auf meinen Bucket verwalten](./bucket-access.md).
:::

## Von Cloud Temple angewendete Konfiguration

Beim Anlegen eines Buckets wendet Cloud Temple eine CORS-Konfiguration aus zwei Regeln an, in dieser Reihenfolge:

| Regel | Erlaubte Origins | Methoden | Erlaubte Header | Exponierte Header | Cache-Dauer des Preflights |
|---|---|---|---|---|---|
| Cloud Temple-Konsole | `https://*.shiva.cloud-temple.com` | `GET`, `HEAD`, `PUT` | `*` | `ETag` | 3000 s |
| Alle Origins | `*` | `GET`, `HEAD`, `PUT`, `POST`, `DELETE` | `*` | `ETag` | 3000 s |

- Die **erste Regel** erlaubt das Hoch- und Herunterladen von Dateien über die Cloud Temple-Konsole.
- Die **zweite Regel** sorgt dafür, dass eine Anfrage mit `Origin`-Header dasselbe Ergebnis erhält wie eine Anfrage ohne diesen Header. Ohne sie würde der Dienst jede Anfrage ablehnen, deren Origin nicht der der Konsole ist (siehe [Ablehnungen verstehen](#ablehnungen-verstehen)).

Buckets, die vor der Einführung dieser Konfiguration angelegt wurden, hat Cloud Temple ohne Ihr Zutun nachgezogen:

- ein Bucket ohne CORS-Konfiguration hat die beiden obigen Regeln erhalten;
- ein Bucket, der bereits eine von Ihnen definierte CORS-Konfiguration trug, hat Ihre Regeln unverändert behalten; die Regel *Cloud Temple-Konsole* wurde dahinter angefügt, ohne die Regel *Alle Origins*, da Sie Ihre Origins selbst gewählt hatten;
- ein Bucket, dessen Konfiguration die Regel *Cloud Temple-Konsole* bereits enthielt, wurde nicht verändert.

:::info[Eine nur einmal geschriebene Konfiguration]
Cloud Temple schreibt diese Konfiguration beim Anlegen des Buckets und schreibt sie danach nicht erneut. Wenn Sie sie mit Ihren eigenen Werkzeugen ändern oder löschen, gilt Ihre Konfiguration: Der Dienst stellt sie nicht wieder her.
:::

## Ablehnungen verstehen

Das Verhalten des Objektspeichers hängt davon ab, ob der Bucket eine CORS-Konfiguration trägt:

- **Bucket ohne CORS-Konfiguration**: Der `Origin`-Header wird ignoriert. Signierte oder vorsignierte Anfragen werden unabhängig von ihrem Origin nicht aus CORS-Gründen abgelehnt, aber es wird kein CORS-Header zurückgegeben und jede **Preflight**-Anfrage (`OPTIONS`) wird abgelehnt. Ein Browser kann daher weder eine Datei hochladen noch lesen.
- **Bucket mit CORS-Konfiguration**: Jede Anfrage mit `Origin`-Header muss anhand von Origin und Methode zu einer Regel passen. Andernfalls wird sie abgelehnt, **auch wenn sie korrekt signiert oder vorsigniert ist**. Eine Anfrage ohne `Origin`-Header wird nie aus CORS-Gründen abgelehnt; Signatur, erlaubte IP-Adressen und die Rechte des Kontos gelten weiterhin.

Die häufigsten Symptome:

| Symptom | Ursache | Maßnahme |
|---|---|---|
| `403 InvalidCorsRequest` bei der `OPTIONS`-Anfrage (Preflight) | Keine CORS-Konfiguration, oder keine Regel deckt den angeforderten Origin, die Methode und die Header ab | Eine Regel hinzufügen, die den Origin der Anwendung abdeckt (siehe unten) |
| `403 InvalidCorsRequest` bei einer `GET`-, `PUT`-… Anfrage mit `Origin`-Header, während dieselbe Anfrage ohne `Origin` mit `200` antwortet | Es gibt eine CORS-Konfiguration, aber keine Regel deckt diesen Origin oder diese Methode ab | Den Origin zu einer Regel hinzufügen oder die Regel *Alle Origins* wiederherstellen |
| `403` mit dem Code `AccessDenied` | Keine CORS-Ablehnung: nicht erlaubte IP-Adresse oder unzureichende Rechte | Siehe [Zugriff auf meinen Bucket verwalten](./bucket-access.md) und die [FAQ](../faq.md) |
| In der Cloud Temple-Konsole schlägt der Upload einer Datei mit einem Netzwerkfehler (*Network Error*) fehl | Die CORS-Konfiguration des Buckets akzeptiert die Konsole nicht mehr, oder die IP-Adresse des Arbeitsplatzes ist bei einem Private- oder Custom-Bucket nicht erlaubt | Die Regel *Cloud Temple-Konsole* wiederherstellen oder die IP-Adresse des Arbeitsplatzes erlauben |

:::tip[Diagnose mit curl]
Wiederholen Sie die Anfrage des Browsers mit und ohne `Origin`-Header. Wird nur die Anfrage mit `Origin` abgelehnt, liegt das Problem tatsächlich bei CORS.

```bash
# Preflight, wie ihn ein Browser vor einem Upload (PUT) sendet
curl -s -o /dev/null -w '%{http_code}\n' -X OPTIONS \
  'https://IHR_NAMESPACE.s3.fr1.cloud-temple.com/IHR_BUCKET/datei.txt' \
  -H 'Origin: https://app.beispiel.com' \
  -H 'Access-Control-Request-Method: PUT' \
  -H 'Access-Control-Request-Headers: content-type'

# Dieselbe vorsignierte URL, mit und dann ohne Origin
curl -s -o /dev/null -w '%{http_code}\n' -H 'Origin: https://app.beispiel.com' 'VORSIGNIERTE_URL'
curl -s -o /dev/null -w '%{http_code}\n' 'VORSIGNIERTE_URL'
```
:::

## Die CORS-Konfiguration selbst verwalten

Die CORS-Konfiguration eines Buckets wird mit den Standard-S3-Befehlen gelesen, geschrieben und gelöscht, von einem Speicherkonto mit der Rolle **maintainer** auf dem Bucket.

:::danger[Achtung]
Das Schreiben einer CORS-Konfiguration **ersetzt die gesamte** bestehende Konfiguration: Es fügt keine Regel hinzu. Lesen Sie immer die vorhandene Konfiguration, bevor Sie sie schreiben, und übernehmen Sie die Regeln, die Sie behalten möchten. Verschwindet die Regel *Cloud Temple-Konsole*, funktionieren Upload und Download von Dateien über die Konsole auf diesem Bucket nicht mehr.
:::

### Die Konfiguration lesen

```bash
aws s3api get-bucket-cors --bucket IHR_BUCKET \
  --endpoint-url https://IHR_NAMESPACE.s3.fr1.cloud-temple.com
```

Ein Bucket ohne Konfiguration antwortet mit dem Fehler `NoSuchCORSConfiguration`.

### Eine Konfiguration schreiben

Erstellen Sie eine Datei `cors.json`. Das folgende Beispiel entspricht der von Cloud Temple angewendeten Konfiguration:

```json
{
  "CORSRules": [
    {
      "AllowedOrigins": ["https://*.shiva.cloud-temple.com"],
      "AllowedMethods": ["GET", "HEAD", "PUT"],
      "AllowedHeaders": ["*"],
      "ExposeHeaders": ["ETag"],
      "MaxAgeSeconds": 3000
    },
    {
      "AllowedOrigins": ["*"],
      "AllowedMethods": ["GET", "HEAD", "PUT", "POST", "DELETE"],
      "AllowedHeaders": ["*"],
      "ExposeHeaders": ["ETag"],
      "MaxAgeSeconds": 3000
    }
  ]
}
```

Wenden Sie sie dann an:

```bash
aws s3api put-bucket-cors --bucket IHR_BUCKET --cors-configuration file://cors.json \
  --endpoint-url https://IHR_NAMESPACE.s3.fr1.cloud-temple.com
```

Um die erlaubten Origins **auf Ihre eigenen Domains zu beschränken**, ersetzen Sie `*` in der zweiten Regel durch die Liste Ihrer Origins, zum Beispiel `"AllowedOrigins": ["https://app.beispiel.com"]`. Beachten Sie, dass jede Anfrage mit einem anderen `Origin` dann abgelehnt wird, einschließlich des Ladens von Schriftarten oder Bildern, das ein Browser von einer Drittseite aus auslöst.

:::info[Zurückgegebener Header]
Bei einer Regel mit dem Origin `*` gibt der Dienst in `Access-Control-Allow-Origin` den Origin des Aufrufers zurück, nicht `*`.
:::

### Die Konfiguration löschen

```bash
aws s3api delete-bucket-cors --bucket IHR_BUCKET \
  --endpoint-url https://IHR_NAMESPACE.s3.fr1.cloud-temple.com
```

Der Bucket kehrt in den oben beschriebenen Zustand *ohne CORS-Konfiguration* zurück: Anfragen mit `Origin` werden wieder akzeptiert, aber jeder Preflight wird abgelehnt, und der Upload von Dateien über die Cloud Temple-Konsole funktioniert nicht mehr.
