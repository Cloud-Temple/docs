---
title: Preguntas frecuentes
---

## ¿Cubre la guardia 24/7 únicamente el IaaS?

La guardia cubre los incidentes de producción que corresponden a la responsabilidad de Cloud Temple en todos sus productos cloud y en la Consola. Las solicitudes de asistencia habituales se tratan en horario laboral según el nivel de soporte suscrito. Los canales de contacto y las garantías de intervención se detallan en los [niveles de soporte](https://www.cloud-temple.com/produits/niveaux-de-support/).

## ¿Qué plazo se debe prever para poner en servicio un entorno cloud?

El plazo de disponibilidad depende de los productos solicitados y de la capacidad disponible. Para un proyecto con una fecha de inicio, verifique el stock de los recursos necesarios en las zonas seleccionadas y acuerde un calendario con su interlocutor de Cloud Temple. Prevea también el tiempo de preparación de la landing zone, en particular para configurar los accesos y la red. Consulte el [recorrido de inicio](./onboarding.md) para identificar las etapas de puesta en servicio.

## ¿Qué operaciones generan una actividad?

Todas las operaciones realizadas desde la Consola o a través de su API: las escrituras (creación, modificación, supresión) así como las lecturas. Cada actividad indica en particular el iniciador, la fecha, el tipo de operación, los recursos afectados y el estado. Ver [Actividades](./concepts.md#actividades).

## ¿Cuándo pasa una actividad de « Recientes » a « Archivadas »?

Una vez finalizada la operación, con éxito o con fallo, la actividad pasa a **Archivadas** entre 24 y 30 horas después de su creación. Una operación más larga permanece en **Recientes** mientras esté en curso, y luego pasa a **Archivadas** en las 6 horas siguientes a su finalización.

## ¿Cuánto tiempo se conservan las actividades archivadas?

558 días, es decir, aproximadamente 18 meses, a partir de su archivado. Este plazo supera el mínimo de 6 meses asociado a la calificación SecNumCloud de la Consola.

## ¿Son estos plazos los mismos para todos los tenants?

Sí. Son fijados por Cloud Temple a nivel de plataforma, idénticos para todos los tenants, y no son configurables.

## ¿Cómo consultar o recuperar las actividades archivadas?

En la Consola, desde el menú **Logs**, pestaña **Archivadas**, con el permiso `activity_read`. A través de la API, con la ruta `GET /activity/v1/activities/archive`: ver la [API de la Consola](./api.md#las-actividades).

Para conservar una copia de sus registros, expórtelos antes del cierre del servicio. Ver [Reversibilidad](./concepts.md#reversibilidad).

## ¿Cubren las actividades los eventos de infraestructura?

No. Trazan las operaciones realizadas en la Consola y su API, no los eventos de la infraestructura subyacente.
