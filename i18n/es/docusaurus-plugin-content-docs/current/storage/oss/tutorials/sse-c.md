---
title: Cifrar sus objetos con su propia clave (SSE-C)
---

El **SSE-C** (*Server-Side Encryption with Customer-provided keys*) permite cifrar un objeto con una clave que usted proporciona en cada solicitud. El almacenamiento de objetos cifra el objeto en la escritura y lo descifra en la lectura, pero nunca le devuelve la clave: sin ella, el objeto ya no puede leerse.

Esta página describe cómo generar una clave y, después, escribir, leer, copiar, compartir y eliminar objetos cifrados con SSE-C mediante AWS CLI.

## Principio

- **No es necesaria ninguna activación**: el SSE-C se elige objeto por objeto, añadiendo la clave a las solicitudes.
- La clave es un valor de **256 bits** (algoritmo `AES256`), transmitido en las cabeceras de cada solicitud, siempre en HTTPS.
- La clave se exige para **leer** el objeto, leer sus metadatos (`HEAD`) y **copiarlo**. No se exige para **eliminarlo** ni para listarlo.
- El SSE-C se suma a las demás protecciones del bucket: direcciones IP autorizadas, permisos de la cuenta de almacenamiento y cifrado en reposo del *namespace*.

:::danger[Clave perdida, datos perdidos]
La gestión de la clave corre enteramente por su cuenta. Una clave perdida no puede ser recuperada ni regenerada por el soporte: los objetos cifrados con ella quedan definitivamente ilegibles. Siguen pudiendo eliminarse, lo que libera el espacio ocupado.
:::

## Requisitos previos

- AWS CLI v2 configurado con las claves de una cuenta de almacenamiento que disponga de los permisos necesarios sobre el bucket.

Los ejemplos siguientes utilizan el endpoint `https://SU_NAMESPACE.s3.fr1.cloud-temple.com`:

```bash
ENDPOINT=https://SU_NAMESPACE.s3.fr1.cloud-temple.com
```

## Generar y conservar una clave

```bash
# Clave aleatoria de 256 bits, legible solo por usted
openssl rand -out mi-clave.bin 32
chmod 600 mi-clave.bin
```

Se recomienda conservar la clave en una caja fuerte de secretos o un gestor de claves, y anotar qué objetos protege. El almacenamiento de objetos no ofrece ningún medio para recuperar la clave utilizada para un objeto.

## Enviar un objeto

```bash
aws s3 cp archivo.dat s3://SU_BUCKET/archivo.dat \
  --sse-c AES256 --sse-c-key fileb://mi-clave.bin \
  --checksum-algorithm CRC32 \
  --endpoint-url $ENDPOINT
```

El mismo comando funciona para los archivos voluminosos, enviados automáticamente en varias partes (*multipart upload*).

Para comprobar que el objeto está cifrado con su clave:

```bash
aws s3api head-object --bucket SU_BUCKET --key archivo.dat \
  --sse-customer-algorithm AES256 --sse-customer-key fileb://mi-clave.bin \
  --endpoint-url $ENDPOINT
```

La respuesta contiene `"SSECustomerAlgorithm": "AES256"`.

Con AWS CLI 2.23.0 o posterior, la opción `--checksum-algorithm CRC32` es necesaria: sin ella, el servicio rechaza el envío. Los demás ajustes posibles se describen en [Configurar el checksum de las herramientas de AWS](./checksum-aws.md).

## Leer un objeto

```bash
aws s3 cp s3://SU_BUCKET/archivo.dat ./archivo.dat \
  --sse-c AES256 --sse-c-key fileb://mi-clave.bin \
  --endpoint-url $ENDPOINT
```

La lectura de una parte del objeto (*range*) funciona de la misma forma, por ejemplo para el primer megabyte:

```bash
aws s3api get-object --bucket SU_BUCKET --key archivo.dat \
  --range bytes=0-1048575 \
  --sse-customer-algorithm AES256 --sse-customer-key fileb://mi-clave.bin \
  --endpoint-url $ENDPOINT extracto.dat
```

Sin la clave, o con otra clave, la lectura se rechaza y no se escribe ningún archivo.

## Copiar un objeto o cambiar de clave

Una copia exige la clave del objeto de origen (`--sse-c-copy-source-key`) y, si la copia debe seguir cifrada con SSE-C, la clave de destino (`--sse-c-key`). Las dos claves pueden ser diferentes, lo que permite **cambiar la clave** de un objeto copiándolo sobre sí mismo:

