---
title: Getting Started Guide
---
import shivaVmHome from '@site/docs/iaas_vmware/images/shiva_vm_home.png'
import shivaVmHomeDesc from '@site/docs/iaas_vmware/images/shiva_vm_home_desc.png'
import shivaVmHomeAlarme from '@site/docs/iaas_vmware/images/shiva_vm_home_alarme.png'
import shivaVmActions from '@site/docs/iaas_vmware/images/shiva_vm_actions.png'
import shivaVmInformations from '@site/docs/iaas_vmware/images/shiva_vm_informations.png'
import shivaVmBandeauRapide from '@site/docs/iaas_vmware/images/shiva_vm_bandeau_rapide.png'
import shivaVmVueRapide from '@site/docs/iaas_vmware/images/shiva_vm_vue_rapide.png'
import shivaVmInfosGenerales from '@site/docs/iaas_vmware/images/shiva_vm_infos_generales.png'
import shivaVmInfosAvancees from '@site/docs/iaas_vmware/images/shiva_vm_infos_avancees.png'
import shivaEditCpuRam from '@site/docs/iaas_vmware/images/shiva_edit_cpu_ram.png'
import shivaVmDiskctrl_001 from '@site/docs/iaas_vmware/images/shiva_vm_diskctrl_001.png'
import shivaCpool_010 from '@site/docs/iaas_vmware/images/shiva_cpool_010.png'
import shivaCpool_011 from '@site/docs/iaas_vmware/images/shiva_cpool_011.png'
import shivaCpool_012 from '@site/docs/iaas_vmware/images/shiva_cpool_012.png'
import shivaCatalogs from '@site/docs/iaas_vmware/images/shiva_catalogs.png'
import shivaCatalogs_002 from '@site/docs/iaas_vmware/images/shiva_catalogs_002.png'
import shivaVmTemplate_002 from '@site/docs/iaas_vmware/images/shiva_vm_template_002.png'
import shivaVmTemplate_001 from '@site/docs/iaas_vmware/images/shiva_vm_template_001.png'
import shivaVmAdv_001 from '@site/docs/iaas_vmware/images/shiva_vm_adv_001.png'
import shivaVmAdv_002 from '@site/docs/iaas_vmware/images/shiva_vm_adv_002.png'
import shivaVmAdv_003 from '@site/docs/iaas_vmware/images/shiva_vm_adv_003.png'
import shivaVmAdv_004 from '@site/docs/iaas_vmware/images/shiva_vm_adv_004.png'
import shivaCpool_001 from '@site/docs/iaas_vmware/images/shiva_cpool_001.png'
import shivaEsx_001 from '@site/docs/iaas_vmware/images/shiva_esx_001.png'
import shivaEsx_002 from '@site/docs/iaas_vmware/images/shiva_esx_002.png'
import shivaCpool_003 from '@site/docs/iaas_vmware/images/shiva_cpool_003.png'
import shivaCpool_004 from '@site/docs/iaas_vmware/images/shiva_cpool_004.png'
import shivaCpool_005 from '@site/docs/iaas_vmware/images/shiva_cpool_005.png'
import shivaCpool_009 from '@site/docs/iaas_vmware/images/shiva_cpool_009.png'
import shivaCpool_007 from '@site/docs/iaas_vmware/images/shiva_cpool_007.png'
import shivaCpool_008Build from '@site/docs/iaas_vmware/images/shiva_cpool_008_build.png'
import shivaCpool_008Firm from '@site/docs/iaas_vmware/images/shiva_cpool_008_firm.png'
import shivaCpool_006 from '@site/docs/iaas_vmware/images/shiva_cpool_006.png'
import shivaSupport from '@site/docs/console/images/console_support_acces.jpg'
import shivaVmPolitiquesBackupAssignMandatory from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_assign_mandatory.png'
import shivaVmPolitiquesBackup from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup.png'
import shivaVmDisquesVirtuelsPolitiques from '@site/docs/iaas_vmware/images/shiva_vm_disques_virtuels_politiques.png'
import shivaVmPolitiquesBackupExecute from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_execute.png'
import shivaVmPolitiquesBackupExecute2 from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_execute2.png'
import shivaVmPolitiquesBackupRetirer from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_retirer.png'
import shivaVmPolitiquesBackupRetirerImpossible from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_retirer_impossible.png'
import shivaBackupHeld_001 from '@site/docs/iaas_vmware/images/shiva_backup_held_001.png'
import shivaBackupHeld_002 from '@site/docs/iaas_vmware/images/shiva_backup_held_002.png'
import shivaVmBackupRestaurer from '@site/docs/iaas_vmware/images/shiva_vm_backup_restaurer.png'
import shivaVmBackupTest from '@site/docs/iaas_vmware/images/shiva_vm_backup_test.png'
import shivaVmBackup_2prod from '@site/docs/iaas_vmware/images/shiva_vm_backup_2prod.png'
import iaasVmwareClusterProvisionedMemory from '@site/docs/iaas_vmware/images/iaas_vmware_cluster_provisioned_memory.png'
import iaasVmwareClusterUsedMemory from '@site/docs/iaas_vmware/images/iaas_vmware_cluster_used_memory.png'
import iaasVmwareClusterWorstCaseAllocationMemory from '@site/docs/iaas_vmware/images/iaas_vmware_cluster_worst_case_allocation_memory.png'
import iaasVmwareEsxMemory from '@site/docs/iaas_vmware/images/iaas_vmware_esx_memory.png'

