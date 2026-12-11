---
title: Usare il SDK Python (Boto3)
---

Boto3 è il kit di sviluppo software (SDK) AWS per Python. Vi permette di creare, configurare e gestire i servizi compatibili con S3, come il storage oggetti Cloud Temple, direttamente dalle vostre applicazioni Python.

## Installazione

L'installatione della libreria avviene semplicemente tramite pip, il gestore di pacchetti Python:

```bash
pip install boto3
```

## Configurazione del client Boto3

Per interagire con il servizio, è necessario inizializzare un client Boto3 fornendo le proprie credenziali e l'endpoint specifico per Cloud Temple.

```python
import boto3

# Le tue credenziali
access_key = 'LA_TUA_ACCESS_KEY'
secret_key = 'LA_TUA_SECRET_KEY'
endpoint_url = 'https://IL_TUO_NAMESPACE.s3.fr1.cloud-temple.com'
region = 'fr1'

# Nome del bucket per gli esempi
bucket_name = 'il-mio-bucket-test'
```

:::info[Regione]
La regione Cloud Temple (`fr1`) è quella che figura nell'URL dell'endpoint. Il parametro `region_name` degli strumenti AWS, invece, non ha alcun effetto sul servizio: qualsiasi valore è accettato, compreso `us-east-1`, valore predefinito di numerosi strumenti.
:::

### Creare il client

```python
s3 = boto3.client(
    "s3",
    aws_access_key_id=access_key,
    aws_secret_access_key=secret_key,
    endpoint_url=endpoint_url,
    region_name=region,
)
```

La configurazione predefinita di Boto3, che firma le richieste in **SigV4**, è adatta a tutte le operazioni descritte in questa pagina. Gli esempi seguenti presuppongono che questo client `s3` e le variabili qui sopra siano definiti.

:::caution[Firma SigV2]
La firma SigV2 (`signature_version='s3'`) è obsoleta e sconsigliata. Con essa, numerose richieste indirizzate al bucket falliscono con l'errore `SignatureDoesNotMatch` (elenco, eliminazione multipla, lettura della configurazione del bucket), in *path-style* come, per alcune, in *virtual-hosted*. Utilizzate la firma SigV4, configurazione predefinita di Boto3.
:::

## 1. Elencare i file di un bucket S3

Per elencare tutti gli oggetti di un bucket, è possibile utilizzare un `paginator`. Questa è il metodo più robusto per scorrere un gran numero di oggetti senza rischiare di superare i limiti di risposta dell'API.

```python
paginator = s3.get_paginator("list_objects_v2")

for page in paginator.paginate(Bucket=bucket_name):
    for obj in page.get("Contents", []):
        print(f"{obj['Key']} - {obj['Size']} byte")
```

## 2. Caricare un oggetto (Upload)

Il metodo `put_object` permette di caricare dati in un bucket. È particolarmente utile quando i dati vengono generati o manipolati in memoria.

```python
import json

json_file = {
    "id": 12345,
    "nome": "Dupont",
    "cognome": "Claire",
    "email": "claire.dupont@example.com",
    "attivo": True,
    "data_creazione": "2024-10-15T08:30:00Z",
}

key = "users/dupont_claire.json"

# Converti in stringa JSON e poi in byte
body_bytes = json.dumps(json_file, indent=2).encode("utf-8")

result = s3.put_object(
    Bucket=bucket_name,
    Key=key,
    Body=body_bytes,
    ContentType="application/json",
)
print(f"Upload riuscito : {result['ResponseMetadata']['HTTPStatusCode']}")
```

Per un file presente su disco, il metodo `upload_file` suddivide automaticamente i file di grandi dimensioni in più parti (*multipart upload*):

```python
s3.upload_file("archive.tar.gz", bucket_name, "backup/archive.tar.gz")
```

### Definire i permessi (ACL) durante l'upload

È possibile specificare i permessi di accesso (ACL) direttamente durante la chiamata a `put_object`:

```python
result = s3.put_object(
    Bucket=bucket_name,
    Key=key,
    Body=body_bytes,
    ContentType="application/json",
    ACL="public-read",  # Rende l'oggetto leggibile pubblicamente
)
```

## 3. Leggere un oggetto (Download)

Per recuperare il contenuto di un oggetto, utilizzate il metodo `get_object`. Esso restituisce un oggetto di tipo `StreamingBody` che potete leggere per ottenere i dati grezzi.

```python
response = s3.get_object(Bucket=bucket_name, Key="users/dupont_claire.json")
content = response["Body"].read().decode("utf-8")
print(content)
```

## 4. Eliminare un oggetto

Il metodo `delete_object` consente di eliminare definitivamente un oggetto da un bucket.

```python
key = "users/dupont_claire.json"
result = s3.delete_object(Bucket=bucket_name, Key=key)
print(f"Eliminazione: {result['ResponseMetadata']['HTTPStatusCode']}")
```

## 5. Rendere un oggetto pubblico (Read All)

Se un oggetto esiste già, potete modificare i suoi permessi per renderlo accessibile in lettura da chiunque utilizzando il metodo `put_object_acl`.

:::danger[Attenzione]
Rendere un oggetto pubblico significa che chiunque disponga dell'URL potrà accedervi. Utilizzate questa opzione con cautela e in conformità con la vostra politica di sicurezza.
:::

```python
key = "users/dupont_claire.json"
s3.put_object_acl(Bucket=bucket_name, Key=key, ACL="public-read")

public_url = f"{endpoint_url.rstrip('/')}/{bucket_name}/{key}"
print("URL pubblica :", public_url)
```

## Risoluzione dei problemi

I messaggi di errore più frequenti sono elencati in [Risolvere gli errori comuni](./common-errors.md).

### Errore `InvalidRequest` sull'algoritmo di checksum

Se un invio o un'eliminazione multipla fallisce con `The algorithm type you specified in x-amz-checksum- header is invalid` o `Checksum algorithm provided is unsupported`, la versione di Boto3 utilizzata calcola per impostazione predefinita un checksum che il servizio non supporta. Vedere [Configurare il checksum degli strumenti AWS](./checksum-aws.md).

### Errore `SignatureDoesNotMatch`

Se ricevete questo errore, verificate:

1. Che la vostra chiave segreta (`aws_secret_access_key`) sia corretta; una chiave di accesso sconosciuta produce l'errore `InvalidAccessKeyId`
2. Che il client non sia configurato con firma SigV2 (`signature_version='s3'`)

### Errore `NoSuchKey` su un'operazione di bucket

Verificate che `endpoint_url` sia l'URL del vostro *namespace* (`https://IL_TUO_NAMESPACE.s3.fr1.cloud-temple.com`), senza il nome del bucket. Vedere [Endpoint e stili di indirizzamento](../concepts.md#endpoint-e-stili-di-indirizzamento).
