---
title: Getting started with VPC
---
import newTabNetwork from '@site/docs/network/vpc/images/new_tab_network.png'
import vpcCreateButton from '@site/docs/network/vpc/images/vpc_create_button.png'
import vpcCreateModal from '@site/docs/network/vpc/images/vpc_create_modale.png'
import vpcOverview from '@site/docs/network/vpc/images/vpc.png'
import vpcDetailsView from '@site/docs/network/vpc/images/vpc_details_view.png'
import vpcNewPrivateNetwork from '@site/docs/network/vpc/images/vpc_new_private_network.png'
import vpcActivateGatewayButton from '@site/docs/network/vpc/images/vpc_activate_gateway_button.png'
import vpcActivateGatewayModal from '@site/docs/network/vpc/images/vpc_activate_gatewat_modale.png'
import vpcOrders from '@site/docs/network/vpc/images/vpc_orders.png'
import vpcStaticIps from '@site/docs/network/vpc/images/vpc_static_ips.png'
import vpcNewStaticIps from '@site/docs/network/vpc/images/vpc_new_static_ips.png'
import vpcNewStaticIpsModale from '@site/docs/network/vpc/images/vpc_new_static_ips_modale.png'
import vpcStaticIpsAssociate from '@site/docs/network/vpc/images/vpc_static_ips_associate_png.png'

# Getting started with VPC

This guide walks you through creating your first Virtual Private Cloud (VPC) and deploying your first private networks.

## Prerequisites

A VPC of the **Dedicated** type requires a subscription to the **IaaS Open Source** offer and at least one OpenIaaS availability zone. The **Mutualized** type requires no prior infrastructure (see the deployment modes in the [concepts](./concepts.md)).

## Step 1: Access the Console

1. Log in to the Cloud Temple Console.
2. In the navigation menu, select **Network** then **VPC**.

<img src={newTabNetwork} />

## Step 2: Order a VPC

1. Click the **New VPC** button.
<img src={vpcCreateButton} />

2. Fill in the guided form:
    * **Name**: Choose a unique name to identify your environment.
    * **Type**: **Mutualized** or **Dedicated**, depending on the infrastructure that will host the VPC. The Dedicated type is only offered with the IaaS Open Source offer and at least one OpenIaaS availability zone.
<img src={vpcCreateModal} />

3. Confirm the creation.

> **Note**: VPC provisioning is fully automated.

### Alternative: Via the Orders Menu

You can also initiate a VPC resource order directly from the **Marketplace** > **Orders** menu.

<img src={vpcOrders} />

<img src={vpcOverview} />

## Step 3: Create Private Networks

Once your VPC is active:

1. Access your VPC details by clicking on its name.
<img src={vpcDetailsView} />

2. Go to the **Private Networks** tab.
3. Click **Add network**.
4. Configure your network:
    * **Name**: Name of the network segment (e.g. `backend`, `frontend`).
    * **IP range**: private address range in CIDR notation (e.g. `192.168.1.0/24`). It must belong to the RFC 1918 ranges, be `/24` or larger, and not overlap the other networks of the VPC. The addresses assignable to machines start at the network address + 10 (`192.168.1.10` in this example).

A VPC has at most 16 private networks.

<img src={vpcNewPrivateNetwork} />

## Step 4: Activate the Gateway and Order Public IPs

To enable Internet access and service exposure:

1. Check if the gateway is activated. If not, click the activation button.
<img src={vpcActivateGatewayButton} />

<img src={vpcActivateGatewayModal} />

1. Once the gateway is active, go to the **Public IPs** tab.
<img src={vpcStaticIps} />

> **Note**: The **Public IPs** list at the root of the VPC menu displays all public IPs (associated or not). The **Public IPs** tab in a VPC's details allows you to manage those associated with that VPC (requires an active gateway).

1. Click the button to order new IPs, or click the "Associate" action to associate one of the IP addresses from the list that is not yet associated.
<img src={vpcNewStaticIps} />

<img src={vpcStaticIpsAssociate} />
<img src={vpcNewStaticIpsModale} />

1. Select the number of IPs you want to order, then confirm your order.

## Step 5: Connect Your Resources

Your private networks are now available in all availability zones (AZ) of the region. You can connect your IaaS Open Source, IaaS VMware or VM Instances virtual machines directly from their respective configuration interfaces.

To learn how to configure a VPC network on a virtual machine, see our tutorial: [Configure a Static IP and a VM](./tutorials/vm_configuration.md).