## Compute

### Virtual Machine Management

The interface for managing your virtual machines is available in the Console under the __'IaaS'__ menu located on the green banner on the left side of the screen.

### Virtual Machine List

In the __'Virtual Machines'__ section, you have access to the list of your virtual machines hosted on your trusted Cloud.

<img src={shivaVmHome} />

You have access to the following information for each virtual machine:

- its name,
- the tags assigned to it,
- its status (powered off, powered on, in progress, host disconnected, or invalid),
- its manager (in a VMware environment, the associated vCenter),
- its operating system,
- The number of virtual CPUs (vCPU),
- The amount of virtual memory (vRAM).

### Actions on Virtual Machines

The following actions are available from this interface:

- Refresh the virtual machine list;
- Export the list in CSV format;
- Filter the list;
- Search for a virtual machine by name;
- Create a new virtual machine.

<img src={shivaVmHomeDesc} />

__An alert banner may be displayed at the top of the list__: it indicates that critical alarms have been triggered on one or more of your virtual machines.
The __'View'__ button allows you to review the virtual machines affected by this notification.

<img src={shivaVmHomeAlarme} />

When you click on the green dropdown arrow on the right side of the list for a virtual machine:

<img src={shivaVmActions} />

You gain access to all information related to it:

<img src={shivaVmInformations} />

A quick banner allows you to perform the following actions:

<img src={shivaVmBandeauRapide} />

- Power on the virtual machine;
- Power it off;
- Restart it;
- Modify the guest OS power options;
- Open the console;
- Mount an ISO;
- Unmount an ISO;
- Clone the virtual machine;
- Move it (vMotion);
- Rename it;
- Delete it.

A quick view provides a visualization of the __storage__, __CPU__, and __RAM__ of the virtual machine.

<img src={shivaVmVueRapide} />

In the __'General Information'__ tab, you will find detailed information about your virtual machine, such as its OS, its physical location (datacenter, datastore, etc.), RAM, CPU, IP addresses, logs, and more.

<img src={shivaVmInfosGenerales} />

From this view, you can perform the following actions:

- Modify the operating system (the virtual machine must be powered off),
- Update the hardware version (the virtual machine must be powered off),
- Modify the RAM or CPU.

An __'Advanced'__ tab allows you to view more specific information such as "VMware tools" info, hardware version, manager, etc...

<img src={shivaVmInfosAvancees} />

### Virtual Machine Snapshots

A snapshot captures the state of a virtual machine at a given point in time. It serves as a rollback point before an intervention, such as an update or a migration.

The following operations are available on virtual machine snapshots:

- create a snapshot;
- modify its name and description;
- delete it;
- restore the virtual machine to the snapshot state.

The required permissions are as follows:

| Operation | Permission |
|---|---|
| View snapshots | `compute_iaas_vmware_read` |
| Create, modify, delete, or restore a snapshot | `compute_iaas_vmware_snapshot` **or** `compute_iaas_vmware_management` |
| Restore a virtual machine attached to a VPC network | In addition to the line above: `vpc_write` |

