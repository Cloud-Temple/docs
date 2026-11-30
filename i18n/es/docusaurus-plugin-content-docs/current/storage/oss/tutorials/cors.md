---
title: Configurar CORS en un bucket S3
---

**CORS** (*Cross-Origin Resource Sharing*) es el mecanismo por el cual un navegador pide al almacenamiento de objetos la autorización para llamar a un bucket desde una página web alojada en otro dominio. Solo afecta a las solicitudes que llevan una cabecera `Origin`: las emitidas por un navegador, o por un proxy que reenvía esa cabecera. Los accesos mediante SDK, CLI, herramienta de copia de seguridad o script, sin cabecera `Origin`, nunca están sujetos a CORS.

Esta página describe la configuración CORS que Cloud Temple aplica a sus buckets, lo que ocurre cuando una solicitud es rechazada, y cómo gestionar esta configuración por su cuenta.

## Por qué CORS es necesario

Cuando envía o descarga un archivo desde la Consola Cloud Temple, su navegador llama **directamente** al bucket, con una URL prefirmada generada por la Consola. El almacenamiento de objetos ve por tanto una solicitud procedente del origen `https://SU_TENANT.shiva.cloud-temple.com`, y el navegador exige que el bucket lo autorice explícitamente: ese es el papel de la configuración CORS.

Lo mismo ocurre con cualquier aplicación web que llame a un bucket desde el navegador de sus usuarios: el origen de esa aplicación debe ser aceptado por la configuración CORS del bucket.

:::caution[Buckets Private y Custom]
En un bucket **Private** o **Custom**, la configuración CORS no basta: la solicitud sale del navegador del usuario, es decir, de la **dirección IP pública de salida** de su puesto (incluidos NAT, proxy o VPN). Esa dirección también debe figurar entre las direcciones autorizadas del bucket. Consulte [Gestionar el acceso a mi bucket](./bucket-access.md).
:::

## Configuración aplicada por Cloud Temple

Al crear un bucket, Cloud Temple le aplica una configuración CORS compuesta por dos reglas, en este orden:

| Regla | Orígenes autorizados | Métodos | Cabeceras autorizadas | Cabeceras expuestas | Duración de caché del preflight |
|---|---|---|---|---|---|
| Consola Cloud Temple | `https://*.shiva.cloud-temple.com` | `GET`, `HEAD`, `PUT` | `*` | `ETag` | 3000 s |
| Todos los orígenes | `*` | `GET`, `HEAD`, `PUT`, `POST`, `DELETE` | `*` | `ETag` | 3000 s |

