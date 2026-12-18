---
title: Getting Started Guide
---

import dashboardQuotas from '@site/docs/console/images/dashboard_quotas_options.jpg'
import consoleNavigation from '@site/docs/console/images/console_navigation.jpg'

## Prerequisites

Before you begin, make sure you have the following:

- An active **Cloud Temple Tenant**
- At least a **Standard Support** subscription for a direct client; **Basic Support** is intended for clients assisted by a trained partner (see the [FAQ](./faq))
- The necessary permissions within your Cloud Temple organization

## Accessing the VM Instances Service

Log in to the **Cloud Temple Console** and navigate to **VM Instances** from the main menu.

The [tenant dashboard](../../console/dashboard.md) can be customized to track VM Instances. Add a **Quotas** card and check **VM Instances** in its settings to display quota usage. A **My Resources** card allows you to display the virtual machine counter. The available information depends on your permissions.

<img src={dashboardQuotas} alt="Quotas card settings, with the VM Instances product selected" style={{maxWidth: 380}} />

Select **VM Instances** in the left sidebar.

<img src={consoleNavigation} alt="Console menu containing the VM Instances entry" style={{maxWidth: 270}} />

You arrive at the list of your VM Instances:

![List of VM Instances](@site/docs/public_cloud/vm_instances/images/vm_instances_liste.png)

The table displays for each VM: its name, its status (On / Off), the availability zone, the instance family, the model, as well as the allocated resources (CPU, RAM, Disk size).

## Deploying a Virtual Machine

Click the **+ New virtual machine** button in the top right to open the creation wizard. This wizard is carried out in **9 steps**.

### Step 1 — Instance Family

![Step 1: Instance Family](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape1_famille.png)

Choose the **instance family** suited to your workload:

| Family | Description | CPU |
|---------|-------------|-----|
| **Development** | Cost-optimized, for test and staging environments | Shared |
| **General Purpose** | Optimal vCPU/RAM balance for standard workloads | Shared |

:::info
The **Performance** family (dedicated vCPU) is available via the custom template.
:::

### Step 2 — Availability Zone

![Step 2: Availability Zone](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape2_az.png)

Select the **availability zone (AZ)** in which your VM will be hosted (e.g. `fr1-az01`).

This choice does not require subscribing to the billed AZ activation of the IaaS offer: this subscription is not a prerequisite for VM Instances.

### Step 3 — Choose an Image

![Step 3: Choose an Image](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape3_template.png)

Browse the catalog of available images via the **OS** and **Appliances** tabs:

- **Debian 13** (Trixie)
- **Rocky Linux**
- And other systems available in the Cloud Temple Marketplace

Select the desired operating system and choose the version from the associated dropdown menu.

### Step 4 — Template

![Step 4: Template](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape4_gabarit.png)

Choose a **predefined template** or create a **Custom template**:

- `dev-1`: 1 vCPU
- `dev-2`: 2 vCPU / 8 GB RAM (selected by default)
- **Custom**: freely enter the number of vCPUs and the amount of RAM

### Step 5 — Name and Backup Policy

![Step 5: Name and Backup Policy](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape5_nom_sauvegarde.png)

Fill in:

| Parameter | Description |
|-----------|-------------|
| **Name** | Unique name of your VM within the tenant |
| **Backup Policy** | `No Backup` by default, or a retention policy if the backup option is subscribed |

This step also displays a summary of the selected operating system and the system disk size.

### Step 6 — Cloud Init

![Step 6: Cloud Init](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape6_cloudinit.png)

This step is **optional**. It allows you to pre-configure your VM on first boot via two editors:

- **Cloud Config**: SSH key injection, hostname configuration, package installation, etc.
- **Network Config**: static network configuration (Netplan format)

Example of a minimal Cloud Config:

```yaml
#cloud-config
hostname: mon-serveur-01
ssh_authorized_keys:
  - ssh-rsa AAAA...votre_cle_publique
packages:
  - htop
```

A checkbox allows you to **delete the Cloud Init configuration disk** after the first boot (recommended for security).

### Step 7 — Disks

![Step 7: Disks](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape7_disques.png)

Configure the disk(s) of your VM:

- **System disk**: created automatically (`system-disk-1`), size determined by the OS
- **Additional disks**: add extra volumes with the desired name, capacity, and storage type

Two storage types are available:

| Type | IOPS |
|------|------|
| **Standard** | ~1,500 IOPS/TB |
| **Enterprise** | ~7,500 IOPS/TB |

### Step 8 — Network Adapters

![Step 8: Network Adapters](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape8_reseau.png)

Associate your VM with a network from the dropdown menu. Two types of networks are available:

- **Private Backbone** (e.g. PACKFR): shared private network with logical isolation
- **VPC**: fully dedicated private network with advanced segmentation

### Step 9 — Summary

![Step 9: Summary](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape9_sommaire.png)

Review the full summary before launching the provisioning:

- General information (family, AZ, model, name, backup)
- Template (CPU, RAM)
- Cloud Init configuration
- Virtual disks
- Network

Click **Create** to launch the deployment. The VM is provisioned in a few minutes.

## Managing Your Virtual Machines

From the list, click on a VM to open its detail panel.

### Information Tab

![VM Detail - Information](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_informations.png)

View and modify your VM settings:
- Name, UUID, availability zone
- Instance family, OS model
- CPU, RAM (modifiable when VM is off)
- Backup policy

Action icons allow you to **start**, **stop**, **restart**, or **open the console** of the VM.

### Disks Tab

![VM Detail - Disks](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_disques.png)

View attached disks and add extra volumes via the **+ Add a disk** button.

From this same button, you can also [import a VHD or VMDK image from object storage](tutorials/import_disks.md) to attach it as a new data disk.

### Network Adapters Tab

![VM Detail - Network](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_reseau.png)

View the VM's network interfaces (network name, MAC address, IPv4/IPv6 address).

### Snapshots Tab

![VM Detail - Snapshots](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_snapshots.png)

Create and manage snapshots of your VM via the **+ Create a snapshot** button. The required permissions are detailed in the tutorial [Taking and managing snapshots](./tutorials/snapshots.md#prerequisites).

### Health Tab

In the VM card, open the **Health** tab to view its CPU and memory usage history, read and write throughput per disk, and the VM's read and write IOPS.

The disk charts measure read and write activity. The provisioned capacity is indicated in the VM card.

To use this data in Grafana or another PromQL-compatible tool, see the [VM Instances metrics reference in Observability](../../console/metrics/concepts.md#vm-instance-metrics-in-prometheus).

## Automation and Infrastructure as Code

The VM Instances service is fully automatable:

### Via the REST API

The Cloud Temple REST API allows full programmatic control of the virtual machine lifecycle.

API reference: [https://shiva.cloud-temple.com/api/](https://shiva.cloud-temple.com/api/)

### Via Terraform

The Cloud Temple Terraform provider allows you to manage your VM Instances as Infrastructure as Code.

```hcl
# Exemple de ressource VM Instances avec Terraform
# Consultez la documentation du provider pour les attributs disponibles
resource "cloudtemple_compute_vm_instance" "example" {
  # ...
}
```

See the [Terraform documentation](/terraform) for provider installation and configuration.

## Useful Resources

- [Cloud Temple public documentation](https://docs.cloud-temple.com/home)
- [API reference](https://shiva.cloud-temple.com/api/)
- [Terraform documentation](/terraform)
- [Availability zone concepts](../../additional_content/concepts_regional.md#availability-zones)
