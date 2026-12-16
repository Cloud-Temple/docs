---
title: Novedades de productos
sidebar_position: 999
---

# Novedades de productos & evoluciones

> Este changelog enumera únicamente las nuevas funcionalidades y actualizaciones significativas de la plataforma Cloud Temple.
> Las correcciones de errores se excluyen intencionadamente.

## v5.6.0 — 2026-12-09

### [Console](/console)
- Páginas de Cómputo y Almacenamiento (VMware, OpenIaaS) : nuevo menú lateral con filtro, una tarjeta plegable por zona y acceso directo a los recursos de cada clúster o pool
- Instantáneas (VMware, OpenIaaS, VM Instances) : acciones propuestas a los usuarios que disponen del nuevo permiso dedicado a las instantáneas, sin la gestión completa de la máquina virtual
- Fechas mostradas en el formato del idioma de la consola en todas las pantallas y exportaciones : DD/MM/AAAA en francés, MM/DD/AAAA en inglés
- Perfil : una notificación confirma el envío del correo electrónico de actualización del perfil, de reinicio de la contraseña o del MFA

### [Console — Organización](/console/iam/concepts)
- Lista de inquilinos : una sola notificación de éxito después de la modificación de los productos de un inquilino

### [Console — Actividades](/console)
- Cronología de una actividad : fecha de la actividad mostrada en el encabezado

### Etiquetas
- Ficha de una máquina virtual (VMware, OpenIaaS) : etiquetas mostradas en viñetas clave / valor, adición en una ventana emergente que propone las claves existentes y sus valores conocidos
- Gestión agrupada de etiquetas (máquinas virtuales VMware y OpenIaaS, equipos Bastion) : presencia de cada clave en la selección y alerta antes de reemplazar un valor existente
- Listas de máquinas virtuales y de equipos Bastion : dos primeras etiquetas visibles en cada fila, lista completa con un clic y filtro por etiqueta al hacer clic en una viñeta

### [Pedidos](/console/orders)
- Pedidos : fechas de la lista, de la exportación CSV y del detalle de un pedido en el formato del idioma de la consola

### [Métricas](/console/metrics/concepts)
- Fichas de host, datastore y Block Storage (VMware, OpenIaaS) : gráficos de métricas mostrados directamente en la ficha ; el detalle de un Block Storage se distribuye en pestañas Métricas y Discos

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Selección de almacenamiento (creación y despliegue de máquina virtual, adición de disco, migración, replicación, clonación) : un clúster de almacenamiento (SDRS) de capacidad nula está atenuado y ya no es seleccionable
- Adición de disco : el resumen muestra el almacenamiento finalmente elegido
- Clonación de una máquina virtual : preselección del clúster de almacenamiento de la máquina de origen

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Adición de disco : preselección del Block Storage que aloja todos los discos de la máquina virtual
- Máquina virtual apagada o suspendida : una ayuda explica que no está asociada a ningún host, en el filtro por host de la lista y en la pestaña Información

### [VM Instances](/public_cloud/vm_instances)
- Tamaño de los discos : el tamaño máximo es el del tipo de almacenamiento y ya no está limitado a 2048 GiB

### [Red](/network/network_overview)
- Propagación de una red desde la pestaña Redes de la página de Cómputo (VMware, OpenIaaS) : las redes ya propagadas están atenuadas y ya no pueden ser seleccionadas

### [VPC](/network/vpc)
- Nuevo firewall VPC, en beta : activación desde el detalle de un VPC, con su estado mostrado en la lista de VPC y en el encabezado del VPC
- Firewall VPC : creación de grupos, de servicios y de políticas que autorizan los flujos, todo está denegado por defecto, con una vista topológica de las reglas y recorridos guiados
- Firewall VPC : estado de conectividad de cada IP estática y de cada adaptador de red, con señalización de las IP públicas facturadas pero inaccesibles
- Firewall VPC : permisos dedicados de lectura y de escritura, distintos de los del VPC
- Configuración del registro PTR (DNS inverso) de las IP públicas
- Mostrado del PTR de la IP pública asociada en la lista de IP estáticas de una red privada
- Posibilidad de eliminar la descripción de una IP pública

### [Object Storage](/storage/oss)
- Ficha de un bucket : ayudas y botones accesibles desde el teclado y nombrados para los lectores de pantalla
- Expiración de las versiones anteriores : la FAQ especifica el comportamiento cuando el versionado está suspendido

### [Bases de datos gestionadas](/databases_overview)
- Restauración de una instancia en una nueva instancia, a una fecha y una hora de su período de restauración, desde la tarjeta de Copia de seguridad de la pestaña Información ; la pestaña Copias de seguridad es eliminada

## v5.5.0 — 2026-11-30

### [Console — Organización](/console/iam/concepts)
- Lista de inquilinos : apertura de la consola desde un enlace explícito en una nueva pestaña
- Lista de inquilinos : acceso a la modificación de los productos haciendo clic en la fila de un inquilino activo
- Lista de inquilinos : reorganización del menú de acciones con Copiar el UUID, Modificar los productos y Conectarse al inquilino

### [Gestor de costes](/console/billing/concepts)
- Informe de consumo : selección de un mes entre los 24 últimos meses para evitar errores en los períodos que abarcan dos meses ; el primer día del mes, el informe se abre en el mes anterior

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Bloqueo de la eliminación del último host ESX de un clúster aún asociado a un clúster de almacenamiento, con indicación de los elementos a tratar

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- Posibilidad de solicitar la eliminación de un pool, con verificación de los prerequisitos y protección de los recursos durante la eliminación
- Señalización de las operaciones que requieren mover previamente los nodos VPC alojados en un pool

### [IaaS OpenSource — Copia de seguridad](/iaas_opensource)
- Restauración de un réplica : precarga de las redes a partir de las tarjetas de red de la máquina de origen
- Restauración PRA : posibilidad de conservar la IP estática VPC de la máquina de origen, con advertencia sobre el riesgo de conflicto si ambas máquinas funcionan simultáneamente

### [VM Instances](/public_cloud/vm_instances)
- Distinción entre una zona temporalmente no disponible por mantenimiento y un agotamiento de stock
- Importación de disco : posibilidad de conceder los accesos de Consola y VM Instances al bucket en un solo paso
- Importación de disco : reemplazo de la estimación del costo de almacenamiento por una información que explica que la capacidad real del disco no se conocerá hasta después de la importación

### [Bare Metal](/iaas_bare-metal)
- Acción Copiar el UUID accesible incluso sin permiso de gestión o de apertura de consola del servidor

### [Red](/network/network_overview)
- Mostrado de los servidores DNS y NTP de los accesos Internet Private Backbone, con posibilidad de copiar sus valores

### [VPC](/network/vpc)
- Mostrado de la ubicación de los nodos de los VPC dedicados, con su zona de disponibilidad y su pool
- Posibilidad de solicitar la migración de un nodo VPC a otro pool elegible
- Identificación de las IP estáticas compartidas entre una máquina OpenIaaS y su copia PRA

### [Object Storage](/storage/oss)
- Consulta y configuración de la expiración automática de las versiones anteriores de un bucket
- Acceso a los elementos eliminados y al historial de versiones cuando el versionado del bucket está suspendido

### [Marketplace](/marketplace)
- Despliegue VMware : conservación de la imagen seleccionada y de las asociaciones de red durante los idassí y vueltas en el asistente
- Despliegue OpenIaaS : mostrado de un error con posibilidad de reintentar cuando los detalles de una imagen no pueden ser cargados

## v5.4.0 — 2026-11-24

### [Métricas](/console/metrics/concepts)
- Gráficos de métricas : los umbrales de alerta se trazan ahora con líneas discontinuas

### [Bases de datos gestionadas](/databases_overview)
- Nuevo producto Bases de datos, en beta y disponible bajo activación : instancias administradas con sus bases, cuentas SQL, fuentes de red autorizadas, copias de seguridad, restauración y métricas

## v5.3.1 — 2026-11-23

### [VM Instances](/public_cloud/vm_instances)
- Actualización de la importación de disco según la familia de instancias

## v5.3.0 — 2026-11-23

### [Console](/console)
- Rediseño : acabados visuales de las modales, de los asistentes de creación de máquina virtual y del túnel de pedido
- Selectores de recursos : borrar la búsqueda con la cruz vuelve a mostrar toda la lista
- Guest tools : su estado se actualiza automáticamente después del inicio o el reinicio de una máquina virtual (VMware, OpenIaaS, VM Instances)

### [Console — Actividades](/console)
- Actividades : cronología más precisa de las acciones realizadas, ahora consultable desde el detalle de una actividad
- Cada usuario puede ahora consultar sus propias actividades y seguir su actualización en tiempo real, sin permiso especial ; el permiso activity_read permite consultar todas las actividades del inquilino

### [Gestor de costes](/console/billing/concepts)
- Informe de consumo : nueva presentación en tabla, con grupos plegables por producto, búsqueda y exportación CSV

### [Pedidos](/console/orders)
- Exportación CSV de la lista de pedidos, con las direcciones IP públicas entregadas como opción

### [Soporte](/console)
- Intervenciones : nueva presentación agrupada por día, con filtros por categoría y por estado, y la selección del período

### [Métricas](/console/metrics/concepts)
- Pestaña Máquinas virtuales : nueva subpestaña Gráficos (una curva por máquina virtual), con filtro de fechas y filtros por máquina virtual, host, clúster o pool (VMware, OpenIaaS)

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Adición de un disco : el clúster de datastores (SDRS) de la máquina virtual está preseleccionado
- Panel de control : el contador « VM con direcciones MAC duplicadas » cuenta las máquinas virtuales y no más sus tarjetas de red

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Panel de control : el contador « VM con direcciones MAC duplicadas » cuenta las máquinas virtuales y no más sus tarjetas de red

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- Cómputo : la lista de hosts puede ser ordenada por zona de disponibilidad
- Eliminación de un Block Storage : la consola exige que esté en mantenimiento y que otro Block Storage del pool permanezca activo
- Eliminación de un Block Storage : el botón Eliminar se activa en cuanto el nombre introducido coincide, sin salir del campo

