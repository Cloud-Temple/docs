---
title: Importar un disco desde el almacenamiento de objetos
---

import importChoixType from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_02_choix_type.jpg'
import importChoixFichier from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_05_choix_fichier.jpg'
import importConfiguration from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_06_configuration.jpg'
import importSommaire from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_07_sommaire.jpg'

Este tutorial explica cómo importar una imagen **VHD o VMDK** desde el servicio **Almacenamiento de Objetos Cloud Temple** y adjuntarla como **nuevo disco de datos** a una VM Instance existente, desde la Consola Cloud Temple.

La importación conserva el contenido de la imagen. No reemplaza el disco de sistema y no crea una nueva máquina virtual.

## Prerrequisitos

- Una VM Instance existente en el tenant seleccionado, disponible para una operación sobre sus discos. La importación desde este asistente no se ofrece para la familia **Enterprise**.
- El permiso de gestión de VM Instances (`public_cloud_vm_instances_management`).
- El servicio Almacenamiento de Objetos activado y el permiso de lectura `object-storage_read`.
- Una imagen compatible ya depositada en un bucket del tenant. Para transferirla, consulte el [guide de démarrage du stockage objet](/storage/oss/quickstart.md).
- Un tipo de almacenamiento disponible para la VM y una cuota suficiente para la **capacidad virtual** de la imagen, que puede ser superior al tamaño del archivo almacenado en el bucket.

