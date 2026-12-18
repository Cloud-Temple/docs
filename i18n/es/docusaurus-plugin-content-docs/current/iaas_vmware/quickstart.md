---
title: Guía de inicio
---
import shivaVmHome from '@site/docs/iaas_vmware/images/shiva_vm_home.png'
import shivaVmHomeDesc from '@site/docs/iaas_vmware/images/shiva_vm_home_desc.png'
import shivaVmHomeAlarme from '@site/docs/iaas_vmware/images/shiva_vm_home_alarme.png'
import shivaVmActions from '@site/docs/iaas_vmware/images/shiva_vm_actions.png'
import shivaVmInformations from '@site/docs/iaas_vmware/images/shiva_vm_informations.png'
import shivaVmBandeauRapide from '@site/docs/iaas_vmware/images/shiva_vm_bandeau_rapide.png'
import shivaVmVueRapide from '@site/docs/iaas_vmware/images/shiva_vm_vue_rapide.png'
import shivaVmInfosGenerales from '@site/docs/iaas_vmware/images/shiva_vm_infos_generales.png'
import shivaVmInfosAvancees from '@site/docs/iaas_vmware/images/shiva_vm_infos_avancees.png'
import shivaEditCpuRam from '@site/docs/iaas_vmware/images/shiva_edit_cpu_ram.png'
import shivaVmDiskctrl_001 from '@site/docs/iaas_vmware/images/shiva_vm_diskctrl_001.png'
import shivaCpool_010 from '@site/docs/iaas_vmware/images/shiva_cpool_010.png'
import shivaCpool_011 from '@site/docs/iaas_vmware/images/shiva_cpool_011.png'
import shivaCpool_012 from '@site/docs/iaas_vmware/images/shiva_cpool_012.png'
import shivaCatalogs from '@site/docs/iaas_vmware/images/shiva_catalogs.png'
import shivaCatalogs_002 from '@site/docs/iaas_vmware/images/shiva_catalogs_002.png'
import shivaVmTemplate_002 from '@site/docs/iaas_vmware/images/shiva_vm_template_002.png'
import shivaVmTemplate_001 from '@site/docs/iaas_vmware/images/shiva_vm_template_001.png'
import shivaVmAdv_001 from '@site/docs/iaas_vmware/images/shiva_vm_adv_001.png'
import shivaVmAdv_002 from '@site/docs/iaas_vmware/images/shiva_vm_adv_002.png'
import shivaVmAdv_003 from '@site/docs/iaas_vmware/images/shiva_vm_adv_003.png'
import shivaVmAdv_004 from '@site/docs/iaas_vmware/images/shiva_vm_adv_004.png'
import shivaCpool_001 from '@site/docs/iaas_vmware/images/shiva_cpool_001.png'
import shivaEsx_001 from '@site/docs/iaas_vmware/images/shiva_esx_001.png'
import shivaEsx_002 from '@site/docs/iaas_vmware/images/shiva_esx_002.png'
import shivaCpool_003 from '@site/docs/iaas_vmware/images/shiva_cpool_003.png'
import shivaCpool_004 from '@site/docs/iaas_vmware/images/shiva_cpool_004.png'
import shivaCpool_005 from '@site/docs/iaas_vmware/images/shiva_cpool_005.png'
import shivaCpool_009 from '@site/docs/iaas_vmware/images/shiva_cpool_009.png'
import shivaCpool_007 from '@site/docs/iaas_vmware/images/shiva_cpool_007.png'
import shivaCpool_008Build from '@site/docs/iaas_vmware/images/shiva_cpool_008_build.png'
import shivaCpool_008Firm from '@site/docs/iaas_vmware/images/shiva_cpool_008_firm.png'
import shivaCpool_006 from '@site/docs/iaas_vmware/images/shiva_cpool_006.png'
import shivaSupport from '@site/docs/console/images/console_support_acces.jpg'
import shivaVmPolitiquesBackupAssignMandatory from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_assign_mandatory.png'
import shivaVmPolitiquesBackup from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup.png'
import shivaVmDisquesVirtuelsPolitiques from '@site/docs/iaas_vmware/images/shiva_vm_disques_virtuels_politiques.png'
import shivaVmPolitiquesBackupExecute from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_execute.png'
import shivaVmPolitiquesBackupExecute2 from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_execute2.png'
import shivaVmPolitiquesBackupRetirer from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_retirer.png'
import shivaVmPolitiquesBackupRetirerImpossible from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_retirer_impossible.png'
import shivaBackupHeld_001 from '@site/docs/iaas_vmware/images/shiva_backup_held_001.png'
import shivaBackupHeld_002 from '@site/docs/iaas_vmware/images/shiva_backup_held_002.png'
import shivaVmBackupRestaurer from '@site/docs/iaas_vmware/images/shiva_vm_backup_restaurer.png'
import shivaVmBackupTest from '@site/docs/iaas_vmware/images/shiva_vm_backup_test.png'
import shivaVmBackup_2prod from '@site/docs/iaas_vmware/images/shiva_vm_backup_2prod.png'
import iaasVmwareClusterProvisionedMemory from '@site/docs/iaas_vmware/images/iaas_vmware_cluster_provisioned_memory.png'
import iaasVmwareClusterUsedMemory from '@site/docs/iaas_vmware/images/iaas_vmware_cluster_used_memory.png'
import iaasVmwareClusterWorstCaseAllocationMemory from '@site/docs/iaas_vmware/images/iaas_vmware_cluster_worst_case_allocation_memory.png'
import iaasVmwareEsxMemory from '@site/docs/iaas_vmware/images/iaas_vmware_esx_memory.png'

