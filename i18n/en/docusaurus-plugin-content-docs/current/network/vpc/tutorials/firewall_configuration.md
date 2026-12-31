---
title: Filter traffic with the firewall
---
import vpcFirewallNewService from '@site/docs/network/vpc/images/vpc_firewall_new_service.png'
import vpcFirewallNewGroup from '@site/docs/network/vpc/images/vpc_firewall_new_group.png'
import vpcFirewallNewPolicySources from '@site/docs/network/vpc/images/vpc_firewall_new_policy_sources.png'
import vpcFirewallNewPolicySummary from '@site/docs/network/vpc/images/vpc_firewall_new_policy_summary.png'
import vpcFirewallPolicies from '@site/docs/network/vpc/images/vpc_firewall_policies.png'
import vpcFirewallMap from '@site/docs/network/vpc/images/vpc_firewall_map.png'
import vpcFirewallActivateModal from '@site/docs/network/vpc/images/vpc_firewall_activate_modal.png'
import vpcFirewallIpStatus from '@site/docs/network/vpc/images/vpc_firewall_ip_status.png'
import vpcFirewallPolicyActions from '@site/docs/network/vpc/images/vpc_firewall_policy_actions.png'

This tutorial sets up the firewall of a VPC that hosts a three-tier application: web servers exposed on the Internet, application servers and a database. At the end, each tier receives only the flows it needs.

How the firewall works is described in [Firewall](../firewall.md).

## Prerequisites

* A VPC. Its gateway is not required to enable the firewall: it is only used for flows with the Internet. This tutorial uses it to expose the web servers, each with a public IP: see [Network Configuration of the VM](./vm_configuration.md).
* A static IP address reserved for the network interface of each machine.
* Each tier on its own private network: machines on the same private network can always communicate with each other over their private addresses.
* The `vpc_firewall_read` and `vpc_firewall_write` permissions.

## Flows to allow

| Source           | Destination      | Services                            | Purpose                            |
|------------------|------------------|-------------------------------------|------------------------------------|
| **Internet**     | `web-frontend`   | `https` (tcp/443), `http` (tcp/80)  | User access to the website         |
| `web-frontend`   | `app-backend`    | `app-api` (tcp/8080)                | Application API calls              |
| `app-backend`    | `database`       | `postgresql` (tcp/5432)             | Database access                    |
| **Entire VPC**   | **Internet**     | `https` (tcp/443)                   | Machine updates                    |

Once the firewall is enabled, any other flow between private networks or with the Internet is blocked: the web servers, for example, cannot reach the database.

The following steps detail the `app-backend` to `database` flow; the other flows are created the same way.

## Step 1: Create the service

A service describes a protocol and its ports. It is shared by all VPCs of the tenant: first check that it does not already exist.

1. In the navigation menu, select **Network** then **VPC**, and open the **Firewall** tab.
2. Click **New service**.
3. Enter the name (`postgresql`), the protocol (`tcp`) and the port (`5432`). Separate multiple ports with commas and write a range as `8000-8100`; **All ports** covers all ports of the protocol.
4. Click **Create**.

<img src={vpcFirewallNewService} alt="Creating a service in the Console" />

:::tip
Service creation is available directly from the policy creation wizard, at the **Services** step.
:::

## Step 2: Create the group

A group gathers the static IP addresses of the machines that play the same role.

1. In the VPC detail view, open the **Firewall** tab, then the **Groups** view.
2. Click **New group**.
3. Enter the name (`database`) and select the static IP addresses of the database servers. Each address is shown with its private network.
4. Confirm the creation.

<img src={vpcFirewallNewGroup} alt="Creating a group in the Console" />

Create the `web-frontend` and `app-backend` groups the same way. The **Internet** and **Entire VPC** groups are provided by the platform.

## Step 3: Create the policy

1. In the **Policies** view, click **New policy**.
2. **Sources** step: choose the `app-backend` group. **Add a group** adds another source; **New group** creates a group without leaving the wizard.
   <img src={vpcFirewallNewPolicySources} alt="Policy creation wizard, Sources step" />
3. **Destinations** step: choose the `database` group.
4. **Services** step: choose the `postgresql` service.
5. **Summary** step: check the direction of the flow. The **Enable the policy as soon as it is created** option is checked by default; uncheck it to prepare the policy without applying it.
   <img src={vpcFirewallNewPolicySummary} alt="Policy creation wizard, Summary step" />
6. Click **Create the policy**.

The policy allows `app-backend` to open connections to `database`, not the reverse. The database's replies pass through without any other policy.

A policy whose source and destination have machines on the same private network is not accepted: these machines already communicate over their private addresses, without going through the firewall.

Then create the policies for the other flows in the table. The **Policies** view lists them with their services and their status: as long as the firewall is disabled, an enabled policy is **Paused**.

<img src={vpcFirewallPolicies} alt="List of firewall policies" />

## Step 4: Check with the map

Before you enable the firewall, the **Map** view shows the flows that will be allowed: each group appears with its private networks, and each arrow represents a policy.

<img src={vpcFirewallMap} alt="Firewall Map view: the groups and the flows between them" />

The **In no group** frame gathers the machines that belong to no group: only the **Entire VPC** policies apply to them.

## Step 5: Enable the firewall

1. In the VPC's **Firewall** tab, click **Enable firewall**.
2. The confirmation dialog describes the effect of enabling the firewall:
   * the machines isolated in their private network, to which no policy opens a flow;
   * the public IPs unreachable from the Internet, for lack of a policy that allows inbound traffic to them;
   * the ineffective policies.
   <img src={vpcFirewallActivateModal} alt="Firewall activation confirmation dialog" />
3. If this summary matches your intent, confirm with **Enable firewall**. Otherwise, cancel and complete the policies.

Once enabling is complete, the VPC firewall is **Enabled** and the **Paused** policies change to **Enabled**.

## Step 6: Check the status of a machine

In the VPC's **Private networks** tab, expand a network: the **Firewall** column shows whether each static IP address is **Allowed** or **Blocked**. Click the status to display its details: the cause of a block, the possible flows with the Internet and with the other private networks, the groups of the address, and the actions to fix it, such as **Add to a group** or **Write a policy**.

<img src={vpcFirewallIpStatus} alt="Firewall status of a static IP address" />

## Step 7: Edit or disable a policy

The **⋮** menu of a policy offers **Edit**, **Disable** and **Delete**. A disabled policy no longer allows anything but keeps its configuration: the same menu then offers **Enable**.

<img src={vpcFirewallPolicyActions} alt="Actions menu of a policy" />

:::info
Disabling or deleting a policy blocks new connections. A connection that is already open continues as long as it carries traffic.
:::
