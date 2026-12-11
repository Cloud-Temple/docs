---
title: Resolver los errores habituales
---

Esta página recoge los mensajes de error más frecuentes con el Almacenamiento de Objetos, su causa y la acción que debe realizarse. El detalle de cada tema se encuentra en la página indicada en la última columna.

## Errores de checksum

| Mensaje | Causa | Acción | Detalle |
|---|---|---|---|
| `InvalidRequest`: `The algorithm type you specified in x-amz-checksum- header is invalid` | A partir de la versión 2.23.0, AWS CLI calcula por defecto un checksum `CRC64NVME`, que el servicio no admite | Añadir `--checksum-algorithm CRC32` al comando | [Configurar el checksum de las herramientas de AWS](./checksum-aws.md) |
| `InvalidRequest`: `Checksum algorithm provided is unsupported. Please try again with any of the valid types: [CRC32, CRC32C, SHA1, SHA256]` | Misma causa, en un envío en varias partes (*multipart upload*) | Añadir `--checksum-algorithm CRC32` al comando | [Configurar el checksum de las herramientas de AWS](./checksum-aws.md) |
| `XAmzContentSHA256Mismatch` | La herramienta envía los datos en flujo, con un checksum transmitido al final de la solicitud, y el servicio rechaza este modo de envío | Definir `AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED`: la herramienta envía entonces la huella del contenido en su lugar | [Configurar el checksum de las herramientas de AWS](./checksum-aws.md) |

## Errores de autenticación y de acceso

| Mensaje | Causa | Acción | Detalle |
|---|---|---|---|
| `InvalidAccessKeyId` | Clave de acceso desconocida | Comprobar la clave de acceso de la cuenta de almacenamiento | [Guía de inicio](../quickstart.md) |
| `SignatureDoesNotMatch` | Clave secreta incorrecta | Comprobar la clave secreta de la cuenta de almacenamiento | [Guía de inicio](../quickstart.md) |
| `SignatureDoesNotMatch` en un listado, una eliminación múltiple o la lectura de la configuración de un bucket | Cliente configurado con firma SigV2 | Utilizar la firma SigV4, configuración predeterminada de las herramientas de AWS | [Usar el SDK de Python (Boto3)](./python-boto3.md) |
| `SignatureDoesNotMatch` en una URL prefirmada de operación de bucket (listado, por ejemplo) | URL generada por Boto3 con la región `us-east-1`, que la firma entonces con SigV2 | Imponer SigV4: `Config(signature_version="s3v4")` | [Puntos de terminación y estilos de direccionamiento](../concepts.md#puntos-de-terminación-y-estilos-de-direccionamiento) |
| `SignatureDoesNotMatch` en una URL prefirmada de un objeto cifrado con su propia clave | Las cabeceras SSE-C no se han enviado | Enviar las tres cabeceras `x-amz-server-side-encryption-customer-*` | [Cifrar sus objetos con su propia clave (SSE-C)](./sse-c.md) |
| `AccessDenied` | Dirección IP no autorizada en el bucket, o permisos insuficientes de la cuenta de almacenamiento | Autorizar la dirección IP o ajustar los permisos | [Gestionar el acceso a mi bucket](./bucket-access.md), [Preguntas Frecuentes](../faq.md) |
| `InvalidCorsRequest` | Solicitud de navegador cuyo origen no está autorizado por la configuración CORS del bucket | Añadir el origen a la configuración CORS | [Configurar CORS en un bucket S3](./cors.md) |

## Errores de configuración del cliente

| Mensaje | Causa | Acción | Detalle |
|---|---|---|---|
| `NoSuchKey` en una operación de bucket (listado, por ejemplo) | El endpoint configurado contiene el nombre del bucket | Configurar la URL del *namespace*, sin el bucket | [Puntos de terminación y estilos de direccionamiento](../concepts.md#puntos-de-terminación-y-estilos-de-direccionamiento) |
| `Could not connect to the endpoint URL: "https://….amazonaws.com/…"` | La herramienta no ha recibido el endpoint del servicio y se dirige a AWS | Indicar `--endpoint-url`, o `endpoint_url` a nivel del perfil de `~/.aws/config` | [Guía de inicio](../quickstart.md) |

## Errores relacionados con el cifrado con clave del cliente (SSE-C)

| Mensaje | Causa | Acción | Detalle |
|---|---|---|---|
| `aws s3 cp`: `An error occurred (400) when calling the HeadObject operation: Bad Request` | Clave ausente o diferente de la utilizada en la escritura | Proporcionar la clave correcta | [Cifrar sus objetos con su propia clave (SSE-C)](./sse-c.md) |
| `Invalid or no customer provided encryption key` | Clave ausente o diferente de la utilizada en la escritura | Proporcionar la clave correcta | [Cifrar sus objetos con su propia clave (SSE-C)](./sse-c.md) |

## Errores de copia

| Mensaje | Causa | Acción | Detalle |
|---|---|---|---|
| `copy failed: … 'TagSet'` | `aws s3 cp` intenta copiar las etiquetas de un objeto de más de 8 MB | Añadir `--copy-props metadata-directive` | [Cifrar sus objetos con su propia clave (SSE-C)](./sse-c.md) |
