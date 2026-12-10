---
title: Preguntas frecuentes
---

## ¿Qué operaciones generan una actividad?

Todas las operaciones realizadas desde la Consola o a través de su API: las escrituras (creación, modificación, eliminación) así como las lecturas. Cada actividad indica en particular el iniciador, la fecha, el tipo de operación, los recursos afectados y el estado. Ver [Actividades](./concepts.md#actividades).

## ¿Cuándo pasa una actividad de « Recientes » a « Archivados »?

Una vez que la operación ha terminado, con éxito o con error, la actividad pasa a **Archivados** entre 24 y 30 horas después de su creación. Una operación más larga permanece en **Recientes** mientras esté en curso, y luego pasa a **Archivados** en las 6 horas siguientes a su finalización.

## ¿Cuánto tiempo se conservan las actividades archivadas?

558 días, es decir, aproximadamente 18 meses, a partir de su archivado. Este plazo supera el mínimo de 6 meses asociado a la calificación SecNumCloud de la Consola.

## ¿Estos plazos son los mismos para todos los tenants?

Sí. Están fijados por Cloud Temple a nivel de la plataforma, son idénticos para todos los tenants y no son configurables.

## ¿Cómo consultar o recuperar las actividades archivadas?

En la Consola, desde el menú **Logs**, pestaña **Archivados**, con el permiso `activity_read`. A través de la API, con la ruta `GET /activity/v1/activities/archive`: ver la [API de la Consola](./api.md#las-actividades).

Para conservar una copia de sus registros, expórtelos antes del cierre del servicio. Ver [Reversibilidad](./concepts.md#reversibilidad).

## ¿Las actividades cubren los eventos de infraestructura?

No. Trazan las operaciones realizadas sobre la Consola y su API, no los eventos de la infraestructura subyacente.