### [VM Instances](/public_cloud/vm_instances)
- Posibilidad de importar un disco desde Object Storage ; si el bucket aún no autoriza el acceso de VM Instances, el asistente permite concederlo
- Pestaña Información : mostrado del estado de las guest tools
- Cuotas : las etiquetas especifican que la cuota se aplica dentro del límite del stock disponible, y que un agotamiento de stock puede ocurrir independientemente de su cuota
- Las pestañas de una máquina virtual están en el mismo orden en la lista y en el detalle
- Actualizar una máquina virtual recarga la pestaña mostrada (tarjetas de red o instantáneas)

### [VPC](/network/vpc)
- Pedido de VPC : la oferta « Compartido » sigue estando disponible, la oferta « Dedicado » requiere un entorno OpenIaaS

### [Object Storage](/storage/oss)
- Buckets privados o personalizados : posibilidad de conceder el acceso a la Consola y a VM Instances sin introducir sus direcciones IP
- Lista blanca de un bucket : las direcciones añadidas por la plataforma (acceso Cloud Temple, direcciones gestionadas) están agrupadas por origen, aparte de las que usted ha introducido

### [Marketplace](/marketplace)
- Creación de una máquina virtual desde el Marketplace : un mensaje recuerda cambiar la contraseña de la eventual cuenta predeterminada de la imagen, con un enlace a su ficha

## v5.2.0 — 2026-11-06

### [Console](/console)
- Lista de máquinas virtuales : el botón de apertura de la consola vuelve a aparecer directamente en cada fila, fuera del menú de acciones
- Consola de las máquinas virtuales : las acciones de la barra de herramientas están agrupadas detrás de un botón flotante, que se puede mover en la ventana
- Tarjetas de red (OpenIaaS, VM Instances) : el mensaje de desajuste de dirección IP nombra la red privada y, para una máquina apagada, indica que la dirección configurada será asignada por DHCP en el primer inicio
- Páginas de Cómputo y Almacenamiento (VMware, OpenIaaS) : el estado plegado o desplegado del menú de clústeres y pools está memorizado para cada página, y el menú plegado indica la selección actual al pasar el cursor
- Salida de mantenimiento de un datastore VMware o de un Block Storage OpenIaaS : bloqueada mientras una eliminación esté en curso en el recurso o uno de sus padres (clúster, pool, zona de disponibilidad)
- Filtro de fechas : un rango puede abarcar un solo día, ajustando las horas de inicio y fin
- Selector de inquilino : el inquilino actual está ahora listado y marcado « Actual »

### [Console — Actividades](/console)
- Registros : el filtro « Fecha de creación » es ahora idéntico en las pestañas Recientes y Archivadas y permite elegir las horas

### [Console — Notificaciones](/console)
- Posibilidad de ocultar las notificaciones de éxito, desde la notificación misma o desde el perfil de usuario

### [Soporte](/console)
- Incidentes : adición de la paginación

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Exportación CSV de las máquinas virtuales : nueva columna VLAN en las informaciones detalladas

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Modificación de los vCPU : el número de vCPU ya no puede superar el número de núcleos del host más pequeño del pool, y solo se proponen los valores de núcleos por socket compatibles

## v5.1.0 — 2026-10-30

### [Console](/console)
- Nuevo tema « Sistema », que sigue automáticamente el modo claro u oscuro del sistema operativo, aplicado por defecto cuando no se ha elegido ningún tema
- Copia del UUID desde el menú de acciones de cada fila de la lista de máquinas virtuales
- Banner de transferencias de archivos : barra de progreso ampliada, título y etiquetas adaptados al estado de las transferencias
- Exportación CSV de los gráficos : fechas en el formato del idioma de la consola

### [Console — Organización](/console/iam/concepts)
- Lista de inquilinos : el nombre de un inquilino en proceso de creación está ahora conservado después de una recarga de la página y mostrado a los otros propietarios de la organización

### [Gestor de costes](/console/billing/concepts)
- El informe de consumo se convierte en una pestaña del Gestor de costos, mostrado solo cuando el seguimiento de costos no está activado
- Mostrado del nombre comercial de los SKU en los gráficos, las tablas y el informe de consumo ; el nombre técnico sigue indicado en las tablas y el informe
- Filtros por producto, SKU e inquilino en el gráfico « Consumo mensual », aplicados automáticamente al hacer clic en una porción de un gráfico circular de la vista previa
- Colores asignados a cada producto, SKU e inquilino en lugar de a su posición en los gráficos : los filtros ya no modifican los colores
- Modo Comparar : la evolución en el período parte del primer mes consumido y señala los nuevos consumos

### [Pedidos](/console/orders)
- El menú Pedidos se ha movido debajo del Marketplace, después del Catálogo
- Selectores de tipos de pedido (zonas de disponibilidad, clústeres, datastores, pools, block storage, servidores y volúmenes Bare Metal) : mostrado del nombre comercial y de su descripción

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Migración entre clústeres : un fallo en la verificación de compatibilidad ya no muestra detalle técnico

### [VM Instances](/public_cloud/vm_instances)
- Mostrado del stock limitado en los tipos de almacenamiento, en la lista y, para el tipo seleccionado, directamente en el campo
- Tamaño de un disco : un exceso del máximo muestra ahora un error que explica la causa (límite del tipo de almacenamiento o cuota restante)

### [LLMaaS](/llmaas)
- Prueba de un modelo: los errores de envío, de transcripción y de micrófono muestran el mensaje del servicio o una etiqueta traducida, en lugar de un código técnico

## v5.0.0 — 2026-10-15

### [Console](/console)
- Nueva consola: rediseño completo de la interfaz, con un nuevo diseño y un tema oscuro
- Selección del tema claro u oscuro desde el perfil, con vistas previas
- Recorrido guiado de la nueva consola en el primer inicio de sesión
- Posibilidad de volver a la versión anterior de la consola desde la ventana « Novedades », mientras siga estando disponible
- Navegación: los productos están agrupados en una sola sección, el Marketplace se coloca bajo el Gestor de costos y « Public Cloud » se convierte en « VM Instances »
- Mención SecNumCloud en el encabezado de las páginas de los productos cualificados
- Los formularios de varios pasos ya no se cierran con un clic fuera de la ventana
- Nueva página de detalle de las máquinas virtuales VMware, OpenIaaS y VM Instances, que reúne información, consumo y últimas actividades
- Menú de acciones en cada fila de la lista de máquinas virtuales

### [Console — Actividades](/console)
- Detalle de actividades enriquecido con los recursos afectados a medida que avanzan

### [Gestor de costes](/console/billing/concepts)
- Diagramas circulares de la vista previa clicables para acceder directamente al detalle del consumo

### [Pedidos](/console/orders)
- Nueva presentación del detalle de un pedido

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Páginas de Cómputo y Almacenamiento rediseñadas: encabezado del clúster con su consumo y nuevas fichas de host y datastore

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- Páginas de Cómputo y Almacenamiento rediseñadas: encabezado del pool con su consumo y nuevas fichas de host, block storage y zona de disponibilidad

### [VM Instances](/public_cloud/vm_instances)
- La información de una máquina virtual permanece consultable durante una operación en curso

### [Object Storage](/storage/oss)
- Explorador de archivos rediseñado: árbol de directorios, panel de detalle, arrastrar y soltar y seguimiento de las transferencias en la lista
- Visualización y restauración de archivos eliminados en los buckets versionados

### [Bastion](/bastion)
- Botón « Copiar todo » para el YAML de despliegue en el detalle de una appliance

### [Marketplace](/marketplace)
- Ficha de un elemento del Marketplace: índice y columna derecha visibles durante el desplazamiento

## v4.53.2 — 2026-10-23

### [Console](/console)
- Mejoras técnicas menores

## v4.53.1 — 2026-10-15

### [Console](/console)
- Mejoras técnicas menores

## v4.53.0 — 2026-10-14

### [Console](/console)
- Protección de las transferencias de archivos en curso al expirar la sesión: interrupción de la redirección automática, mostrado del progreso y posibilidad de reconectarse en una nueva pestaña

### [Console — Organización](/console/iam/concepts)
- Eliminación de un tenant: la instrucción de confirmación ahora se muestra por encima del campo de entrada

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Posibilidad de solicitar el reinicio de un host ESX desde la lista de hosts

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- Posibilidad de solicitar el reinicio de un host XCP desde la lista de hosts, con un aviso de indisponibilidad del pool cuando el último host activo se ve afectado

### [VM Instances](/public_cloud/vm_instances)
- Mostrado de badges beta en las familias de instancias y las clases de almacenamiento afectadas
- Mostrado de indicadores de disponibilidad y stock bajo según la familia, la zona y el almacenamiento seleccionados, con desactivación de las opciones no disponibles
- Importación de un disco de datos VHD o VMDK desde el Object Storage del tenant, con selección del archivo y seguimiento del progreso
- Limitación a 8 tarjetas de red por máquina virtual, con indicación del límite durante la creación y el añadido de una tarjeta
- Mostrado del precio del almacenamiento y del costo estimado al añadir un disco, así como del costo tras la extensión
- Identificación de las máquinas virtuales en error por un estado dedicado y adición del filtro correspondiente
- Creación, restauración y cambio de la política de copia de seguridad de una máquina virtual: solo se proponen las políticas compatibles con la familia de instancia
- Restauración de una copia de seguridad: solo se proponen las familias de instancia hacia las que se puede restaurar la copia de seguridad

## v4.52.2 — 2026-10-09

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Posibilidad de desacoplar el último clúster de almacenamiento de un clúster de hipervisor

## v4.52.0 — 2026-10-06

