---
title: Hacer una copia de seguridad y restaurar una máquina virtual
tags:
  - iaas_opensource
  - tutorials
  - iaas_opensource_backup
---

import backupPolicyOpenIaas_001 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_001.png'
import backupPolicyOpenIaas_002 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_002.png'
import backupPolicyOpenIaas_003 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_003.png'
import backupPolicyOpenIaas_004 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_004.png'
import backupPolicyOpenIaas_005 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_005.png'
import backupPolicyOpenIaas_006 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_006.png'
import backupRestorationOpenIaas_001 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_restoration_iaas_opensource_001.png'
import backupRestorationOpenIaas_002 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_restoration_iaas_opensource_002.png'

Este tutorial describe la gestión de las copias de seguridad de una máquina virtual OpenIaaS desde la Consola Cloud Temple: asignar una política de copia de seguridad, retirarla, supervisar la ejecución de las copias de seguridad y restaurar una máquina. El funcionamiento de la copia de seguridad se describe en [Copia de seguridad de máquinas virtuales](../../concepts.md#copia-de-seguridad-de-máquinas-virtuales).

## Añadir una política de copia de seguridad

1. En el menú **OpenIaaS**, abra la página **Máquinas Virtuales**.
2. Seleccione la máquina virtual y, a continuación, la pestaña **Políticas de copias de seguridad**.

   <img src={backupPolicyOpenIaas_001} alt="Pestaña Políticas de copias de seguridad de una máquina virtual" />

3. Haga clic en **Añadir una política**, elija la política en la lista y, a continuación, haga clic en **Añadir**.

   <img src={backupPolicyOpenIaas_002} alt="Ventana Añadir una política" />

## Retirar una política de copia de seguridad

:::warning[Al menos una política por máquina]
SecNumCloud exige que cada máquina virtual tenga asignada al menos una política de copia de seguridad.
:::

1. Abra la pestaña **Políticas de copias de seguridad** de la máquina virtual.
2. En el menú de acciones de la política, elija **Retirar** y confirme.

   <img src={backupPolicyOpenIaas_003} alt="Acción Retirar en el menú de una política de copia de seguridad" />

## Comprobar la ejecución de las copias de seguridad

1. En el menú **Copia de seguridad**, abra la página **Informes** y seleccione una política.

   <img src={backupPolicyOpenIaas_004} alt="Selección de una política en la página Informes" />

2. Las copias de seguridad de la política se muestran ordenadas por **Fecha de inicio**.

   <img src={backupPolicyOpenIaas_005} alt="Lista de las copias de seguridad de una política" />

3. Para mostrar el detalle de una copia de seguridad, utilice la acción **Ver**.

   <img src={backupPolicyOpenIaas_006} alt="Detalle de una copia de seguridad" />

## Restaurar una máquina virtual

La restauración no sustituye la máquina virtual original: crea una nueva máquina virtual, fechada, en el almacenamiento seleccionado.

1. En la página **Máquinas Virtuales**, seleccione la máquina virtual y, a continuación, la pestaña **Copias de seguridad**.
2. En el menú de acciones de la copia de seguridad que desea restaurar, elija **Restaurar**.

   <img src={backupRestorationOpenIaas_001} alt="Acción Restaurar en el menú de una copia de seguridad" />

3. Seleccione el almacenamiento en bloque de destino y haga clic en **Restaurar**. Marque **Generar una nueva dirección MAC** si la máquina original sigue en servicio en la misma red: dos interfaces que comparten una dirección MAC en la misma red entran en conflicto.

   <img src={backupRestorationOpenIaas_002} alt="Ventana de restauración con la elección del almacenamiento de destino" />
