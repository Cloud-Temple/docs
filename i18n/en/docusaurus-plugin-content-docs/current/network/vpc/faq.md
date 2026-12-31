---
title: Frequently asked questions
---

## What is the difference between the Dedicated and Mutualized types?

The type designates the infrastructure that hosts the VPC instances (routers, gateway). With the **Dedicated** type, they are deployed on your IaaS OpenSource infrastructure: this type requires a subscription to the IaaS OpenSource offering and at least one OpenIaaS availability zone. With the **Mutualized** type, they are hosted on Cloud Temple's shared infrastructure. In both cases, a VPC belongs to a single tenant. See [Deployment modes](./concepts.md#deployment-modes).

## How many VPCs and private networks can I create?

8 VPCs per tenant and 16 private networks per VPC. See [Limits](./concepts.md#limits).

## Which address ranges can I use for a private network?

A private IPv4 range, within the RFC 1918 ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), with a size of `/24` or larger. The private networks of a VPC must not overlap.

## Why do my machines' addresses start at .10?

In each private network, the addresses assignable to machines start at the network address + 10 (`192.168.1.10` for `192.168.1.0/24`). The preceding addresses are reserved for the VPC: the gateway uses the first one (`192.168.1.1`).

## Which machines can I connect to a VPC private network?

IaaS OpenSource, IaaS VMware and VM Instances virtual machines. For an IaaS OpenSource or IaaS VMware virtual machine, see the [Network Configuration of the VM](./tutorials/vm_configuration.md) tutorial.

## My machine does not get its reserved IP address: what should I check?

Two points:

- the network interface of the machine's operating system must be set to **DHCP**: the VPC's DHCP service assigns it the reserved address;
- the reserved IP address must be associated with the MAC address of this network interface.

## Can machines in two private networks of the same VPC communicate?

Yes. The VPC routes traffic between its private networks, with no configuration. When the VPC firewall is enabled, only the flows authorized by its policies pass through.

## How do my machines access the Internet?

Through the VPC gateway, once activated: activation is described in the [getting started guide](./quickstart.md). The address seen by the remote service depends on the machine:

- without a floating IP, it is the VPC's public IP address;
- with a floating IP associated with its private IP address, it is that floating IP.

This is the address that a partner filtering incoming connections must allow.

## How do I expose a machine on the Internet?

Activate the VPC gateway, then associate a public IP (floating IP) with the machine's private IP address: address translation is automatic. A public IP is associated with only one private IP address at a time. As long as the VPC firewall is disabled, all incoming connections to the public IP reach the machine, whatever the port: before the association, limit them to the services to publish, with the [VPC firewall](./firewall.md) or the machine's firewall. See the [Network Configuration of the VM](./tutorials/vm_configuration.md) tutorial.

## How do I set the reverse DNS (PTR) of a public IP?

In the VPC's **Public IPs** tab, choose **Edit** in the IP's actions menu, then fill in the **PTR record** field. A public IP that is not associated is in the **Public IPs** list at the root of the VPC menu. Cloud Temple does not check that this name points to the address: also create the matching A record in your DNS zone. Publication of the PTR can take up to an hour: check it with `dig -x <public IP>`. See [PTR record of a public IP](./tutorials/vm_configuration.md#3-ptr-record-of-a-public-ip-optional).

## How do I free up a pool that hosts a VPC node?

With the **Dedicated** type, the VPC nodes (its routers and its gateway) are deployed on your IaaS OpenSource pools. Some operations on a pool, such as restarting its master host or putting its last available Block Storage into maintenance, fail as long as it hosts one: first migrate the node to another pool. See [Migrate a VPC node](./tutorials/node_migration.md).

## How do I configure the VPC firewall?

In the VPC's **Firewall** tab in the Console, or through the API: you define IP address groups, services and the policies that allow flows between these groups. See [Firewall](./firewall.md) and the [Filter traffic with the firewall](./tutorials/firewall_configuration.md) tutorial.

## Why can my machines no longer reach the Internet since the firewall was enabled?

Once enabled, the firewall also denies outbound flows. Create a policy whose destination is the **Internet** group, for the services you need: for example **Entire VPC** to **Internet** for `https`. See [Flows to and from the Internet](./firewall.md#flows-to-and-from-the-internet).

## Does the firewall filter traffic within a private network?

Not between private addresses: this traffic does not go through the firewall. However, a connection to the public IP of a machine on the same private network goes through the VPC gateway: once enabled, the firewall blocks it by default. Within a private network, therefore use the private address. Finer segmentation is the client's responsibility (machine firewalls or dedicated security equipment). See the [VPC responsibility matrix (RACI)](../../contractual/network/raci_vpc.md).

## Does the VPC offer peering between VPCs, a VPN, IPv6 or static routes?

Not at present. Follow the product's progress on the [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3AVPC).
