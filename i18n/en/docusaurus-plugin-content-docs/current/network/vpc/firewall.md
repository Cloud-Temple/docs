---
title: Firewall
---
import vpcFirewallMap from '@site/docs/network/vpc/images/vpc_firewall_map.png'

## Overview

The VPC firewall filters the traffic that crosses the VPC router: between its private networks, and between the VPC and the Internet. Once enabled, it denies any flow that no policy allows. It is configured per VPC, in the Cloud Temple Console or via the API.

## How it works

* **Everything is denied, except what a policy allows.** A policy allows connections to be opened from its sources to its destinations, for its services. Replies to an allowed connection pass through without any additional rule.
* **The firewall filters routed traffic.** Traffic between two machines on the same private network does not go through the router: it is never filtered. To separate two machines, place them on different private networks.
* **The router's services remain reachable.** DHCP, DNS, NTP and ping to the gateway answer the machines, whatever the state of the firewall.

## Firewall objects

| Object        | Scope  | Role |
|---------------|--------|------|
| **Service**   | Tenant | A protocol and, for TCP and UDP, ports. A service can be reused in all VPCs of the tenant. |
| **Group**     | VPC    | A set of static IP addresses of the VPC, which can belong to several private networks. |
| **Policy**    | VPC    | An authorization: source groups to destination groups, for one or more services. |

### Services

* The protocol is a lowercase IANA keyword (`tcp`, `udp`, `icmp`, `gre`, `esp`…) or `tcp_udp`, which covers both TCP and UDP. The keyword does not always match the common name: OSPF is written `ospfigp`. The Console lists the accepted protocols.
* Ports apply only to `tcp`, `udp` and `tcp_udp`: a port (`443`), a range (`8000-8100`) or a list of both (`443,8000-8100`), with at most 16 items and no overlap. Without a port, the service covers all ports of the protocol.
* A service can be modified at any time: the change applies to all VPCs whose policies use it. A service used by a policy cannot be deleted.

Services are managed in the **Firewall** tab of the VPC list, since they are shared by all VPCs of the tenant. The policy creation wizard also lets you create one.

### Groups

* A group member is a static IP address of a private network of the VPC: a machine belongs to a group through the IP address reserved for its network interface.
* A group used by a policy cannot be deleted. Removing a member is always possible: it can only reduce the allowed flows.

Each VPC has two groups provided by the platform, which can be neither modified nor deleted:

| Group | Designates |
|---|---|
| **Internet** | Everything outside the VPC. |
| **Entire VPC** | All static IP addresses of the VPC, including those created after the policy. |

### Policies

A policy allows each of its services, from each of its sources to each of its destinations. It can be disabled without being deleted: it then allows nothing and keeps its configuration.

Composition rules:

* **Internet** and **Entire VPC** must be alone on their side of the policy.
* **Entire VPC** can only be combined with **Internet** or with itself:
  * **Entire VPC** to **Internet**: outbound access to the Internet for all machines of the VPC;
  * **Internet** to **Entire VPC**: inbound access to all machines of the VPC that have a public IP;
  * **Entire VPC** to **Entire VPC**: flows between all private networks of the VPC.
* The same group cannot be both source and destination, except **Entire VPC**.
* A source and a destination cannot have members on the same private network: this traffic does not go through the router, so the rule would never apply. This check also applies when a member is added to a group already used by a policy.

## Flows to and from the Internet

* **Inbound**: a policy whose source is **Internet** only reaches the destination members that have a public IP (floating IP). The others cannot be reached from the Internet: the Console points this out when the policy is created, and the groups concerned are labeled **Open to the internet**.
* **Outbound**: once the firewall is enabled, outbound access to the Internet also requires a policy, whose destination is **Internet**. For example, **Entire VPC** to **Internet** for `https` lets all machines download their updates.

The IP address seen by a remote service is described in the [FAQ](./faq.md#how-do-my-machines-access-the-internet).

## Enabling the firewall

The firewall is enabled and disabled per VPC. Policies can be prepared before the firewall is enabled: as long as it is disabled, they filter nothing, and the Console's **Map** view shows the flows that will be allowed once the firewall is enabled.

<img src={vpcFirewallMap} />

Before you confirm, the Console lists the machines that would be isolated in their private network, the public IPs that would become unreachable from the Internet, and the ineffective policies.

:::warning[Prepare the policies before enabling the firewall]
Enabled without any policy, the firewall denies all routed flows, including outbound access to the Internet. First create the policies your applications need.
:::

Enabling and disabling apply to all instances of the VPC:

* while the firewall is being enabled, the VPC already filters as if it were enabled;
* while the firewall is being disabled, filtering may still apply;
* if the operation does not complete on all instances, the VPC remains in this intermediate state: run the operation again to complete it, or run the reverse operation to abandon it.

## Statuses

### Policy status

| Status | Meaning |
|---|---|
| **Enabled** | The policy applies. |
| **Paused** | The policy is enabled, but the VPC firewall is disabled: the policy will apply once the firewall is enabled. |
| **Disabled** | The policy allows nothing. |
| **Ineffective** | Shown next to the status: the policy produces no rule, for example because one of its groups is empty. The reason appears on hover. |

### Machine status

When the firewall is enabled, a **Firewall** column shows whether each static IP address is **Allowed** or **Blocked**: in the network adapters of virtual machines and in the IP address list of a private network. A blocked machine is isolated in its private network. The status details give the cause of a block and the possible flows with the Internet and with the other private networks, and suggest an action to fix it, such as adding the address to a group.

The API provides this status for each static IP address, with the first cause of a denial:

| Cause | Meaning |
|---|---|
| `not_a_group_member` | The address belongs to no group. Since every address is a member of **Entire VPC**, this cause indicates an anomaly: contact support. |
| `groups_have_no_policy` | No policy uses the groups of this address. |
| `policies_disabled` | All the policies that use its groups are disabled. |
| `floating_ip_missing` | The address is the destination of a policy whose source is **Internet**, but it has no public IP. |
| `policies_have_no_effect` | The policies that use its groups produce no rule, for example because the group on the other side is empty. |

This status describes what the configuration provides for, not the traffic actually observed.

## Good to know

* **Established connections survive revocation.** Deleting or disabling a policy denies new connections, but a connection that is already open continues as long as it carries traffic.
* **Concurrent changes via the API.** Changes to a policy are not protected against concurrent writes: the last one wins. Read the policy again just before modifying it.

## Configure the firewall via the API

Firewall operations are described in the Console's [API portal](../../console/api.md#api-portal-access). They require the `vpc_firewall_read` permission for reading and the `vpc_firewall_write` permission for changes, enabling included. The paths below belong to the `vpc` module: `https://shiva.cloud-temple.com/api/vpc/v1/firewall/services`, for example.

| Resource | Path |
|---|---|
| Tenant services | `/v1/firewall/services` |
| Accepted protocols | `/v1/firewall/protocols` |
| Groups and members | `/v1/vpc/{vpcId}/firewall/groups` |
| Policies | `/v1/vpc/{vpcId}/firewall/policies` |
| Enabling | `/v1/vpc/{vpcId}/firewall/secure_mode` |
| IP address status | `/v1/vpc/{vpcId}/firewall/static_ips` |

In the API, the groups provided by the platform are named `INTERNET` and `VPC`. Changes are asynchronous: they return an [activity](../../console/api.md#activities), whose final state gives the result or the reason for a rejection.

## Responsibilities

Defining the policies is the client's responsibility. The allocation of responsibilities is detailed in the [VPC responsibility matrix (RACI)](../../contractual/network/raci_vpc.md).
