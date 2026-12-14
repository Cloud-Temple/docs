---
title: Cifrare i vostri oggetti con la vostra chiave (SSE-C)
---

L'**SSE-C** (*Server-Side Encryption with Customer-provided keys*) permette di cifrare un oggetto con una chiave che fornite a ogni richiesta. Lo storage a oggetti cifra l'oggetto in scrittura e lo decifra in lettura, ma non vi restituisce mai la chiave: senza di essa, l'oggetto non può più essere letto.

Questa pagina descrive come generare una chiave, quindi scrivere, leggere, copiare, condividere ed eliminare oggetti cifrati in SSE-C con AWS CLI.

## Principio

- **Non è necessaria alcuna attivazione**: l'SSE-C si sceglie oggetto per oggetto, aggiungendo la chiave alle richieste.
- La chiave è un valore di **256 bit** (algoritmo `AES256`), trasmesso nelle intestazioni di ogni richiesta, sempre in HTTPS.
- La chiave è richiesta per **leggere** l'oggetto, leggerne i metadati (`HEAD`) e **copiarlo**. Non è richiesta per **eliminarlo** né per elencarlo.
- L'SSE-C si aggiunge alle altre protezioni del bucket: indirizzi IP autorizzati, diritti dell'account di storage e cifratura a riposo del *namespace*.

:::danger[Chiave persa, dati persi]
La gestione della chiave è interamente a vostro carico. Una chiave persa non può essere né recuperata né rigenerata dal supporto: gli oggetti cifrati con essa sono definitivamente illeggibili. Restano eliminabili, il che libera lo spazio occupato.
:::

## Prerequisiti

- AWS CLI v2 configurato con le chiavi di un account di storage che dispone dei diritti necessari sul bucket.

Gli esempi seguenti utilizzano l'endpoint `https://VOSTRO_NAMESPACE.s3.fr1.cloud-temple.com`:

```bash
ENDPOINT=https://VOSTRO_NAMESPACE.s3.fr1.cloud-temple.com
```

## Generare e conservare una chiave

```bash
# Chiave casuale di 256 bit, leggibile solo da voi
openssl rand -out mia-chiave.bin 32
chmod 600 mia-chiave.bin
```

Si raccomanda di conservare la chiave in una cassaforte di segreti o in un gestore di chiavi, e di annotare quali oggetti protegge. Lo storage a oggetti non fornisce alcun mezzo per ritrovare la chiave utilizzata per un oggetto.

## Inviare un oggetto

```bash
aws s3 cp file.dat s3://VOSTRO_BUCKET/file.dat \
  --sse-c AES256 --sse-c-key fileb://mia-chiave.bin \
  --checksum-algorithm CRC32 \
  --endpoint-url $ENDPOINT
```

Lo stesso comando funziona per i file di grandi dimensioni, inviati automaticamente in più parti (*multipart upload*).

Per verificare che l'oggetto sia cifrato con la vostra chiave:

```bash
aws s3api head-object --bucket VOSTRO_BUCKET --key file.dat \
  --sse-customer-algorithm AES256 --sse-customer-key fileb://mia-chiave.bin \
  --endpoint-url $ENDPOINT
```

La risposta contiene `"SSECustomerAlgorithm": "AES256"`.

Con AWS CLI 2.23.0 o successiva, l'opzione `--checksum-algorithm CRC32` è necessaria: senza di essa, il servizio rifiuta l'invio. Le altre impostazioni possibili sono descritte in [Configurare il checksum degli strumenti AWS](./checksum-aws.md).

## Leggere un oggetto

```bash
aws s3 cp s3://VOSTRO_BUCKET/file.dat ./file.dat \
  --sse-c AES256 --sse-c-key fileb://mia-chiave.bin \
  --endpoint-url $ENDPOINT
```

La lettura di una parte dell'oggetto (*range*) funziona allo stesso modo, ad esempio per il primo megabyte:

```bash
aws s3api get-object --bucket VOSTRO_BUCKET --key file.dat \
  --range bytes=0-1048575 \
  --sse-customer-algorithm AES256 --sse-customer-key fileb://mia-chiave.bin \
  --endpoint-url $ENDPOINT estratto.dat
```

Senza la chiave, o con un'altra chiave, la lettura viene rifiutata e nessun file viene scritto.

## Copiare un oggetto o cambiare chiave

Una copia richiede la chiave dell'oggetto sorgente (`--sse-c-copy-source-key`) e, se la copia deve restare cifrata in SSE-C, la chiave di destinazione (`--sse-c-key`). Le due chiavi possono essere diverse, il che permette di **cambiare la chiave** di un oggetto copiandolo su se stesso:

