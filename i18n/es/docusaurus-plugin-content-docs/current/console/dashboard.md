---
title: Personalizar el panel de control
---

import vueEnsemble from '@site/docs/console/images/dashboard_vue_ensemble.png'
import personnaliser from '@site/docs/console/images/dashboard_personnaliser.jpg'
import catalogue from '@site/docs/console/images/dashboard_catalogue.jpg'
import reglages from '@site/docs/console/images/dashboard_reglages_carte.jpg'
import onglets from '@site/docs/console/images/dashboard_onglets.jpg'
import alertesSelection from '@site/docs/console/images/dashboard_alertes_selection.jpg'
import consommation from '@site/docs/console/images/dashboard_consommation_options.jpg'
import commandes from '@site/docs/console/images/dashboard_commandes_options.jpg'
import compteurs from '@site/docs/console/images/dashboard_compteurs.jpg'
import activite from '@site/docs/console/images/dashboard_activite_options.jpg'

El panel de control de la Consola Cloud Temple reúne la información de su tenant en forma de **tarjetas**: alertas, consumo, cuotas, actividad, soporte y recursos. Puede elegir las tarjetas que se muestran, ajustar su contenido y distribuirlas en pestañas.

<img src={vueEnsemble} alt="Vue d'ensemble d'un tableau de bord personnalisé en mode clair : onglet Exploitation avec les cartes Quotas, Occupation de l'infrastructure, Support et Incidents ; valeurs masquées" />

*Ejemplo de disposición personalizada en la pestaña Explotación. Los valores de los contadores y de los indicadores están ocultos para esta ilustración.*