## Calcul

### Gestión de máquinas virtuales

La interfaz de gestión de sus máquinas virtuales está disponible en la Consola en el menú __'IaaS'__ situado en la barra verde a la izquierda de la pantalla.

### Lista de máquinas virtuales

En la sección __'Machines virtuelles'__, tiene acceso a la lista de sus máquinas virtuales alojadas en su Cloud de confianza.

<img src={shivaVmHome} />

Tiene acceso a la siguiente información, para cada máquina virtual:

- su nombre,
- las etiquetas que le están asignadas,
- su estado (apagada, encendida, en proceso, host desconectado o inválido),
- su gestor (en entorno VMware, el Vcenter asociado),
- su sistema operativo,
- La cantidad de CPU virtuales (vCPU),
- La cantidad de memoria virtual (vRAM).

### Acciones sobre las máquinas virtuales

Las siguientes acciones son posibles desde esta interfaz:

- Actualizar la lista de máquinas virtuales;
- Exportar la lista en formato CSV;
- Filtrar la lista;
- Buscar una máquina virtual por su nombre;
- Crear una nueva máquina virtual.

<img src={shivaVmHomeDesc} />

__Un banner de alertas puede estar presente en la parte superior de la lista__: indica que se han activado alarmas críticas en una o varias de sus máquinas virtuales.
El botón __'Voir'__ permite consultar las máquinas virtuales que están afectadas por esta notificación.

<img src={shivaVmHomeAlarme} />

Cuando hace clic en la flecha desplegable verde a la derecha de la lista para una máquina virtual:

<img src={shivaVmActions} />

Accede a toda la información relacionada con la misma:

<img src={shivaVmInformations} />

Un banner rápido permite realizar las siguientes acciones:

<img src={shivaVmBandeauRapide} />

- Encender la máquina virtual;
- Apagarla;
- Reiniciarla;
- Modificar las opciones de alimentación del SO invitado;
- Abrir la consola;
- Montar un ISO;
- Desmontar un ISO;
- Clonar la máquina virtual;
- Moverla (vMotion);
- Renombrarla;
- Eliminarla.

Una vista rápida ofrece una visualización del __almacenamiento__, del __CPU__ y de la __RAM__ de la máquina virtual.

<img src={shivaVmVueRapide} />

En la pestaña __'Informations générales'__, encontrará información detallada relativa a su máquina virtual, como su SO, su ubicación física (datacenter, datastore, etc.), la RAM, el CPU, las direcciones IP, los registros, y otros.

<img src={shivaVmInfosGenerales} />

Desde esta vista, puede realizar las siguientes acciones:

