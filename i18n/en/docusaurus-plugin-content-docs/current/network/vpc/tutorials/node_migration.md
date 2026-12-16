---
title: Migrate a VPC node
---
import vpcNodeMigrationMenu from '@site/docs/network/vpc/images/vpc_node_migration_menu.png'
import vpcNodeMigrationNode from '@site/docs/network/vpc/images/vpc_node_migration_node.png'
import vpcNodeMigrationSummary from '@site/docs/network/vpc/images/vpc_node_migration_summary.png'
import vpcNodeMigrationOpeniaasAlert from '@site/docs/network/vpc/images/vpc_node_migration_openiaas_alert.png'
import vpcNodeMigrationOrder from '@site/docs/network/vpc/images/vpc_node_migration_order.png'

With the **Dedicated** type, the VPC instances (routers, gateway), called nodes in the Console, are deployed on your IaaS OpenSource pools. This tutorial moves a node to another of your pools: preparation, order, tracking, then checks after the migration.

:::info[Dedicated VPCs only]
Migration only applies to VPCs of the **Dedicated** type. The nodes of a VPC of the **Mutualized** type are hosted on Cloud Temple's shared infrastructure: they cannot be migrated, and the Console does not offer the **Migrate a VPC node** action.
:::

## When to migrate a node

Some operations on a pool fail as long as it hosts a VPC node. The Console flags them and offers to migrate the node:

* restarting or updating the pool's master host: the operation is blocked;
* putting the pool's last available Block Storage into maintenance: the operation is blocked;
* deleting a pool or an availability zone: the prior check requires that no dedicated VPC node be located in the availability zone concerned. Move each node concerned to a pool in another availability zone.

If none of your other pools can host the node, the Console says so: the operation is then only possible after the VPC is deleted.

## Prerequisites

* A VPC of the **Dedicated** type.
* Another IaaS OpenSource pool, in the availability zone of your choice.
* The `vpc_read`, `vpc_write` and `order_write` permissions to order the migration, and `compute_iaas_opensource_read` to list your pools.
* No order in progress on the VPC, on the node, on its current pool or on the target pool: the migration would be refused.

## Prepare the migration

1. Locate the nodes: the **Pools** column of the VPC list shows the pools that host the nodes of each dedicated VPC.
2. Choose a target pool that does not already host another node of the same VPC: two nodes on the same pool reduce the VPC's redundancy. The Console only offers pools free of the VPC's other nodes; if none remain, it offers the other pools, with a warning.
3. Only one node of a VPC is migrated at a time: to move several, place one order per node, each one after the previous one has finished.
4. Schedule the migration outside the peak activity periods of your services.

## Effects of the migration

* The node is recreated on the target pool, under a new identifier.
* The VPC addresses do not change: gateway of the private networks, public IP of the VPC, public IPs associated with your machines. Your machines require no reconfiguration.
* As long as the order is in progress, the Console refuses another migration of a node of the same VPC. On both the source pool and the target pool, it also blocks restarting and updating the master host, as well as putting the last available Block Storage into maintenance.

## Order the migration

### From the VPC list

1. In the navigation menu, select **Network** then **VPC**. In the **VPCs** tab, open the VPC's actions menu, then click **Migrate a VPC node**. The action is only offered for a VPC of the **Dedicated** type.  
<img src={vpcNodeMigrationMenu} alt="Migrate a VPC node action in the actions menu of a dedicated VPC" />

2. At the **VPC node** step, choose the node to move: the list shows the **Current location** of each one, with its availability zone and its pool. If the VPC has only one node to move, it is already selected. Click **Next**.  
<img src={vpcNodeMigrationNode} alt="Choice of the node to migrate and its current location" />

3. At the **Target pool** step, choose the destination pool, then click **Next**.

4. Check the **Summary** (node, current location, target pool), then click **Migrate**.  
<img src={vpcNodeMigrationSummary} alt="Summary of the migration before the order" />

### From IaaS OpenSource

When a node blocks an operation on a pool, the Console warning offers the **Migrate a VPC node** button. It opens the same window, with the pool's node already selected.  
<img src={vpcNodeMigrationOpeniaasAlert} alt="Host update blocked by a VPC node, with the Migrate a VPC node button" />

Without the required permissions, the warning says so instead of showing the button: a user who holds them must migrate the node before the operation.

## Track the migration

The migration is an order, processed automatically. It is tracked in the **Marketplace** > **Orders** menu, under the name **Migrate a VPC node**, which the **Order type** filter lets you find: see [Deploy resources](../../../console/orders.md).

The order detail shows its status and its dates. Under **Order details**, it recalls the VPC and the node's **Current location** and **Target location**. Once the migration is complete, the order changes to the **Delivered** status.  
<img src={vpcNodeMigrationOrder} alt="Detail of a delivered node migration order" />

## Check after the migration

1. In the VPC list, check that the **Pools** column shows the target pool.
2. From a machine in each private network, check that it keeps its IP address and that its usual flows pass through: to the other private networks and, if the VPC gateway is activated, to the Internet.
3. From the Internet, check that the services exposed by a public IP respond.
4. Retry the operation that the node was blocking.