Para un bucket privado o personalizado, el acceso de VM Instances debe estar autorizado. El asistente permite conceder este acceso con el permiso `object-storage_write`, como se describe en la [étape 3](#paso-3--autorizar-el-acceso-y-elegir-el-archivo).

## Preparar la imagen de disco

### Formatos propuestos en la Consola

| Formato | Preparación |
| --- | --- |
| **VHD dinámico** (`.vhd`) | Utilice un VHD dinámico autónomo. Los VHD fijos o diferenciales deben ser convertidos previamente. |
| **VMDK** (`.vmdk`) | Utilice el disco de una exportación OVF/OVA compatible (`streamOptimized`) o un VMDK autónomo de tipo `monolithicSparse`. Un descriptor solo, un disco dependiente de un padre o un disco distribuido en varios archivos no es suficiente. |
| **OVA** | Extraiga primero el archivo VMDK del archivo OVA, luego deposite este archivo en el bucket. El archivo OVA en sí mismo no puede ser seleccionado para la importación. |
| **Otros formatos** | Convierta la imagen a VHD dinámico antes de depositarla. El asistente descrito aquí permite seleccionar las extensiones `.vhd` y `.vmdk`. Renombrar la extensión de un archivo no convierte su contenido. |

Para extraer un archivo OVA, ejecute el siguiente comando en un directorio de trabajo que contenga su exportación, nombrada aquí `export.ova` :

```bash
tar -xf export.ova
```

Si es necesaria una conversión, trabaje sobre una exportación terminada, que ya no es modificada por la VM de origen. Ejemplo con QEMU, donde `source.img` designa la imagen a convertir :

```bash
qemu-img convert -p -O vpc -o subformat=dynamic,force_size=on source.img disk.vhd
```

La opción `force_size=on` conserva el tamaño virtual de la fuente. Para las opciones de conversión, consulte la [documentation de qemu-img](https://www.qemu.org/docs/master/tools/qemu-img.html).

La compatibilidad se controla durante la importación: la extensión del archivo no garantiza que su estructura sea aceptada. Si un VHD o un VMDK es rechazado, siga el mensaje de error para preparar una imagen compatible.

### Tamaño del disco y objeto de origen

El tamaño del nuevo disco está determinado por el **tamaño virtual de la imagen, redondeado al Gio superior**. No se introduce en el asistente. Por ejemplo, un archivo comprimido de 8 Gio puede representar un disco virtual de 100 Gio: es esta capacidad virtual la que debe caber en la cuota de almacenamiento.

:::caution[Conserver la source pendant l'import]
No modifique, no reemplace y no elimine el objeto de origen durante la importación. Conserve también los accesos necesarios al bucket hasta el final de la operación.
:::

## Paso 1 — Abrir el asistente de adición de disco

1. En la Consola, abra **Cloud Public > VM Instances**.
2. Seleccione la VM de destino para abrir su panel de detalle.
3. Abra la pestaña **Discos**.
4. Haga clic en **+ Añadir un disco**.

{/* CAPTURE 01 — Onglet Disques et bouton Ajouter un disque. */}

En el paso **Tipo**, elija **Importar desde el almacenamiento de objetos**, luego haga clic en **Siguiente**.

<img src={importChoixType} alt="Étape Type : importer une image depuis le stockage objet." style={{maxWidth: 1200, width: '100%'}} />

Si solo aparece el formulario de creación de un disco vacío, verifique la familia de la VM, la activación del servicio Almacenamiento de Objetos y su permiso `object-storage_read`. La importación no se ofrece para una VM de familia **Enterprise**.

## Paso 2 — Seleccionar el bucket

En el paso **Bucket**, seleccione el bucket que contiene su imagen. La lista permite buscar un bucket por su nombre. Haga clic en **Siguiente**.

{/* CAPTURE 03 — Étape Bucket, liste ouverte et bucket de démonstration sélectionné. */}

Un bucket en gris no puede ser utilizado para esta importación. Pase el cursor sobre él para leer la razón: el nombre debe entre otras cosas respetar el formato aceptado por el asistente.

## Paso 3 — Autorizar el acceso y elegir el archivo

### Autorizar a VM Instances a acceder al bucket

Si el bucket privado o personalizado no autoriza aún a VM Instances, el paso **Archivo de imagen** muestra una solicitud de autorización en lugar de los archivos.

Si los accesos de la **Consola** y de **VM Instances** están ambos ausentes, haga clic en **Aceptar los dos** para autorizarlos en un solo paso. Si falta un solo acceso, el botón es **Aceptar**. Espere luego a que el acceso sea efectivo; el mensaje « Demande d'autorisation envoyée. L'accès sera effectif dans quelques instants. » puede aparecer temporalmente.

{/* CAPTURE 04 — Demande des accès Console et VM Instances, bouton Accepter les deux. */}

La autorización se concede a nivel del bucket. Puede ser revocada desde su pestaña **Parámetro bucket**; espere el final de las importaciones que utilizan este bucket antes de retirarla. Para las reglas de esta autorización, consulte [Autorizar el acceso de la Consola y de VM Instances a un bucket](../../../storage/oss/tutorials/cloud-temple-access.md).

Si no dispone de `object-storage_write`, pida a un usuario habilitado que conceda este acceso. Los botones de aceptación no se ofrecen entonces. Si el acceso ya está autorizado, esta solicitud no aparece.

### Elegir la imagen

Recorra el árbol del bucket, abra la carpeta que contiene la imagen y seleccione el archivo `.vhd` o `.vmdk` a importar. El nombre del archivo seleccionado aparece sobre el árbol. Haga clic en **Siguiente**.

<img src={importChoixFichier} alt="Étape Fichier image : sélection d'une image VHD dans le bucket de démonstration." style={{maxWidth: 1200, width: '100%'}} />

Los archivos no admisibles están deshabilitados; su indicación explica el bloqueo. Verifique el formato, la ruta del archivo y la cuota disponible. Si la lista no puede ser cargada, consulte la sección [Résoudre un problème](#resolver-un-problema).

## Paso 4 — Configurar el disco

En el paso **Configuración del disco**, complete los siguientes parámetros:

| Campo | Acción |
| --- | --- |
| **Nombre** | Verifique el nombre propuesto a partir del archivo o introduzca un nombre explícito, por ejemplo `donnees-archive`. El nombre está limitado a 128 caracteres; el prefijo `ctpub-` está reservado. |
| **Tipo de almacenamiento** | Seleccione un tipo disponible para la VM, su familia de instancia y su zona de disponibilidad. |

<img src={importConfiguration} alt="Configuration du disque : nom, type de stockage et information sur la capacité." style={{maxWidth: 1200, width: '100%'}} />

No hay campo de capacidad para una importación: el tamaño se calcula a partir de la imagen. Haga clic en **Siguiente**.

:::info[Estimation du stockage]
El asistente no muestra una estimación del costo de almacenamiento para una importación. Un recuadro en la configuración y el resumen precisa que la capacidad está definida en el archivo y no puede ser determinada por el asistente antes de la importación. Las condiciones tarifarias están disponibles en el [catalogue des tarifs publics](https://www.cloud-temple.com/nos-tarifs-publics/).
:::

## Paso 5 — Verificar e iniciar la importación

El paso **Resumen** resume:

- la fuente: bucket, ruta del archivo y tamaño del archivo;
- el destino: máquina virtual, nombre del disco y tipo de almacenamiento.

Verifique en particular la VM de destino y la ruta completa del archivo. El tamaño mostrado en la parte **Fuente** es el del archivo, no necesariamente la capacidad del disco que será creado.

<img src={importSommaire} alt="Source dans le sommaire : bucket, fichier image et taille du fichier." style={{maxWidth: 1200, width: '100%'}} />

Haga clic en **Importar**. El asistente se cierra y la operación se inicia de manera asíncrona. El cierre del asistente no significa que el disco esté listo: espere el final de la actividad de importación.

## Paso 6 — Seguir el progreso

En la pestaña **Discos**, la barra **Importación del disco en curso...** muestra el progreso. Una barra sin porcentaje puede aparecer mientras este no esté disponible. También puede consultar la actividad correspondiente en la Consola.

{/* CAPTURE 08 — Onglet Disques pendant l'import, bandeau et pourcentage visibles. */}

El procesamiento puede incluir un análisis y una conversión de la imagen antes de su adjuntamiento. El porcentaje puede por lo tanto evolucionar de manera irregular. La transferencia continúa si sale del panel de la VM.

Espere el final de la importación antes de iniciar otra operación sobre los discos de esta VM. La eliminación de la VM o la restauración de un snapshot puede ser rechazada mientras la importación esté activa.

## Paso 7 — Verificar el disco importado

Cuando la importación tiene éxito, el nuevo disco aparece en la tabla **Discos**. Verifique su nombre, su capacidad y su tipo de almacenamiento, luego controle su contenido desde el sistema operativo de la VM.

{/* CAPTURE 09 — Tableau Disques après succès, nouveau disque et capacité visibles. */}

Si la VM estaba encendida pero el adjuntamiento en caliente no pudo ser realizado, el mensaje de fin de operación puede precisar que el disco será visible en el próximo reinicio. Verifique este mensaje antes de planificar un reinicio.

:::warning[Ne pas formater un disque importé]
El disco importado ya contiene los datos de la imagen de origen. No aplique los pasos de particionado o formateo del tutorial de adición de un disco vacío. Identifique las particiones y los sistemas de archivos existentes antes de montarlas o ponerlas en línea.
:::

Bajo Linux, identifique el nuevo disco y sus sistemas de archivos con las herramientas de gestión de discos de su distribución. Bajo Windows, consulte **Gestión de discos** y verifique los volúmenes existentes; no acepte una inicialización o formateo sin haber verificado el contenido esperado.

## Resolver un problema

### El contenido del bucket no se muestra

La autorización de acceso de la **Consola** permite recorrer los archivos; la de **VM Instances** permite realizar la importación. Son dos autorizaciones distintas, que el asistente propone conceder en un solo paso cuando faltan ambas.

Si un mensaje pide autorizar a la Consola a acceder al bucket, haga clic en **Aceptar** con una cuenta que disponga de `object-storage_write`, luego reintente la carga. Verifique también que el archivo haya sido transferido correctamente al bucket seleccionado.

{/* CAPTURE 10 — Message d'accès Console dans le sélecteur de fichiers, avec Accepter. */}

### La autorización es solicitada sin botón de aceptación

Su cuenta no dispone de `object-storage_write`. Pida a un usuario que disponga de este permiso que conceda el acceso indicado en el mensaje, luego reabra el asistente.

{/* CAPTURE 11 — Demande d'accès VM Instances sans bouton, permission requise visible. */}

### El archivo no puede ser seleccionado o la importación es rechazada

| Situación | Verificación o acción |
| --- | --- |
| Archivo deshabilitado en el árbol | Pase el cursor sobre el archivo para leer la razón. El asistente no acepta que las extensiones `.vhd` y `.vmdk` y rechaza entre otras cosas una ruta que contenga el carácter `<`. |
| Imagen no compatible | Utilice una exportación autónoma compatible, extraiga el VMDK de una OVA o convierta la imagen a VHD dinámico según el mensaje recibido. |
| Cuota insuficiente o capacidad fuera de límite | Verifique el tamaño virtual de la imagen y los límites indicados por el servicio. Un pequeño archivo comprimido puede corresponder a un disco de gran capacidad. |
| Ningún tipo de almacenamiento disponible | Verifique los tipos propuestos para la VM y la cuota del tenant. Reintente cuando haya almacenamiento disponible o contacte al soporte. |
| Otra operación está en curso | Espere su final antes de relanzar la importación. |

{/* CAPTURE 12 — Fichier désactivé et indication expliquant le refus de sélection. */}

### La actividad de importación falla o su resultado es incierto

Consulte el mensaje de la actividad y conserve su identificador para una eventual solicitud al soporte.

- **Fuente modificada, ausente o no válida**: corrija el objeto de origen y verifique sus accesos antes de iniciar una nueva importación.
- **Error temporal de lectura o de transferencia**: espere el final de la actividad y siga el mensaje antes de reintentar.
- **Resultado desconocido o error de adjuntamiento/finalización**: verifique la lista de discos y contacte al soporte antes de relanzar. Un disco puede haber sido creado aunque la operación no haya podido ser confirmada.

{/* CAPTURE 13 — Détail d'une activité d'import échouée, message et identifiant visibles. */}

## Ir más lejos

- [Ajouter un disque vide à une VM](/public_cloud/vm_instances/tutorials/manage_disks.md).
- [Consulter la FAQ VM Instances](/public_cloud/vm_instances/faq.md).
- [Gérer le stockage objet](/storage/oss/quickstart.md).
