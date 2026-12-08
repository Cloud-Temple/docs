---
title: Concepts
---

## Overview

The **VM Instances** service is a shared compute product that allows you to deploy virtual machines on demand, without managing the underlying infrastructure. It offers several service classes, from cost-effective development to critical production, and integrates natively with Cloud Temple networks. You can start with a single VM and scale your usage with no minimum commitment.

### Target audiences and use cases

- **Development teams**: test and staging environments at a controlled cost.
- **Web and application production**: hosting of business applications and websites.
- **Data-intensive applications**: databases, data processing.
- **Enterprises and public sector**: data hosting in a sovereign environment.

## Benefits

| Benefit               | Description                                                                                         |
|------------------------|-----------------------------------------------------------------------------------------------------|
| Flexibility and choice | Multiple service classes and templates to adapt cost to each use case.                       |
| Management simplicity  | The infrastructure is fully managed; VMs are deployed from the Marketplace in a few minutes. |
| Sovereignty           | Data hosted in France, on a SecNumCloud-certified service.                                   |
| Full integration   | Compatible with VPC and Private Backbone, manageable via API and Terraform.                  |
| Scalability            | No minimum: you start with a single VM.                                                   |

## Features

| Feature             | Description                                                                                       |
|----------------------------|---------------------------------------------------------------------------------------------------|
| Service classes         | Development, General Purpose, and Performance (dedicated vCPU).                                        |
| Predefined and custom templates | Ready-to-use templates, or freely chosen number of vCPU and amount of RAM.             |
| Marketplace deployment    | VM creation from the official images in the Cloud Temple Marketplace.                      |
| Cloud-init                 | Automatic pre-configuration of instances at startup.                                         |
| Zone selection           | Selection of the availability zone at deployment time.                                             |
| Snapshots                  | Creation and management of snapshots from the Console.                                               |
| Persistent storage        | System disk and additional Flash volumes, in Standard or Enterprise class.                   |
| Network                     | Up to 7 network interfaces, VPC with floating IP, Private Backbone.                                 |
| Backup (optional)   | Automatic daily backup with retention based on the VM family.                    |

### Deployment and images

