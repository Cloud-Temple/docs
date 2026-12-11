---
title: Risolvere gli errori comuni
---

Questa pagina elenca i messaggi di errore più frequenti con lo storage a oggetti, la loro causa e l'azione da intraprendere. Il dettaglio di ciascun argomento si trova nella pagina indicata nell'ultima colonna.

## Errori di checksum

| Messaggio | Causa | Azione | Dettaglio |
|---|---|---|---|
| `InvalidRequest`: `The algorithm type you specified in x-amz-checksum- header is invalid` | A partire dalla versione 2.23.0, AWS CLI calcola per impostazione predefinita un checksum `CRC64NVME`, che il servizio non supporta | Aggiungere `--checksum-algorithm CRC32` al comando | [Configurare il checksum degli strumenti AWS](./checksum-aws.md) |
| `InvalidRequest`: `Checksum algorithm provided is unsupported. Please try again with any of the valid types: [CRC32, CRC32C, SHA1, SHA256]` | Stessa causa, su un invio in più parti (*multipart upload*) | Aggiungere `--checksum-algorithm CRC32` al comando | [Configurare il checksum degli strumenti AWS](./checksum-aws.md) |
| `XAmzContentSHA256Mismatch` | Lo strumento invia i dati in flusso, con un checksum trasmesso alla fine della richiesta, e il servizio rifiuta questa modalità di invio | Definire `AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED`: lo strumento invia allora l'impronta del contenuto al suo posto | [Configurare il checksum degli strumenti AWS](./checksum-aws.md) |

## Errori di autenticazione e di accesso

| Messaggio | Causa | Azione | Dettaglio |
|---|---|---|---|
| `InvalidAccessKeyId` | Chiave di accesso sconosciuta | Verificare la chiave di accesso dell'account di storage | [Guida di avvio rapido](../quickstart.md) |
| `SignatureDoesNotMatch` | Chiave segreta errata | Verificare la chiave segreta dell'account di storage | [Guida di avvio rapido](../quickstart.md) |
| `SignatureDoesNotMatch` su un elenco, un'eliminazione multipla o la lettura della configurazione di un bucket | Client configurato con firma SigV2 | Utilizzare la firma SigV4, configurazione predefinita degli strumenti AWS | [Usare il SDK Python (Boto3)](./python-boto3.md) |
| `SignatureDoesNotMatch` su un URL pre-firmato di operazione di bucket (ad esempio un elenco) | URL generato da Boto3 con la regione `us-east-1`, che lo firma allora in SigV2 | Imporre SigV4: `Config(signature_version="s3v4")` | [Endpoint e stili di indirizzamento](../concepts.md#endpoint-e-stili-di-indirizzamento) |
| `SignatureDoesNotMatch` su un URL pre-firmato di un oggetto cifrato con la vostra chiave | Le intestazioni SSE-C non sono state inviate | Inviare le tre intestazioni `x-amz-server-side-encryption-customer-*` | [Cifrare i vostri oggetti con la vostra chiave (SSE-C)](./sse-c.md) |
| `AccessDenied` | Indirizzo IP non autorizzato sul bucket, oppure diritti insufficienti dell'account di storage | Autorizzare l'indirizzo IP o adeguare i diritti | [Gestire l'accesso al mio bucket](./bucket-access.md), [FAQ](../faq.md) |
| `InvalidCorsRequest` | Richiesta del browser la cui origine non è autorizzata dalla configurazione CORS del bucket | Aggiungere l'origine alla configurazione CORS | [Configurare il CORS di un bucket S3](./cors.md) |

## Errori di configurazione del client

| Messaggio | Causa | Azione | Dettaglio |
|---|---|---|---|
| `NoSuchKey` su un'operazione di bucket (ad esempio un elenco) | L'endpoint configurato contiene il nome del bucket | Configurare l'URL del *namespace*, senza il bucket | [Endpoint e stili di indirizzamento](../concepts.md#endpoint-e-stili-di-indirizzamento) |
| `Could not connect to the endpoint URL: "https://….amazonaws.com/…"` | Lo strumento non ha ricevuto l'endpoint del servizio e si rivolge ad AWS | Specificare `--endpoint-url`, oppure `endpoint_url` a livello del profilo di `~/.aws/config` | [Guida di avvio rapido](../quickstart.md) |

## Errori legati alla cifratura con chiave del cliente (SSE-C)

| Messaggio | Causa | Azione | Dettaglio |
|---|---|---|---|
| `aws s3 cp`: `An error occurred (400) when calling the HeadObject operation: Bad Request` | Chiave assente o diversa da quella utilizzata in scrittura | Fornire la chiave corretta | [Cifrare i vostri oggetti con la vostra chiave (SSE-C)](./sse-c.md) |
| `Invalid or no customer provided encryption key` | Chiave assente o diversa da quella utilizzata in scrittura | Fornire la chiave corretta | [Cifrare i vostri oggetti con la vostra chiave (SSE-C)](./sse-c.md) |

## Errori di copia

| Messaggio | Causa | Azione | Dettaglio |
|---|---|---|---|
| `copy failed: … 'TagSet'` | `aws s3 cp` tenta di copiare i tag di un oggetto di oltre 8 MB | Aggiungere `--copy-props metadata-directive` | [Cifrare i vostri oggetti con la vostra chiave (SSE-C)](./sse-c.md) |
