---
title: Usar el SDK de Python (Boto3)
---

Boto3 es el kit de desarrollo de software (SDK) de AWS para Python. Le permite crear, configurar y gestionar servicios compatibles con S3, como el almacenamiento objeto Cloud Temple, directamente desde sus aplicaciones de Python.

## Instalación

La instalación de la biblioteca se realiza de forma sencilla mediante pip, el gestor de paquetes de Python:

```bash
pip install boto3
```

## Configuración del cliente Boto3

Para interactuar con el servicio, debe inicializar un cliente Boto3 proporcionándole sus credenciales y el punto de terminación (endpoint) específico de Cloud Temple.

```python
import boto3

# Sus credenciales
access_key = 'SU_CLAVE_DE_ACCESO'
secret_key = 'SU_CLAVE_SECRETA'
endpoint_url = 'https://SU_NAMESPACE.s3.fr1.cloud-temple.com'
region = 'fr1'

# Nombre del bucket para los ejemplos
bucket_name = 'mi-bucket-test'
```

:::info[Región]
La región Cloud Temple (`fr1`) es la que figura en la URL del endpoint. El parámetro `region_name` de las herramientas de AWS, en cambio, no tiene efecto sobre el servicio: se acepta cualquier valor, incluido `us-east-1`, valor predeterminado de numerosas herramientas.
:::

### Crear el cliente

```python
s3 = boto3.client(
    "s3",
    aws_access_key_id=access_key,
    aws_secret_access_key=secret_key,
    endpoint_url=endpoint_url,
    region_name=region,
)
```

La configuración predeterminada de Boto3, que firma las solicitudes con **SigV4**, es adecuada para todas las operaciones descritas en esta página. Los ejemplos siguientes suponen que este cliente `s3` y las variables anteriores están definidos.

:::caution[Firma SigV2]
La firma SigV2 (`signature_version='s3'`) está obsoleta y se desaconseja. Con ella, numerosas solicitudes dirigidas al bucket fallan con el error `SignatureDoesNotMatch` (listado, eliminación múltiple, lectura de la configuración del bucket), tanto en *path-style* como, para algunas, en *virtual-hosted*. Utilice la firma SigV4, configuración predeterminada de Boto3.
:::

## 1. Listar los archivos de un bucket S3

Para listar todos los objetos de un bucket, puede utilizar un `paginator`. Este es el método más robusto para recorrer un gran número de objetos sin correr el riesgo de exceder los límites de respuesta de la API.

```python
paginator = s3.get_paginator("list_objects_v2")

for page in paginator.paginate(Bucket=bucket_name):
    for obj in page.get("Contents", []):
        print(f"{obj['Key']} - {obj['Size']} bytes")
```

## 2. Subir un objeto (Upload)

El método `put_object` permite subir datos a un bucket. Es especialmente útil cuando los datos se generan o manipulan en memoria.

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

# Convertir a cadena JSON y luego a bytes
body_bytes = json.dumps(json_file, indent=2).encode("utf-8")

result = s3.put_object(
    Bucket=bucket_name,
    Key=key,
    Body=body_bytes,
    ContentType="application/json",
)
print(f"Subida exitosa: {result['ResponseMetadata']['HTTPStatusCode']}")
```

Para un archivo presente en disco, el método `upload_file` divide automáticamente los archivos voluminosos en varias partes (*multipart upload*):

```python
s3.upload_file("archivo.tar.gz", bucket_name, "copias-de-seguridad/archivo.tar.gz")
```

### Definir los permisos (ACL) durante la carga

Puede especificar los permisos de acceso (ACL) directamente durante la llamada a `put_object`:

```python
result = s3.put_object(
    Bucket=bucket_name,
    Key=key,
    Body=body_bytes,
    ContentType="application/json",
    ACL="public-read",  # Hacer que el objeto sea legible públicamente
)
```

## 3. Leer un objeto (Descargar)

Para recuperar el contenido de un objeto, utilice el método `get_object`. Este devuelve un objeto del tipo `StreamingBody` que puede leerse para obtener los datos sin procesar.

```python
response = s3.get_object(Bucket=bucket_name, Key="users/dupont_claire.json")
content = response["Body"].read().decode("utf-8")
print(content)
```

## 4. Eliminar un objeto

El método `delete_object` permite eliminar permanentemente un objeto de un bucket.

```python
key = "users/dupont_claire.json"
result = s3.delete_object(Bucket=bucket_name, Key=key)
print(f"Eliminación: {result['ResponseMetadata']['HTTPStatusCode']}")
```

## 5. Hacer un objeto público (Leer todo)

Si un objeto ya existe, puede modificar sus permisos para que sea legible públicamente mediante el método `put_object_acl`.

:::danger[Atención]
Hacer público un objeto significa que cualquier persona con la URL puede acceder a él. Use esta opción con precaución y de acuerdo con su política de seguridad.
:::

```python
key = "users/dupont_claire.json"
s3.put_object_acl(Bucket=bucket_name, Key=key, ACL="public-read")

public_url = f"{endpoint_url.rstrip('/')}/{bucket_name}/{key}"
print("URL pública :", public_url)
```

## Solución de problemas

Los mensajes de error más frecuentes se recogen en [Resolver los errores habituales](./common-errors.md).

### Error `InvalidRequest` sobre el algoritmo de checksum

Si un envío o una eliminación múltiple falla con `The algorithm type you specified in x-amz-checksum- header is invalid` o `Checksum algorithm provided is unsupported`, la versión de Boto3 utilizada calcula por defecto un checksum que el servicio no admite. Consulte [Configurar el checksum de las herramientas de AWS](./checksum-aws.md).

### Error `SignatureDoesNotMatch`

Si recibe este error, compruebe lo siguiente:

1. Que su clave secreta (`aws_secret_access_key`) sea correcta; una clave de acceso desconocida produce el error `InvalidAccessKeyId`  
2. Que el cliente no esté configurado con firma SigV2 (`signature_version='s3'`)

### Error `NoSuchKey` en una operación de bucket

Compruebe que `endpoint_url` es la URL de su *namespace* (`https://SU_NAMESPACE.s3.fr1.cloud-temple.com`), sin el nombre del bucket. Consulte [Puntos de terminación y estilos de direccionamiento](../concepts.md#puntos-de-terminación-y-estilos-de-direccionamiento).