Esta página describe el panel de control de un **tenant**. La [vista de organización](./console_quickstart.md#vista-de-organización) posee su propio panel de control.

## Acceder al panel de control

1. Conéctese a la Consola y [elija su tenant de trabajo](./onboarding.md#elegir-su-tenant-de-trabajo).
2. Abra **Panel de control** en la navegación.

La disposición inicial presenta **Mis alertas**, **Consumo**, **Mis pedidos** y **Actividad de las últimas 24 h**, según los servicios y los permisos disponibles. Utilice el botón **Actualizar** en la parte superior de la página para recargar los datos.

:::info[Un contenido adaptado a sus accesos]
El catálogo de tarjetas y la información propuesta dependen de los productos activados en el tenant, de los recursos disponibles y de sus permisos. Personalizar el panel de control no otorga ningún derecho adicional sobre los servicios.
:::

## Añadir y ajustar una tarjeta

<img src={personnaliser} alt="Bouton Personnaliser et bouton de rafraîchissement du tableau de bord" />

1. Haga clic en **Personalizar** en la parte superior de la página.
2. Haga clic en **Añadir una tarjeta** en la cuadrícula.
3. En el **Catálogo de tarjetas**, haga clic en **Añadir** junto al tipo deseado.
4. Ajuste la tarjeta en el panel que se abre a la derecha de la página.
5. Haga clic en **Terminar** para salir de la personalización.

<img src={catalogue} alt="Extrait du catalogue proposant les cartes Alertes, Consommation, Quotas, Occupation, Support, Incidents et Interventions" style={{maxWidth: 380}} />

Un mismo tipo de tarjeta puede añadirse varias veces con ajustes diferentes. Puede, por ejemplo, crear una tarjeta de alertas críticas y otra para el conjunto de las alertas, o separar los pedidos abiertos de los pedidos cerrados.

En modo de personalización, el botón de configuración sobre cada tarjeta permite reabrir sus ajustes. Los cambios se aplican a medida que se realizan. Cerrar el panel devuelve a la cuadrícula sin anular las modificaciones.

### Nombre, ancho y densidad

- **Nombre de la tarjeta**: escriba un título de 60 caracteres como máximo en su encabezado o en el panel de configuración. Borre el título personalizado para recuperar el del tipo de tarjeta.
- **Ancho**: elija el número de columnas ocupadas o estire el borde derecho de la tarjeta. La cuadrícula tiene hasta cuatro columnas, según el ancho de la pantalla.
- **Densidad**: elija **Compacta** o **Cómoda** para adaptar la presentación de las cifras, de los indicadores y de las listas.

La altura sigue al contenido. Las tarjetas **Mis pedidos** y **Actividad de las últimas 24 h** permiten también elegir una altura de **4, 6 o 10 líneas**.

<img src={reglages} alt="Réglages d'une carte : nom, largeur de une à quatre colonnes et densité compacte ou confortable" style={{maxWidth: 380}} />

### Desplazar o eliminar una tarjeta

En una pantalla que permite el desplazamiento, arrastre la tarjeta por su asa o su encabezado hacia la ubicación deseada. En una pantalla estrecha, las tarjetas se apilan y las posibilidades de ancho y de desplazamiento se adaptan al espacio disponible.

Para eliminar una tarjeta, haga clic en su papelera y confirme. El botón **Cancelar** del mensaje mostrado permite revertir esta eliminación durante unos segundos. Se refiere a la última acción reversible y no constituye un historial de todas sus modificaciones. También puede añadir de nuevo este tipo de tarjeta desde el catálogo.

Eliminar una tarjeta modifica únicamente su panel de control: los recursos que presenta siguen disponibles en las páginas de los servicios.

## Distribuir las tarjetas en pestañas

Las pestañas permiten agrupar las tarjetas por uso, por ejemplo para el seguimiento de las alertas, del consumo o de las operaciones. El panel de control puede contener hasta **ocho pestañas**.

1. Active **Personalizar**.
2. Haga clic en **Distribuir en pestañas** para crear una segunda pestaña. El botón **+** de la barra permite luego añadir otras.
3. Seleccione una pestaña y utilice su lápiz para renombrarla.
4. Para mover una tarjeta a otra pestaña, elija la **Pestaña** de destino en su configuración. También puede soltar la tarjeta sobre la pestaña de destino mediante arrastrar y soltar.
5. Haga clic en **Terminar**.

<img src={onglets} alt="Onglets Principal et Infrastructure, avec les commandes de renommage, suppression, ajout d'onglet et ajout de carte" />

La papelera de la pestaña seleccionada permite eliminarla tras confirmación, junto con las tarjetas que contiene. La última pestaña no puede eliminarse. Cuando la disposición no contiene más que una pestaña, la barra de pestañas desaparece tras la personalización.

## Elegir la información a mostrar

| Tarjeta | Información mostrada | Ajustes específicos |
| --- | --- | --- |
| **Mis alertas** | Alertas de los recursos y servicios accesibles. | Alertas supervisadas, agrupadas por producto; nivel mínimo **Atención** o **Crítico**; visualización **Lista** o **Por dominio**. |
| **Consumo** | Consumo del mes en curso o evolución mensual, con acceso al gestor de costes. | Período, previsión de fin de mes, comparación con el mes anterior; historial de 3, 6 o 12 meses, o duración automática según el ancho; distribución por producto o total. |
| **Cuotas** | Utilización de las cuotas para los productos que exponen esta información. | Productos a mostrar. |
| **Ocupación de la infraestructura** | Tasa de ocupación de CPU, RAM y almacenamiento de las infraestructuras VMware y OpenIaaS, cuando las métricas son accesibles. | Productos a mostrar. |
| **Soporte** | Tickets abiertos, respuestas y validaciones pendientes, incidentes de soporte. | Contadores a mostrar. |
| **Incidentes** | Incidentes abiertos en el tenant e incidentes compartidos. | Contadores a mostrar. |
| **Intervenciones** | Intervenciones en curso y programadas. | Contadores a mostrar. |
| **Mis pedidos** | Últimos pedidos abiertos o cerrados y su estado. | Estado, productos y número de líneas. |
| **Actividad de las últimas 24 h** | Actividades creadas durante las últimas 24 horas, con su estado y la información de progreso o de fallo disponible. | Todas las actividades o solo los fallos; número de líneas. |
| **Mis recursos** | Contadores de recursos de los productos accesibles. | Contadores a mostrar, agrupados por producto. |

### Leer las alertas

En la configuración de **Mis alertas**, marque las alertas a supervisar. Cada producto puede desplegarse para seleccionar las alertas una por una; su casilla permite seleccionar o deseleccionar todo el grupo. Puede así supervisar las máquinas virtuales en error sin mostrar todas las alertas del producto.

<img src={alertesSelection} alt="Sélection des alertes surveillées, avec le groupe VM Instances déplié" style={{maxWidth: 380}} />

El nivel **Atención** incluye las advertencias y las alertas críticas; el nivel **Crítico** conserva solo las alertas críticas. Con este último nivel, la configuración solo propone las alertas susceptibles de ser críticas.

La visualización **Por dominio** agrupa las alertas. Según el dominio, un clic abre directamente la página correspondiente o filtra la lista en la tarjeta. **Mostrar todo** elimina este filtro. Las alertas que disponen de un enlace permiten acceder a la página correspondiente.

Un mensaje **Ninguna alerta en curso** se refiere únicamente a las alertas supervisadas y a los datos accesibles. Si una carga falla, la tarjeta señala los dominios afectados: este error no debe interpretarse como una ausencia de alertas.

### Interpretar el consumo, las cuotas y la ocupación

- **Consumo**: elija **Mes en curso** para un resumen, o **Varios meses** para seguir la evolución. Active la información de previsión de fin de mes y de comparación con el mes anterior según su necesidad. Para el historial, elija una duración automática según el ancho de la tarjeta, o fije 3, 6 o 12 meses, y luego una visualización **Por producto** o **Total**. La previsión es una estimación. Para consultar el detalle, abra el [Gestor de costes](./billing/concepts.md).
- **Cuotas**: los indicadores representan la utilización de los límites del producto. Para VM Instances, la cuota máxima sigue sujeta al stock disponible.
- **Ocupación de la infraestructura**: las cifras corresponden al último valor disponible, promediado sobre los hosts y los espacios de almacenamiento. Describen la ocupación de la infraestructura, y no la tasa de utilización de una cuota. Una medida ausente o en error aparece como no disponible, no como una ocupación nula.

<img src={consommation} alt="Options de consommation : période, informations complémentaires et durée de l'historique" style={{maxWidth: 380}} />

Para las tarjetas **Cuotas** y **Ocupación de la infraestructura**, marque los productos deseados en la configuración. Dos tarjetas separadas pueden servir para comparar los productos, con un título propio para cada una.

### Seleccionar los contadores

Las tarjetas **Soporte**, **Incidentes**, **Intervenciones** y **Mis recursos** proponen una lista de contadores a marcar. Para los recursos, despliegue el producto para elegir cada contador, o utilice la casilla del producto para seleccionar el grupo. Por ejemplo, una tarjeta puede mostrar las máquinas virtuales VMware y otra las zonas de disponibilidad.

<img src={compteurs} alt="Choix des compteurs de ressources, avec les machines virtuelles et les zones de disponibilité VMware" style={{maxWidth: 380}} />

### Filtrar los pedidos

En **Mis pedidos**, elija el estado **Abierto** o **Cerrado**, los productos a seguir y el número de líneas a mostrar. Añada dos tarjetas si desea conservar las dos vistas lado a lado. El enlace **Ver todo** da acceso a la página completa de los pedidos.

<img src={commandes} alt="Paramètres des commandes : hauteur de 4, 6 ou 10 lignes, densité et statut ouvert ou fermé" style={{maxWidth: 380}} />

### Consultar las actividades

Elija **Todas** o **Solo fallos** en la configuración, y luego 4, 6 o 10 líneas según el espacio deseado.

<img src={activite} alt="Paramètres de la carte Activité des dernières 24 h : hauteur, densité et filtre des échecs" style={{maxWidth: 380}} />

Cuando la tarjeta está ajustada en **Todas**, los filtros **Todas**, **Fallos** y **En curso** permiten elegir las actividades listadas. Haga clic en una actividad para consultar su detalle.

El ámbito es el de sus permisos sobre el registro de actividades. Cuando está limitado a sus operaciones, la tarjeta muestra **Solo sus actividades**. Para un historial más amplio, utilice la página [Registros](./console_quickstart.md#registro---seguimiento-de-las-actividades).

### Ejemplos de organización

- **Explotación**: una pestaña con las alertas críticas a ancho completo, las actividades en fallo y las intervenciones programadas.
- **Capacidad**: una pestaña que agrupa las cuotas, la ocupación de la infraestructura y los contadores de recursos, con una tarjeta por producto si es necesario.
- **Seguimiento de costes y solicitudes**: una pestaña con el historial de consumo sobre 12 meses, los pedidos abiertos y los tickets pendientes de respuesta.

Estos ejemplos se componen con las tarjetas disponibles para su usuario. No son modelos para importar: añada las tarjetas y sus filtros desde el catálogo.

## Guardar y recuperar su disposición

La disposición, las pestañas y los ajustes de las tarjetas son propios de **su usuario y del tenant seleccionado**. Se guardan automáticamente durante la personalización. Tras haber realizado sus modificaciones, haga clic en **Terminar** y verifique el mensaje que confirma el guardado.

Una disposición guardada puede recuperarse con la misma cuenta en el mismo tenant desde otro navegador o dispositivo. Los otros usuarios conservan su propia disposición. Cada tenant posee sus ajustes.

:::warning[Si el guardado falla]
Un mensaje indica que las modificaciones no han podido guardarse y no están, por el momento, conservadas más que en este navegador. Entonces no están garantizadas en otro dispositivo. Si el panel de control se señala como demasiado voluminoso, elimine algunas tarjetas o contadores.
:::

En la próxima apertura, la Consola intenta recuperar los cambios conservados localmente. Si otra disposición ha sido guardada entre tanto en otro dispositivo, reemplaza los cambios locales no guardados; un mensaje le informa de ello.

## Volver a la disposición inicial

En modo **Personalizar**, haga clic en **Restablecer**. Esta acción restablece la disposición inicial y sus tarjetas, según sus accesos, reemplazando sus pestañas y ajustes personalizados. El botón **Cancelar** del mensaje de confirmación permite volver a la disposición anterior mientras este mensaje esté mostrado.

## Comprender un estado vacío o un error

| Mensaje o situación | Acción posible |
| --- | --- |
| Una tarjeta no aparece en el catálogo. | Verifique los productos activados en el tenant y sus permisos junto a su administrador. |
| **Nada que mostrar** en una tarjeta. | Abra su configuración y seleccione la información a presentar. |
| Ninguna actividad, pedido o alerta. | Verifique el período, el estado y los filtros elegidos. Un resultado vacío es distinto de un error de carga. |
| Algunos datos no han podido cargarse. | Utilice el botón de nuevo intento de la tarjeta, cuando se propone, o **Actualizar** en la parte superior de la página. |
| **Su panel de control está vacío**. | Haga clic en **Personalizar** para añadir tarjetas o restablecer la disposición. |

Si un error persiste, [contacte al soporte](./console_quickstart.md#acceso-al-soporte-técnico) especificando la tarjeta afectada y el mensaje mostrado.
