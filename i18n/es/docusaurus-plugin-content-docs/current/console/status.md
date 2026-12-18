---
title: Operaciones planificadas y gestión de incidentes
---
import shivaInterventionMenu01 from '@site/docs/console/images/shiva_intervention_menu01.png'
import shivaInterventionMenu03 from '@site/docs/console/images/shiva_intervention_menu03.png'
import shivaInterventionMenu04 from '@site/docs/console/images/shiva_intervention_menu04.png'
import shivaInterventionMenu05 from '@site/docs/console/images/shiva_intervention_menu05.png'
import consoleIncidentsAcces from '@site/docs/console/images/console_incidents_acces.jpg'
import shivaIncident_002 from '@site/docs/console/images/shiva_incident_002.png'
import shivaIncident_003 from '@site/docs/console/images/shiva_incident_003.png'
import shivaIncident_004 from '@site/docs/console/images/shiva_incident_004.png'
import shivaIncident_005 from '@site/docs/console/images/shiva_incident_005.png'
import shivaIncident_006 from '@site/docs/console/images/shiva_incident_006.png'

Al igual que cualquier plataforma de infraestructura Cloud, la plataforma Cloud Temple está sujeta a trabajos y mantenimiento de hardware y software de forma regular.

## Acceso a las operaciones e incidentes en curso

El icono de seguimiento de operaciones permite visualizar las operaciones planificadas en la infraestructura Cloud Temple así como los incidentes abiertos en el tenant. Este icono es accesible en la barra de iconos en la parte superior izquierda de la pantalla y tiene la forma de un icono __'Herramientas'__

<img src={shivaInterventionMenu01} />

Este icono tiene como objetivo proporcionar una visibilidad sobre las intervenciones planificadas, en curso y terminadas y/o los incidentes en el tenant.

Cuando hay intervenciones y/o incidentes en curso, aparece un número sobre el icono.

Al hacer clic en visualización rápida, encontrará las intervenciones en curso. También es posible hacer clic en __'Todas las intervenciones'__ o __'Todos los incidentes e informes del tenant'__ para mostrar más detalles.

<img src={shivaInterventionMenu03} />

## Seguimiento de las intervenciones planificadas

La página Intervenciones está compuesta por dos pestañas. La primera pestaña permite visualizar las intervenciones previstas para los próximos 60 días y las intervenciones en curso.

<img src={shivaInterventionMenu04} />

Las intervenciones terminadas, por su parte, son visibles en la segunda pestaña 'Terminado'. Las intervenciones terminadas se conservan y son accesibles durante 60 días en el pasado, permitiendo un seguimiento completo del historial de las operaciones de mantenimiento.

<img src={shivaInterventionMenu05} />

El acceso a esta información requiere para el perfil del usuario el permiso '__intervention_read__'.

## Gestión de incidentes

Se deben distinguir dos tipos de incidentes: los incidentes globales, que afectan al conjunto del sistema, y los incidentes específicos de un ámbito de cliente, que impactan únicamente los recursos o servicios asociados a un cliente particular.

### Incidentes globales

La recuperación de la información sobre los incidentes globales no requiere ningún permiso particular. Una franja roja se muestra desde la conexión a la consola para alertar de la presencia de un incidente global en curso de resolución. El usuario tiene la posibilidad de ocultar temporalmente esta franja durante su sesión, pero esta reaparecerá en cada nueva conexión o al actualizar la página, mientras el incidente siga sin resolver.

El icono de alerta en la franja superior da acceso a la información sobre los incidentes globales.

<img src={consoleIncidentsAcces} alt="Icône d'alerte des incidents globaux dans le bandeau supérieur" />

Un botón __'Más información'__ redirige a la página pública de seguimiento de incidentes, permitiendo acceder a información adicional sobre el incidente en curso:

<img src={shivaIncident_002} />

Es posible obtener los informes de los incidentes globales. El acceso a estos informes requiere el permiso específico '__incident_management__'. Los informes de incidentes globales se archivan y son accesibles durante 60 días después de su resolución, garantizando una trazabilidad completa de los eventos del sistema.

A continuación se muestra un ejemplo de la pestaña que muestra estos informes:

<img src={shivaIncident_003} />

### Incidentes en un ámbito de cliente

La visibilidad de los incidentes específicos de un ámbito de cliente requiere el permiso __incident_read__. Estos incidentes están representados por un icono dedicado, acompañado de una insignia roja que indica el número de incidentes en curso.

El icono es clicable, permitiendo listar los tickets asociados a los incidentes. Cada ticket incluye un enlace hacia los detalles del incidente, ofreciendo la posibilidad de seguir el avance de su resolución. Los incidentes resueltos y sus informes (CRs) permanecen consultables durante 60 días, permitiendo un análisis retrospectivo y un seguimiento de las acciones correctivas implementadas.

<img src={shivaIncident_004} />

Para consultar los detalles de un incidente, es necesario ser el autor del ticket de incidente o disponer del permiso __support_management__.

### Gestión de las notificaciones

Con el objetivo de informar rápidamente a los usuarios en caso de un nuevo incidente, se ha implementado un sistema de notificaciones por correo electrónico. Desde su perfil de usuario, una pestaña titulada '*Mis suscripciones*' permite a los usuarios suscribirse a las notificaciones para los dos tipos de incidentes. De este modo, recibirán un correo electrónico en un plazo muy corto en el momento de la declaración o de la resolución de un incidente.

<img src={shivaIncident_005} />

El asunto del correo electrónico indicará el tipo de incidente y, en el caso de un incidente vinculado a un ámbito, el nombre del ámbito impactado. La notificación contendrá también un enlace que permite acceder directamente a los detalles del incidente:

<img src={shivaIncident_006} />
