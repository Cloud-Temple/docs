---
title: Verwendung des Python SDK (Boto3)
---

Boto3 ist das AWS Software Development Kit (SDK) für Python. Es ermöglicht Ihnen das Erstellen, Konfigurieren und Verwalten von S3-kompatiblen Diensten, wie dem Cloud Temple Objektspeicher, direkt aus Ihren Python-Anwendungen heraus.

## Installation

Die Installation der Bibliothek erfolgt einfach über pip, den Python-Paketmanager:

```bash
pip install boto3
```

## Boto3 Client-Konfiguration

Um mit dem Dienst zu interagieren, müssen Sie zunächst einen Boto3-Client initialisieren, indem Sie ihm Ihre Anmeldedaten und den spezifischen Cloud Temple Endpunkt bereitstellen.

```python
import boto3

# Ihre Anmeldedaten
access_key = 'IHR_ACCESS_KEY'
secret_key = 'IHR_SECRET_KEY'
endpoint_url = 'https://IHR_NAMESPACE.s3.fr1.cloud-temple.com'
region = 'fr1'

# Name des Buckets für die Beispiele
bucket_name = 'mein-test-bucket'
```

:::info[Region]
Die Cloud Temple-Region (`fr1`) ist diejenige, die in der URL des Endpunkts steht. Der Parameter `region_name` der AWS-Tools hat dagegen keine Auswirkung auf den Dienst: Jeder Wert wird akzeptiert, einschließlich `us-east-1`, dem Standardwert vieler Tools.
:::

### Client erstellen

```python
s3 = boto3.client(
    "s3",
    aws_access_key_id=access_key,
    aws_secret_access_key=secret_key,
    endpoint_url=endpoint_url,
    region_name=region,
)
```

Die Standardkonfiguration von Boto3, die Anfragen mit **SigV4** signiert, eignet sich für alle auf dieser Seite beschriebenen Operationen. Die folgenden Beispiele setzen voraus, dass dieser Client `s3` und die obigen Variablen definiert sind.

:::caution[SigV2-Signatur]
Die SigV2-Signatur (`signature_version='s3'`) ist veraltet und wird nicht empfohlen. Mit ihr schlagen zahlreiche an den Bucket gerichtete Anfragen mit dem Fehler `SignatureDoesNotMatch` fehl (Auflisten, Massenlöschung, Lesen der Bucket-Konfiguration), im *path-style* wie, bei einigen, auch im *virtual-hosted*. Verwenden Sie die SigV4-Signatur, die Standardkonfiguration von Boto3.
:::

## 1. Dateien in einem S3-Bucket auflisten

Um alle Objekte eines Buckets aufzulisten, können Sie einen `paginator` verwenden. Dies ist die robusteste Methode, um eine große Anzahl von Objekten zu durchlaufen, ohne API-Antwortlimits zu riskieren.

```python
paginator = s3.get_paginator("list_objects_v2")

for page in paginator.paginate(Bucket=bucket_name):
    for obj in page.get("Contents", []):
        print(f"{obj['Key']} - {obj['Size']} Bytes")
```

## 2. Ein Objekt hochladen (Upload)

Die Methode `put_object` ermöglicht das Hochladen von Daten in einen Bucket. Sie ist besonders nützlich, wenn die Daten im Speicher generiert oder verarbeitet werden.

```python
import json

json_file = {
    "id": 12345,
    "nom": "Dupont",
    "prenom": "Claire",
    "email": "claire.dupont@example.com",
    "actif": True,
    "date_creation": "2024-10-15T08:30:00Z",
}

key = "users/dupont_claire.json"

# Konvertierung in JSON-String, dann in Bytes
body_bytes = json.dumps(json_file, indent=2).encode("utf-8")

result = s3.put_object(
    Bucket=bucket_name,
    Key=key,
    Body=body_bytes,
    ContentType="application/json",
)
print(f"Upload erfolgreich: {result['ResponseMetadata']['HTTPStatusCode']}")
```

Für eine Datei auf dem Datenträger teilt die Methode `upload_file` große Dateien automatisch in mehrere Teile auf (*Multipart-Upload*):

```python
s3.upload_file("archiv.tar.gz", bucket_name, "sicherungen/archiv.tar.gz")
```

### Berechtigungen (ACL) beim Hochladen festlegen

Sie können Zugriffsberechtigungen (ACL) direkt beim Aufruf von `put_object` angeben:

```python
result = s3.put_object(
    Bucket=bucket_name,
    Key=key,
    Body=body_bytes,
    ContentType="application/json",
    ACL="public-read",  # Das Objekt öffentlich lesbar machen
)
```

## 3. Ein Objekt lesen (Download)

Um den Inhalt eines Objekts abzurufen, verwenden Sie die Methode `get_object`. Sie gibt ein Objekt vom Typ `StreamingBody` zurück, das Sie lesen können, um die Rohdaten zu erhalten.

```python
response = s3.get_object(Bucket=bucket_name, Key="users/dupont_claire.json")
content = response["Body"].read().decode("utf-8")
print(content)
```

## 4. Ein Objekt löschen

Die Methode `delete_object` ermöglicht das dauerhafte Löschen eines Objekts aus einem Bucket.

```python
key = "users/dupont_claire.json"
result = s3.delete_object(Bucket=bucket_name, Key=key)
print(f"Löschung: {result['ResponseMetadata']['HTTPStatusCode']}")
```

## 5. Ein Objekt öffentlich machen (Read All)

Wenn ein Objekt bereits existiert, können Sie seine Berechtigungen ändern, um es mit der Methode `put_object_acl` öffentlich lesbar zu machen.

:::danger[Achtung]
Ein Objekt öffentlich zu machen bedeutet, dass jeder mit der URL darauf zugreifen kann. Verwenden Sie diese Option mit Vorsicht und gemäß Ihrer Sicherheitsrichtlinie.
:::

```python
key = "users/dupont_claire.json"
s3.put_object_acl(Bucket=bucket_name, Key=key, ACL="public-read")

public_url = f"{endpoint_url.rstrip('/')}/{bucket_name}/{key}"
print("Öffentliche URL:", public_url)
```

## Fehlerbehebung

Die häufigsten Fehlermeldungen sind unter [Häufige Fehler beheben](./common-errors.md) aufgeführt.

### Fehler `InvalidRequest` zum Prüfsummenalgorithmus

Wenn ein Upload oder eine Massenlöschung mit `The algorithm type you specified in x-amz-checksum- header is invalid` oder `Checksum algorithm provided is unsupported` fehlschlägt, berechnet die verwendete Boto3-Version standardmäßig eine Prüfsumme, die der Dienst nicht unterstützt. Siehe [Prüfsummen der AWS-Tools konfigurieren](./checksum-aws.md).

### Fehler `SignatureDoesNotMatch`

Wenn dieser Fehler auftritt, prüfen Sie Folgendes:

1. Dass Ihr geheimer Schlüssel (`aws_secret_access_key`) korrekt ist; ein unbekannter Zugriffsschlüssel erzeugt den Fehler `InvalidAccessKeyId`
2. Dass der Client nicht für die SigV2-Signatur (`signature_version='s3'`) konfiguriert ist

### Fehler `NoSuchKey` bei einer Bucket-Operation

Prüfen Sie, dass `endpoint_url` die URL Ihres *Namespace* ist (`https://IHR_NAMESPACE.s3.fr1.cloud-temple.com`), ohne den Bucket-Namen. Siehe [Endpunkte und Adressierungsstile](../concepts.md#endpunkte-und-adressierungsstile).