Disk consolidation and other virtual machine management operations (modification, deletion, etc.) remain reserved for the `compute_iaas_vmware_management` permission. To delegate only snapshots, for example to a script, see the [PAT limited to snapshots](../console/api.md#snapshot-only-pat).

:::warning[Restoring a snapshot]
Restoring a snapshot reverts the virtual machine to the snapshot state: any data written since then is lost. A `compute_iaas_vmware_snapshot` permission therefore remains a sensitive right.
:::

### Editing the RAM or CPU of a Virtual Machine

Go to the __'Virtual Machines'__ tab, display the details of a virtual machine,
select the __'General Information'__ tab, and click on the edit button for the variable to modify:

<img src={shivaEditCpuRam} />

### Disk Modes

You can add different disk modes:

- __Persistent__: Changes are immediately and permanently written to the virtual disk. __This is the recommended mode.__
- __Independent non-persistent__: Changes made to the virtual disk are logged in a new log file and deleted upon power off. Not affected by snapshots. __It is not supported by backup.__
- __Independent persistent__: Changes are immediately and permanently written to the virtual disk. Not affected by snapshots. __It is not supported by backup.__

### Virtual Machine Controller Management

You can modify the disk controller type for your virtual machine.

<img src={shivaVmDiskctrl_001} />

Virtual machines can be equipped with SCSI and NVME controllers, with a limit of 4 controllers of each type. Each controller can manage up to 15 disks.

A SCSI controller can be configured with different subtypes: Para Virtual, Bus Logic, LSI Logic, or LSI Logic SAS.

The Para Virtual controller is distinguished by its extended capacity. It can support up to 64 disks when the hardware version of the virtual machine is compatible with an ESXi version 6.7 or higher.

> __Important__: If you want to modify the type of a Para Virtual controller that has more than 15 disks, you must first detach the disks on the affected slots.

### Virtual Machine Console

The console of a virtual machine is accessible from the virtual machine list by clicking on the __'Console'__ icon:

<img src={shivaCpool_010} />

A new tab in your browser opens and the console of your machine is displayed, based on a __VNC__ client:

<img src={shivaCpool_011} />

In the __VNC__ menu, it is possible:

- to request the sending of special key combinations,
- to force a keyboard mapping (in case we could not correctly identify your keyboard),
- to open a text field that can be sent to the machine. This method replaces the old non-functional clipboard,
- to switch to full-screen mode.

__Note__:
Window scaling is automatic.

#### Keyboard Layout Support

Input performed in the console depends on the keyboard language of your web browser, the keyboard language of the virtual machine, and whether the 'enforce keyboard' option is enabled on the left side of the screen. Here is a summary of the possible situations:

| Physical machine keyboard language (input) | Virtual machine keyboard language | 'enforce keyboard' option selected | Result (output)        |
| ------------------------------------------------- | ----------------------------------------- | -------------------------------------- | ------------------------ |
| French                                          | French                                  | No                                     | ✅                       |
| French                                          | French                                  | Yes                                    | Not recommended          |
| French                                          | English                                 | No                                     | English                  |
| French                                          | English                                 | Yes                                    | ✅                       |
| English                                         | French                                  | No                                     | French                   |
| English                                         | French                                  | Yes                                    | ✅                       |
| English                                         | English                                 | No                                     | ✅                       |
| English                                         | English                                 | Yes                                    | Not recommended          |

__Note__:

- If certain characters do not pass through manual input, you can try via the clipboard.

#### Clipboard Functionality

This feature allows you to send an entire string of characters to your virtual machine. It is important to note that the "enforce keyboard" key affects how this string of characters
will be transmitted to your virtual machine. If you notice during console input that the "enforce keyboard" option is necessary, remember to enable it before using the clipboard.
This feature can be used to send a password, a command, or a configuration file content, for example:

<img src={shivaCpool_012} />

Upon clicking the "Paste" button, the content of your text field is sent to your virtual machine.

### Cloud Temple Virtual Machine Catalogs

Cloud Temple provides you with a catalog of `Templates` that is regularly enriched and updated by our teams.
It currently includes several dozen `Templates` and images to deploy on your virtual machines.

<img src={shivaCatalogs} />

To publish an ISO/OVF, go to the __'Catalog'__ view and click on the __'publish files'__ button at the top of the page:

<img src={shivaCatalogs_002} />

It is possible to convert a VM into a template and export it to the catalog. To do so, select a virtual machine and use the __'clone'__ action button:

<img src={shivaVmTemplate_002} />

Select __'Export as vm-template'__:

<img src={shivaVmTemplate_001} />

Then fill in the required information. It will then be possible to deploy a new VM from the template using the __'New virtual machine'__ button or from the __'Catalogs'__ page. It is also possible to export the VM in OVF format.

__Good to know__: it is possible to convert an OVA file to OVF and vice versa.
The most commonly used method is VMware Converter, but there is also a simple method using ```tar```

Extracting the ova file:

```
tar -xvf vmName.ova
```

Creating an OVA file from an OVF file:

```
tar -cvf vmName-NEW.ova vmName.ovf vmName-disk1.vmdk vmName.mf
```

### Advanced Virtual Machine Configuration: Extra Config

Extra Config provide a flexible way to include key=value pairs in a virtual machine's configuration. The keys and values are interpreted by the system when the virtual machine is deployed.

You can now modify __Extra Config__ type properties yourself in the advanced options of a virtual machine:

<img src={shivaVmAdv_001} />

You can add a property from a list of keys. Additionally, you can modify the value of a key that you have added yourself. Existing key=value pairs cannot be modified.

Please contact support for any request to add new keys.

<img src={shivaVmAdv_002} />

__Note__ : *For GPU usage by the virtual machine, it is mandatory to enable the 'pciPassthru.use64bitMMIO' key and to allocate the required amount of MMIO (Memory-mapped I/O) space via 'pciPassthru.64bitMMIOSizeGB'. It is strongly recommended to refer to the [official Nvidia documentation](https://docs.nvidia.com/vgpu/17.0/grid-vgpu-release-notes-vmware-vsphere/index.html#tesla-p40-large-memory-vms).*

### Advanced Virtual Machine Configuration: vAPP

You can also modify __vAPP__ type properties in the advanced options of a virtual machine:

<img src={shivaVmAdv_003} />

You can add a property, modify it, or delete it. Four types of properties are available: String, Number, Boolean, Password:

<img src={shivaVmAdv_004} />

__Note__ : *The virtual machine must be stopped to modify its vAPP properties.*

### Managing __'hypervisors'__ and __'Cpools'__ (hypervisor clusters)

The management of your hypervisors is done in the __'Compute'__ submenu of the __'IaaS'__ menu, located in the green banner on the left side of your screen.

<img src={shivaCpool_001} />

In this submenu, you have a view of:

- The hypervisor software stack, their AZ and their resources,
- The backup software stack.

As of January 2024, the hypervisor offering available on the Cloud Temple qualified infrastructure is based on VMware. The backup software used is IBM Spectrum Protect Plus.

### Managing VMware Clusters

To access VMware cluster management, click in the __'Compute'__ submenu of the __'IaaS'__ menu:

By default, the first tab lists all hypervisors (across all clusters):

<img src={shivaEsx_001} />

It is possible to view the details of a hypervisor by clicking on its name:

<img src={shivaEsx_002} />

There is a tab per hypervisor cluster to view the details of each:

<img src={shivaCpool_003} />

If you click on a cluster, you see a summary of its composition:

- The total compute power expressed in GHz,
- The total available memory and the used ratio,
- The total storage space (all types combined) as well as the used share,
- The automation mechanisms for compute blade unavailability (__'Vsphere DRS'__),
- The number of virtual machines,
- The number of hypervisors.

#### Interpreting the displayed consumption data

<img src={iaasVmwareClusterProvisionedMemory} />

__Allocated Memory (Cluster) :__ This graph represents the total amount of memory allocated to the cluster.

<img src={iaasVmwareClusterUsedMemory} />

__Consumed Memory (Cluster) :__ This view displays the memory actively consumed only by the virtual machines of the cluster. This corresponds to the physical memory actually used by the VMs for their operations, which is a key indicator of the current workload.

<img src={iaasVmwareClusterWorstCaseAllocationMemory} />

__Worst-Case Allocation (Cluster) :__ This graph illustrates the memory that would be required if all virtual machines in the cluster were to simultaneously consume the full amount of memory allocated to them (the maximum consumption scenario). The result also includes the memory required for the cluster's operation as well as various VMware-specific parameters (the calculation is not simply equal to the sum of the RAM of all virtual machines). This allows anticipating critical resource needs and preventing memory exhaustion.

<img src={iaasVmwareEsxMemory} />

__Consumed Memory (ESX) :__ Unlike the cluster graphs, this one shows the entire memory consumed on a specific ESX host. This includes not only the memory used by the virtual machines hosted on this host, but also the memory consumed by the hypervisor system itself (ESXi overhead).

<img src={shivaCpool_004} />

You see displayed for each hypervisor in the __'Hosts'__ tab:

- __CPU__ and __Memory__ usage,
- The number of assigned virtual machines,
- The availability of a new build for the hypervisor operating system where applicable,
- The hypervisor status (connected in production, in maintenance, powered off, ...),
- An action menu.

<img src={shivaCpool_005} />

Several actions are possible from the __'Hosts'__ tab:

- order new hypervisors via the __'Add a host'__ button:

<img src={shivaCpool_009} />

- ability to view __the details of a hypervisor__:

<img src={shivaCpool_007} />

- to enter or exit the __maintenance state__ of a hypervisor,
- to __update__ the hypervisor where applicable; to do so, __it must be in maintenance__. There are two types of updates:

1. VMware builds (new versions of the hypervisor):

<img src={shivaCpool_008Build} />

1. The firmware update of your compute blade (bios and daughter card firmware):

<img src={shivaCpool_008Firm} />

*__Remark__* :

- *Cloud Temple makes builds available for hypervisors at regular intervals.
It is important to regularly update your hypervisors, particularly to allow the application of security patches.
However, __we do not update your hypervisors on our own__. Cloud Temple has no visibility into the availability commitments of your workloads.
We therefore leave it to you to implement your change management and apply the new builds at the most appropriate time.*
- *The update process is fully automated. You must have at least two hypervisors in your cluster to allow an update without service interruption.*

{/*TODO: Add missing page. */}
{/* -*It is necessary to have the appropriate permissions to perform the various actions.**/}

You also see all affinity/anti-affinity rules for your hypervisor cluster in the __'Rules'__ section.

### Managing the Affinity of Your Virtual Machines

__Affinity and anti-affinity rules__ allow you to control the placement of virtual machines on your hypervisors.
They can be used to manage the resource usage of your __'Cpool'__.
For example, they can help balance the workload between servers or isolate resource-intensive workloads.
In a VMware __'Cpool'__, these rules are often used to manage the behavior of virtual machines with vMotion.
vMotion allows moving virtual machines from one host to another without service interruption.

You can configure through rule management:

- __Affinity Rules__ : These rules ensure that certain virtual machines are run on the same physical host.
They are used to improve performance by keeping virtual machines that communicate frequently
together on the same server to reduce network latency. Affinity rules are useful in scenarios
where performance is critical, such as in the case of databases or applications that require fast communication between servers.

- __Anti-Affinity Rules__ : Conversely, these rules ensure that certain virtual machines are not run
on the same physical host. They are important for availability and resilience, for example,
to prevent critical machines from all being affected in the event of a single server failure.
Anti-affinity rules are crucial for applications requiring high availability,
such as in production environments where fault tolerance is a priority.
For example, you do not want your two Active Directory servers to be on the same hypervisor.

When creating a rule, you define the rule type (affinity / anti-affinity), the rule name,
its activation state (__'Status'__) and the affected machines in your hypervisor cluster.

<img src={shivaCpool_006} />

*Remark: the affinity/anti-affinity rules offered in the console are rules concerning virtual machines among themselves (no rules between hypervisors and virtual machines).*

## Backup

### Creating a Backup Policy

To add a new backup policy, you must submit a request to support. Support is accessible from the lifebuoy icon in the top right corner of the window.

The creation of a new backup policy is done through __a service request__ specifying:

    The name of your Organization
    The name of a contact with their email and phone number to finalize the configuration
    The name of the tenant
    The name of the backup policy
    The characteristics (x days, y weeks, z months, ...)

<img src={shivaSupport} alt="Lifebuoy icon providing access to support" />

### Assigning a Backup Policy to a Virtual Machine

When an SLA is assigned to a virtual machine (VM), all disks associated with that VM automatically inherit the same SLA. Subsequently, it is possible to manually trigger the backup execution via the "Backup Policies" tab. In the absence of a manual trigger, the backup will run automatically according to the schedule configured by the SLA.

SecNumCloud makes it mandatory to assign a backup policy to a virtual machine before its startup. Otherwise, you will receive the following notification:

<img src={shivaVmPolitiquesBackupAssignMandatory} />

Click on the __'Backup Policies'__ tab in your virtual machine's menu. You can view the backup policy(ies) assigned to it there.

To assign a new backup policy to the virtual machine, click on the __'Add a policy'__ button and select the desired backup policy.

<img src={shivaVmPolitiquesBackup} />

### Assigning a Backup Policy to a Virtual Disk

It is also possible to assign an SLA directly to a specific virtual disk of a machine. In this case, the virtual machine does not inherit this SLA applied individually to the disk. However, it is not possible to manually trigger the backup execution at the disk level, as this feature is not supported in Spectrum Protect Plus.

On the other hand, it is possible to exclude certain disks from one or more backup policies (SLAs) of the VM, which allows unassigning one or more SLA(s) on a per-disk basis. This approach offers the flexibility to manually trigger the execution of an SLA backup without affecting all disks of the virtual machine, thus enabling more granular backup management.

Click on the action bar of the disk to which you want to assign a backup policy. Then, click on __'Policies'__ and select the desired backup policy.

<img src={shivaVmDisquesVirtuelsPolitiques} />

*Note* : The policy to be added must be located in a different availability zone from the virtual machine.

### Executing a Backup Policy

In the __'Backup Policies'__ menu of your virtual machine, click on the __'Execute'__ button in the __'Actions'__ column of the backup policy you wish to execute.

<img src={shivaVmPolitiquesBackupExecute} />

To execute a backup policy, you can also go from the __'Backups'__ section in the menu of
your virtual machine. Click on the __'Execute backup'__ button, then select the backup you wish to execute from the dropdown list.

<img src={shivaVmPolitiquesBackupExecute2} />

### Removing a Backup Policy

In the __'Backup Policies'__ menu of your virtual machine, click on the __'Remove'__ button in the __'Actions'__ column of the backup policy you wish to remove.

<img src={shivaVmPolitiquesBackupRetirer} />

__Warning, it is not possible to remove the last SLA on a powered-on virtual machine:__

<img src={shivaVmPolitiquesBackupRetirerImpossible} />

### Deleting a Backup Policy: Case of a Suspended Backup Policy ("Held")

When the last resource is disassociated from an SLA policy, the system automatically detects this situation. As a result, all jobs related to that SLA policy automatically switch to the "Suspended" ("Held") state. It is important to note that at this stage, direct deletion of the SLA policy is not possible due to the existence of dependent jobs. To proceed with the deletion of the policy, a series of steps must be followed.

You must verify that the affected jobs are indeed in the "Suspended" state. Once this verification is done, these jobs can be deleted. Only after deleting these dependent jobs can the SLA policy be permanently removed from the system.

A particular case deserves specific attention: adding a new resource to an SLA policy whose dependent jobs have not been deleted. In this situation, the job identifiers will be retained. However, it is crucial to note that jobs in the "Suspended" state will not automatically resume. Manual intervention will be necessary to reactivate them and allow their execution.

note: For any clarification on this situation, contact Cloud Temple support.

The Cloud Temple console prevents the assignment of a virtual machine to a suspended policy:

<img src={shivaBackupHeld_001} />

Similarly, it is not possible to start a virtual machine that is associated with a suspended backup policy:

<img src={shivaBackupHeld_002} />

### Restoring a backup

The __'Backups'__ tab in your virtual machines menu allows you to access the list of backups for that machine.
To restore a backup, click the __'Restore'__ button on the line corresponding to the backup you wish to restore.

<img src={shivaVmBackupRestaurer} />

1. __Production mode__ : Production mode enables disaster recovery on the local site from primary storage or a remote disaster recovery site, by replacing the original machine images with recovery images. All configurations are transferred as part of the recovery, including names and identifiers, and all data copy jobs associated with the virtual machine continue to run. As part of a production mode restore, you can choose to replace the storage in the virtual machine with a virtual disk from a previous virtual machine backup.

2. __Test mode__ : Test mode creates temporary virtual machines for development, testing, snapshot verification, and disaster recovery verification based on a repeatable schedule, without impacting production environments. Test machines run as long as necessary to perform the test and verification, then they are cleaned up. Through isolated networking, you can establish a safe environment to test your work without interfering with the virtual machines used for production. Virtual machines created in test mode have unique names and identifiers to avoid any conflict in your production environment.

3. __Clone mode__ : Clone mode creates copies of virtual machines for use cases requiring permanent or long-running copies for data exploration or duplication of a test environment on an isolated network. Virtual machines created in clone mode have unique names and identifiers to avoid any conflict in your production environment. In clone mode, you must be mindful of resource consumption as clone mode creates permanent or long-term machines.

__The restore defaults to "TEST" mode to preserve production__ and you can choose the name of the restored VM:

<img src={shivaVmBackupTest} />

Note that if the tests are satisfactory, it is possible to switch a virtual machine from test mode to production mode:

<img src={shivaVmBackup_2prod} />