```bash
aws s3 cp s3://VOSTRO_BUCKET/file.dat s3://VOSTRO_BUCKET/file.dat \
  --sse-c-copy-source AES256 --sse-c-copy-source-key fileb://vecchia-chiave.bin \
  --sse-c AES256 --sse-c-key fileb://nuova-chiave.bin \
  --copy-props metadata-directive \
  --endpoint-url $ENDPOINT
```

:::caution[Punti di attenzione]
- Per una copia di oltre 8 MB, l'opzione `--copy-props metadata-directive` è necessaria: senza di essa, il comando fallisce con l'errore `'TagSet'`. Conserva i metadati dell'oggetto, ma non i suoi tag.
- Su un bucket con versioning, la copia crea una nuova versione: le versioni precedenti restano cifrate con la vecchia chiave, fino alla loro eliminazione.
- Una copia senza `--sse-c` non è più cifrata in SSE-C: è protetta soltanto dalla cifratura a riposo del *namespace*.
:::

## Condividere un oggetto tramite URL pre-firmato

Un URL pre-firmato di un oggetto SSE-C non contiene la chiave: la persona che lo utilizza deve inviare la chiave in tre intestazioni, che fanno parte della firma. Un tale URL non è quindi utilizzabile così com'è in un browser, e condividerlo equivale a condividere la chiave.

Generare l'URL con il SDK Python (Boto3), che aggiunge le intestazioni SSE-C alla firma. La firma SigV4 è imposta: con la regione `us-east-1`, Boto3 firmerebbe altrimenti l'URL in SigV2, sconsigliata.

```python
import boto3
from botocore.config import Config

s3 = boto3.client(
    "s3",
    endpoint_url="https://VOSTRO_NAMESPACE.s3.fr1.cloud-temple.com",
    config=Config(signature_version="s3v4"),
)
with open("mia-chiave.bin", "rb") as f:
    chiave = f.read()

url = s3.generate_presigned_url(
    "get_object",
    Params={
        "Bucket": "VOSTRO_BUCKET",
        "Key": "file.dat",
        "SSECustomerAlgorithm": "AES256",
        "SSECustomerKey": chiave,
    },
    ExpiresIn=3600,
)
print(url)
```

Scaricare l'oggetto con questo URL, inviando la chiave codificata in base64 e la sua impronta MD5:

```bash
curl -o file.dat \
  -H 'x-amz-server-side-encryption-customer-algorithm: AES256' \
  -H "x-amz-server-side-encryption-customer-key: $(openssl base64 -A -in mia-chiave.bin)" \
  -H "x-amz-server-side-encryption-customer-key-MD5: $(openssl dgst -md5 -binary mia-chiave.bin | base64)" \
  'URL_PREFIRMATO'
```

Senza queste intestazioni, la richiesta viene rifiutata (`403 SignatureDoesNotMatch`).

## Eliminare un oggetto

L'eliminazione non richiede la chiave, anche per un oggetto la cui chiave è stata persa:

```bash
aws s3api delete-object --bucket VOSTRO_BUCKET --key file.dat \
  --endpoint-url $ENDPOINT
```

Su un bucket con versioning, questo comando aggiunge un marcatore di eliminazione e conserva le versioni esistenti. Per eliminare definitivamente una versione, specificatene l'identificativo:

```bash
aws s3api list-object-versions --bucket VOSTRO_BUCKET --prefix file.dat \
  --endpoint-url $ENDPOINT

aws s3api delete-object --bucket VOSTRO_BUCKET --key file.dat \
  --version-id VERSION_ID --endpoint-url $ENDPOINT
```

## Errori comuni

| Sintomo | Causa | Azione |
|---|---|---|
| `aws s3 cp`: `An error occurred (400) when calling the HeadObject operation: Bad Request` | Chiave assente o diversa da quella utilizzata in scrittura | Fornire la chiave corretta con `--sse-c AES256 --sse-c-key` |
| `aws s3api get-object`: `Invalid or no customer provided encryption key` | Chiave assente o diversa da quella utilizzata in scrittura | Fornire la chiave corretta con `--sse-customer-algorithm AES256 --sse-customer-key` |
| Invio: `InvalidRequest` con `The algorithm type you specified in x-amz-checksum- header is invalid` o `Checksum algorithm provided is unsupported` | Algoritmo di checksum predefinito (`CRC64NVME`) delle versioni recenti di AWS CLI non supportato | Aggiungere `--checksum-algorithm CRC32` (vedere [Configurare il checksum degli strumenti AWS](./checksum-aws.md)) |
| Copia di oltre 8 MB: `copy failed: ... 'TagSet'` | `aws s3 cp` tenta di copiare i tag dell'oggetto | Aggiungere `--copy-props metadata-directive` |
| URL pre-firmato: `403 SignatureDoesNotMatch` | Le intestazioni SSE-C non sono state inviate, oppure non corrispondono alla chiave utilizzata per firmare | Inviare le tre intestazioni `x-amz-server-side-encryption-customer-*` |
