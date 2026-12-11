---
title: Prüfsummen der AWS-Tools konfigurieren
---

Seit Version **2.23.0** berechnet AWS CLI standardmäßig bei jedem Upload eine `CRC64NVME`-Prüfsumme. Der Objektspeicher unterstützt die Algorithmen `CRC32`, `CRC32C`, `SHA1` und `SHA256`, nicht jedoch `CRC64NVME`: Die Anfrage wird dann abgelehnt.

Die folgenden Tools berechnen standardmäßig eine vom Dienst akzeptierte Prüfsumme und erfordern keine Einstellung:

| Tool | Festgestellte Versionen |
|---|---|
| Python-SDK Boto3 | 1.37, 1.44 |
| Rclone | 1.60, 1.76 |
| Terraform, AWS-Provider (`hashicorp/aws`) | 6.75 |

Andere Tools, die auf einem AWS-SDK basieren, können sich je nach Version wie AWS CLI verhalten.

Diese Seite beschreibt die beiden Einstellungen, die diesen Fehler vermeiden, ihre Unterschiede und ihre Syntax je nach Tool.

## Symptome

Das Hochladen eines Objekts, das Synchronisieren eines Ordners, eine Massenlöschung oder das Schreiben einer Lifecycle-Regel schlägt mit einem dieser Fehler fehl:

```
An error occurred (InvalidRequest) when calling the PutObject operation: The algorithm type you specified in x-amz-checksum- header is invalid.
An error occurred (InvalidRequest) when calling the CreateMultipartUpload operation: Checksum algorithm provided is unsupported. Please try again with any of the valid types: [CRC32, CRC32C, SHA1, SHA256]
```

Lesen, Kopieren und Löschen einzelner Objekte sind nicht betroffen.

## Die beiden Einstellungen

| Einstellung | Geltungsbereich | Wirkung |
|---|---|---|
| **Algorithmus wählen**: `--checksum-algorithm CRC32` (oder `CRC32C`, `SHA1`, `SHA256`) | Der Befehl oder Aufruf, in dem sie steht | Eine unterstützte Prüfsumme wird berechnet und vom Dienst überprüft: Die Integrität des Uploads wird weiterhin kontrolliert. Die Einstellung muss jedem Upload-Befehl hinzugefügt werden. |
| **Nur bei Bedarf berechnen**: `AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED` | Alle Befehle der Shell oder des Profils | Es wird keine Prüfsumme berechnet, wenn die Operation sie nicht erfordert. Die Befehle bleiben unverändert, was sich für Tools eignet, deren Optionen Sie nicht steuern können, aber der Upload profitiert nicht mehr von dieser Integritätsprüfung. |

Es wird empfohlen, den Algorithmus zu wählen, wenn Sie die Befehle oder den Code ändern können. Beide Einstellungen können kombiniert werden.

:::caution[Operationen, die eine Prüfsumme erfordern]
`WHEN_REQUIRED` gilt nicht für Operationen, für die eine Prüfsumme obligatorisch ist, etwa die Massenlöschung (`aws s3api delete-objects`) oder das Schreiben einer Lifecycle-Regel (`aws s3api put-bucket-lifecycle-configuration`): Das Tool berechnet dann seinen Standardalgorithmus, und die Anfrage wird abgelehnt. Wählen Sie für diese Operationen den Algorithmus ausdrücklich.
:::

## Syntax je nach Tool

### AWS CLI

Den Algorithmus wählen, Befehl für Befehl:

```bash
aws s3 cp datei.dat s3://IHR_BUCKET/ --checksum-algorithm CRC32 \
  --endpoint-url https://IHR_NAMESPACE.s3.fr1.cloud-temple.com

aws s3 sync ./ordner s3://IHR_BUCKET/ordner/ --checksum-algorithm CRC32 \
  --endpoint-url https://IHR_NAMESPACE.s3.fr1.cloud-temple.com

aws s3api delete-objects --bucket IHR_BUCKET --delete file://objekte.json \
  --checksum-algorithm CRC32 \
  --endpoint-url https://IHR_NAMESPACE.s3.fr1.cloud-temple.com
```

Nur bei Bedarf berechnen, für die aktuelle Shell:

```bash
export AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED
```

oder dauerhaft im Profil von `~/.aws/config`:

```ini
[default]
request_checksum_calculation = when_required
```

### Python-SDK (Boto3)

Mit seiner Standardkonfiguration ist Boto3 nicht betroffen. Wenn Sie den Algorithmus festlegen möchten, Aufruf für Aufruf:

```python
s3.put_object(Bucket="IHR_BUCKET", Key="datei.dat", Body=data, ChecksumAlgorithm="CRC32")
s3.upload_file("datei.dat", "IHR_BUCKET", "datei.dat", ExtraArgs={"ChecksumAlgorithm": "CRC32"})
s3.delete_objects(Bucket="IHR_BUCKET", Delete={"Objects": [{"Key": "datei.dat"}]}, ChecksumAlgorithm="CRC32")
```

Oder eine Prüfsumme nur dann berechnen, wenn die Operation sie erfordert, für den gesamten Client:

```python
from botocore.config import Config

s3 = boto3.client(
    "s3",
    endpoint_url="https://IHR_NAMESPACE.s3.fr1.cloud-temple.com",
    config=Config(request_checksum_calculation="when_required"),
)
```

### Andere Tools auf Basis eines AWS-SDK

Wenn ein Tool die oben beschriebenen Fehler erzeugt, ohne die Wahl des Algorithmus zu ermöglichen, setzen Sie die Umgebungsvariable, bevor Sie es starten:

```bash
export AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED
```

Diese Variable wird von den AWS-SDKs erkannt, die standardmäßig eine Prüfsumme berechnen; auf Operationen mit obligatorischer Prüfsumme hat sie keine Wirkung.