### [IaaS VMware — Copia de seguridad](/iaas_vmware)
- Restauración de una máquina virtual cuyos discos están distribuidos en varios datastores: selección de un datastore de destino para cada datastore de origen

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Pestaña Snapshots: identificación del tipo de cada snapshot (manual, copia de seguridad, replicación, huérfano)
- Relocalización de una máquina virtual: posibilidad de conservar el host de origen para migrar solo el almacenamiento, ahora utilizable en un pool de un solo host

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- Host maestro: retirada de las acciones de mantenimiento e indicación del procedimiento a seguir para su eliminación (eliminación de su pool)
- Almacenamiento: puesta en mantenimiento y salida de mantenimiento de un Block Storage desde la consola

### [IaaS OpenSource — Copia de seguridad](/iaas_opensource)
- Informes de copia de seguridad: las ejecuciones de una política están ordenadas por fecha de inicio, de la más reciente a la más antigua

### [Marketplace](/marketplace)
- Despliegue de una imagen: precarga de la configuración cloud-init (user-data y configuración de red) proporcionada por la imagen, modificable antes del despliegue

## v4.51.0 — 2026-09-18

### [Console — Organización](/console/iam/concepts)
- Adición de una columna « Tipo » (SecNumCloud / Legacy) en la lista de tenants
- El favorito de un tenant ahora se indica por un badge « Favorito » en la lista de tenants

### [Identidad y acceso (IAM)](/console/iam)
- Aclaración del impacto de la reinscripción de un usuario: el modal de confirmación especifica que se enviará un nuevo correo electrónico de inscripción

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Envío de los atajos de teclado del sistema (Alt+Tab, ⌘, Échap…) hacia la consola de la máquina virtual en pantalla completa (API Keyboard Lock, navegador Chromium)

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Aclaración del aviso al mover un disco virtual: las máquinas virtuales asociadas ya no se anuncian como suspendidas, solo ciertas acciones están temporalmente no disponibles

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- Detalle de un pool: visualización y gestión de los Block Storage desde Compute, y de los hosts desde Storage (pestañas cruzadas)

## v4.50.0 — 2026-09-10

### [Console](/console)
- Actualización de las unidades de cuotas mostradas (GiB)

### [Console — Organización](/console/iam/concepts)
- Mostrado del seguimiento de preparación de un tenant en su creación

### [Pedidos](/console/orders)
- Adición del pedido de eliminación de una IP pública VPC
- Adición del pedido de eliminación de una IP Private Backbone

### [VPC](/network/vpc)
- Mostrado del estado de configuración y selección de IP estática en las operaciones de máquinas virtuales
- Posibilidad de elegir una red VPC y configurar en ella una IP estática en todos los formularios que requieren una configuración de red en una máquina virtual (creación, despliegue, migración, restauración, exportación)

## v4.49.3 — 2026-09-09

### [Bare Metal](/iaas_bare-metal)
- Adición de la columna « Fabric » en la pestaña de red de un servidor Bare Metal

## v4.49.1 — 2026-09-03

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- La acción « Asociar una IP pública » de la pestaña « Tarjetas de red » está deshabilitada cuando la gateway del VPC no está activada

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- La acción « Asociar una IP pública » de la pestaña « Tarjetas de red » está deshabilitada cuando la gateway del VPC no está activada

### [VM Instances](/public_cloud/vm_instances)
- La acción « Asociar una IP pública » de la pestaña « Tarjetas de red » está deshabilitada cuando la gateway del VPC no está activada

## v4.49.0 — 2026-08-31

### [Console](/console)
- Lanzamiento automático del tutorial de bienvenida en el primer inicio de sesión de un usuario
- Eliminación de las notificaciones de error al cargar el panel de control cuando los entornos no están aprovisionados

### [Console — Organización](/console/iam/concepts)
- Mostrado del precio de activación de un tenant en el modal de creación, en modo Organización

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Asociación y disociación de una IP pública desde la pestaña « Tarjetas de red » de una máquina virtual conectada a un VPC

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Mostrado del tipo de lámina en lugar de su descripción en la « Clase » de los clústeres

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- El número de vCPU propuesto al redimensionar una máquina virtual ahora está limitado por su capacidad máxima
- Asociación y disociación de una IP pública desde la pestaña « Tarjetas de red » de una máquina virtual conectada a un VPC

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- Mostrado del tipo de lámina en lugar de su descripción en la « Clase » de los pools

### [IaaS OpenSource — Copia de seguridad](/iaas_opensource)
- Mención en la restauración que especifica que la máquina virtual de origen no es reemplazada: se crea una nueva máquina virtual con fecha

### [VM Instances](/public_cloud/vm_instances)
- Ocultación de los campos y mensaje explícito cuando no hay almacenamiento disponible, al añadir y a la extensión de un disco
- Asociación y disociación de una IP pública desde la pestaña « Tarjetas de red » de una máquina virtual conectada a un VPC
- Posibilidad de elegir una plantilla personalizada (vCPU y RAM libres, dentro de los límites de la familia de instancia) en la creación, en la restauración y en el redimensionamiento de una VM Instance

### [Bare Metal](/iaas_bare-metal)
- Mostrado del tipo de lámina en lugar de su descripción en la « Clase » de los servidores Bare Metal

### [Red](/network/network_overview)
- Reserva de IP interco: bloqueo de las direcciones de red y de difusión, e indicador « Reservada » en las IP reservadas

### [VPC](/network/vpc)
- El botón « Nuevo VPC » de la lista ahora está deshabilitado cuando se alcanza el límite de VPC

## v4.48.0 — 2026-08-13

### [Console](/console)
- Mejora de la persistencia de la selección de idioma, ahora vinculada al perfil de usuario

### [Console — Organización](/console/iam/concepts)
- Los productos de un tenant ahora están agrupados según sean modificables, no desactivables o no disponibles, con el motivo del bloqueo

### [Gestor de costes](/console/billing/concepts)
- La sección Gestor de costos ya no aparece en el panel de control Organización cuando la organización no es elegible
- Mostrado de una tarjeta de error, en lugar de un costo nulo, cuando la recuperación de los consumos falla en el panel de control Organización
- Las filas de plan de soporte ahora están agrupadas bajo « Soporte » en el costo por tenant, en lugar de un tenant « Desconocido »

### [Pedidos](/console/orders)
- Mensaje explícito cuando no hay suficiente espacio disponible para un tipo de almacenamiento, al pedir una zona de disponibilidad o un pool

### [Soporte](/console)
- Las descripciones y los informes post-incidente ahora están formateados (markdown) en la página Incidentes
- Los mensajes globales de soporte ahora se muestran en modo Organización

### [VM Instances](/public_cloud/vm_instances)
- El costo estimado mostrado al crear una VM Instance ahora es mensual, sobre una base de 730 h/mes

### [VPC](/network/vpc)
- El nombre del VPC ahora se muestra antes del nombre de la red en los selectores de red
- El nombre del VPC ahora precede al nombre de la red en la pestaña Adaptadores de red de las máquinas virtuales
- Armonización de los colores de las etiquetas de tipo de VPC (compartido, dedicado) con los de las redes
- La opción VM Instances ahora está disponible desde el formulario de asociación de una IP estática
- Los adaptadores de red ya asociados a una IP estática ahora están deshabilitados en el formulario de asociación

### [Object Storage](/storage/oss)
- Selección del estilo de direccionamiento (path-style o virtual-hosted) al generar un enlace de compartición de un archivo
- Aviso en los buckets cuyo nombre no es compatible con DNS: solo el acceso path-style es posible

### [Marketplace](/marketplace)
- Solo las zonas de disponibilidad compatibles con la imagen seleccionada ahora se proponen durante el despliegue desde el Marketplace
- El precio de un producto del Marketplace desplegado como VM Instance ahora indica que se calcula según el CPU, la RAM y el almacenamiento

### [Housing (Colocation)](/housing)
- Adición de los tipos de interfaz 1000BASE-SX y 10GBASE-SR en la reserva de ubicación en colocación

## v4.47.0 — 2026-07-30

### [Console](/console)
- La documentación Swagger del módulo Pedidos ahora está disponible

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Durante el despliegue de una máquina virtual, solo se proponen los elementos desplegables del catálogo (OVF y plantillas de máquina virtual)

### [VM Instances](/public_cloud/vm_instances)
- El costo estimado (horario) ahora se muestra al crear una instancia, con el detalle por concepto (vCPU, RAM, discos)

### [VPC](/network/vpc)
- Al pedir un nuevo VPC, ahora puede elegir un despliegue en un entorno dedicado (su infraestructura OpenIaaS) o en un entorno compartido (sujeto a una suscripción al producto VM Instances)

### [Object Storage](/storage/oss)
- Las mayúsculas ahora se rechazan en el nombre de un bucket, de conformidad con las reglas de nomenclatura

### [Marketplace](/marketplace)
- Ahora puede desplegar una VM Instance (Public Cloud) directamente desde la ficha de un producto Marketplace

## 2026-07-27 — Bases de datos gestionadas (Preview)

### [MariaDB gestionado](/managed_mariadb)
- El modelo de despliegue Distributed se renombra MultiAZ
- Las plantillas de instancia ahora van hasta 6X-Large (32 vCPU y 128 Gio de memoria) y el almacenamiento extensible en caliente hasta 512 Gio
- Publicación de las recomendaciones de dimensionamiento que explican la calibración de los parámetros del motor, con un aviso sobre la activación de `performance_schema` por debajo de la plantilla X-Large
- La restauración en un punto en el tiempo ya no se ofrece: las copias de seguridad ahora se basan en las copias de seguridad físicas diarias y las exportaciones lógicas, sin archivado continuo de los registros de transacciones

### [PostgreSQL gestionado](/managed_postgresql)
- Nueva arquitectura basada en el operador de Kubernetes CloudNative-PG y el plugin de copia de seguridad Barman Cloud
- Tres modelos de despliegue: StandAlone en instancia única, Replica en tres instancias replicadas de forma asíncrona con conmutación automática, y Enterprise en tres instancias replicadas de forma síncrona en dos nodos como mínimo, la durabilidad está garantizada sin bloqueo en caso de indisponibilidad de un nodo
- Despliegue declarativo mediante recursos personalizados de Kubernetes, utilizable vía Terraform o Helm, y exportación nativa de las métricas hacia Prometheus

