---
title: Configurar el checksum de las herramientas de AWS
---

Desde la versión **2.23.0**, AWS CLI calcula por defecto, en cada envío, un checksum `CRC64NVME`. El Almacenamiento de Objetos admite los algoritmos `CRC32`, `CRC32C`, `SHA1` y `SHA256`, pero no `CRC64NVME`: la solicitud se rechaza entonces.

Las herramientas siguientes calculan por defecto un checksum aceptado por el servicio y no requieren ningún ajuste:

| Herramienta | Versiones comprobadas |
|---|---|
| SDK de Python Boto3 | 1.37, 1.44 |
| Rclone | 1.60, 1.76 |
| Terraform, proveedor AWS (`hashicorp/aws`) | 6.75 |

Otras herramientas basadas en un SDK de AWS pueden, según su versión, comportarse como AWS CLI.

Esta página describe los dos ajustes que evitan este error, sus diferencias y su sintaxis según la herramienta.

## Síntomas

El envío de un objeto, la sincronización de una carpeta, una eliminación múltiple o la escritura de una regla de ciclo de vida falla con uno de estos errores:

```
An error occurred (InvalidRequest) when calling the PutObject operation: The algorithm type you specified in x-amz-checksum- header is invalid.
An error occurred (InvalidRequest) when calling the CreateMultipartUpload operation: Checksum algorithm provided is unsupported. Please try again with any of the valid types: [CRC32, CRC32C, SHA1, SHA256]
```

Las lecturas, copias y eliminaciones de objetos individuales no se ven afectadas.

## Los dos ajustes

| Ajuste | Alcance | Efecto |
|---|---|---|
| **Elegir el algoritmo**: `--checksum-algorithm CRC32` (o `CRC32C`, `SHA1`, `SHA256`) | El comando o la llamada en que figura | Se calcula un checksum admitido y el servicio lo verifica: la integridad del envío sigue controlada. El ajuste debe añadirse a cada comando de envío. |
| **Calcular solo si es necesario**: `AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED` | Todos los comandos del shell o del perfil | No se calcula ningún checksum cuando la operación no lo exige. Los comandos no cambian, lo que conviene a las herramientas cuyas opciones usted no controla, pero el envío deja de beneficiarse de este control de integridad. |

Se recomienda elegir el algoritmo cuando pueda modificar los comandos o el código. Los dos ajustes pueden combinarse.

:::caution[Operaciones que exigen un checksum]
`WHEN_REQUIRED` no se aplica a las operaciones para las que un checksum es obligatorio, como la eliminación múltiple (`aws s3api delete-objects`) o la escritura de una regla de ciclo de vida (`aws s3api put-bucket-lifecycle-configuration`): la herramienta calcula entonces su algoritmo predeterminado, y la solicitud se rechaza. Para estas operaciones, elija el algoritmo explícitamente.
:::

## Sintaxis por herramienta

### AWS CLI

Elegir el algoritmo, comando por comando:

```bash
aws s3 cp archivo.dat s3://SU_BUCKET/ --checksum-algorithm CRC32 \
  --endpoint-url https://SU_NAMESPACE.s3.fr1.cloud-temple.com

aws s3 sync ./carpeta s3://SU_BUCKET/carpeta/ --checksum-algorithm CRC32 \
  --endpoint-url https://SU_NAMESPACE.s3.fr1.cloud-temple.com

aws s3api delete-objects --bucket SU_BUCKET --delete file://objetos.json \
  --checksum-algorithm CRC32 \
  --endpoint-url https://SU_NAMESPACE.s3.fr1.cloud-temple.com
```

Calcular solo si es necesario, para el shell actual:

```bash
export AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED
```

o de forma permanente, en el perfil de `~/.aws/config`:

```ini
[default]
request_checksum_calculation = when_required
```

### SDK de Python (Boto3)

Con su configuración predeterminada, Boto3 no se ve afectado. Si desea fijar el algoritmo, llamada por llamada:

```python
s3.put_object(Bucket="SU_BUCKET", Key="archivo.dat", Body=data, ChecksumAlgorithm="CRC32")
s3.upload_file("archivo.dat", "SU_BUCKET", "archivo.dat", ExtraArgs={"ChecksumAlgorithm": "CRC32"})
s3.delete_objects(Bucket="SU_BUCKET", Delete={"Objects": [{"Key": "archivo.dat"}]}, ChecksumAlgorithm="CRC32")
```

O calcular un checksum solo si la operación lo exige, para todo el cliente:

```python
from botocore.config import Config

s3 = boto3.client(
    "s3",
    endpoint_url="https://SU_NAMESPACE.s3.fr1.cloud-temple.com",
    config=Config(request_checksum_calculation="when_required"),
)
```

### Otras herramientas basadas en un SDK de AWS

Si una herramienta produce los errores descritos más arriba sin permitir elegir el algoritmo, defina la variable de entorno antes de lanzarla:

```bash
export AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED
```

Esta variable la reconocen los SDK de AWS que calculan un checksum por defecto; no tiene efecto sobre las operaciones con checksum obligatorio.
