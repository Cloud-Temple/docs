---
title: Network Configuration of the VM
---
import vpcCreateNetworkAdaptersVmModale from '@site/docs/network/vpc/images/vpc_create_network_adapters_vm_modale.png'
import vpcCreateNetworkAdaptersVmSelectNetworks from '@site/docs/network/vpc/images/vpc_create_network_adapters_vm_select_networks.png'
import vpcCreateNetworkAdaptersVm from '@site/docs/network/vpc/images/vpc_create_network_adapters_vm.png'
import vpcDetailIpsPub from '@site/docs/network/vpc/images/vpc_detail_ips_pub.png'
import vpcIpPubAssociate from '@site/docs/network/vpc/images/vpc_ip_pub_associate.png'
import vpcIpPubEditPtr from '@site/docs/network/vpc/images/vpc_ip_pub_edit_ptr.png'
import vpcMacAddressAssociateModale from '@site/docs/network/vpc/images/vpc_mac_address_associate_modale.png'

# Network Configuration of the VM

This tutorial guides you through connecting a virtual machine to a VPC network and assigning it a static (private) IP address, as well as a public IP address and its PTR record if required.

## Prerequisites

* Have a VPC and a private network created.
* Have a VM deployed (Open Source IaaS or VMware).

## 1. Assigning a Static Private IP Address

You can set the private IP address of your VM in two ways.

### Method A: From the Virtual Machine (Recommended)

This method allows you to configure the network and IP in a single step during interface creation.

1. Access the detailed view of your virtual machine.
2. Go to the **Network adapters** tab.
3. Click the **New network adapter** button to add an interface.
<img src={vpcCreateNetworkAdaptersVm} />

4. In the modal, select your VPC network.
<img src={vpcCreateNetworkAdaptersVmModale} />

5. Once the network is selected, choose one of the available static IPs.
<img src={vpcCreateNetworkAdaptersVmSelectNetworks} />

6. Confirm the creation.

> **Note**: You can edit the network adapter later to switch networks if needed.

### Method B: From the Private Networks View

This method is useful for reserving an IP address before creating a VM or for modifying an existing association.

1. Go to the detailed view of your VPC, tab **Private Networks**.
2. Expand the IP address pool of the relevant network.
3. Click the "Associate with a MAC address" action for an available IP.
4. In the modal, associate one of the static IPs with a VM's MAC address.
<img src={vpcMacAddressAssociateModale} />

> **Note**: The assignable IPs start at the network address + 10 (for example `192.168.1.10` for `192.168.1.0/24`). The preceding addresses are reserved for the VPC.

## 2. Associating a Public IP (Optional)

If you want to make your VM accessible from the internet. The VPC gateway must be activated (see the [getting started guide](../quickstart.md)). A public IP is associated with only one static IP at a time.

:::warning[Limit the exposed services before the association]
As long as the VPC firewall is disabled, all new connections from the Internet to the public IP reach the machine, whatever the port and protocol. Once the firewall is enabled, only those allowed by a policy from **Internet** get through. Before the association, check that the [VPC firewall](../firewall.md) or the machine's firewall only allows the services you want to publish.
:::

1. From the detailed view of your VPC, go to the **Public IPs** tab.  
<img src={vpcDetailIpsPub} />

2. Click the **Associate a public IP** button.

3. In the modal, select the target private network and static IP, then confirm the association.  
<img src={vpcIpPubAssociate} />

4. Once the association is complete, you can use this public IP address to access your VM.

## 3. PTR Record of a Public IP (Optional)

The PTR record associates a name with the public IP, for reverse DNS resolution.

1. From the detailed view of your VPC, in the **Public IPs** tab, open the IP's actions menu, then click **Edit**. This tab only shows the public IPs associated with a static IP of the VPC: for a public IP that is not associated, use the **Public IPs** list at the root of the VPC menu, which offers the same action.

2. In the **PTR record** field, enter the desired name, for example `mail.example.com`, then click **Save**.  
<img src={vpcIpPubEditPtr} alt="Entering the PTR record of a public IP in the Console" />

3. Once the change is complete, the name appears in the **PTR record** column of the **Public IPs** tab, as well as in the private network's list of static IPs, next to the associated public IP. Publication to public DNS can take up to an hour: before relying on this name, check that it is published by querying reverse DNS, for example with `dig -x <public IP>`.

The name consists of letters, digits, hyphens and dots, without a trailing dot: at most 63 characters between two dots, 255 in total. To remove the record, clear the field, then save. When you release the public IP, its PTR record is deleted.

> **Note**: Cloud Temple does not check that the name actually points to the address. Also create the matching A record in your DNS zone.

## Guest OS Configuration

**Important**: To ensure the static (private) IP address is correctly assigned, make sure the network interface of your guest operating system (OS) is set to **DHCP** mode. The VPC's DHCP service will handle assigning the reserved address.
