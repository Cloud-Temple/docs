---
title: Ihre Objekte mit Ihrem eigenen Schlüssel verschlüsseln (SSE-C)
---

**SSE-C** (*Server-Side Encryption with Customer-provided keys*) ermöglicht es, ein Objekt mit einem Schlüssel zu verschlüsseln, den Sie bei jeder Anfrage mitliefern. Der Objektspeicher verschlüsselt das Objekt beim Schreiben und entschlüsselt es beim Lesen, gibt Ihnen den Schlüssel aber niemals zurück: Ohne ihn kann das Objekt nicht mehr gelesen werden.

Diese Seite beschreibt, wie Sie einen Schlüssel erzeugen und anschließend mit AWS CLI SSE-C-verschlüsselte Objekte schreiben, lesen, kopieren, teilen und löschen.

## Prinzip

- **Keine Aktivierung erforderlich**: SSE-C wird Objekt für Objekt gewählt, indem der Schlüssel den Anfragen hinzugefügt wird.
- Der Schlüssel ist ein Wert von **256 Bit** (Algorithmus `AES256`), der in den Headern jeder Anfrage übertragen wird, stets über HTTPS.
- Der Schlüssel ist erforderlich, um das Objekt zu **lesen**, seine Metadaten zu lesen (`HEAD`) und es zu **kopieren**. Er ist nicht erforderlich, um es zu **löschen** oder aufzulisten.
- SSE-C ergänzt die übrigen Schutzmaßnahmen des Buckets: erlaubte IP-Adressen, Rechte des Speicherkontos und Verschlüsselung im Ruhezustand des *Namespace*.

:::danger[Schlüssel verloren, Daten verloren]
Die Verwaltung des Schlüssels liegt vollständig in Ihrer Verantwortung. Ein verlorener Schlüssel kann vom Support weder wiederhergestellt noch neu erzeugt werden: Die damit verschlüsselten Objekte sind endgültig unlesbar. Sie bleiben löschbar, wodurch der belegte Speicherplatz freigegeben wird.
:::

## Voraussetzungen

- AWS CLI v2, konfiguriert mit den Schlüsseln eines Speicherkontos, das über die erforderlichen Rechte auf dem Bucket verfügt.

Die folgenden Beispiele verwenden den Endpunkt `https://IHR_NAMESPACE.s3.fr1.cloud-temple.com`:

```bash
ENDPOINT=https://IHR_NAMESPACE.s3.fr1.cloud-temple.com
```

## Einen Schlüssel erzeugen und aufbewahren

```bash
# Zufälliger 256-Bit-Schlüssel, nur für Sie lesbar
openssl rand -out mein-schluessel.bin 32
chmod 600 mein-schluessel.bin
```

Es wird empfohlen, den Schlüssel in einem Secret-Tresor oder einem Schlüsselverwaltungssystem aufzubewahren und zu notieren, welche Objekte er schützt. Der Objektspeicher bietet keine Möglichkeit, den für ein Objekt verwendeten Schlüssel wiederzufinden.

## Ein Objekt hochladen

```bash
aws s3 cp datei.dat s3://IHR_BUCKET/datei.dat \
  --sse-c AES256 --sse-c-key fileb://mein-schluessel.bin \
  --checksum-algorithm CRC32 \
  --endpoint-url $ENDPOINT
```

Derselbe Befehl funktioniert für große Dateien, die automatisch in mehreren Teilen hochgeladen werden (*Multipart-Upload*).

Um zu prüfen, ob das Objekt mit Ihrem Schlüssel verschlüsselt ist:

```bash
aws s3api head-object --bucket IHR_BUCKET --key datei.dat \
  --sse-customer-algorithm AES256 --sse-customer-key fileb://mein-schluessel.bin \
  --endpoint-url $ENDPOINT
```

Die Antwort enthält `"SSECustomerAlgorithm": "AES256"`.

Ab AWS CLI 2.23.0 ist die Option `--checksum-algorithm CRC32` erforderlich: Ohne sie lehnt der Dienst den Upload ab. Die übrigen möglichen Einstellungen sind unter [Prüfsummen der AWS-Tools konfigurieren](./checksum-aws.md) beschrieben.

## Ein Objekt lesen

```bash
aws s3 cp s3://IHR_BUCKET/datei.dat ./datei.dat \
  --sse-c AES256 --sse-c-key fileb://mein-schluessel.bin \
  --endpoint-url $ENDPOINT
```

Das Lesen eines Teils des Objekts (*Range*) funktioniert auf dieselbe Weise, zum Beispiel für das erste Megabyte:

```bash
aws s3api get-object --bucket IHR_BUCKET --key datei.dat \
  --range bytes=0-1048575 \
  --sse-customer-algorithm AES256 --sse-customer-key fileb://mein-schluessel.bin \
  --endpoint-url $ENDPOINT auszug.dat
```

Ohne den Schlüssel oder mit einem anderen Schlüssel wird das Lesen abgelehnt, und es wird keine Datei geschrieben.

## Ein Objekt kopieren oder den Schlüssel wechseln

Eine Kopie erfordert den Schlüssel des Quellobjekts (`--sse-c-copy-source-key`) und, wenn die Kopie SSE-C-verschlüsselt bleiben soll, den Zielschlüssel (`--sse-c-key`). Die beiden Schlüssel können unterschiedlich sein, sodass Sie den **Schlüssel** eines Objekts **wechseln** können, indem Sie es auf sich selbst kopieren:

