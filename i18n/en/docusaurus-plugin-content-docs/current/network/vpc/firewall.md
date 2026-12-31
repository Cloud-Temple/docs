---
title: Firewall
---
import vpcFirewallMap from '@site/docs/network/vpc/images/vpc_firewall_map.png'

## Overview

The VPC firewall controls the traffic between your private networks, and between your machines and the Internet. You describe the flows your applications need: once the firewall is enabled, everything else is blocked.

It is configured per VPC, in the **Firewall** tab of the Console or via the API, with the `vpc_firewall_read` permission for viewing and the `vpc_firewall_write` permission for changes.

For a step-by-step setup, follow the [Filter traffic with the firewall](./tutorials/firewall_configuration.md) tutorial.

## How it works

* **Everything is blocked, except what you allow.** An authorization, called a policy, lets machines open connections to other machines, for specific services. Replies pass through automatically.
* **Machines on the same private network can always communicate with each other over their private addresses.** The firewall controls the traffic between private networks and with the Internet. It also filters a connection to the public IP of a machine on the same private network: use its private address instead. To separate two machines, place them on different private networks.
* **The gateway's services remain available**, whatever the state of the firewall: address assignment (DHCP), name resolution (DNS) by the gateway, and ping to the gateway. Once the firewall is enabled, a machine that uses an external DNS server needs a policy to **Internet** for that service: DNS (TCP and UDP, port 53).

## Services, groups and policies

| Object        | Answers the question | Example |
|---------------|----------------------|---------|
| **Service**   | What traffic?        | `https`: TCP, port 443 |
| **Group**     | Which machines?      | `web-frontend`: the web servers |
| **Policy**    | Who can reach whom, and for what traffic? | `web-frontend` to `app-backend`, for `app-api` |

### Services

A service specifies a protocol (TCP, UDP, ICMP…) and, for TCP and UDP, a port, a range of ports or all ports.

Services are shared by all VPCs of the tenant: you create a service once and reuse it everywhere. A change to a service applies to all the policies that use it. Services are managed in the **Firewall** tab of the VPC list, or directly from the policy creation wizard.

### Groups

A group gathers machines that play the same role, through the static IP address reserved for their network interface. A group can bring together machines from several private networks, and a machine can belong to several groups. Only static IP addresses of the VPC can be members: a group never designates an address or a range outside the VPC.

Each VPC also has two groups provided by the platform:

| Group | Designates |
|---|---|
| **Internet** | Everything outside the VPC. |
| **Entire VPC** | All machines that have a static IP address reserved in the VPC, including those added later. |

A machine without a reserved static IP address belongs to no group, not even **Entire VPC**: once the firewall is enabled, it only communicates with the machines of its private network and with the gateway services.

### Policies

A policy allows source groups to open connections to destination groups, for one or more services. Direction matters: a policy from `app-backend` to `database` does not allow the database to open a connection to the application servers.

A few common needs:

| Need | Source | Destination |
|---|---|---|
| Give all machines access to the Internet | **Entire VPC** | **Internet** |
| Publish a website on the Internet | **Internet** | The group of web servers |
| Open a flow between two tiers of an application | The calling group | The called group |
| Let all private networks of the VPC communicate | **Entire VPC** | **Entire VPC** |

Some combinations are not possible:

* **Internet** and **Entire VPC** must be alone on their side of the policy, and **Entire VPC** can only be combined with **Internet** or with itself.
* A source and a destination cannot have machines on the same private network: these machines already communicate over their private addresses, without going through the firewall.

A policy can be disabled without being deleted: it then allows nothing, and can be enabled again exactly as it was. Disabling or deleting a policy blocks new connections; a connection that is already open continues as long as it carries traffic.

## Flows to and from the Internet

Flows to and from the Internet go through the VPC gateway, which must be enabled.

* **Inbound**: only machines that have a public IP (floating IP) can be reached from the Internet. The Console flags a policy from **Internet** to machines without a public IP, and the groups that can be reached from the Internet are labeled **Open to the internet**.
* **Outbound**: once the firewall is enabled, access to the Internet also requires a policy, to **Internet**. For example, **Entire VPC** to **Internet** for `https` lets all machines download their updates.

The IP address seen by a remote service is described in the [FAQ](./faq.md#how-do-my-machines-access-the-internet).

## Enabling the firewall

Prepare your policies before you enable the firewall: as long as it is disabled, nothing is blocked, and the Console's **Map** view shows the flows your policies will allow.

<img src={vpcFirewallMap} alt="Firewall Map view: the groups and the flows between them" />

Before you confirm enabling the firewall, the Console gives a summary: the machines that would be isolated in their private network, the public IPs that would become unreachable from the Internet, and the ineffective policies.

:::warning[Prepare the policies before enabling the firewall]
Enabled without any policy, the firewall blocks all traffic between private networks and with the Internet, including access to the Internet. Before enabling it, create the policies your machines need, in particular for:

* administration access (SSH, RDP);
* name resolution, if your machines use external DNS servers;
* updates and monitoring;
* your application flows.
:::

Filtering starts as soon as the enabling operation begins, and may continue until the disabling operation is complete. If either one does not complete, run it again to finish it, or run the reverse operation to abandon it.

## Statuses

### Policy status

| Status | Meaning |
|---|---|
| **Enabled** | The policy applies. |
| **Paused** | The policy is enabled, but the VPC firewall is disabled: the policy will apply once the firewall is enabled. |
| **Disabled** | The policy allows nothing. |
| **Ineffective** | Shown next to the status: in practice, the policy allows no flow, for example because one of its groups is empty. The reason appears on hover. |

### Machine status

When the firewall is enabled, the **Firewall** column shows whether each machine is **Allowed** or **Blocked**, in the IP address list of a private network and in the network adapters of virtual machines. A blocked machine can only communicate with the machines on its own private network and with the gateway's services.

The status details show the possible flows with the Internet and with the other private networks. For a blocked machine, they give the cause and suggest an action to fix it, such as adding it to a group. A machine is blocked when:

* no policy uses its groups;
* the policies that use its groups are all disabled;
* the only flows that concern it come from the Internet, and it has no public IP;
* the policies that use its groups have no effect, for example because the group on the other side is empty.

This status describes what the configuration provides for, not the traffic actually observed.

## Configure the firewall via the API

The Console operations are also available via the API, which is described in the Console's [API portal](../../console/api.md#api-portal-access).

## Responsibilities

Defining the policies is the client's responsibility. The allocation of responsibilities is detailed in the [VPC responsibility matrix (RACI)](../../contractual/network/raci_vpc.md).