## v4.46.0 — 2026-07-24

### [Console — Organización](/console/iam/concepts)
- Ahora puede crear un tenant directamente desde la página Tenants, seleccionando los productos asociados

### [Console — Actividades](/console)
- Los registros de actividad ahora pueden filtrarse por módulo

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- La dirección IP pública se muestra ahora en la lista de interfaces de red de una máquina virtual conectada a un VPC
- Una pestaña « Salud » está ahora disponible en el detalle de una máquina virtual, accesible desde la lista

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Ahora puede solicitar una réplica VMware entre zonas de disponibilidad

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- La lista de interfaces de red de una máquina virtual conectada a un VPC muestra ahora la dirección IP pública
- Una pestaña « Salud » está ahora disponible en el detalle de una máquina virtual abierto desde la lista

### [VM Instances](/public_cloud/vm_instances)
- La dirección IP pública se muestra ahora en la lista de adaptadores de red de una instancia conectada a un VPC
- Una pestaña « Salud » está ahora disponible en el detalle de una instancia, accesible desde la lista

### [Housing (Colocation)](/housing)
- Los pedidos de Colocación están ahora disponibles: reserva de espacio, instalación y desinstalación de equipos
- Los pedidos de Colocación de intervención están ahora disponibles: acompañamiento técnico y smart hands
- Los pedidos de Colocación de cableado y descableado (CPE) están ahora disponibles
- Los pedidos de Colocación no soportados por la consola están ahora claramente señalados, con una invitación a contactar al soporte

## v4.45.5 — 2026-07-23

### [VM Instances](/public_cloud/vm_instances)
- La creación de una instancia se basa ahora en la selección de una imagen de sistema, que reemplaza a las plantillas

## v4.45.4 — 2026-07-22

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Durante la configuración de los núcleos por socket de una máquina virtual OpenIaaS, la topología del procesador (número de sockets y núcleos por socket) se muestra ahora explícitamente

