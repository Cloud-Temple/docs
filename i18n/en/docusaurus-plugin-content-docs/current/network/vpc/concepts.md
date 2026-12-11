---
title: Concepts
---

<a id="concepts-vpc"></a>
<a id="définition-et-positionnement"></a>

## Introduction

The **VPC (Virtual Private Cloud)** is a managed networking service for creating isolated, secure private networks that can be managed from the Cloud Temple Console. It offers a cloud-native experience: network and security configuration is automated, with no network equipment to install or manage.

The VPC private networks interconnect the **IaaS OpenSource**, **IaaS VMware** and **VM Instances** services.

### VPC vs Private Backbone

Two network consumption modes are offered:

* **Private Backbone (legacy offering)**:
  * ideal for experts seeking maximum autonomy and specific network configurations (extended L2);
  * requires manual installation and management of security equipment (firewalls, routers);
  * manual management of the addressing plan.

* **VPC**:
  * designed for a cloud-native, automated experience;
  * built-in security (gateway, filtering, NAT) with no third-party equipment to manage;
  * managed, highly available service;
  * ideal for modern projects, DevOps and web application hosting.

<a id="cas-dusage"></a>

### Audiences and use cases

* **Critical application hosting** requiring strong isolation.
* **Multi-project segmentation** (production, pre-production, development).
* **Test environments** that are ephemeral and isolated.
* **Sovereign network foundations** for sensitive data.

## Benefits

| Benefit                     | Description                                                                                 |
|-----------------------------|---------------------------------------------------------------------------------------------|
| High availability           | The data plane is designed for 99.99% availability.                                         |
| Multi-zone without reconfiguration | A single addressing plan spans several availability zones, with no IP reconfiguration. |
| Built-in security           | Gateway, filtering and NAT are included, with no network equipment to manage.               |
| Unified management          | Management from the Console or via API.                                                     |
| Sovereignty                 | SecNumCloud-qualified service.                                                              |

<a id="fonctionnalités-principales"></a>

## Features

| Feature                       | Description                                                                 |
|-------------------------------|-----------------------------------------------------------------------------|
| **Regional private networks** | Multi-AZ deployment and transparent L2 propagation.                         |
| **Private Networks**          | Segmented networks to which IaaS OpenSource, IaaS VMware and VM Instances machines connect. |
| **Native routing**            | Routing between the private networks of the same VPC, with no configuration. With the firewall enabled, only authorized flows pass through. |
| **IPAM & DHCP**               | Reservation of private IP addresses by MAC address, assigned to machines via DHCP. |
| **Internet access**           | Outbound access to the Internet once the gateway is activated: through the machine's floating IP if it has one, otherwise through the VPC's public IP address. |
| **Floating IPs**              | Public IP address associated with a private IP address, to expose a machine on the Internet (1:1 address translation). |
| **Reverse DNS (PTR)**         | Customizable PTR record for each floating IP, in the Console and via the API: see [Network Configuration of the VM](./tutorials/vm_configuration.md#3-ptr-record-of-a-public-ip-optional). |
| **Firewall**                  | Filtering of flows between private networks and to and from the Internet, by address groups and services. Configurable in the Console and via the API: see [Firewall](./firewall.md). |

### Deployment modes

The VPC type is chosen when the VPC is created. It designates the infrastructure that hosts the VPC instances (routers, gateway): in both cases, a VPC belongs to a single tenant.

* **Dedicated**: the VPC instances are deployed on your IaaS OpenSource infrastructure. This type requires a subscription to the IaaS OpenSource offering and at least one OpenIaaS availability zone.
* **Mutualized**: the VPC instances are hosted on Cloud Temple's shared infrastructure. This type requires no prior infrastructure, for occasional needs or cloud-native environments.

## Architecture

The VPC relies on a redundant, highly available architecture built on Cloud Temple's low-latency inter-AZ backbone.

### Key components

* **VPC Router**: at the core of each VPC, it routes traffic between the various Private Networks (east-west traffic) and hosts the DHCP service and the firewall.
* **Private Networks (VLANs)**: layer 2 network segments that connect your virtual machines. They natively span several availability zones without IP reconfiguration.
* **External Gateway**: optional entry and exit point for Internet traffic (north-south). It performs address translation: outbound traffic through the machine's floating IP or, failing that, through the VPC's public IP address; exposure of machines through floating IPs.

## Regions and availability zones

The VPC is available in the FR1 region. Its private networks span several availability zones, with a single addressing plan.

## Technical specifications

| Parameter                 | Value                           |
|---------------------------|---------------------------------|
| VPCs per tenant           | 8                               |
| Private networks per VPC  | 16                              |
| IP addressing             | Private IPv4 (RFC 1918)         |
| Private network size      | `/24` minimum                   |
| Inter-AZ traffic          | Included                        |
| Inbound traffic           | Included                        |

### Limits

* 8 VPCs per tenant and 16 private networks per VPC.
* Private networks are IPv4, within the RFC 1918 ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), with a size of `/24` or larger, and do not overlap within the same VPC.
* In each private network, the addresses assignable to machines start at the network address + 10 (for example `192.168.1.10` for `192.168.1.0/24`). The preceding addresses are reserved: the gateway uses the first one (`192.168.1.1`).

## Security and compliance

The VPC is certified HDS and ISO 27001, and SecNumCloud-qualified.

<a id="isolation-et-sécurité"></a>

### Isolation and security

The VPC guarantees strict isolation:

* each VPC is an independent network entity, logically isolated from other tenants;
* with the Dedicated type, the VPC instances are deployed on your own IaaS OpenSource resources;
* all configuration operations are traceable via the Console.

## Service availability

| Component                                                    | Availability target, measured over one month  |
|--------------------------------------------------------------|-----------------------------------------------|
| Data plane (inter-network routing, NAT, DNAT)                | 99.99%                                        |
| Control plane (API, Console)                                 | 99.9%                                         |

## Responsibilities

The allocation of responsibilities between the customer and Cloud Temple is detailed in the [VPC responsibility matrix (RACI)](../../contractual/network/raci_vpc.md).

## Reversibility

The VPC configuration (private networks, IP addresses, public IPs, firewall) can be read via the API: you can export it before the end of the service.

## Upcoming changes

Follow the product's progress on the [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3AVPC).

## Pricing

VPC pricing is published on the product page on the Cloud Temple website:
[VPC — pricing](https://www.cloud-temple.com/produits/virtual-private-cloud-souverain/).
