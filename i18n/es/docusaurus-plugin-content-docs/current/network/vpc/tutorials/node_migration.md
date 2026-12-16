---
title: Migrar un nodo del VPC
---
import vpcNodeMigrationMenu from '@site/docs/network/vpc/images/vpc_node_migration_menu.png'
import vpcNodeMigrationNode from '@site/docs/network/vpc/images/vpc_node_migration_node.png'
import vpcNodeMigrationSummary from '@site/docs/network/vpc/images/vpc_node_migration_summary.png'
import vpcNodeMigrationOpeniaasAlert from '@site/docs/network/vpc/images/vpc_node_migration_openiaas_alert.png'
import vpcNodeMigrationOrder from '@site/docs/network/vpc/images/vpc_node_migration_order.png'

Con el tipo **Dedicated**, las instancias del VPC (routers, pasarela), denominadas nodos en la Consola, se despliegan en sus pools IaaS OpenSource. Este tutorial traslada un nodo a otro de sus pools: preparación, pedido, seguimiento y, por último, comprobaciones tras la migración.

:::info[Solo VPC de tipo Dedicated]
La migración solo se aplica a los VPC de tipo **Dedicated**. Los nodos de un VPC de tipo **Mutualized** se alojan en la infraestructura compartida de Cloud Temple: no se migran y la Consola no ofrece la acción **Migrate a VPC node**.
:::

## Cuándo migrar un nodo

Algunas operaciones en un pool fallan mientras este aloje un nodo del VPC. La Consola las señala y propone migrar el nodo:

* el reinicio o la actualización del host maestro del pool: la operación queda bloqueada;
* la puesta en mantenimiento del último Block Storage disponible del pool: la operación queda bloqueada;
* la eliminación de un pool o de una zona de disponibilidad: la comprobación previa exige que no haya ningún nodo de VPC dedicado en la zona de disponibilidad afectada. Traslade cada nodo afectado a un pool de otra zona de disponibilidad.

Si ningún otro de sus pools puede acoger el nodo, la Consola lo indica: en ese caso, la operación solo es posible tras la eliminación del VPC.

## Requisitos previos

* Un VPC de tipo **Dedicated**.
* Otro pool IaaS OpenSource, en la zona de disponibilidad que usted elija.
* Los permisos `vpc_read`, `vpc_write` y `order_write` para solicitar la migración, y `compute_iaas_opensource_read` para listar sus pools.
* Ningún pedido en curso sobre el VPC, sobre el nodo, sobre su pool actual ni sobre el pool de destino: la migración sería rechazada.

## Preparar la migración

1. Localice la ubicación de los nodos: la columna **Pools** de la lista de VPC muestra los pools que alojan los nodos de cada VPC dedicado.
2. Elija un pool de destino que no aloje ya otro nodo del mismo VPC: dos nodos en el mismo pool reducen la redundancia del VPC. La Consola solo propone pools libres de los demás nodos del VPC; si no queda ninguno, propone los demás pools, con una advertencia.
3. Solo se migra un nodo de un VPC a la vez: para trasladar varios, realice un pedido por nodo, cada uno una vez finalizado el anterior.
4. Planifique la migración fuera de los periodos de mayor actividad de sus servicios.

## Efectos de la migración

* El nodo se vuelve a crear en el pool de destino, con un nuevo identificador.
* Las direcciones del VPC no cambian: pasarela de las redes privadas, IP pública del VPC, IP públicas asociadas a sus máquinas. Sus máquinas no requieren ninguna reconfiguración.
* Mientras el pedido esté en curso, la Consola rechaza otra migración de un nodo del mismo VPC. Tanto en el pool de origen como en el pool de destino, también bloquea el reinicio y la actualización del host maestro, así como la puesta en mantenimiento del último Block Storage disponible.

## Solicitar la migración

### Desde la lista de VPC

1. En el menú de navegación, seleccione **Network** y luego **VPC**. En la pestaña **VPCs**, abra el menú de acciones del VPC y, a continuación, haga clic en **Migrate a VPC node**. La acción solo se ofrece para un VPC de tipo **Dedicated**.  
<img src={vpcNodeMigrationMenu} alt="Acción Migrate a VPC node en el menú de acciones de un VPC dedicado" />

2. En el paso **VPC node**, elija el nodo que desea trasladar: la lista indica la **Current location** de cada uno, con su zona de disponibilidad y su pool. Si el VPC solo tiene un nodo que trasladar, ya está seleccionado. Haga clic en **Next**.  
<img src={vpcNodeMigrationNode} alt="Elección del nodo que se va a migrar y de su ubicación actual" />

3. En el paso **Target pool**, elija el pool de destino y, a continuación, haga clic en **Next**.

4. Compruebe el **Summary** (nodo, ubicación actual, pool de destino) y, a continuación, haga clic en **Migrate**.  
<img src={vpcNodeMigrationSummary} alt="Resumen de la migración antes del pedido" />

### Desde IaaS OpenSource

Cuando un nodo bloquea una operación en un pool, la advertencia de la Consola propone el botón **Migrate a VPC node**. Este abre la misma ventana, con el nodo del pool ya seleccionado.  
<img src={vpcNodeMigrationOpeniaasAlert} alt="Actualización de un host bloqueada por un nodo VPC, con el botón Migrate a VPC node" />

Sin los permisos necesarios, la advertencia lo indica en lugar del botón: un usuario que los tenga debe migrar el nodo antes de la operación.

## Seguir la migración

La migración es un pedido, que se procesa automáticamente. Se sigue en el menú **Marketplace** > **Orders**, con el nombre **Migrate a VPC node**, que el filtro **Order type** permite encontrar: consulte [Desplegar recursos](../../../console/orders.md).

El detalle del pedido indica su estado y sus fechas. En **Order details**, recuerda el VPC, la **Current location** y la **Target location** del nodo. Una vez finalizada la migración, el pedido pasa al estado **Delivered**.  
<img src={vpcNodeMigrationOrder} alt="Detalle de un pedido de migración de nodo entregado" />

## Verificar tras la migración

1. En la lista de VPC, compruebe que la columna **Pools** muestra el pool de destino.
2. Desde una máquina de cada red privada, compruebe que conserva su dirección IP y que sus flujos habituales pasan: hacia las demás redes privadas y, si la pasarela del VPC está activada, hacia Internet.
3. Desde Internet, compruebe que los servicios expuestos por una IP pública responden.
4. Vuelva a lanzar la operación que el nodo bloqueaba.
