---
title: Frequently Asked Questions
---

## Can you directly import the VMDK disk of an Amazon EC2 instance?

A VMDK file exported from Amazon EC2 is not sufficient to directly deploy the complete virtual machine. To deploy a VM from a template [OVF](./tutorials/deploy_vm_template.md), publish the template in the catalog. Validate the compatibility of the export and the migration method before deciding whether to rebuild the VM.

## Where are IaaS VMware backups stored?

IaaS VMware backups are stored in a different availability zone and on a different physical site than the virtual machine. The service operation is described in the **Backup and continuity** section of the [IaaS VMware](./concepts.md) documentation.
