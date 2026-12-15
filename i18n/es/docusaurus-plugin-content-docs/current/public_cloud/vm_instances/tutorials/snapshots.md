---
title: Capturar y gestionar instantáneas
---

Las instantáneas permiten capturar el estado de una VM en un instante T. Son útiles antes de una actualización mayor, una migración o cualquier operación de riesgo.

## Prerrequisitos

- Una VM Instance en su tenant
- Para consultar las instantáneas: el permiso `public_cloud_vm_instances_read`
- Para crear, eliminar o restaurar una instantánea: el permiso `public_cloud_vm_instances_snapshot` **o** el permiso `public_cloud_vm_instances_management`

:::info[Delegar únicamente las instantáneas]
El permiso `public_cloud_vm_instances_snapshot` da acceso a las instantáneas sin derecho de modificación ni de supresión sobre la VM en sí. Permite crear un usuario o un token de acceso personal (PAT) dedicado, por ejemplo para un script que toma una instantánea antes de una intervención. Ver el [PAT limitado a las instantáneas](../../../console/api.md#pat-limitado-a-los-snapshots).
:::

## Paso 1 — Acceder a las instantáneas

Desde la lista de VM Instances, haga clic en la línea de su VM para abrir su panel de detalle, luego navegue a la pestaña **Snapshots**.

![Détail VM - Snapshots](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_snapshots.png)

Ve la lista de instantáneas existentes con, para cada entrada: el nombre, el estado y la fecha de creación.

## Paso 2 — Crear una instantánea

Haga clic en **+ Créer un snapshot**.

Introduzca un nombre explícito para identificar esta instantánea, por ejemplo:
- `avant-mise-a-jour-nginx`
- `prod-2026-04-17-avant-migration`

Haga clic en **Créer**. La instantánea pasa al estado **Disponible** una vez finalizada la captura.

:::tip[Buenas prácticas de nombrado]
- Incluya la **fecha** en el nombre para facilitar la identificación
- Precise el **motivo** de la instantánea (ej: avant-upgrade, avant-migration)
- Ejemplos: `web01-2026-04-17-avant-nginx-upgrade`, `db-prod-avant-migration-v2`
:::

## Paso 3 — Restaurar desde una instantánea

Para restaurar su VM al estado capturado por una instantánea, haga clic en el menú **Actions** (icono ⋮) a la derecha de la instantánea correspondiente, luego seleccione **Restaurer**.

:::caution
La restauración desde una instantánea **sobrescribe el estado actual** de la VM. Todas las modificaciones realizadas después de la toma de la instantánea se perderán. Asegúrese de que todos los datos importantes estén respaldados antes de proceder.
:::

## Paso 4 — Eliminar una instantánea obsoleta

Las instantáneas consumen espacio de almacenamiento y se facturan en consecuencia. Elimine las instantáneas que se han vuelto innecesarias para optimizar sus costos.

Haga clic en el menú **Actions** (icono ⋮) a la derecha de la instantánea, luego seleccione **Supprimer**.

## Buenas prácticas generales

| Buena práctica | Razón |
|----------------|--------|
| Tomar una instantánea **antes de cualquier operación crítica** | Permite un retorno rápido en caso de problema |
| **Nombrar explícitamente** las instantáneas | Facilita la identificación en caso de urgencia |
| **Eliminar las instantáneas obsoletas** regularmente | Reduce los costos de almacenamiento |
| No utilizar las instantáneas como **copia de seguridad a largo plazo** | Las instantáneas están ligadas al ciclo de vida de la VM; utilice la política de copia de seguridad dedicada para la retención a largo plazo |

## Diferencia entre instantánea y copia de seguridad

| | Instantánea | Copia de seguridad |
|--|----------|------------|
| **Uso** | Punto de retorno rápido (operaciones cortas) | Protección a largo plazo de los datos |
| **Retención** | Manual | Configurable (política de retención) |
| **Costo** | Por Go ocupado | Opción de pago adicional |
| **Configuración** | Pestaña Snapshots de la VM | Pestaña Informations → Politique de sauvegarde |
