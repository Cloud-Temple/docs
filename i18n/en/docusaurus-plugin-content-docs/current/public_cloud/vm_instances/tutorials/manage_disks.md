---
title: Managing VM Disks
---

This tutorial explains how to add an additional storage disk to an already deployed VM and prepare it from the operating system.

To reuse the content of an existing VHD or VMDK image, refer to the [Import a disk from object storage](import_disks.md) tutorial instead. The partitioning and formatting steps below only apply to a **new empty disk**.

## Prerequisites

- An active VM Instance in your tenant

## Step 1 — Access the VM's disks

From the VM Instances list, click on your VM's row to open its detail panel.

![VM Detail - Disks](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_disques.png)

Navigate to the **Disks** tab (disk icon in the left sidebar of the detail panel). You will see the list of disks currently attached to the VM, with each disk's name, size, and storage type.

## Step 2 — Open the add disk form

Click the **+ Add a disk** button at the top right of the disks table.

If the wizard displays a **Type** step, choose **Create a disk**, then click **Next**. The other option, **Import from object storage**, allows you to reuse an existing image.

![Add disk modal](@site/docs/public_cloud/vm_instances/images/vm_instances_ajout_disque_modal.png)

The **Add a disk** form opens with the following fields:

| Field | Description |
|-------|-------------|
| **Name** | Disk identifier in the console |
| **Storage type** | Standard (~1,500 IOPS/TiB) or Enterprise (~7,500 IOPS/TiB) |

## Step 3 — Configure and add the disk

Fill in the parameters:

1. **Name**: enter a descriptive name, e.g. `data-postgresql`
2. **Storage type**:
   - Choose **Standard** for general data (logs, files, backups)
   - Choose **Enterprise** for databases or I/O-intensive workloads

If the wizard has multiple steps, click **Next** to review the **Summary**, then click **Add**. In the simple form, click **Add** directly. The disk is attached to the VM in real time, without the need for a restart.

## Step 4 — Partition and mount the disk (inside the VM)

After adding from the console, connect to your VM and initialize the disk:

```bash
# Lister les disques disponibles
lsblk

# Créer une partition (remplacez /dev/vdb par le bon device)
sudo fdisk /dev/vdb
# Dans fdisk, tapez : n → p → 1 → Entrée → Entrée → w

# Formater la partition
sudo mkfs.ext4 /dev/vdb1

# Créer le point de montage
sudo mkdir -p /data

# Monter le disque
sudo mount /dev/vdb1 /data

# Vérifier le montage
df -h /data

# Rendre le montage persistant au redémarrage
echo '/dev/vdb1 /data ext4 defaults 0 2' | sudo tee -a /etc/fstab
```

:::caution
Adapt the device name (`/dev/vdb`, `/dev/vdc`, etc.) according to the output of the `lsblk` command. The first additional disk is generally `/dev/vdb`.
:::

## Going further

- For a high-performance disk, use the **Enterprise** type (~7,500 IOPS/TiB) — ideal for PostgreSQL, MySQL, or any I/O-intensive workload.
- You can attach up to **16 volumes** per VM, with a maximum size of **2 TiB** per volume.
- Billing is based on **allocated GiB**, regardless of actual usage.