### [LLMaaS](/llmaas)
- El monto mínimo de crédito LLMaaS ha cambiado; consulte el [catálogo tarifario oficial Cloud Temple](https://www.cloud-temple.com/nos-tarifs-publics/).

## v4.45.3 — 2026-07-21

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Durante el despliegue de una máquina virtual, un mensaje « Ninguna plantilla disponible » se muestra ahora cuando el catálogo está vacío

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Durante el despliegue de una máquina virtual, un mensaje « Ninguna plantilla disponible » se muestra ahora cuando el catálogo está vacío

## v4.45.2 — 2026-07-17

### [Console](/console)
- Mejoras técnicas menores

## v4.45.0 — 2026-07-10

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Durante una operación bloqueante, las máquinas virtuales muestran ahora un estado explícito: copia de seguridad, snapshot o restauración en curso
- La edición del CPU se adapta ahora a la opción de adición de CPU en caliente (CPU hot add) y al estado de la máquina virtual

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Durante una operación bloqueante, las máquinas virtuales muestran ahora un estado explícito (copia de seguridad, snapshot o restauración en curso)
- El detalle de una máquina virtual presenta ahora un resumen de uso (CPU, RAM, almacenamiento)

### [VM Instances](/public_cloud/vm_instances)
- Las instancias muestran ahora un estado explícito (copia de seguridad, snapshot o restauración en curso) durante una operación bloqueante
- Las métricas de uso instantáneo (CPU, RAM, almacenamiento) se muestran ahora para cada instancia
- La unicidad del nombre se controla ahora tanto en la creación como en la restauración de una instancia

### [Red](/network/network_overview)
- Durante un pedido que incluye una etapa de propagación, las nuevas redes solo se crean en la validación final del pedido

## v4.44.2 — 2026-07-03

### [VM Instances](/public_cloud/vm_instances)
- El tipo de red (backbone privado) se muestra ahora en los adaptadores de red de una instancia, incluso sin la funcionalidad VPC

## v4.44.1 — 2026-07-02

### [Console](/console)
- Mejoras técnicas menores

## v4.44.0 — 2026-07-02

### [Pedidos](/console/orders)
- Las acciones de aprovisionamiento de infraestructura tienen ahora en cuenta los roles de negocio (cómputo, red, VPC, bare metal…) en complemento de los derechos de pedido

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- El seguimiento del envío de archivos ISO y OVF ha sido mejorado y ahora es posible cancelar un envío en curso

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- El seguimiento del envío de archivos ISO y XVA ha sido mejorado y ahora es posible cancelar un envío en curso

### [VM Instances](/public_cloud/vm_instances)
- Los tamaños de disco ya no aceptan valores decimales, ya sea en la creación de una instancia como en la adición o extensión de un disco

### [VPC](/network/vpc)
- Desde la tarjeta de red de una máquina virtual vinculada a una red VPC, ahora accede directamente al VPC correspondiente (VMware, OpenIaaS y VM Instances)
- Algunos pedidos VPC pueden ahora realizarse en paralelo: adición de una pasarela durante la creación de una red privada (y viceversa), y varias eliminaciones simultáneas de redes privadas

## 2026-06-30 — API de métricas

### [Métricas](/console/metrics/concepts)
- Un token de acceso puede ahora verificar la disponibilidad del servicio de métricas a través del punto de API `HEAD /v1/configuration`

## v4.43.0 — 2026-06-30

### [Console](/console)
- Los selectores de red distinguen ahora visualmente las redes VPC y Backbone privado
- Un tutorial interactivo está ahora disponible en la página Usuarios

### [Console — Actividades](/console)
- Ahora puede consultar el detalle de una actividad desplegando su línea en las listas Recientes y Archivadas
- Cada actividad cuenta ahora con una página de detalle dedicada, accesible mediante enlace directo
- El detalle de una actividad es ahora accesible desde las notificaciones de éxito y de fallo
- Ahora puede consultar el JSON completo de una actividad, copiarlo o descargarlo
- La lista de actividades archivadas puede ahora ordenarse por fecha de creación

### [Pedidos](/console/orders)
- La visualización del progreso de un pedido ha sido rediseñada

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- El detalle de una máquina virtual se muestra ahora en una nueva vista
- Durante la modificación en caliente, la coherencia entre CPU y núcleos por socket se controla: se muestran advertencias y los valores no válidos no se aceptan

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Ahora puede solicitar la eliminación de un entorno IaaS

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Una nueva vista de detalle está disponible para las máquinas virtuales
- Ahora puede filtrar la lista de máquinas virtuales por zona de disponibilidad (AZ)

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- La página de un Storage Repository muestra ahora la fecha de toma del snapshot de un disco

### [VM Instances](/public_cloud/vm_instances)
- El detalle de una instancia se muestra en una nueva vista
- El botón « Iniciar una copia de seguridad ahora » está ahora deshabilitado cuando la copia de seguridad no está disponible

### [VPC](/network/vpc)
- La descripción de la dirección IP pública se muestra ahora al asociarla a una red privada

### [Object Storage](/storage/oss)
- Ahora puede agregar una descripción a las direcciones IP autorizadas (whitelist) de un bucket

## v4.42.0 — 2026-06-22

### [Console](/console)
- La sección « Privacidad » ha sido actualizada

### [Object Storage](/storage/oss)
- La disponibilidad del certificado TLS wildcard para el acceso S3 en host-style se indica ahora
- Ahora puede subir un archivo a S3 desde una URL prefirmada
- Ahora puede activar el versionado en un bucket
- Ahora puede gestionar las versiones de un archivo

## v4.41.1 — 2026-06-11

### [Pedidos](/console/orders)
- El máximo disponible al solicitar un Block Storage ha sido actualizado

## v4.41.0 — 2026-06-08

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Los mensajes relacionados con los inventarios son ahora más precisos al solicitar hipervisores o aumentar la RAM de un clúster

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Al agregar un disco existente a una máquina virtual, el UUID del disco se muestra ahora cuando varios discos tienen el mismo nombre

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- Una advertencia se muestra ahora al solicitar la actualización del host maestro de un pool

### [VPC](/network/vpc)
- La solicitud de un VPC requiere ahora que una zona de disponibilidad OpenIaaS esté desplegada

## 2026-06-06 — Servidor MCP de la Console

- Recurso de ayuda para la autenticación que describe la obtención de un token de acceso personal y el formato de encabezado esperado; los errores de autenticación indican ahora la causa y el procedimiento a seguir
- Cambio de configuración con impacto: la URL de la API indicada en la configuración del servidor debe ahora incluir el segmento `/api`, a actualizar antes del despliegue de esta versión bajo pena de errores 404. La URL se controla al inicio y la infraestructura de claves públicas privadas está soportada

## 2026-06-05 — Servidor MCP de la Console

- Consulta del nombre y la versión del servidor desplegado

## v4.40.0 — 2026-06-02

### [Console](/console)
- Un recorrido de bienvenida interactivo está ahora disponible

### [Console — Organización](/console/iam/concepts)
- El gestor de costos está ahora disponible en la vista de organización
- La vista de organización cuenta ahora con una visualización dedicada

### [Pedidos](/console/orders)
- La etapa de red ya no aparece en los pedidos cuando solo el producto VPC está activado

### [Soporte](/console)
- Los planes y los contactos de soporte han sido actualizados

### [Tickets de soporte](/console)
- Las funcionalidades de infogestión han sido retiradas de los tickets de soporte

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Las funcionalidades de la biblioteca de contenido público han sido retiradas

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- El valor predeterminado de la etapa CloudInit ha sido actualizado para los despliegues OpenIaaS desde la Marketplace
- El envío de caracteres especiales desde el portapapeles de la consola de una máquina virtual ha sido mejorado

### [Red](/network/network_overview)
- Ahora puede eliminar la descripción de una dirección IP
- Ahora puede completar el campo `description` al crear una red virtual
- Ahora puede completar el campo `description` al modificar una red virtual

### [VPC](/network/vpc)
- La descripción de una IP flotante VPC se muestra ahora
- Ahora puede modificar la descripción de una IP flotante VPC

## 2026-05-25 — Servidor MCP de la Console

- Cada denegación de permiso indica ahora el producto correspondiente y el nombre exacto del permiso a activar en el token de acceso personal

## 2026-05-24 — Servidor MCP de la Console

- Gestión del soporte desde un agente: lista y detalle de tickets, creación, comentario, cierre, consulta de mantenimientos planificados y sus categorías, incidentes del tenant e incidentes de la plataforma
- Opción de destrucción después del inicio en el despliegue desde la Marketplace
- Recorrido guiado de despliegue de una máquina virtual Linux
- Recursos consultables directamente: glosario de términos IaaS OpenSource, topología de un pool que reúne hosts, depósitos de almacenamiento, redes e indicadores en una sola lectura, y catálogo Marketplace filtrado en IaaS OpenSource

## 2026-05-23 — Servidor MCP de la Console

- Recorrido del catálogo Marketplace con filtros, y fichas técnicas IaaS OpenSource (XVA) y VMware (OVF) detallando procesadores, memoria, discos y nombres exactos de las interfaces de red
- Despliegue de una máquina virtual IaaS OpenSource desde un elemento del catálogo, idempotente por nombre
- Control del suministro de energía de las máquinas virtuales IaaS OpenSource — encendido, apagado, reinicio, pausa, suspensión y reanudación — idempotente por estado
- Seguimiento de operaciones largas a través de las actividades

## 2026-05-22 — Servidor MCP de la Console

- Consulta extendida de IaaS OpenSource: pools, hosts, máquinas virtuales, snapshots, adaptadores de red con detección de direcciones MAC duplicadas, discos virtuales y estado de replicación, todas estas operaciones siendo de solo lectura
- Filtros aplicables en el servidor sobre el conjunto de estas listas

## v4.39.2 — 2026-05-22

### [Red](/network/network_overview)
- Ahora puede eliminar el registro PTR de una dirección IP pública o de una dirección IP de interconexión

## v4.39.1 — 2026-05-20

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Las reglas de nombramiento de los snapshots de máquina virtual han sido modificadas

### [Bare Metal](/iaas_bare-metal)
- Ahora puede modificar la descripción de una lámina

### [Red](/network/network_overview)
- Ahora puede modificar el registro PTR de una dirección IP de interconexión

## v4.39.0 — 2026-04-23

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Los discos existentes se muestran ahora al agregar un nuevo disco
- Durante el movimiento (vMotion) de una máquina virtual en modo « solo recurso de cómputo », ahora es posible elegir un clúster

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Los discos existentes se muestran ahora al agregar un nuevo disco

### [VM Instances](/public_cloud/vm_instances)
- La lista de VM Instances puede ahora exportarse en formato CSV
- La visualización de la frecuencia de una política de copia de seguridad ha sido revisada

### [Bare Metal](/iaas_bare-metal)
- La selección de redes es ahora obligatoria durante la propagación de una red en un Bare Metal

## 2026-04-20 — Bases de datos gestionadas (Preview)

### [MariaDB gestionado](/managed_mariadb)
- Publicación de los parámetros del motor asociados a cada plantilla de instancia: `innodb_buffer_pool_size`, `innodb_buffer_pool_instances`, `max_allowed_packet` y `table_open_cache`
- Revisión de las plantillas de instancia: el límite se reduce a 3X-Large (8 vCPU y 32 Gio de memoria) y el almacenamiento máximo extensible en caliente pasa de 512 Gio a 128 Gio

### [PostgreSQL gestionado](/managed_postgresql)
- Publicación de los parámetros del motor asociados a cada plantilla de instancia: `shared_buffers`, `effective_cache_size`, `work_mem` y `max_connections`
- Revisión de las plantillas de instancia: el límite se reduce a 3X-Large (8 vCPU y 32 Gio de memoria) y el almacenamiento máximo extensible en caliente pasa de 512 Gio a 128 Gio

## v4.38.1 — 2026-04-18

### [VM Instances](/public_cloud/vm_instances)
- Las redes propuestas se filtran ahora tanto en la creación de una instancia como en la modificación de un adaptador de red

## v4.38.0 — 2026-04-17

### [Identidad y acceso (IAM)](/console/iam)
- Seis nuevos permisos están disponibles: `billing_read`, `vpc_read`, `vpc_write`, `public_cloud_vm_instances_read`, `public_cloud_vm_instances_management` y `public_cloud_vm_instances_console_access`
- El nombre del producto correspondiente aparece ahora al inicio de la descripción de cada permiso

### [Gestor de costes](/console/billing/concepts)
- La interfaz del gestor de costos ha sido mejorada
- La unidad mostrada en los gráficos de consumo ha sido actualizada

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Durante el despliegue de una máquina virtual, la etapa de selección de una imagen del Marketplace ha sido revisada

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Ahora puede alternar la vista de la página de catálogo entre cuadrícula y tabla
- El paso de selección de una imagen de Marketplace durante el despliegue de una máquina virtual ha sido actualizado

### [VM Instances](/public_cloud/vm_instances)
- El panel de control muestra ahora el uso de las cuotas de VM Instances
- Una nueva página presenta la lista de las VM Instances
- Ahora puede crear una nueva instancia
- Ahora puede consultar y gestionar los discos, los adaptadores de red y las instantáneas de una instancia
- Ahora puede actualizar las capacidades de una instancia y modificar su estado
- Ahora puede acceder a la consola de una instancia

### [LLMaaS](/llmaas)
- La visualización de los precios en la vista de consumo y el formulario de recarga de crédito han sido actualizados

## 2026-04-15 — Bases de datos gestionadas (Preview)

### [MariaDB gestionado](/managed_mariadb)
- Apertura en Preview de MariaDB Administrado: modelos StandAlone y Distributed en clúster de tres nodos detrás de un proxy, almacenamiento replicado en tres zonas de disponibilidad y compromiso de disponibilidad del 99,9 %

### [PostgreSQL gestionado](/managed_postgresql)
- Apertura en Preview de PostgreSQL Administrado: modelos StandAlone y Distributed en clúster de tres nodos detrás de un proxy, replicación síncrona multi-zona sin pérdida de datos y restauración en un punto en el tiempo

## v4.37.0 — 2026-04-02

### [Gestor de costes](/console/billing/concepts)
- Adición del monto previsto en la página de consumo para el gráfico y la tendencia
- Mejora visual cuando hay un error o demasiado pocos datos en el consumo del mes en curso

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Mejora del formulario para desplegar una máquina virtual desde un elemento del catálogo
- Adición de la posibilidad de cambiar el tipo de visualización (cuadrícula o tabla) desde la página de catálogo

## v4.36.0 — 2026-03-27

### [Console](/console)
- Actualización de los gráficos de métricas y consumo

### [Gestor de costes](/console/billing/concepts)
- Adición de la página del gestor de costos
- Posibilidad de visualizar los costos del mes en curso
- Posibilidad de visualizar los costos en un intervalo de fechas y comparar las tendencias

### [Pedidos](/console/orders)
- Bloqueo del desprovisionamiento de un clúster de hipervisores cuando un clúster de almacenamiento está adjunto

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- Adición de filtros y órdenes en la lista de discos desde los detalles de un Block Storage

### [VPC](/network/vpc)
- Mejora de la interfaz en la carga de datos en los formularios

## v4.35.4 — 2026-03-18

### [Console](/console)
- Mejora de la reconexión a los websockets

### [Soporte](/console)
- Adición de una solución de respaldo para la creación de un ticket de soporte cuando los websockets están desconectados

## v4.35.3 — 2026-03-17

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Actualización de la recuperación de los discos durante la carga de los réplicas desde la pestaña Replicación

## v4.35.0 — 2026-03-11

### [Pedidos](/console/orders)
- Adición de la orden de eliminación de un mapeo cpool/spool
- Adición de la orden de desprovisionamiento de red privada VPC
- Modificaciones en la orden de desprovisionamiento de un volumen Bare Metal, es posible ordenar la eliminación desde la lista de volúmenes
- Adición de la orden de eliminación de mapeo de volumen Bare Metal
- Adición de la orden de desprovisionamiento de VPC
- Bloqueo del desprovisionamiento de un datastore si es el último de un clúster de datastore

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Posibilidad de añadir un límite de RAM en una máquina virtual

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Actualización del multi vMotion de VMware para permitir mover las VMs de un clúster a otro

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- Adición de la posibilidad de actualizar un host
- Visualización de la información de las actualizaciones de un host

### [Red](/network/network_overview)
- Desactivación del botón de eliminación de propagación de red cuando no hay ninguna propagación entregada

### [LLMaaS](/llmaas)
- Visualización del consumo agrupado por tipo de tokens

## v4.34.0 — 2026-02-18

### [Console](/console)
- Actualización mayor del motor de renderizado de la aplicación
- Los menús VMware y OpenIaaS no se muestran cuando solo el módulo de métricas está activado

### [Métricas](/console/metrics/concepts)
- Posibilidad de exportar en CSV desde las páginas de Métricas VMware y OpenIaaS

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Durante un desplazamiento de máquina virtual no es posible seleccionar el mismo host de destino que el host actual de la máquina virtual
- Adición del botón 'Nuevo catálogo' en la página Catálogo VMware

## 2026-02-04 — Servidor MCP de la Console

- Consulta de los modelos de máquinas virtuales, de las redes, de los hosts y de los depósitos de almacenamiento IaaS OpenSource

## 2026-02-03 — Servidor MCP de la Console

- Puesta a disposición del servidor MCP (Model Context Protocol) de la Consola, autenticado mediante token de acceso personal
- Consulta y control de las máquinas virtuales VMware desde un agente: lista, detalle, centros de datos virtuales, encendido y apagado

## v4.33.0 — 2026-01-21

### [Pedidos](/console/orders)
- Adición de la orden de eliminación de una propagación de red en OpenIaaS

### [Métricas](/console/metrics/concepts)
- Adición de filtros para las páginas de métricas VMware y OpenIaaS

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Adición de la página de métricas 'Máquinas Virtuales'
- Adición de la página de detalles de las métricas para cada VM

## v4.32.0 — 2026-01-14

### [Soporte](/console)
- Actualización del modal de cierre de un ticket de soporte

### [IaaS VMware — Copia de seguridad](/iaas_vmware)
- Durante la asignación de una política de copia de seguridad en un disco, ahora se propone inventariar el disco si no es reconocido por la solución de copia de seguridad

### [Bare Metal](/iaas_bare-metal)
- La eliminación de un volumen BFS en un Bare Metal está ahora bloqueada, el volumen será eliminado en la eliminación del Bare Metal
- Durante la orden de un Bare Metal, el primer volumen es ahora renombrado 'volumen BFS'

## v4.31.0 — 2026-01-07

### [IaaS VMware — Copia de seguridad](/iaas_vmware)
- Actualización de las explicaciones de info-burbuja sobre las opciones disponibles durante la restauración de una máquina virtual

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Las instantáneas vinculadas a las políticas de copia de seguridad son ahora visibles
- Visualización del Host vinculado a la ubicación de almacenamiento de un ISO durante la carga y desde la página de catálogo

### [Object Storage](/storage/oss)
- Visualización de una tarjeta explicativa desde la pestaña MPU incompletos cuando la IP de la Consola no está autorizada impidiendo la visualización de la pestaña

### [Marketplace](/marketplace)
- Visualización de la tarjeta de error durante el acceso a una página de la marketplace que no existe

## v4.30.1 — 2025-12-16

### [Console](/console)
- Mejora de la visualización de errores vacíos mostrando por defecto el estado HTTP devuelto

## v4.30.0 — 2025-12-12

### [VPC](/network/vpc)
- Posibilidad de asociar una IP estática a una dirección MAC personalizada

### [LLMaaS](/llmaas)
- En las métricas de consumo, filtrado de las series que tienen valores en 0

## v4.29.0 — 2025-12-09

### [VPC](/network/vpc)
- Mejora de la sincronización de las acciones en las páginas VPCs
- Adición de la asociación de una IP estática a una IP pública desde la lista de IPs estáticas

### [Almacenamiento](/storage/oss)
- Adición de los MPU incompletos desde la página de un bucket
- Posibilidad de eliminar un MPU incompleto

## v4.28.0 — 2025-11-21

### [Console](/console)
- Adición de la posibilidad de mostrar mensajes de información globales visibles en toda la aplicación

### [Pedidos](/console/orders)
- Posibilidad de ordenar una adición de crédito LLMaaS para el tenant
- Posibilidad de ordenar un VPC
- Posibilidad de ordenar una red privada en un VPC
- Posibilidad de ordenar una IP pública para el producto VPC
- Posibilidad de activar la gateway para un VPC
- Adición de la posibilidad de ordenar la eliminación de un tenant

### [Métricas](/console/metrics/concepts)
- Mejora de la visualización de los tooltips en los gráficos de métricas: ahora es posible hacer clic en un punto para fijar el tooltip y consultar el conjunto de datos

### [Red](/network/network_overview)
- Agrupación de las páginas Redes e Internet bajo un producto único: Backbone privado
- Adición de la gestión del registro PTR durante la modificación de una IP pública
- Bloqueo de la compartición para ciertos tipos de redes

### [VPC](/network/vpc)
- Integración del producto VPC
- Adición de una página que lista los VPC
- Adición de una página Detalles de un VPC
- Posibilidad de gestionar las redes privadas, las IPs públicas y la gateway de un VPC
- Posibilidad de asociar una IP estática de una red privada VPC a un adaptador de red VMware o OpenIaaS
- Posibilidad de asociar una IP estática con una IP pública de un VPC

### [LLMaaS](/llmaas)
- Adición de una pestaña de Facturación en la página LLMaaS para los tenants con el prepago activado
- Visualización del crédito restante para los tenants en modo prepago, en el panel de control y desde la pestaña de Facturación

## v4.27.0 — 2025-11-12

### [Pedidos](/console/orders)
- Adición de una verificación sobre el stock disponible durante la orden de recursos
- Adición de un filtro por tipo de orden y por producto en la lista de órdenes

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Mejora de la consola de las máquinas virtuales. Mejor gestión de teclado, y adición de un portapapeles

### [IaaS VMware — Copia de seguridad](/iaas_vmware)
- Adición de una alerta en el panel de control para los VSnap de copia de seguridad SPP que tienen una ocupación demasiado alta

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Mejora de la consola de las máquinas virtuales. Mejor gestión de teclado, y adición de un portapapeles

### [Marketplace](/marketplace)
- Adición de la posibilidad de mostrar los detalles técnicos de una imagen

## v4.26.5 — 2025-11-04

### [Console](/console)
- Mejora del tamaño de los gráficos del panel de control durante el redimensionamiento de la ventana

## v4.26.3 — 2025-10-31

### [Métricas](/console/metrics/concepts)
- Modificación del nombre de las exportaciones de métricas presentadas en los gráficos

## v4.26.0 — 2025-10-22

### [Console](/console)
- Adición de un botón para copiar el UUID del ámbito actual desde el perfil de usuario
- Rediseño completo del Panel de control
- Adición de una reconexión automática al seguimiento de actividades cuando la conexión se interrumpe

### [Pedidos](/console/orders)
- Actualización de los formularios de orden para añadirlos a las diferentes páginas correspondientes (ejemplo nuevo Datastore desde la página Almacenamiento)

### [Soporte](/console)
- Adición de la dirección de correo electrónico de la persona que cerró el ticket en la calificación del ticket de soporte

### [Métricas](/console/metrics/concepts)
- Rediseño de la recuperación de las métricas VMware, la URL de la página es ahora /iaas/metrics
- Adición de una pestaña de métricas de infraestructura VMware en el cómputo
- Adición de una pestaña de métricas de infraestructura VMware en el Almacenamiento
- Adición de una página de métricas para OpenIaaS
- Adición de una pestaña de métricas de infraestructura OpenIaaS en el cómputo
- Adición de una pestaña de métricas de infraestructura OpenIaaS en el Almacenamiento

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Adición de las nuevas claves extra_config (guestinfo.metadata, guestinfo.metadata.encoding, guestinfo.userdata, guestinfo.userdata.encoding)
- Bloqueo de la selección de un hostcluster sin host activo
- Durante la creación de una máquina virtual VMware la selección del vCenter se hace ahora en función de la zona de disponibilidad seleccionada
- Adición de límites en los nombres y descripciones durante la carga de un archivo en VMware

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Durante la adición de un disco OpenIaaS, los almacenamientos que no pertenecen al Pool de la máquina virtual son ahora filtrados
- Durante una instantánea, la opción para capturar la memoria está ahora desmarcada por defecto

### [IaaS OpenSource — Copia de seguridad](/iaas_opensource)
- Adición de la posibilidad de ejecutar una copia de seguridad desde la pestaña de copias de seguridad de una máquina virtual OpenIaaS

### [Red](/network/network_overview)
- Eliminación de la restricción que impedía la selección de varios tipos de redes en la página de redes virtuales

### [Object Storage](/storage/oss)
- Optimización de la recuperación de los archivos de un bucket

### [PaaS OpenShift](/paas_openshift)
- Adición de una página que lista los clústeres OpenShift
- Adición de una página de detalles de un clúster OpenShift

### [Marketplace](/marketplace)
- Adición de un filtro por UUID y posibilidad de copiar el UUID de un elemento

## v4.25.0 — 2025-10-16

### [Marketplace](/marketplace)
- Actualización del uso de la configuración avanzada y de las propiedades OVF durante el despliegue de una máquina virtual VMware

## v4.24.0 — 2025-09-24

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Posibilidad de desplegar una imagen de máquina virtual desde la lista de máquinas virtuales

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Posibilidad de desplegar una imagen de máquina virtual desde la lista de máquinas virtuales

### [Red](/network/network_overview)
- Adición de una validación para bloquear la eliminación de la compartición de una red si la red está propagada en otro Tenant

### [Marketplace](/marketplace)
- Adición del producto Marketplace
- Adición de una página que lista las soluciones disponibles en el catálogo
- Adición de una página para consultar los detalles de una solución
- Posibilidad de desplegar una imagen de máquina virtual en un entorno OpenIaaS o VMware desde los detalles de una solución
- Posibilidad de contactar a un socio para una solución de servicios administrados

## v4.23.0 — 2025-09-12

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Adición del soporte de 4 nuevos valores extra-configs

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- No mostrar la alerta HA en las VMs concernidas cuando el ISO local no está montado
- Durante la adición o el redimensionamiento de un disco, indicar si el SR vinculado está utilizado para una configuración de replicación

### [IaaS OpenSource — Copia de seguridad](/iaas_opensource)
- Adición del nombre de la AZ en el informe de copia de seguridad

### [Object Storage](/storage/oss)
- Actualización de la información concerniente al ciclo de vida de un bucket

### [LLMaaS](/llmaas)
- Adición del producto LLMaaS
- Adición de la lista de los modelos disponibles
- Adición de la lista de las claves API con posibilidad de crearlas
- Adición del consumo por modelos y por claves
- Adición de los detalles de un modelo
- Posibilidad de probar un modelo

## v4.22.1 — 2025-09-10

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Modificación de las alertas concernientes a la configuración del formato de disco elegido, durante un vMotion que incluye almacenamiento

## v4.22.0 — 2025-09-02

### [Pedidos](/console/orders)
- Adición de la orden de eliminación de propagación de red desde la página de todas las órdenes, el conjunto de órdenes disponibles son ahora accesibles desde esta página

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Actualización de las condiciones sobre el cambio del formato de disco durante el desplazamiento de una máquina virtual y adición de información sobre el formato del disco actual durante una configuración por disco

## v4.21.0 — 2025-08-22

### [Console](/console)
- Actualización de la visualización cuando no se ha creado/provisionado ningún dato o cuando se produce un error durante la obtención de información.

### [Soporte](/console)
- Apertura de las modales de soporte con el servicio asociado preseleccionado
- Adición de una insignia en el menú y la barra de navegación cuando un ticket de soporte requiere una respuesta

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Adición de la posibilidad de exportar en CSV la lista de réplicas VMware
- Mejora del control deslizante de selección de RAM en ciertos pedidos
- Adición de la gestión de las opciones Static differed and immediate para vMotion

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Bloqueo de la eliminación de un cluster no vacío o con hosts/datastores no en mantenimiento

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Adición de la posibilidad de exportar en CSV la lista de réplicas OpenIaaS y las políticas asociadas
- Adición de precisiones sobre las herramientas utilizadas por las máquinas virtuales (pvDrivers, managementAgent y tools)
- Adición de verificaciones para la alta disponibilidad (HA)

### [Red](/network/network_overview)
- Modificación de la selección de una dirección IPv4 con una lista disponible

## v4.20.0 — 2025-07-29

### [Pedidos](/console/orders)
- Adición de información sobre los stocks limitados y en ruptura de los recursos de cálculo al realizar un pedido de una nueva zona de disponibilidad

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Adición de una opción VMware Tools para sincronizar la hora con el host
- Actualización de las condiciones sobre el cifrado de una máquina virtual

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Retirada de la información de última ejecución de las políticas de replicación que provocaba lentitudes
- Gestión del TX checksumming para los adaptadores de red
- Adición de una advertencia sobre la replicación OpenIaaS si el número de AZ es inferior a 2
- Adición de la alta disponibilidad (HA) para los pools y máquinas virtuales

## v4.19.0 — 2025-07-24

### [Pedidos](/console/orders)
- Actualización del pedido de IPs públicas con la posibilidad de pedir un prefijo IPv6
- Actualización de la visualización de los pedidos disponibles cuando no hay ningún entorno aprovisionado

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Adición de un filtro de replicación en la lista de máquinas virtuales
- Actualización de la modal de creación de una máquina virtual

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Adición de un filtro de replicación en la lista de máquinas virtuales

### [Red](/network/network_overview)
- Actualización de la página Internet con la adición de la gestión de IPv6

## v4.18.0 — 2025-07-15

### [Console](/console)
- Actualización de la visualización cuando no hay datos creados/aprovisionados o cuando se produce un error al obtener información.

### [Pedidos](/console/orders)
- Actualización de las etapas de internet al realizar un pedido de una nueva zona de disponibilidad o de un nuevo pool

### [Soporte](/console)
- Adición de un servicio de seguridad para cada producto al crear un ticket de soporte

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Adición de un enlace de un ISO montado en un controlador hacia el elemento correspondiente en el catálogo

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Adición de una página Replicación OpenIaaS con la lista de réplicas y las políticas de replicación
- Posibilidad de añadir y eliminar una configuración de replicación a una máquina virtual OpenIaaS
- Posibilidad de crear y eliminar una política de replicación
- Posibilidad de restaurar un réplica
- Posibilidad de exportar las máquinas virtuales en formato CSV.

## v4.17.0 — 2025-06-20

### [Pedidos](/console/orders)
- Posibilidad de pedir un Pool OpenIaaS
- Posibilidad de pedir la asociación de un volumen existente a un Bare Metal existente desde la página de un Bare Metal, desde la página de un volumen y desde la página de pedidos

### [Soporte](/console)
- Posibilidad de eliminar un archivo en un ticket de soporte
- La descripción sobre la satisfacción al cierre de un ticket ahora es opcional

## v4.16.0 — 2025-06-04

### [Console](/console)
- Adición de las traducciones en inglés en la página de informes de consumo del menú de pedidos

### [Pedidos](/console/orders)
- Posibilidad de pedir el aumento de tamaño de un volumen bare metal
- Posibilidad de pedir el aumento de tamaño de un Block Storage OpenIaaS

### [Soporte](/console)
- Rediseño de la creación de un ticket de soporte
- Interpretación del markdown en un ticket de soporte y actualización del orden de visualización de los comentarios
- Adición de un feedback al cierre de un ticket de soporte
- Actualización de la visualización de los pictogramas según el impacto de un incidente global

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Adición de una opción para conservar la configuración de una máquina virtual durante una restauración en Producción en el cluster de origen

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Adición de un mensaje de advertencia en caso de falta de espacio en disco en un Block Storage (90% utilizado) y aviso durante los pedidos

### [Object Storage](/storage/oss)
- Adición de la descripción de los roles S3 durante la asignación en un bucket

## v4.15.1 — 2025-05-27

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Visualización de un error cuando una red está mal configurada en un adaptador de red de una máquina virtual, impidiendo también el inicio de la máquina virtual

## v4.15.0 — 2025-05-13

### [Console](/console)
- Ajuste de las unidades visualizadas en los recursos de infraestructura: GiB (Gibibyte) en lugar de GB (Gigabyte)

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Posibilidad de mover un disco OpenIaaS
- Posibilidad de conectar y desconectar un disco OpenIaaS
- Visualización del estado conectado/desconectado de un disco
- Posibilidad de copiar el UUID de un disco, red virtual o snapshot
- Posibilidad de elegir el nombre de una máquina virtual durante un despliegue de archivo XVA
- Adición de la posibilidad de asignar una política de copia de seguridad al momento de iniciar una máquina virtual si no tiene ninguna.

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- Adición de acciones disponibles en un disco desde un Block Storage

### [Bare Metal](/iaas_bare-metal)
- Adición de las direcciones MAC en la tabla de interfaces de un Bare Metal
- Adición de una página sobre los detalles de un volumen Bare Metal

## v4.14.0 — 2025-04-28

### [Console](/console)
- Posibilidad de fijar páginas en el menú
- Actualización del renderizado de las documentaciones API

### [Pedidos](/console/orders)
- Posibilidad de pedir la eliminación de un Block Storage OpenIaaS
- Posibilidad de pedir la adición de un Block Storage a un Pool OpenIaaS
- Posibilidad de pedir la eliminación de un Host OpenIaaS
- Adición de la información del producto concernido en la lista de pedidos
- Posibilidad de pedir la adición de un Host a un pool OpenIaaS

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Posibilidad de poner un Host en mantenimiento
- Posibilidad de editar la descripción de un modelo
- Posibilidad de elegir un Host al inicio de una máquina virtual
- Adición de una regla de unicidad en el nombre de las máquinas virtuales OpenIaaS

## v4.13.0 — 2025-04-08

### [Console](/console)
- Adición de estadísticas e información de contacto en la página Soporte

### [Pedidos](/console/orders)
- Rediseño de la visualización de los detalles de un pedido
- Rediseño de la visualización de las opciones de pedidos
- Actualización de la visualización para pedir el primer baremetal cuando no hay ninguno
- Actualización del pedido de un Bare Metal con la selección de la propagación de las redes en las interfaces del Bare Metal
- Posibilidad de propagar un VLAN en un Bare Metal
- Posibilidad de añadir un volumen a un baremetal
- Posibilidad de desaprovisionar un volumen de un Bare Metal
- Posibilidad de desaprovisionar un Bare Metal

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Adición de un botón copiar UUID en las redes y catálogos VMware

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Adición de un botón copiar UUID en las redes y catálogos OpenIaaS
- Adición de un botón copiar UUID en un Bare Metal

### [Bare Metal](/iaas_bare-metal)
- Adición de la visualización de las interfaces de red y las redes que están propagadas en un baremetal
- Adición de las acciones encender, reiniciar y apagar un baremetal

### [Red](/network/network_overview)
- Posibilidad de visualizar las propagaciones en un Bare Metal de una red

## v4.12.0 — 2025-03-25

### [Console](/console)
- Posibilidad de eliminar una IP whitelist desde la página de acceso

### Etiquetas
- Adición de las etiquetas en las máquinas virtuales OpenIaaS

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Actualización de la recuperación de las recomendaciones API sobre las reglas de afinidad/anti-afinidad de un HostCluster

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Visualización de la importación de un XVA OpenIaaS en la lista de descargas
- Posibilidad de adjuntar un disco existente a una máquina virtual
- Posibilidad de desadjuntar un disco existente de una máquina virtual

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- Actualización de la visualización de los discos de un Block Storage OpenIaaS

## v4.11.3 — 2025-03-21

### [Object Storage](/storage/oss)
- Actualización del mensaje de error durante el acceso a los archivos de un bucket Object Storage

## v4.11.1 — 2025-03-12

### [Pedidos](/console/orders)
- Actualización de los nombres de las zonas de disponibilidad durante un pedido
- Modificación del mínimo de datastore durante el pedido de un datastoreCluster

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Cuando el campo label de hostCluster y datastoreCluster se modifica en vacío, el nombre técnico se aplicará por defecto

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Cuando el campo label de los pools se modifica en vacío, el nombre técnico se aplicará por defecto
- Adición de una burbuja informativa en la página catálogo y durante la importación ISO para indicar que el XVA es compatible durante la creación de una máquina virtual

## v4.11.0 — 2025-03-10

### [Pedidos](/console/orders)
- Actualización de los tipos de redes autorizados durante la creación de una AZ
- Actualización de los recursos mínimos a aprovisionar durante el pedido de una nueva zona de disponibilidad

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Visualización del nombre de la máquina virtual en la pestaña de la consola para VMware

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Adición de la gestión de las etiquetas en los datastore cluster y host cluster VMware

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Permitir el despliegue de una máquina virtual mediante importación XVA para OpenIaaS
- Adición de la gestión de las etiquetas en los pools OpenIaaS
- Visualización del nombre de la máquina virtual en la pestaña de la consola para OpenIaaS

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- Actualización de las informaciones CPU de los hosts y pools OpenIaaS

### [Bare Metal](/iaas_bare-metal)
- Adición de los IOPS/TO en los volúmenes baremetal

## v4.10.0 — 2025-03-04

### [Console](/console)
- Actualización de los enlaces hacia la nueva documentación pública

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Adición de una alerta para informar a los usuarios en caso de duplicado de direcciones MAC en la lista de máquinas virtuales y durante la creación o modificación de adaptadores de red
- Adición de una opción para forzar el apagado o el reinicio de una máquina virtual
- La memoria ya no se incluirá por defecto durante un snapshot si la máquina virtual no está encendida
- Posibilidad de renombrar y redimensionar un disco
- Adición de la eliminación de los ISO y modelos desde la página catálogo
- Adición de la posibilidad de eliminar el disco de configuración 'Cloud Init' durante el despliegue de una máquina virtual

## v4.9.1 — 2025-02-27

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Posibilidad de editar un adaptador de red en una máquina virtual encendida

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Adición de restricciones sobre los caracteres autorizados en los nombres de las máquinas virtuales OpenIaaS

## v4.9.0 — 2025-02-21

### [Console](/console)
- Hacer clicables los nombres en las tablas cuando existe una página relacionada
- Mejorar la apertura de las consolas para evitar la apertura de varias pestañas si hay varias ventanas abiertas en la misma página
- Mostrar un error durante la apertura de una consola si el navegador no autoriza las redirecciones en la aplicación

### [Métricas](/console/metrics/concepts)
- Visualización de la unidad de la RAM en la página de salud de las máquinas virtuales

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Bloqueo de la creación de una máquina virtual si el espacio en los Block Storage seleccionados no es suficiente
- Vaciar las direcciones MAC por defecto durante la creación de una máquina virtual OpenIaaS

### [Almacenamiento](/storage/oss)
- Posibilidad de copiar en el portapapeles un punto de terminación S3

## v4.8.0 — 2025-02-14

### [Pedidos](/console/orders)
- Adición del pedido de propagación de una red en Pools OpenIaaS
- Adición de los pedidos de propagación de red en la página de todos los pedidos

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Visualización del número de discos asignados y disponibles por controlador en una máquina virtual
- Actualización de las condiciones sobre el número de discos posibles a añadir en controladores SCSI Para Virtual en función de la versión de hardware de la máquina virtual

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Posibilidad de añadir opciones Cloud Init a la creación de una máquina virtual OpenIaaS
- Visualización de los discos en la página de un Block Storage
- Posibilidad de actualizar la configuración del boot firmware de una máquina virtual OpenIaaS
- Posibilidad de clonar una máquina virtual OpenIaaS

### [Red](/network/network_overview)
- Actualización de la visualización de las propagaciones de una red y adición de propagaciones OpenIaaS
- Actualización de la creación de una red y posibilidad de propagar la red en la infraestructura OpenIaaS desde su creación

## v4.7.0 — 2025-02-03

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- La exportación en OVF está bloqueada cuando la máquina virtual está cifrada

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Visualización de las relaciones datastores clusters y host clusters en las páginas Cálculo y Almacenamiento

### [IaaS VMware — Copia de seguridad](/iaas_vmware)
- Modificación de la opción de inicio después de la restauración para un entorno SecNumCloud durante la restauración en modo clon o producción en un host o cluster alternativo

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Adición de los botones montar y desmontar un ISO OpenIaaS en la barra de acciones de una máquina virtual

### [Red](/network/network_overview)
- Mejora de la visualización de las propagaciones de las redes cuando hay solicitudes de eliminación de propagaciones en curso

## v4.6.0 — 2025-01-30

### [Console](/console)
- Retirada de los caracteres visualizados durante la autocompletación al añadir observadores a la creación de un ticket de soporte
- Actualización de la visualización del menú y de las páginas disponibles para las ofertas VMware y OpenIaaS en un nuevo entorno sin zonas de disponibilidad aprovisionadas

### [Console — Notificaciones](/console)
- Actualización de la visualización de las suscripciones a las notificaciones desde la página de perfil

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Adición de la posibilidad de cifrar una máquina virtual

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Adición de la exportación en modelo de una máquina virtual

## v4.5.0 — 2025-01-17

### [Console](/console)
- Adición de la descripción en la creación y visualización de las whitelists
- Posibilidad de modificar la descripción de una whitelist

### [Pedidos](/console/orders)
- Adición de un pedido de nueva Zona de Disponibilidad OpenIaaS
- Adición de un pedido para Bare Metal
- Vincular un clúster de hipervisores a un clúster de almacenamiento

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Mostrar el tamaño restante entre paréntesis en los árboles de selección de almacenamiento

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Adición del peor caso de asignación de memoria en un hostCluster VMware

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Adición de la carga ISO en los catálogos OpenIaaS
- Adición del desplazamiento de las máquinas virtuales OpenIaaS
- Posibilidad de elegir los discos y redes al crear una máquina virtual OpenIaaS

### [Bare Metal](/iaas_bare-metal)
- Adición de una página que lista los Bare Metal
- Adición de una página que lista los volúmenes Bare Metal
- Adición de una página con los detalles de un Bare Metal
- Adición de la posibilidad de abrir una consola Bare Metal

## v4.4.0 — 2025-01-13

### [Console](/console)
- Modificaciones técnicas realizadas durante el proceso de autenticación

## v4.3.0 — 2024-12-19

### [Console — Actividades](/console)
- Adición de los enlaces "acceder al recurso" en las actividades relacionadas con XOA y Object-Storage

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Adición de las etiquetas y la IP de la máquina virtual en la exportación CSV de las máquinas virtuales

### [IaaS VMware — Copia de seguridad](/iaas_vmware)
- Ofrecer exportar únicamente los elementos filtrados en la exportación CSV de los informes de copia de seguridad en la subpestaña de máquinas virtuales

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- Adición de las plantillas de VM XOA desde la página de catálogos

### [Object Storage](/storage/oss)
- Posibilidad de crear y restablecer la clave de acceso global desde las cuentas de almacenamiento

## v4.2.0 — 2024-12-10

### [Console](/console)
- Adición de redirecciones hacia la página de estado

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Los elementos ya presentes en 'Mi catálogo' siguen mostrándose en 'Catálogo público'
- Adición de redirecciones en los componentes citados en un elemento del catálogo VMware
- Actualización de la visualización de la RAM en un clúster de hipervisores
- Eliminación de la opción de replicar automáticamente los nuevos discos que causaba errores
- Adición de validaciones en la replicación de una máquina virtual
- Adición de nuevas configuraciones adicionales PCIPassthru desde la configuración avanzada de una máquina virtual para la gestión de GPU
- Posibilidad de añadir un controlador PCI en las máquinas virtuales

### [IaaS VMware — Infraestructura](/iaas_vmware)
- Visualización de las recomendaciones y fallos DRS desde un clúster de hipervisores
- Nuevo estado en los hipervisores y datastores cuando una solicitud de mantenimiento está en curso
- Adición de la información sobre el GPU de un hipervisor

### [IaaS VMware — Copia de seguridad](/iaas_vmware)
- Eliminación de varias opciones de copia de seguridad no funcionales en máquinas virtuales en modo de prueba

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Adición de una página de copia de seguridad para la sección de copias de seguridad OpenIaas que lista los errores, las políticas, los informes de copias de seguridad y permite la recuperación de máquinas virtuales eliminadas

### [IaaS OpenSource — Infraestructura](/iaas_opensource)
- Adición de una página para listar las zonas de disponibilidad OpenIaas
- Adición de una página de almacenamiento para la sección OpenIaas
- Adición de una página de cómputo para la sección OpenIaas

### [Housing (Colocation)](/housing)
- Modificación de la información mostrada desde la página de dispositivos

## v4.1.1 — 2024-11-18

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Mejora de la edición de la memoria, la conversión se realiza hacia la unidad con el último valor entero
- Durante una instantánea, el botón para guardar la RAM se desactiva cuando la máquina virtual está apagada
- Cuando varias máquinas virtuales están desplegadas, la lista de discos no se muestra de inmediato

### [IaaS VMware — Copia de seguridad](/iaas_vmware)
- Adición del botón de exportación CSV en la pestaña de máquinas virtuales de la página de informes de copia de seguridad

## v4.1.0 — 2024-11-13

### [Console](/console)
- Posibilidad de enviar un archivo durante un feedback

### [Identidad y acceso (IAM)](/console/iam)
- Desactivación de la posibilidad de eliminar un propietario

### [Pedidos](/console/orders)
- Adición de la gestión de adición, eliminación y edición de un datastore desde la página de pedidos
- Adición de la posibilidad de eliminar un Host

### [IaaS VMware — Máquinas virtuales](/iaas_vmware)
- Adición de las actividades de instantáneas en la pestaña de instantáneas de una VM
- Visualización del tamaño real de las máquinas virtuales en la exportación CSV

### [IaaS VMware — Infraestructura](/iaas_vmware)
- En las páginas de cómputo y almacenamiento, el filtro por zonas de disponibilidad se aplica también a las pestañas de clúster
- Visualización de los porcentajes de uso en las barras de consumo (CPU / RAM / Almacenamiento)

### [IaaS OpenSource — Máquinas virtuales](/iaas_opensource)
- Adición de una validación sobre la presencia de políticas de copia de seguridad en la opción de inicio automático
- Adición de una opción para forzar el apagado/reinicio de las máquinas virtuales sin guest-tools instalados
- Mejora del mensaje de ejecución de una política OpenIaas en una máquina virtual específica

### [Bastion](/bastion)
- Adición de una validación en el campo Host de un equipo

## v4.0.3 — 2024-11-04

### [Console](/console)
- Mejoras y correcciones relacionadas con el nuevo diseño

## v4.0.2 — 2024-10-30

### [Console](/console)
- Mejoras y correcciones relacionadas con el nuevo diseño

## v4.0.1 — 2024-10-25

### [Console](/console)
- Mejoras y correcciones relacionadas con el nuevo diseño

## v4.0.0 — 2024-10-18

### [Console](/console)
- Nuevo diseño de la Consola
- Rediseño de las páginas de infraestructura y copia de seguridad

---

:::info[Historial anterior]

El historial completo de las versiones anteriores a v4.0 (v1.0 a v3.38.1, de febrero de 2019 a octubre de 2024) está disponible en el [historial Git](https://github.com/Cloud-Temple/docs) del proyecto.

:::