- La **primera regla** permite enviar y descargar archivos desde la Consola Cloud Temple.
- La **segunda regla** hace que una solicitud con cabecera `Origin` obtenga el mismo resultado que una solicitud sin ella. Sin esta regla, el servicio rechazaría cualquier solicitud cuyo origen no fuera el de la Consola (consulte [Entender los rechazos](#entender-los-rechazos)).

Los buckets creados antes de la introducción de esta configuración han sido actualizados por Cloud Temple, sin acción por su parte:

- un bucket sin configuración CORS recibió las dos reglas anteriores;
- un bucket que ya tenía una configuración CORS definida por usted conservó sus reglas tal cual; la regla *Consola Cloud Temple* se añadió después de ellas, sin la regla *Todos los orígenes*, puesto que usted había elegido sus orígenes;
- un bucket cuya configuración ya contenía la regla *Consola Cloud Temple* no fue modificado.

:::info[Una configuración escrita una sola vez]
Cloud Temple escribe esta configuración al crear el bucket y no la vuelve a escribir después. Si la modifica o la elimina con sus propias herramientas, su configuración prevalece: el servicio no la restablece.
:::

## Entender los rechazos

El comportamiento del almacenamiento de objetos depende de la presencia de una configuración CORS en el bucket:

- **Bucket sin configuración CORS**: la cabecera `Origin` se ignora. Las solicitudes firmadas o prefirmadas no se rechazan por un motivo CORS, sea cual sea su origen, pero no se devuelve ninguna cabecera CORS y toda solicitud de **preflight** (`OPTIONS`) es rechazada. Un navegador no puede, por tanto, ni enviar ni leer un archivo.
- **Bucket con configuración CORS**: cada solicitud que lleva una cabecera `Origin` debe corresponder a una regla, por su origen y su método. Si no, es rechazada, **aunque esté correctamente firmada o prefirmada**. Una solicitud sin cabecera `Origin` nunca se rechaza por un motivo CORS; la firma, las direcciones IP autorizadas y los permisos de la cuenta siguen aplicándose.

Los síntomas más frecuentes:

| Síntoma | Causa | Acción |
|---|---|---|
| `403 InvalidCorsRequest` en la solicitud `OPTIONS` (preflight) | Ninguna configuración CORS, o ninguna regla cubre el origen, el método y las cabeceras solicitados | Añadir una regla que cubra el origen de la aplicación (ver más abajo) |
| `403 InvalidCorsRequest` en una solicitud `GET`, `PUT`… con cabecera `Origin`, mientras que la misma solicitud sin `Origin` responde `200` | Existe una configuración CORS, pero ninguna regla cubre ese origen o ese método | Añadir el origen a una regla, o restablecer la regla *Todos los orígenes* |
| `403` con el código `AccessDenied` | No es un rechazo CORS: dirección IP no autorizada o permisos insuficientes | Consulte [Gestionar el acceso a mi bucket](./bucket-access.md) y las [Preguntas frecuentes](../faq.md) |
| En la Consola Cloud Temple, el envío de un archivo falla con un error de red (*Network Error*) | La configuración CORS del bucket ya no acepta la Consola, o la dirección IP del puesto no está autorizada en un bucket Private o Custom | Restablecer la regla *Consola Cloud Temple*, o autorizar la dirección IP del puesto |

:::tip[Diagnosticar con curl]
Repita la solicitud del navegador con y sin cabecera `Origin`. Si solo se rechaza la solicitud con `Origin`, el problema está efectivamente relacionado con CORS.

```bash
# Preflight tal como lo emite un navegador antes de un envío (PUT)
curl -s -o /dev/null -w '%{http_code}\n' -X OPTIONS \
  'https://SU_NAMESPACE.s3.fr1.cloud-temple.com/SU_BUCKET/archivo.txt' \
  -H 'Origin: https://app.ejemplo.com' \
  -H 'Access-Control-Request-Method: PUT' \
  -H 'Access-Control-Request-Headers: content-type'

# Misma URL prefirmada, con y luego sin Origin
curl -s -o /dev/null -w '%{http_code}\n' -H 'Origin: https://app.ejemplo.com' 'URL_PREFIRMADA'
curl -s -o /dev/null -w '%{http_code}\n' 'URL_PREFIRMADA'
```
:::

## Gestionar la configuración CORS por su cuenta

La configuración CORS de un bucket se lee, se escribe y se elimina con los comandos S3 estándar, desde una cuenta de almacenamiento con el rol **maintainer** en el bucket.

:::danger[Atención]
Escribir una configuración CORS **sustituye la totalidad** de la configuración existente: no añade una regla. Lea siempre la configuración vigente antes de escribirla, e incluya las reglas que desea conservar. Si la regla *Consola Cloud Temple* desaparece, el envío y la descarga de archivos desde la Consola dejan de funcionar en ese bucket.
:::

### Leer la configuración

```bash
aws s3api get-bucket-cors --bucket SU_BUCKET \
  --endpoint-url https://SU_NAMESPACE.s3.fr1.cloud-temple.com
```

Un bucket sin configuración responde con el error `NoSuchCORSConfiguration`.

### Escribir una configuración

Cree un archivo `cors.json`. El ejemplo siguiente reproduce la configuración aplicada por Cloud Temple:

```json
{
  "CORSRules": [
    {
      "AllowedOrigins": ["https://*.shiva.cloud-temple.com"],
      "AllowedMethods": ["GET", "HEAD", "PUT"],
      "AllowedHeaders": ["*"],
      "ExposeHeaders": ["ETag"],
      "MaxAgeSeconds": 3000
    },
    {
      "AllowedOrigins": ["*"],
      "AllowedMethods": ["GET", "HEAD", "PUT", "POST", "DELETE"],
      "AllowedHeaders": ["*"],
      "ExposeHeaders": ["ETag"],
      "MaxAgeSeconds": 3000
    }
  ]
}
```

Después aplíquelo:

```bash
aws s3api put-bucket-cors --bucket SU_BUCKET --cors-configuration file://cors.json \
  --endpoint-url https://SU_NAMESPACE.s3.fr1.cloud-temple.com
```

Para **restringir los orígenes** autorizados únicamente a sus dominios, sustituya `*` en la segunda regla por la lista de sus orígenes, por ejemplo `"AllowedOrigins": ["https://app.ejemplo.com"]`. Tenga en cuenta que cualquier solicitud con otro `Origin` será entonces rechazada, incluidas las descargas de fuentes o imágenes iniciadas por un navegador desde un sitio de terceros.

:::info[Cabecera devuelta]
Para una regla cuyo origen es `*`, el servicio devuelve en `Access-Control-Allow-Origin` el origen del llamante, y no `*`.
:::

### Eliminar la configuración

```bash
aws s3api delete-bucket-cors --bucket SU_BUCKET \
  --endpoint-url https://SU_NAMESPACE.s3.fr1.cloud-temple.com
```

El bucket vuelve al estado *sin configuración CORS* descrito más arriba: las solicitudes con `Origin` vuelven a aceptarse, pero todo preflight es rechazado, y el envío de archivos desde la Consola Cloud Temple deja de funcionar.
