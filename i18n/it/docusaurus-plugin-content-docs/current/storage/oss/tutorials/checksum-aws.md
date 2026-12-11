---
title: Configurare il checksum degli strumenti AWS
---

Dalla versione **2.23.0**, AWS CLI calcola per impostazione predefinita, a ogni invio, un checksum `CRC64NVME`. Lo storage a oggetti supporta gli algoritmi `CRC32`, `CRC32C`, `SHA1` e `SHA256`, ma non `CRC64NVME`: la richiesta viene quindi rifiutata.

Gli strumenti seguenti calcolano per impostazione predefinita un checksum accettato dal servizio e non richiedono alcuna impostazione:

| Strumento | Versioni verificate |
|---|---|
| SDK Python Boto3 | 1.37, 1.44 |
| Rclone | 1.60, 1.76 |
| Terraform, provider AWS (`hashicorp/aws`) | 6.75 |

Altri strumenti basati su un SDK AWS possono, a seconda della versione, comportarsi come AWS CLI.

Questa pagina descrive le due impostazioni che evitano questo errore, le loro differenze e la loro sintassi a seconda dello strumento.

## Sintomi

L'invio di un oggetto, la sincronizzazione di una cartella, un'eliminazione multipla o la scrittura di una regola del ciclo di vita fallisce con uno di questi errori:

```
An error occurred (InvalidRequest) when calling the PutObject operation: The algorithm type you specified in x-amz-checksum- header is invalid.
An error occurred (InvalidRequest) when calling the CreateMultipartUpload operation: Checksum algorithm provided is unsupported. Please try again with any of the valid types: [CRC32, CRC32C, SHA1, SHA256]
```

Le letture, le copie e le eliminazioni di singoli oggetti non sono interessate.

## Le due impostazioni

| Impostazione | Ambito | Effetto |
|---|---|---|
| **Scegliere l'algoritmo**: `--checksum-algorithm CRC32` (oppure `CRC32C`, `SHA1`, `SHA256`) | Il comando o la chiamata in cui figura | Un checksum supportato viene calcolato e verificato dal servizio: l'integrità dell'invio resta controllata. L'impostazione va aggiunta a ogni comando di invio. |
| **Calcolare solo se necessario**: `AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED` | Tutti i comandi della shell o del profilo | Nessun checksum viene calcolato quando l'operazione non lo richiede. I comandi restano invariati, il che è adatto agli strumenti di cui non controllate le opzioni, ma l'invio non beneficia più di questo controllo di integrità. |

Si raccomanda di scegliere l'algoritmo quando potete modificare i comandi o il codice. Le due impostazioni possono essere combinate.

:::caution[Operazioni che richiedono un checksum]
`WHEN_REQUIRED` non si applica alle operazioni per le quali un checksum è obbligatorio, come l'eliminazione multipla (`aws s3api delete-objects`) o la scrittura di una regola del ciclo di vita (`aws s3api put-bucket-lifecycle-configuration`): lo strumento calcola allora il suo algoritmo predefinito, e la richiesta viene rifiutata. Per queste operazioni, scegliete l'algoritmo esplicitamente.
:::

## Sintassi per strumento

### AWS CLI

Scegliere l'algoritmo, comando per comando:

```bash
aws s3 cp file.dat s3://VOSTRO_BUCKET/ --checksum-algorithm CRC32 \
  --endpoint-url https://VOSTRO_NAMESPACE.s3.fr1.cloud-temple.com

aws s3 sync ./cartella s3://VOSTRO_BUCKET/cartella/ --checksum-algorithm CRC32 \
  --endpoint-url https://VOSTRO_NAMESPACE.s3.fr1.cloud-temple.com

aws s3api delete-objects --bucket VOSTRO_BUCKET --delete file://oggetti.json \
  --checksum-algorithm CRC32 \
  --endpoint-url https://VOSTRO_NAMESPACE.s3.fr1.cloud-temple.com
```

Calcolare solo se necessario, per la shell corrente:

```bash
export AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED
```

oppure in modo permanente, nel profilo di `~/.aws/config`:

```ini
[default]
request_checksum_calculation = when_required
```

### SDK Python (Boto3)

Con la configurazione predefinita, Boto3 non è interessato. Se desiderate fissare l'algoritmo, chiamata per chiamata:

```python
s3.put_object(Bucket="VOSTRO_BUCKET", Key="file.dat", Body=data, ChecksumAlgorithm="CRC32")
s3.upload_file("file.dat", "VOSTRO_BUCKET", "file.dat", ExtraArgs={"ChecksumAlgorithm": "CRC32"})
s3.delete_objects(Bucket="VOSTRO_BUCKET", Delete={"Objects": [{"Key": "file.dat"}]}, ChecksumAlgorithm="CRC32")
```

Oppure calcolare un checksum solo se l'operazione lo richiede, per tutto il client:

```python
from botocore.config import Config

s3 = boto3.client(
    "s3",
    endpoint_url="https://VOSTRO_NAMESPACE.s3.fr1.cloud-temple.com",
    config=Config(request_checksum_calculation="when_required"),
)
```

### Altri strumenti basati su un SDK AWS

Se uno strumento produce gli errori descritti sopra senza consentire di scegliere l'algoritmo, definite la variabile d'ambiente prima di avviarlo:

```bash
export AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED
```

Questa variabile è riconosciuta dagli SDK AWS che calcolano un checksum per impostazione predefinita; resta senza effetto sulle operazioni con checksum obbligatorio.