```bash
aws s3 cp s3://IHR_BUCKET/datei.dat s3://IHR_BUCKET/datei.dat \
  --sse-c-copy-source AES256 --sse-c-copy-source-key fileb://alter-schluessel.bin \
  --sse-c AES256 --sse-c-key fileb://neuer-schluessel.bin \
  --copy-props metadata-directive \
  --endpoint-url $ENDPOINT
```

:::caution[Zu beachten]
- Für eine Kopie von mehr als 8 MB ist die Option `--copy-props metadata-directive` erforderlich: Ohne sie schlägt der Befehl mit dem Fehler `'TagSet'` fehl. Sie bewahrt die Metadaten des Objekts, nicht jedoch seine Tags.
- Auf einem versionierten Bucket erzeugt die Kopie eine neue Version: Die früheren Versionen bleiben bis zu ihrer Löschung mit dem alten Schlüssel verschlüsselt.
- Eine Kopie ohne `--sse-c` ist nicht mehr SSE-C-verschlüsselt: Sie ist nur noch durch die Verschlüsselung im Ruhezustand des *Namespace* geschützt.
:::

## Ein Objekt per vorsignierter URL teilen

Eine vorsignierte URL eines SSE-C-Objekts enthält den Schlüssel nicht: Die Person, die sie verwendet, muss den Schlüssel in drei Headern senden, die Teil der Signatur sind. Eine solche URL ist daher in einem Browser nicht direkt verwendbar, und sie zu teilen bedeutet, den Schlüssel zu teilen.

Erzeugen Sie die URL mit dem Python-SDK (Boto3), das die SSE-C-Header in die Signatur aufnimmt. Die SigV4-Signatur wird erzwungen: Mit der Region `us-east-1` würde Boto3 die URL sonst mit SigV2 signieren, was nicht empfohlen wird.

```python
import boto3
from botocore.config import Config

s3 = boto3.client(
    "s3",
    endpoint_url="https://IHR_NAMESPACE.s3.fr1.cloud-temple.com",
    config=Config(signature_version="s3v4"),
)
with open("mein-schluessel.bin", "rb") as f:
    schluessel = f.read()

url = s3.generate_presigned_url(
    "get_object",
    Params={
        "Bucket": "IHR_BUCKET",
        "Key": "datei.dat",
        "SSECustomerAlgorithm": "AES256",
        "SSECustomerKey": schluessel,
    },
    ExpiresIn=3600,
)
print(url)
```

Laden Sie das Objekt mit dieser URL herunter und senden Sie dabei den base64-kodierten Schlüssel und seinen MD5-Hash:

```bash
curl -o datei.dat \
  -H 'x-amz-server-side-encryption-customer-algorithm: AES256' \
  -H "x-amz-server-side-encryption-customer-key: $(openssl base64 -A -in mein-schluessel.bin)" \
  -H "x-amz-server-side-encryption-customer-key-MD5: $(openssl dgst -md5 -binary mein-schluessel.bin | base64)" \
  'VORSIGNIERTE_URL'
```

Ohne diese Header wird die Anfrage abgelehnt (`403 SignatureDoesNotMatch`).

## Ein Objekt löschen

Das Löschen erfordert den Schlüssel nicht, auch nicht bei einem Objekt, dessen Schlüssel verloren gegangen ist:

```bash
aws s3api delete-object --bucket IHR_BUCKET --key datei.dat \
  --endpoint-url $ENDPOINT
```

Auf einem versionierten Bucket fügt dieser Befehl eine Löschmarkierung hinzu und behält die vorhandenen Versionen bei. Um eine Version endgültig zu löschen, geben Sie ihre Kennung an:

```bash
aws s3api list-object-versions --bucket IHR_BUCKET --prefix datei.dat \
  --endpoint-url $ENDPOINT

aws s3api delete-object --bucket IHR_BUCKET --key datei.dat \
  --version-id VERSION_ID --endpoint-url $ENDPOINT
```

## Häufige Fehler

| Symptom | Ursache | Maßnahme |
|---|---|---|
| `aws s3 cp`: `An error occurred (400) when calling the HeadObject operation: Bad Request` | Schlüssel fehlt oder unterscheidet sich von dem beim Schreiben verwendeten | Den richtigen Schlüssel mit `--sse-c AES256 --sse-c-key` angeben |
| `aws s3api get-object`: `Invalid or no customer provided encryption key` | Schlüssel fehlt oder unterscheidet sich von dem beim Schreiben verwendeten | Den richtigen Schlüssel mit `--sse-customer-algorithm AES256 --sse-customer-key` angeben |
| Upload: `InvalidRequest` mit `The algorithm type you specified in x-amz-checksum- header is invalid` oder `Checksum algorithm provided is unsupported` | Standard-Prüfsummenalgorithmus (`CRC64NVME`) aktueller AWS CLI-Versionen wird nicht unterstützt | `--checksum-algorithm CRC32` hinzufügen (siehe [Prüfsummen der AWS-Tools konfigurieren](./checksum-aws.md)) |
| Kopie von mehr als 8 MB: `copy failed: ... 'TagSet'` | `aws s3 cp` versucht, die Tags des Objekts zu kopieren | `--copy-props metadata-directive` hinzufügen |
| Vorsignierte URL: `403 SignatureDoesNotMatch` | Die SSE-C-Header wurden nicht gesendet oder entsprechen nicht dem zum Signieren verwendeten Schlüssel | Die drei Header `x-amz-server-side-encryption-customer-*` senden |