```bash
aws s3 cp s3://SU_BUCKET/archivo.dat s3://SU_BUCKET/archivo.dat \
  --sse-c-copy-source AES256 --sse-c-copy-source-key fileb://clave-antigua.bin \
  --sse-c AES256 --sse-c-key fileb://clave-nueva.bin \
  --copy-props metadata-directive \
  --endpoint-url $ENDPOINT
```

:::caution[Puntos de atención]
- Para una copia de más de 8 MB, la opción `--copy-props metadata-directive` es necesaria: sin ella, el comando falla con el error `'TagSet'`. Conserva los metadatos del objeto, pero no sus etiquetas (*tags*).
- En un bucket versionado, la copia crea una nueva versión: las versiones anteriores siguen cifradas con la clave antigua, hasta que se eliminen.
- Una copia sin `--sse-c` ya no está cifrada con SSE-C: solo queda protegida por el cifrado en reposo del *namespace*.
:::

## Compartir un objeto mediante URL prefirmada

Una URL prefirmada de un objeto SSE-C no contiene la clave: la persona que la utiliza debe enviar la clave en tres cabeceras, que forman parte de la firma. Por tanto, una URL así no puede utilizarse tal cual en un navegador, y compartirla equivale a compartir la clave.

Genere la URL con el SDK de Python (Boto3), que añade las cabeceras SSE-C a la firma. Se impone la firma SigV4: con la región `us-east-1`, Boto3 firmaría si no la URL con SigV2, que se desaconseja.

```python
import boto3
from botocore.config import Config

s3 = boto3.client(
    "s3",
    endpoint_url="https://SU_NAMESPACE.s3.fr1.cloud-temple.com",
    config=Config(signature_version="s3v4"),
)
with open("mi-clave.bin", "rb") as f:
    clave = f.read()

url = s3.generate_presigned_url(
    "get_object",
    Params={
        "Bucket": "SU_BUCKET",
        "Key": "archivo.dat",
        "SSECustomerAlgorithm": "AES256",
        "SSECustomerKey": clave,
    },
    ExpiresIn=3600,
)
print(url)
```

Descargue el objeto con esta URL, enviando la clave codificada en base64 y su huella MD5:

```bash
curl -o archivo.dat \
  -H 'x-amz-server-side-encryption-customer-algorithm: AES256' \
  -H "x-amz-server-side-encryption-customer-key: $(openssl base64 -A -in mi-clave.bin)" \
  -H "x-amz-server-side-encryption-customer-key-MD5: $(openssl dgst -md5 -binary mi-clave.bin | base64)" \
  'URL_PREFIRMADA'
```

Sin estas cabeceras, la solicitud se rechaza (`403 SignatureDoesNotMatch`).

## Eliminar un objeto

La eliminación no requiere la clave, incluso para un objeto cuya clave se ha perdido:

```bash
aws s3api delete-object --bucket SU_BUCKET --key archivo.dat \
  --endpoint-url $ENDPOINT
```

En un bucket versionado, este comando añade un marcador de eliminación y conserva las versiones existentes. Para eliminar definitivamente una versión, indique su identificador:

```bash
aws s3api list-object-versions --bucket SU_BUCKET --prefix archivo.dat \
  --endpoint-url $ENDPOINT

aws s3api delete-object --bucket SU_BUCKET --key archivo.dat \
  --version-id VERSION_ID --endpoint-url $ENDPOINT
```

## Errores habituales

| Síntoma | Causa | Acción |
|---|---|---|
| `aws s3 cp`: `An error occurred (400) when calling the HeadObject operation: Bad Request` | Clave ausente o diferente de la utilizada en la escritura | Proporcionar la clave correcta con `--sse-c AES256 --sse-c-key` |
| `aws s3api get-object`: `Invalid or no customer provided encryption key` | Clave ausente o diferente de la utilizada en la escritura | Proporcionar la clave correcta con `--sse-customer-algorithm AES256 --sse-customer-key` |
| Envío: `InvalidRequest` con `The algorithm type you specified in x-amz-checksum- header is invalid` o `Checksum algorithm provided is unsupported` | Algoritmo de checksum predeterminado (`CRC64NVME`) de las versiones recientes de AWS CLI, no admitido | Añadir `--checksum-algorithm CRC32` (consulte [Configurar el checksum de las herramientas de AWS](./checksum-aws.md)) |
| Copia de más de 8 MB: `copy failed: ... 'TagSet'` | `aws s3 cp` intenta copiar las etiquetas del objeto | Añadir `--copy-props metadata-directive` |
| URL prefirmada: `403 SignatureDoesNotMatch` | Las cabeceras SSE-C no se han enviado, o no corresponden a la clave utilizada para firmar | Enviar las tres cabeceras `x-amz-server-side-encryption-customer-*` |
