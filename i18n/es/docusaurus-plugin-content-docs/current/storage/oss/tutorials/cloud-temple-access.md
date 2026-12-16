---
title: Autorizar el acceso de la Consola y de VM Instances a un bucket
---

Un bucket **Private** o **Custom** solo acepta las solicitudes procedentes de sus direcciones IP autorizadas. Algunos servicios de Cloud Temple acceden a sus buckets desde sus propias direcciones: por tanto, son rechazados mientras usted no los haya autorizado. Esta autorización es un **consentimiento** que usted da bucket por bucket y servicio por servicio, y que puede retirar en cualquier momento.

Esta página describe lo que abre cada consentimiento, cómo darlo o retirarlo desde la Consola o mediante la API, y cómo reconocerlo en la lista de direcciones autorizadas de un bucket.

## Servicios afectados

| Servicio | Por qué accede al bucket | Lo que abre el consentimiento |
|---|---|---|
| **Consola Cloud Temple** | Desde la Consola, recorrer los archivos y carpetas del bucket, mostrar sus versiones y las cargas incompletas | Las direcciones de salida de la Consola se añaden a las direcciones autorizadas del bucket |
| **VM Instances** | [Importar un disco](../../../public_cloud/vm_instances/tutorials/import_disks.md) desde un archivo del bucket | Las direcciones de salida de VM Instances se añaden a las direcciones autorizadas, y VM Instances puede **leer** los objetos del bucket, en solo lectura, con una cuenta de servicio dedicada |

VM Instances solo lee sus objetos desde sus propias direcciones de salida, sea cual sea el tipo de acceso del bucket. Su cuenta de servicio no aparece entre sus cuentas de almacenamiento, y solo puede leer los objetos de los buckets que la han autorizado.

:::caution[Carga y descarga de archivos desde la Consola]
El consentimiento de la Consola no basta para cargar o descargar archivos: su navegador transfiere entonces los datos directamente con el bucket, desde la **dirección IP pública de salida** de su puesto. En un bucket Private o Custom, esta dirección también debe estar autorizada. Consulte [Gestionar el acceso a mi bucket](./bucket-access.md) y [Configurar CORS en un bucket S3](./cors.md).
:::

## Reglas del consentimiento

- **Por bucket y por servicio**: autorizar la Consola en un bucket no autoriza ni a VM Instances, ni a la Consola en otro bucket.
- **El tipo de acceso no cambia**: dar o retirar un consentimiento nunca modifica el tipo del bucket (Public, Private o Custom).
- **Las direcciones las gestiona Cloud Temple**: cuando Cloud Temple cambia las direcciones de salida de un servicio, actualiza los buckets que lo han autorizado, sin ninguna acción por su parte. Estas direcciones nunca se registran como sus propias entradas.
- **Revocable en cualquier momento**: la retirada elimina las direcciones del servicio y, para VM Instances, su derecho de lectura. Sus propias direcciones no cambian.
- **Trazado**: cada modificación que concede o retira un consentimiento queda registrada en la actividad de la modificación.

Según el tipo de acceso del bucket:

| Tipo de acceso | Consola Cloud Temple | VM Instances |
|---|---|---|
| **Private** | Consentimiento posible | Consentimiento posible |
| **Custom** | Consentimiento posible | Consentimiento posible |
| **Public** | No aplica: el bucket no está filtrado por dirección | Consentimiento posible (ver más abajo) |

:::info[Por qué un consentimiento de VM Instances en un bucket Public]
El tipo Public elimina el filtrado por dirección IP, pero por sí solo no concede ningún derecho de lectura sobre los objetos. En un bucket Public, la Consola no necesita ninguna autorización: solo la bloqueaba el filtrado por dirección. VM Instances, en cambio, lee sus objetos con su propia cuenta de servicio, que no tiene ningún derecho mientras usted no la haya autorizado: sea cual sea el tipo de acceso, es el consentimiento lo que le da este derecho de lectura.
:::

Cambiar el tipo de acceso de un bucket tiene los siguientes efectos sobre los consentimientos:

- **Private ↔ Custom**: los consentimientos se conservan.
- **A Public**: el consentimiento de la Consola se retira; el consentimiento de VM Instances se conserva, y sus direcciones vuelven si el bucket pasa de nuevo a Private o Custom.
- **A Private**: sus propias entradas (direcciones y descripciones) se sustituyen por las direcciones IP públicas de su tenant; los consentimientos se conservan.

## Desde la Consola Cloud Temple

Cuando una función de la Consola necesita un acceso que el bucket rechaza, la Consola muestra un mensaje que propone autorizar el servicio correspondiente: la Consola Cloud Temple para recorrer los archivos, VM Instances para importar un disco. Tras la aceptación, el acceso es efectivo en unos instantes.

