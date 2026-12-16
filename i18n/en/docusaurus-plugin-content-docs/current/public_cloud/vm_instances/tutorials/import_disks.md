---
title: Importing a disk from object storage
---

import importChoixType from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_02_choix_type.jpg'
import importChoixFichier from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_05_choix_fichier.jpg'
import importConfiguration from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_06_configuration.jpg'
import importSommaire from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_07_sommaire.jpg'

This tutorial explains how to import a **VHD or VMDK** image from the **Cloud Temple Object Storage** service and attach it as a **new data disk** to an existing VM Instance, from the Cloud Temple Console.

The import preserves the image content. It does not replace the system disk and does not create a new virtual machine.

## Prerequisites

- An existing VM Instance in the selected tenant, available for a disk operation. The import from this wizard is not offered for the **Enterprise** family.
- The VM Instances management permission (`public_cloud_vm_instances_management`).
- The Object Storage service enabled and the `object-storage_read` read permission.
- A compatible image already uploaded to a bucket in the tenant. To transfer it, see the [object storage quickstart guide](/storage/oss/quickstart.md).
- A storage type available for the VM and a sufficient quota for the **virtual capacity** of the image, which can be larger than the size of the file stored in the bucket.

For a private or custom bucket, VM Instances access must be authorized. The wizard allows granting this access with the `object-storage_write` permission, as described in [Step 3](#step-3--authorize-access-and-choose-the-file).

## Preparing the disk image

### Formats offered in the Console

| Format | Preparation |
| --- | --- |
| **Dynamic VHD** (`.vhd`) | Use a standalone dynamic VHD. Fixed or differential VHDs must be converted beforehand. |
| **VMDK** (`.vmdk`) | Use the disk from a compatible OVF/OVA export (`streamOptimized`) or a standalone `monolithicSparse` VMDK. A descriptor alone, a disk dependent on a parent, or a disk spread across multiple files is not sufficient. |
| **OVA** | First extract the VMDK file from the archive, then upload that file to the bucket. The OVA archive itself cannot be selected for the import. |
| **Other formats** | Convert the image to a dynamic VHD before uploading it. The wizard described here allows selecting the `.vhd` and `.vmdk` extensions. Renaming a file extension does not convert its content. |

To extract an OVA archive, run the following command in a working directory containing your export, named here `export.ova`:

```bash
tar -xf export.ova
```

If a conversion is necessary, work on a completed export that is no longer modified by the source VM. Example with QEMU, where `source.img` designates the image to convert:

```bash
qemu-img convert -p -O vpc -o subformat=dynamic,force_size=on source.img disk.vhd
```

The `force_size=on` option preserves the virtual size of the source. For conversion options, see the [qemu-img documentation](https://www.qemu.org/docs/master/tools/qemu-img.html).

Compatibility is checked during the import: the file extension does not guarantee that its structure is accepted. If a VHD or VMDK is rejected, follow the error message to prepare a compatible image.

### Disk size and source object

The size of the new disk is determined by the **virtual size of the image, rounded up to the nearest GiB**. It is not entered in the wizard. For example, a compressed file of 8 GiB can represent a virtual disk of 100 GiB: it is this virtual capacity that must fit within the storage quota.

:::caution[Preserve the source during the import]
Do not modify, replace, or delete the source object during the import. Also keep the necessary bucket access in place until the operation is complete.
:::

## Step 1 — Open the add disk wizard

1. In the Console, open **Cloud Public > VM Instances**.
2. Select the destination VM to open its detail panel.
3. Open the **Disks** tab.
4. Click on **+ Add a disk**.

{/* CAPTURE 01 — Onglet Disques et bouton Ajouter un disque. */}

At the **Type** step, choose **Import from object storage**, then click on **Next**.

<img src={importChoixType} alt="Étape Type : importer une image depuis le stockage objet." style={{maxWidth: 1200, width: '100%'}} />

If only the empty disk creation form appears, check the VM family, the Object Storage service activation, and your `object-storage_read` permission. The import is not offered for a VM of the **Enterprise** family.

## Step 2 — Select the bucket

At the **Bucket** step, select the bucket containing your image. The list allows searching for a bucket by name. Click on **Next**.

{/* CAPTURE 03 — Étape Bucket, liste ouverte et bucket de démonstration sélectionné. */}

A grayed-out bucket cannot be used for this import. Hover over it to read the reason: the name must in particular respect the format accepted by the wizard.

## Step 3 — Authorize access and choose the file

### Authorize VM Instances to access the bucket

If the private or custom bucket does not yet authorize VM Instances, the **Image file** step displays an authorization request instead of the files.

If both the **Console** and **VM Instances** accesses are missing, click on **Accept both** to authorize them in a single step. If only one access is missing, the button is **Accept**. Then wait for the access to take effect; the message "Authorization request sent. Access will be effective in a few moments." may appear temporarily.

{/* CAPTURE 04 — Demande des accès Console et VM Instances, bouton Accepter les deux. */}

The authorization is granted at the bucket level. It can be revoked from its **Bucket settings** tab; wait for the end of imports using this bucket before removing it. For the rules of this authorization, see [Allowing the Console and VM Instances to access a bucket](../../../storage/oss/tutorials/cloud-temple-access.md).

If you do not have `object-storage_write`, ask an authorized user to grant this access. The accept buttons are then not offered. If the access is already authorized, this request does not appear.

### Choose the image

Browse the bucket tree, open the folder containing the image, and select the `.vhd` or `.vmdk` file to import. The name of the selected file appears above the tree. Click on **Next**.

<img src={importChoixFichier} alt="Étape Fichier image : sélection d'une image VHD dans le bucket de démonstration." style={{maxWidth: 1200, width: '100%'}} />

Ineligible files are disabled; their indication explains the block. Check the format, the file path, and the available quota. If the list cannot be loaded, see the [Troubleshooting](#troubleshooting) section.

## Step 4 — Configure the disk

At the **Disk configuration** step, fill in the following parameters:

| Field | Action |
| --- | --- |
| **Name** | Check the name suggested from the file or enter an explicit name, for example `donnees-archive`. The name is limited to 128 characters; the `ctpub-` prefix is reserved. |
| **Storage type** | Select a type available for the VM, its instance family, and its availability zone. |

<img src={importConfiguration} alt="Configuration du disque : nom, type de stockage et information sur la capacité." style={{maxWidth: 1200, width: '100%'}} />

There is no capacity field for an import: the size is calculated from the image. Click on **Next**.

:::info[Storage estimation]
The wizard does not display a storage cost estimation for an import. A box in the configuration and the summary specifies that the capacity is defined in the file and cannot be determined by the wizard before the import. Pricing terms are available in the [public pricing catalog](https://www.cloud-temple.com/en/our-public-rates/).
:::

## Step 5 — Verify and start the import

The **Summary** step summarizes:

- the source: bucket, file path, and file size;
- the destination: virtual machine, disk name, and storage type.

In particular, verify the destination VM and the full file path. The size displayed in the **Source** section is that of the file, not necessarily the capacity of the disk that will be created.

<img src={importSommaire} alt="Source dans le sommaire : bucket, fichier image et taille du fichier." style={{maxWidth: 1200, width: '100%'}} />

Click on **Import**. The wizard closes and the operation is launched asynchronously. Closing the wizard does not mean the disk is ready: wait for the end of the import activity.

## Step 6 — Track the progress

In the **Disks** tab, the **Disk import in progress...** banner displays the progress. A bar without a percentage may appear until it becomes available. You can also consult the corresponding activity in the Console.

{/* CAPTURE 08 — Onglet Disques pendant l'import, bandeau et pourcentage visibles. */}

The processing may include an analysis and conversion of the image before its attachment. The percentage may therefore evolve irregularly. The transfer continues if you leave the VM panel.

Wait for the end of the import before launching another operation on the disks of this VM. Deleting the VM or restoring a snapshot may be refused while the import is active.

## Step 7 — Verify the imported disk

When the import succeeds, the new disk appears in the **Disks** table. Check its name, capacity, and storage type, then verify its content from the VM's operating system.

{/* CAPTURE 09 — Tableau Disques après succès, nouveau disque et capacité visibles. */}

If the VM was on but hot-plugging could not be performed, the end-of-operation message may specify that the disk will be visible at the next restart. Check this message before scheduling a restart.

:::warning[Do not format an imported disk]
The imported disk already contains the data from the source image. Do not apply the partitioning or formatting steps from the add empty disk tutorial. Identify the existing partitions and file systems before mounting or bringing them online.
:::

On Linux, identify the new disk and its file systems using your distribution's disk management tools. On Windows, check **Disk Management** and verify the existing volumes; do not accept an initialization or formatting without having verified the expected content.

## Troubleshooting

### The bucket content is not displayed

The **Console** access authorization allows browsing files; the **VM Instances** one allows performing the import. These are two distinct authorizations that the wizard offers to grant in a single step when both are missing.

If a message asks to authorize the Console to access the bucket, click on **Accept** with an account having `object-storage_write`, then retry the loading. Also check that the file has been properly transferred to the selected bucket.

{/* CAPTURE 10 — Message d'accès Console dans le sélecteur de fichiers, avec Accepter. */}

### Authorization is requested without an accept button

Your account does not have `object-storage_write`. Ask a user with this permission to grant the access indicated in the message, then reopen the wizard.

{/* CAPTURE 11 — Demande d'accès VM Instances sans bouton, permission requise visible. */}

### The file cannot be selected or the import is rejected

| Situation | Check or action |
| --- | --- |
| File disabled in the tree | Hover over the file to read the reason. The wizard only accepts the `.vhd` and `.vmdk` extensions and in particular rejects a path containing the `<` character. |
| Incompatible image | Use a compatible standalone export, extract the VMDK from an OVA, or convert the image to a dynamic VHD according to the message received. |
| Insufficient quota or capacity out of range | Check the virtual size of the image and the limits indicated by the service. A small compressed file can correspond to a large-capacity disk. |
| No storage type available | Check the types offered for the VM and the tenant quota. Retry when storage is available or contact support. |
| Another operation is in progress | Wait for it to finish before restarting the import. |

{/* CAPTURE 12 — Fichier désactivé et indication expliquant le refus de sélection. */}

### The import activity fails or its result is uncertain

Consult the activity message and keep its identifier for a potential support request.

- **Source modified, missing, or invalid**: fix the source object and check its access before launching a new import.
- **Temporary read or transfer error**: wait for the end of the activity and follow the message before retrying.
- **Unknown result or attachment/finalization error**: check the disk list and contact support before retrying. A disk may have been created even if the operation could not be confirmed.

{/* CAPTURE 13 — Détail d'une activité d'import échouée, message et identifiant visibles. */}

## Going further

- [Add an empty disk to a VM](/public_cloud/vm_instances/tutorials/manage_disks.md).
- [Consult the VM Instances FAQ](/public_cloud/vm_instances/faq.md).
- [Manage object storage](/storage/oss/quickstart.md).