VM Instances are deployed from the **official images in the Cloud Temple Marketplace**. The available templates are those from the [Marketplace filtered for OpenIaaS](https://www.cloud-temple.com/marketplace/?m_deployment%5B%5D=openiaas&post_type=marketplace). This curated image catalog guarantees tested, maintained, and ready-to-use environments for each supported operating system.

The service supports **Cloud-init** for automatic pre-configuration of instances at startup (SSH key injection, network configuration, initialization scripts, etc.).

### Migrating an OS not available in the Marketplace

An operating system that is not available in the Marketplace can be migrated via **Veeam Bare Metal Recovery**, subject to technical validation. The VM infrastructure operation is then guaranteed, but not that of the guest OS, its applications, or the required agents when they are not installed or configured correctly. Guest OS support is then limited.

### Automation

The service is fully manageable via:

- **Cloud Temple Console**: graphical interface for daily management and metrics visualization (CPU, RAM, disk);
- **Cloud Temple REST API**: programmatic control of the VM lifecycle;
- **Cloud Temple Terraform Provider**: Infrastructure as Code.

## Architecture

VM Instances run on a shared infrastructure, with strict logical isolation between clients. All volumes are **persistent Flash volumes mounted over the network** (*network-attached*): there is no ephemeral local storage, and your data is retained independently of the virtual machine's state.

Each VM connects to the **VPC** or the **Private Backbone** through its network interfaces, and can be deployed from the Marketplace in the availability zone of your choice.

## Regions and availability zones

The VM Instances service is deployed in the **FR1** region. When creating a virtual machine, you can choose the **availability zone (AZ)** in which it will be hosted. This choice does not require enabling the availability zone feature of the IaaS offering.

For more information on Cloud Temple availability zones and regions, see:

- [Availability zone concepts](../../additional_content/concepts_regional.md#availability-zones)
- [Region concepts](../../additional_content/concepts_regional.md)

## Technical specifications

### Service classes

The service offers three service classes tailored to different types of workloads:

| Class | Description | Resources |
|--------|-------------|------------|
| **Development** | Cost-optimized, for test, integration, and staging environments. Suited to non-critical workloads with variable usage. | Shared |
| **General Purpose** | Optimal vCPU/RAM balance for standard workloads (web applications, microservices, moderate-sized databases). | Shared |
| **Performance** | Designed for intensive workloads requiring high CPU performance. **vCPUs are dedicated** to guarantee consistent performance. | Dedicated vCPU |

### Templates (Flavors)

Predefined templates are offered for each service class. It is also possible to create **custom templates** by freely choosing the number of vCPU and the amount of RAM.

#### Development

Optimized for test, integration, and staging environments at a controlled cost.

| Flavor | vCPU | RAM | Typical use |
|--------|------|-----|------------|
| dev.small | 1 | 2 GB | Unit testing, light CI |
| dev.medium | 2 | 4 GB | Integration, internal tools |
| dev.large | 4 | 8 GB | Staging environment |

#### General Purpose

Suited to web applications, microservices, and moderate-sized databases.

| Flavor | vCPU | RAM | Typical use |
|--------|------|-----|------------|
| gp.small | 1 | 4 GB | Microservice, functional testing |
| gp.medium | 2 | 8 GB | Web server, lightweight application |
| gp.large | 4 | 16 GB | Standard application |
| gp.xlarge | 8 | 32 GB | Medium database |
| gp.2xlarge | 16 | 64 GB | Critical application |

#### Performance

**vCPUs are dedicated** to guarantee consistent performance, even under heavy load.

| Flavor | vCPU | RAM | Typical use |
|--------|------|-----|------------|
| perf.medium | 2 | 4 GB | Light computing, CI/CD |
| perf.large | 4 | 8 GB | Batch processing, encoding |
| perf.xlarge | 8 | 16 GB | Intensive computing |
| perf.2xlarge | 16 | 32 GB | Simulation, analytics |

#### Custom templates

It is possible to create a custom template by freely selecting:

- The number of vCPU
- The amount of RAM

This flexibility allows precise sizing to application needs while optimizing costs.

The following limits apply per VM, depending on the selected family and subject to quota and available capacity.

| Family | Maximum vCPU | Maximum RAM |
| --- | ---: | ---: |
| Development | 16 | 24 GiB |
| General Purpose | 32 | 128 GiB |
| Enterprise (beta) | 32 | 128 GiB |

:::note
Template specifications may evolve. Consult the Cloud Temple console for the up-to-date list.
:::

### Storage

All volumes in the VM Instances service are **persistent Flash volumes mounted over the network** (*network-attached*). There is no ephemeral local storage: your data is retained independently of the virtual machine's state.

#### System disk

Each virtual machine automatically has a **Flash system disk** to host the operating system. This disk is a storage resource of the service and is not free; its size depends on the selected operating system:

- Size: between **15 and 100 GB** depending on the selected OS.

The system disk is billed per **GB**. Its automatic creation with the VM means it is required for OS deployment, not that it is included for free.

#### Additional volumes

It is possible to add additional storage volumes to each virtual machine:

- **Size**: from **1 to 2,048 GB** per volume
- **Maximum number**: 16 volumes per VM
- **Per-family cap**: **2 TB per VM** in Development and General Purpose; **16 TB per VM** in Enterprise
- **Granularity**: allocation per GB
- **Billing**: per allocated GB, with choice of storage class

#### Storage classes

Two block storage classes are available for additional volumes:

| Class | Use | Performance | Minimum size | Maximum size |
| --- | --- | --- | --- | --- |
| **Enterprise** | High-performance block storage for latency-sensitive workloads. | **7,500 IOPS/TB** | **1 GB** | **2,048 GB** |
| **Standard** | Standard block storage suited to most workloads. | **1,500 IOPS/TB** | **1 GB** | **2,048 GB** |

These classes are built on Cloud Temple's [block storage](../../storage/block/block_storage.md), whose page describes the technology and architecture.

### Network

#### Network interface

Each VM instance can have **1 to 7 network interfaces**. Each network interface is associated with **a single network**.

#### Network compatibility

This interface can be connected to two types of Cloud Temple networks:

- **Private backbone network**: shared private network with strict logical isolation between tenants. Ideal for interconnecting your Cloud Temple resources in a controlled environment. [Learn more](../../network/private_network/private_network.md)
- **VPC (Virtual Private Cloud)**: fully managed private network enabling advanced segmentation and fine-grained network configuration of your environments. [Learn more](../../network/vpc/vpc.md)

#### Floating IP

On a **VPC** network, it is possible to associate a **floating IP** with a VM instance. A floating IP is a public IP address that you can freely attach or detach from an instance, independently of its lifecycle.

#### Virtual appliances

The **Stormshield** and **FortiVM** virtual appliances are compatible with the **Enterprise family**, subject to compliance with technical prerequisites and the applicable support scope.

### Limits

- **Volumes**: 16 additional volumes per VM, from 1 to 2,048 GB each.
- **Network interfaces**: 7 per VM, with a single network per interface.
- **Available capacity**: VM creation and restart are subject to available capacity.

## Security and compliance

VM Instances is HDS and ISO 27001 certified, and SecNumCloud qualified.

- **Isolation**: shared environment with strict logical isolation between clients.
- **Encryption**: at-rest encryption of the underlying storage infrastructure is provided by the service. VM Instances does not allow configuring a customer key via an HSM-KMS to encrypt its volumes. Application-level data encryption (file system, database) remains your responsibility.
- **Data residency**: data hosted in France.

<a id="protection-des-données"></a>

## Backup and continuity

### Backup (optional)

Automatic backup is a paid add-on option. When enabled, it runs once per day, between **8:00 PM and 10:00 PM**. The automatic frequency is fixed. The `No Backup` policy disables automatic backup.

| VM family | Retention policies |
| --- | --- |
| **Development (DEV)** and **General Purpose (GP)** | 7, 30, or 90 restore points. |
| **Enterprise** | 7, 30, or 90 days. |

On **DEV** and **GP**, multiple backups performed on the same day each count as a restore point. For example, with a **30 restore points** policy, if 30 backups are performed on the same day, the 30 retained points correspond to that single day.

Backups are stored in dedicated buckets of Cloud Temple's S3 service. These buckets are not directly accessible to clients. VM Instances backups do not support immutability via S3 Object Lock nor file-by-file restoration.

:::info
VM replication is not included.
:::

<a id="sla-et-disponibilité"></a>

## Service availability

The availability target is **99.9% per VM Instance**, measured over a month. It covers compute resources (CPU, RAM); network connectivity and persistent storage have their own commitments. Resource guarantee depends on the chosen service class.

VM tools, pre-installed on Marketplace images, are required for availability measurement: it is recommended not to disable or remove them.

## Responsibilities

The division of responsibilities between the client and Cloud Temple is detailed in the [VM Instances RACI matrix](../../contractual/vm-instances/raci.md).

Access to the service for a **direct client** requires at minimum **Standard Support**, even if the client self-manages the OS and applications. **Basic Support** is intended for clients accompanied by a trained partner.

## Reversibility

| Operation                 | Deliverable                              | Timeline       | Cost       |
|---------------------------|---------------------------------------|-------------|------------|
| Data export        | Disk images, in standard formats | 30 days | No charge |
| Migration assistance | Technical support                     | On request | On quote  |
| Secure purge           | Certificate of destruction             | 7 days     | Included     |

## Pricing

Compute is billed hourly, with no monthly commitment; any started hour is due. Stopping a VM suspends billing for vCPU and RAM, but not for storage. The details of billing rules and quotas are described in the [VM Instances FAQ](./faq.md). Pricing is published on the Cloud Temple product page:
[VM Instances — pricing](https://www.cloud-temple.com/produits/vm-instances/).