Para ver o retirar un consentimiento, abra la pestaña **Bucket settings** del bucket, sección **Cloud Temple access**. En la lista de direcciones autorizadas de un bucket Custom, las direcciones gestionadas por Cloud Temple se agrupan aparte: eliminar las de un servicio retira el consentimiento dado a ese servicio.

Solo un usuario con el permiso `object-storage_write` puede conceder o retirar un consentimiento.

## Mediante la API

Los ejemplos utilizan un token de acceso obtenido como se describe en la [documentación de la API de la Consola](../../../console/api.md).

### Campos del consentimiento

Dos campos booleanos llevan el consentimiento, en la creación de un bucket (`POST /v1/buckets`) y en la actualización de sus accesos (`PUT /v1/buckets/{bucket}/whitelist`):

| Campo | Servicio | Tipos de acceso aceptados |
|---|---|---|
| `consoleAccess` | Consola Cloud Temple | `private`, `custom` |
| `vmiAccess` | VM Instances | `private`, `custom`, `public` |

`true` concede el consentimiento, `false` lo retira. El campo `accessType` es obligatorio en la actualización: reenvíe el tipo actual del bucket para no cambiarlo.

### Crear un bucket con un consentimiento

```bash
curl -s -X POST 'https://shiva.cloud-temple.com/api/storage/object/v1/buckets' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"name": "my-bucket", "accessType": "private", "consoleAccess": true, "vmiAccess": true}'
```

En un bucket `custom` creado con un consentimiento pero sin `ipWhiteList`, sus propias entradas son los prefijos IP públicos de su tenant.

### Conceder o retirar un consentimiento

Conceder el acceso de la Consola a un bucket Custom, sin modificar sus propias direcciones:

```bash
curl -s -X PUT 'https://shiva.cloud-temple.com/api/storage/object/v1/buckets/my-bucket/whitelist' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"accessType": "custom", "consoleAccess": true}'
```

Retirar el acceso de VM Instances a un bucket Private:

```bash
curl -s -X PUT 'https://shiva.cloud-temple.com/api/storage/object/v1/buckets/my-bucket/whitelist' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"accessType": "private", "vmiAccess": false}'
```

Para estas dos solicitudes, la respuesta `201` devuelve en la cabecera `Location` el identificador de la actividad que sigue la modificación.

### Qué decide un consentimiento

En `PUT /v1/buckets/{bucket}/whitelist`, el consentimiento de cada servicio se decide en este orden:

1. **El campo enviado** (`consoleAccess`, `vmiAccess`): `true` concede, `false` retira.
2. **Si no, la lista enviada** (`ipWhiteList`, bucket Custom): el consentimiento se concede si la lista contiene una dirección del servicio, y se retira en caso contrario.
3. **Si no, el consentimiento ya registrado** se conserva.

:::caution[Sustituir la lista de un bucket Custom]
`ipWhiteList` sustituye la lista completa. Si la envía sin `consoleAccess` ni `vmiAccess`, y sin las direcciones de un servicio autorizado, el consentimiento de ese servicio se **retira**. Para modificar sus direcciones sin tocar los consentimientos, envíe los campos `consoleAccess` y `vmiAccess` con su valor actual, o reenvíe la lista completa leída con `GET /v1/buckets/{bucket}/whitelist?includeDescriptions=true`.
:::

Si un bucket Custom ya contenía las direcciones de un servicio de Cloud Temple antes de que existiera el consentimiento, este acceso se considera autorizado y se conserva.

### Leer el estado de los consentimientos

`GET /v1/buckets/{bucket}` devuelve los campos `consoleAccess` y `vmiAccess` del bucket.

`GET /v1/buckets/{bucket}/whitelist?includeDescriptions=true` devuelve cada dirección autorizada con su procedencia en el campo `source`:

| `source` | Procedencia |
|---|---|
| `client` | En un bucket Custom, una dirección que usted ha añadido; en un bucket Private, una dirección IP pública de su tenant |
| `client-vpc` | Una dirección IP pública de una de sus VPC (pasarela de internet o IP flotante) |
| `cloudtemple-console` | Una dirección de salida de la Consola Cloud Temple, presente con su consentimiento |
| `cloudtemple-vmi` | Una dirección de salida de VM Instances, presente con su consentimiento |

Sin el parámetro `includeDescriptions=true`, la respuesta de este mismo endpoint es una simple tabla de direcciones, sin procedencia: las direcciones de Cloud Temple también figuran en ella.

## Con Terraform

El provider Terraform de Cloud Temple no gestiona el consentimiento. Las reglas anteriores se aplican a las solicitudes que envía: cuando actualiza la lista `whitelist` de un bucket Custom, un consentimiento se retira si la lista no contiene las direcciones del servicio. Para conservarlo, añada a `whitelist` los valores `cidr` que la API devuelve con la fuente `cloudtemple-console` o `cloudtemple-vmi`.