- Modificar el sistema operativo (la máquina virtual debe estar apagada),
- Actualizar la versión del hardware (la máquina virtual debe estar apagada),
- Modificar la RAM o el CPU.

Una pestaña __'Avancé'__ permite consultar información más específica como las infos "VMware tools", la versión hardware, el gestor, etc...

<img src={shivaVmInfosAvancees} />

### Snapshots de una máquina virtual

Un snapshot captura el estado de una máquina virtual en un momento dado. Sirve como punto de retorno antes de una intervención, como una actualización o una migración.

Las siguientes operaciones son posibles sobre los snapshots de una máquina virtual:

- crear un snapshot;
- modificar su nombre y su descripción;
- eliminarlo;
- restaurar la máquina virtual al estado del snapshot.

Los permisos requeridos son los siguientes:

| Operación | Permiso |
|---|---|
| Consultar los snapshots | `compute_iaas_vmware_read` |
| Crear, modificar, eliminar o restaurar un snapshot | `compute_iaas_vmware_snapshot` **ou** `compute_iaas_vmware_management` |
| Restaurar una máquina virtual vinculada a una red VPC | Además de la línea anterior: `vpc_write` |

La consolidación de discos y las demás operaciones de gestión de la máquina virtual (modificación, eliminación, etc.) siguen reservadas al permiso `compute_iaas_vmware_management`. Para delegar únicamente los snapshots, por ejemplo a un script, ver el [PAT limité aux snapshots](../console/api.md#pat-limitado-a-los-snapshots).

:::warning[Restauration d'un snapshot]
Restaurar un snapshot devuelve la máquina virtual al estado del snapshot: los datos escritos desde entonces se pierden. Un permiso `compute_iaas_vmware_snapshot` sigue siendo un derecho sensible.
:::

### Edición de la RAM o el CPU de una máquina virtual

Vaya a la pestaña __'Machines Virtuelles'__, muestre los detalles de una máquina virtual,
seleccione la pestaña __'Infos générales'__ y haga clic en el botón de edición de la variable a modificar:

<img src={shivaEditCpuRam} />

### Los modos de discos

Puede agregar diferentes modos de discos:

- __Persistant__: Los cambios se escriben de inmediato y de forma definitiva en el disco virtual. __Este es el modo recomendado.__
- __Indépendant non-persistant__: Los cambios realizados en el disco virtual se registran en un nuevo log y se eliminan al apagar. No afectado por los snapshots. __No es compatible con la copia de seguridad.__
- __Indépendant persistant__: Los cambios se escriben de inmediato y de forma definitiva en el disco virtual. No afectado por los snapshots. __No es compatible con la copia de seguridad.__

### Gestión de controladores de máquina virtual

Puede modificar el tipo de controlador de disco para su máquina virtual.

<img src={shivaVmDiskctrl_001} />

Las máquinas virtuales pueden estar equipadas con controladores SCSI y NVME, con un límite de 4 controladores de cada tipo. Cada controlador puede gestionar hasta 15 discos.

Un controlador SCSI puede configurarse con diferentes subtipos: Para Virtual, Bus Logic, LSI Logic o LSI Logic SAS.

El controlador Para Virtual se distingue por su capacidad ampliada. Puede soportar hasta 64 discos cuando la versión hardware de la máquina virtual es compatible con un ESXi en versión 6.7 o superior.

> __Important__: Si desea modificar el tipo de un controlador Para Virtual que posee más de 15 discos, deberá primero desvincular los discos en los slots correspondientes.

### Consola de una máquina virtual

La consola de una máquina virtual es accesible desde la lista de máquinas virtuales haciendo clic en el icono __'Console'__:

<img src={shivaCpool_010} />

Se abre una nueva pestaña de su navegador y se muestra entonces la consola de su máquina, basada en un cliente __VNC__:

<img src={shivaCpool_011} />

Es posible en el menú __VNC__:

- solicitar el envío de teclas especiales,
- forzar un mapeo de teclado (en caso de que no hayamos podido identificar correctamente su teclado),
- abrir un campo de texto transmisible a la máquina. Este método reemplaza el antiguo portapapeles no funcional,
- pasar a modo pantalla completa.

__Note__:
El escalado de la ventana es automático.

#### Soporte disposiciones clavier

La entrada realizada en la consola depende del idioma del teclado de su navegador web, del idioma del teclado de la máquina virtual y de la activación o no de la opción 'enforce keyboard' a la izquierda de la pantalla. A continuación se presenta un resumen de las situaciones posibles:

| Idioma del teclado de la máquina física (entrada) | Idioma del teclado de la máquina virtual | Opción 'enforce keyboard' seleccionada | Resultado (salida)        |
| ------------------------------------------------- | ----------------------------------------- | -------------------------------------- | ------------------------ |
| Français                                          | Français                                  | Non                                    | ✅                       |
| Français                                          | Français                                  | Oui                                    | Non conseillé            |
| Français                                          | Anglais                                   | Non                                    | Anglais                  |
| Français                                          | Anglais                                   | Oui                                    | ✅                       |
| Anglais                                           | Français                                  | Non                                    | Français                 |
| Anglais                                           | Français                                  | Oui                                    | ✅                       |
| Anglais                                           | Anglais                                   | Non                                    | ✅                       |
| Anglais                                           | Anglais                                   | Oui                                    | Non conseillé            |

__Note__:

- Si algunos caracteres no pasan con la entrada manual, puede intentarlo a través del portapapeles.

#### Funcionamiento del portapapeles

Esta funcionalidad le permite enviar toda una cadena de caracteres a su máquina virtual. Es importante señalar que la tecla "enforce keyboard" influye en la forma en que esta cadena de caracteres
será transmitida a su máquina virtual. Si observa durante la entrada en la consola que la opción "enforce keyboard" es necesaria, piense en activarla antes de usar el portapapeles.
Esta funcionalidad puede ser utilizada para el envío de una contraseña, de un comando, o de un contenido de archivo de configuración por ejemplo:

<img src={shivaCpool_012} />

Al hacer clic en el botón "Paste", el contenido de su campo de texto es enviado a su máquina virtual.

### Catálogos de máquinas virtuales Cloud Temple

Cloud Temple pone a su disposición un catálogo de `Templates` regularmente enriquecido y actualizado por nuestros equipos.
Incluye a día de hoy varias decenas de `Templates` e imágenes para desplegar en sus máquinas virtuales.

<img src={shivaCatalogs} />

Para publicar un ISO/OVF, debe ir a la vista __'Catalogue'__ y hacer clic en el botón __'publier des fichiers'__ en la parte superior de la página:

<img src={shivaCatalogs_002} />

Es posible transformar una VM en plantilla y exportarla en el catálogo. Para ello, seleccione una máquina virtual y utilice el botón de acción __'clone'__:

<img src={shivaVmTemplate_002} />

Seleccione __'Exporter en vm-template'__:

<img src={shivaVmTemplate_001} />

Complete a continuación la información necesaria. Será entonces posible desplegar una nueva VM a partir de la plantilla desde el botón __'Nouvelle machine virtuelle'__ o desde la página __'Catalogues'__. También es posible exportar la VM en formato OVF.

__Bon à savoir__: es posible convertir un archivo OVA a OVF y viceversa.
El método más comúnmente utilizado es Vmware convertor pero también existe un método simple utilizando ```tar```

Extracción del archivo ova:

```
tar -xvf vmName.ova
```

Crear un archivo OVA desde un archivo OVF:

```
tar -cvf vmName-NEW.ova vmName.ovf vmName-disk1.vmdk vmName.mf
```

### Configuración avanzada de las máquinas virtuales: Extra Config

Los Extra Config proporcionan un medio flexible para incluir pares clave=valor en la configuración de una máquina virtual. Las claves y los valores son interpretados por el sistema cuando la máquina virtual se despliega.

Ahora, usted mismo puede modificar las propiedades de tipo __Extra Config__ en las opciones avanzadas de una máquina virtual:

<img src={shivaVmAdv_001} />

Puede agregar una propiedad entre una lista de claves. Además, puede modificar el valor de una clave que usted mismo haya agregado. Los pares clave=valor ya existentes no son modificables.

Por favor, contacte al soporte para cualquier solicitud de adición de nuevas claves.

<img src={shivaVmAdv_002} />

__Nota__ : *Para el uso de GPU por la máquina virtual, es obligatorio activar la clave 'pciPassthru.use64bitMMIO' y asignar la cantidad de espacio MMIO (Memory-mapped I/O) necesaria mediante 'pciPassthru.64bitMMIOSizeGB'. Se recomienda encarecidamente consultar la [documentación oficial de Nvidia](https://docs.nvidia.com/vgpu/17.0/grid-vgpu-release-notes-vmware-vsphere/index.html#tesla-p40-large-memory-vms).*

### Configuración avanzada de las máquinas virtuales: vAPP

También puede modificar las propiedades de tipo __vAPP__ en las opciones avanzadas de una máquina virtual:

<img src={shivaVmAdv_003} />

Puede agregar una propiedad, modificarla o eliminarla. Se proponen cuatro tipos de propiedades: String, Número, Booleano, Contraseña:

<img src={shivaVmAdv_004} />

__Nota__ : *La máquina virtual debe estar detenida para modificar sus propiedades vAPP.*

### Gestión de los __'hipervisores'__ y __'Cpool'__ (clústeres de hipervisores)

La gestión de sus hipervisores se realiza en el submenú __'Cálculo'__ del menú __'IaaS'__, situado en la barra lateral verde a la izquierda de su pantalla.

<img src={shivaCpool_001} />

En este submenú, dispone de una vista sobre:

- El stack de software de hipervisores, su AZ y sus recursos,
- El stack de software de copia de seguridad.

En enero de 2024, la oferta de hipervisores disponible en la infraestructura calificada Cloud Temple se basa en VMware. El software de copia de seguridad utilizado es IBM Spectrum Protect Plus.

### Gestión de los clústeres VMware

Para acceder a la gestión de los clústeres VMware, haga clic en el submenú __'Cálculo'__ del menú __'IaaS'__ :

Por defecto, la primera pestaña lista todos los hipervisores (todos los clústeres combinados):

<img src={shivaEsx_001} />

Es posible visualizar los detalles de un hipervisor haciendo clic en su nombre:

<img src={shivaEsx_002} />

Existe una pestaña por clúster de hipervisores para consultar los detalles de cada uno:

<img src={shivaCpool_003} />

Si hace clic en un clúster, ve la síntesis de su composición:

- El total de la potencia de cálculo expresado en Ghz,
- El total de la memoria disponible y la proporción utilizada,
- El total del espacio de almacenamiento (todos los tipos combinados) así como la proporción utilizada,
- Los mecanismos de automatización ante la indisponibilidad de un nodo de cálculo (__'Vsphere DRS'__),
- El número de máquinas virtuales,
- El número de hipervisores.

#### Interpretar los datos de consumo mostrados

<img src={iaasVmwareClusterProvisionedMemory} />

__Memoria asignada (Clúster) :__ Este gráfico representa la cantidad total de memoria asignada al clúster.

<img src={iaasVmwareClusterUsedMemory} />

__Memoria consumida (Clúster) :__ Esta vista muestra la memoria activamente consumida únicamente por las máquinas virtuales del clúster. Esto corresponde a la memoria física realmente utilizada por las VMs para sus operaciones, lo cual es un indicador clave de la carga de trabajo actual.

<img src={iaasVmwareClusterWorstCaseAllocationMemory} />

__Asignación en el peor de los casos (Clúster) :__ Este gráfico ilustra la memoria que se requeriría si todas las máquinas virtuales del clúster consumieran simultáneamente la totalidad de la memoria que les ha sido asignada (el escenario de consumo máximo). El resultado integra también la memoria necesaria para el funcionamiento del clúster así como diferentes parámetros propios de VMware (el cálculo no es simplemente igual a la suma de la RAM de todas las máquinas virtuales). Esto permite anticipar las necesidades de recursos críticos y prevenir el agotamiento de la memoria.

<img src={iaasVmwareEsxMemory} />

__Memoria consumida (ESX) :__ A diferencia de los gráficos del clúster, este muestra el conjunto de la memoria consumida en un host ESX específico. Esto incluye no solo la memoria utilizada por las máquinas virtuales alojadas en este host, sino también la memoria consumida por el sistema del hipervisor en sí mismo (overhead de ESXi).

<img src={shivaCpool_004} />

Ve aparecer para cada hipervisor en la pestaña __'Hosts'__ :

- El uso de __CPU__ y __Memoria__,
- El número de máquinas virtuales asignadas,
- La disponibilidad de un nuevo build para el sistema operativo del hipervisor, en su caso,
- El estado del hipervisor (conectado en producción, en mantenimiento, apagado, ...),
- Un menú de acciones.

<img src={shivaCpool_005} />

Varias acciones son posibles desde la pestaña __'Hosts'__ :

- solicitar nuevos hipervisores mediante el botón __'Añadir un host'__ :

<img src={shivaCpool_009} />

- posibilidad de consultar __el detalle de un hipervisor__ :

<img src={shivaCpool_007} />

- de entrar o salir del __estado de mantenimiento__ un hipervisor,
- de __actualizar__ en su caso este hipervisor ; para ello, __debe imperativamente estar en mantenimiento__. Existen dos tipos de actualizaciones:

1. Los builds de VMware (las nuevas versiones del hipervisor):

<img src={shivaCpool_008Build} />

1. La actualización del firmware de su nodo de cálculo (bios y firmware de tarjetas hijas):

<img src={shivaCpool_008Firm} />

*__Observación__* :

- *Cloud Temple pone a disposición los builds para los hipervisores a intervalos regulares.
Es importante actualizar regularmente sus hipervisores, en particular para permitir la aplicación de los parches de seguridad.
Sin embargo, __no actualizamos por nuestra cuenta sus hipervisores__. Cloud Temple no tiene visibilidad sobre los compromisos de disponibilidad de sus workloads.
Por lo tanto, le dejamos implementar su gestión del cambio y aplicar en el mejor momento los nuevos builds.*
- *El proceso de actualización es completamente automatizado. Debe disponer de al menos dos hipervisores en su clúster para permitir una actualización sin interrupción del servicio.*

{/*TODO: Add missing page. */}
{/* -*Il est nécessaire d'avoir les permissions adéquates pour effectuer les différentes actions.**/}

Ve también el conjunto de las reglas de afinidad/anti-afinidad para su clúster de hipervisores en la sección __'Reglas'__.

### Gestión de la afinidad de sus máquinas virtuales

Las __reglas de afinidad y anti-afinidad__ permiten controlar la ubicación de las máquinas virtuales en sus hipervisores.
Pueden ser utilizadas para gestionar el uso de los recursos de su __'Cpool'__.
Por ejemplo, pueden ayudar a equilibrar la carga de trabajo entre los servidores o a aislar las cargas de trabajo intensivas en recursos.
En un __'Cpool'__ VMware, estas reglas se utilizan a menudo para gestionar el comportamiento de las máquinas virtuales con vMotion.
vMotion permite mover máquinas virtuales de un host a otro sin interrupción del servicio.

Puede configurar mediante la gestión de reglas:

- __Reglas de Afinidad__ : Estas reglas aseguran que ciertas máquinas virtuales se ejecuten en el mismo host físico.
Se utilizan para mejorar el rendimiento manteniendo las máquinas virtuales que se comunican frecuentemente
juntas en el mismo servidor para reducir la latencia de red. Las reglas de afinidad son útiles en escenarios
donde el rendimiento es crítico, como en el caso de bases de datos o aplicaciones que requieren una comunicación rápida entre los servidores.

- __Reglas de Anti-afinidad__ : Por el contrario, estas reglas garantizan que ciertas máquinas virtuales no se ejecuten
en el mismo host físico. Son importantes para la disponibilidad y la resiliencia, por ejemplo,
para evitar que máquinas críticas estén todas afectadas en caso de fallo de un servidor único.
Las reglas de anti-afinidad son cruciales para las aplicaciones que requieren alta disponibilidad,
como en los entornos de producción donde la tolerancia a fallos es una prioridad.
Por ejemplo, no desea que sus dos Active Directory estén en el mismo hipervisor.

Al crear una regla, define el tipo de regla (afinidad / anti-afinidad), el nombre de la regla,
su estado de activación (__'Estado'__) y las máquinas concernidas de su clúster de hipervisores.

<img src={shivaCpool_006} />

*Observación: las reglas de afinidad/anti-afinidad propuestas en la consola son reglas que conciernen a las máquinas virtuales entre sí (no hay reglas entre hipervisores y máquinas virtuales).*

## Copia de seguridad

### Crear una política de copia de seguridad

Para agregar una nueva política de copia de seguridad, es necesario hacer una solicitud al soporte. El soporte es accesible desde el icono de flotador en la parte superior derecha de la ventana.

La creación de una nueva política de copia de seguridad se realiza mediante __una solicitud de servicio__ indicando:

    El nombre de su Organización
    El nombre de un contacto con su correo electrónico y número de teléfono para finalizar la configuración
    El nombre del tenant
    El nombre de la política de copia de seguridad
    Las características (x días, y semanas, z meses, ...)

<img src={shivaSupport} alt="Icône de bouée donnant accès au support" />

### Asignar una política de copia de seguridad a una máquina virtual

Cuando una SLA se asigna a una máquina virtual (VM), todos los discos asociados a esta VM heredan automáticamente la misma SLA. Posteriormente, es posible lanzar manualmente la ejecución de la copia de seguridad mediante la pestaña "Políticas de copia de seguridad". En ausencia de un lanzamiento manual, la copia de seguridad se ejecutará automáticamente según el planificado configurado por la SLA.

SecNumCloud hace obligatoria la asignación de una política de copia de seguridad a una máquina virtual antes de su inicio. En caso contrario, tendrá la siguiente notificación:

<img src={shivaVmPolitiquesBackupAssignMandatory} />

Haga clic en la pestaña __'Políticas de copia de seguridad'__ del menú de su máquina virtual. Puede visualizar allí la o las políticas de copia de seguridad asignada(s) a la misma.

Para asignar una nueva política de copia de seguridad a la máquina virtual, haga clic en el botón __'Añadir una política'__ y seleccione la política de copia de seguridad deseada.

<img src={shivaVmPolitiquesBackup} />

### Asignar una política de copia de seguridad a un disco virtual

También es posible asignar una SLA directamente a un disco virtual específico de una máquina. En este caso, la máquina virtual no hereda de esta SLA aplicada individualmente al disco. Sin embargo, no es posible lanzar manualmente la ejecución de la copia de seguridad a nivel de los discos, ya que esta funcionalidad no está soportada en Spectrum Protect Plus.

Por el contrario, es posible excluir ciertos discos de una o varias políticas de copia de seguridad (SLA) de la VM, lo que permite desasignar una o varias SLA(s) sobre una base disco por disco. Este enfoque ofrece la flexibilidad de lanzar manualmente la ejecución de la copia de seguridad de una SLA sin afectar todos los discos de la máquina virtual, permitiendo así una gestión más fina de las copias de seguridad.

Haga clic en la barra de acciones del disco al cual desea asignar una política de copia de seguridad. Luego, haga clic en __'Políticas'__ y seleccione la política de copia de seguridad deseada.

<img src={shivaVmDisquesVirtuelsPolitiques} />

*Nota* : La política a agregar debe encontrarse en una zona de disponibilidad diferente de la máquina virtual.

### Ejecutar una política de copia de seguridad

En el menú __'Políticas de copia de seguridad'__ de su máquina virtual, haga clic en el botón __'Ejecutar'__ de la columna __'Acciones'__ de la política de copia de seguridad que desea ejecutar.

<img src={shivaVmPolitiquesBackupExecute} />

Para ejecutar una política de copia de seguridad, también puede partir de la sección __'Copias de seguridad'__ en el menú de
su máquina virtual. Haga clic en el botón __'Ejecutar la copia de seguridad'__, luego seleccione la copia de seguridad que desea ejecutar en la lista desplegable.

<img src={shivaVmPolitiquesBackupExecute2} />

### Retirar una política de copia de seguridad

En el menú __'Políticas de copia de seguridad'__ de su máquina virtual, haga clic en el botón __'Retirar'__ de la columna __'Acciones'__ de la política de copia de seguridad que desea retirar.

<img src={shivaVmPolitiquesBackupRetirer} />

__Atención, no es posible retirar la última SLA en una máquina virtual encendida :__

<img src={shivaVmPolitiquesBackupRetirerImpossible} />

### Supresión de una política de copia de seguridad: caso de una política de copia de seguridad suspendida ("held")

Cuando el último recurso se disocia de una política SLA, el sistema detecta automáticamente esta situación. En consecuencia, todos los trabajos relacionados con esta política SLA pasan automáticamente al estado "Suspendido" ("Held"). Es importante señalar que a esta etapa, la supresión directa de la política SLA no es posible debido a la existencia de trabajos dependientes. Para proceder a la supresión de la política, debe seguirse una serie de pasos.

Es necesario verificar que los trabajos concernidos estén efectivamente en estado "Suspendido". Una vez realizada esta verificación, estos trabajos pueden ser suprimidos. Solo después de haber suprimido estos trabajos dependientes, la política SLA podrá ser definitivamente borrada del sistema.

Un caso particular merece una atención específica: la adición de un nuevo recurso a una política SLA cuyos trabajos dependientes no han sido suprimidos. En esta situación, los identificadores de los trabajos se conservarán. Sin embargo, es crucial señalar que los trabajos en estado "Suspendido" no reanudarán automáticamente. Será necesaria una intervención manual para reactivarlos y permitir su ejecución.

nota: Para cualquier precisión sobre esta situación, contacte al soporte de Cloud Temple.

La consola Cloud Temple impide la asignación de una máquina virtual a una política suspendida:

<img src={shivaBackupHeld_001} />

De igual manera, no es posible iniciar una máquina virtual que está asociada a una política de copia de seguridad suspendida:

<img src={shivaBackupHeld_002} />

### Restaurar una copia de seguridad

La pestaña __'Copias de seguridad'__ del menú de sus máquinas virtuales le permite acceder a la lista de copias de seguridad de la misma.
Para restaurar una copia de seguridad, haga clic en el botón __'Restaurar'__ en la línea correspondiente a la copia de seguridad que desea restaurar.

<img src={shivaVmBackupRestaurer} />

1. __Modo producción__ : El modo producción permite la recuperación tras un incidente en el sitio local desde el almacenamiento primario o un sitio de recuperación tras un incidente remoto, reemplazando las imágenes de máquina originales por las imágenes de recuperación. Todas las configuraciones se transfieren en el marco de la recuperación, incluidos los nombres y los identificadores, y todos los trabajos de copia de datos asociados a la máquina virtual continúan ejecutándose. En el marco de una restauración en modo producción, puede elegir reemplazar el almacenamiento en la máquina virtual por un disco virtual proveniente de una copia de seguridad anterior de la máquina virtual.

2. __Modo prueba__ : El modo prueba crea máquinas virtuales temporales para el desarrollo, la prueba, la verificación de instantánea y la verificación de recuperación tras un incidente según un planificable repetible, sin impacto en los entornos de producción. Las máquinas de prueba se ejecutan el tiempo necesario para realizar la prueba y la verificación, y luego se limpian. Mediante la red aislada, puede establecer un entorno seguro para probar sus trabajos sin interferir con las máquinas virtuales utilizadas para la producción. Las máquinas virtuales creadas en modo prueba poseen nombres e identificadores únicos para evitar cualquier conflicto en su entorno de producción.

3. __Modo clon__ : El modo clon crea copias de las máquinas virtuales para los casos de uso que requieren copias permanentes o de ejecución prolongada para la exploración de datos o la duplicación de un entorno de prueba en una red aislada. Las máquinas virtuales creadas en modo clon poseen nombres e identificadores únicos para evitar cualquier conflicto en su entorno de producción. En modo clon, debe prestar atención al consumo de recursos, ya que el modo clon crea máquinas permanentes o a largo plazo.

__La restauración está en modo "TEST" por defecto para preservar la producción__ y es posible elegir el nombre de la vm restaurada :

<img src={shivaVmBackupTest} />

Tenga en cuenta que si las pruebas son satisfactorias, es posible pasar una máquina virtual del modo prueba al modo producción :

<img src={shivaVmBackup_2prod} />
