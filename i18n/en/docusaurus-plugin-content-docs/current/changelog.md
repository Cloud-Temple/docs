---
title: Documentation Changelog
displayed_sidebar: docSidebar
---

# Documentation Changelog

### December 31, 2026 – VPC firewall and public IPs

- **VPC**: The [Firewall](./network/vpc/firewall.md) and [FAQ](./network/vpc/faq.md) pages, the [Filter traffic with the firewall](./network/vpc/tutorials/firewall_configuration.md) tutorial and the [responsibility matrix](./contractual/network/raci_vpc.md) specify that machines on the same private network communicate unfiltered over their private addresses, but that a connection to the public IP of one of them is filtered.

### December 23, 2026 – DBaaS

- Compare the [Solo and Duo offers](./dbaas/concepts.md#offres), choose a [failover mode](./dbaas/concepts.md#bascule) and prepare to [resume writes after a failover](./dbaas/faq.md#duo).
- See the [DBaaS concepts](./dbaas/concepts.md) for the [service limits](./dbaas/concepts.md#limits), the PostgreSQL versions offered, the availability commitment, reversibility and where the service is hosted.
- Before switching your applications over to a restored copy, read [what this copy does not allow](./dbaas/tutorials/postgresql/restauration.md#reconnexion): it cannot itself be restored to a specific point in time.

### December 21, 2026 – DBaaS

- See the [PostgreSQL Solo specifications](./dbaas/concepts.md) and the [FAQ](./dbaas/faq.md) to plan network access, prepare for service interruptions and keep a copy of your data for more than seven days.
- Follow the [export and import example](./dbaas/tutorials/postgresql/restauration.md#une-base) to recover a single database from a restored copy.
- Learn how to [plan for additional capacity needs](./dbaas/faq.md#capacite), [check a running operation](./dbaas/faq.md#suivi) and [reconnect an application after a restore](./dbaas/tutorials/postgresql/restauration.md#reconnexion).
- Compare the [PostgreSQL sizes](./dbaas/concepts.md#gabarits) and check which [DBaaS permissions](./console/iam/concepts.md) to assign in your tenant.

### December 16, 2026 – DBaaS PostgreSQL

- Compare the seven [PostgreSQL Solo sizes](./dbaas/concepts.md#gabarits), from S to 8XL, then [deploy an instance](./dbaas/tutorials/postgresql/quickstart.md) and connect over TLS.
- Learn how to [manage SQL privileges and allowed sources](./dbaas/tutorials/postgresql/administration.md), [test reads and writes with psql and Sequelize](./dbaas/tutorials/postgresql/connexion.md) and [restore an instance to a point in time](./dbaas/tutorials/postgresql/restauration.md).

### December 16, 2026: VPC node migration

- **VPC**: New [Migrate a VPC node](./network/vpc/tutorials/node_migration.md) tutorial: when to migrate a node of a dedicated VPC, prerequisites, ordering from the VPC list or from IaaS OpenSource, order tracking and checks after the migration. The [FAQ](./network/vpc/faq.md) explains how to free up a pool that hosts a node.

### December 15, 2026: Importing a disk into VM Instances

- **VM Instances**: The tutorial [Importing a disk from object storage](./public_cloud/vm_instances/tutorials/import_disks.md) describes the preparation of VHD and VMDK images, bucket permissions, import in the Console, and verification of the resulting disk.

### December 11, 2026: Reverse DNS for public IPs of the VPC

- **VPC**: The tutorial [VM network configuration](./network/vpc/tutorials/vm_configuration.md) explains how to set the PTR record for a public IP in the Console. The [Concepts](./network/vpc/concepts.md) page and the [FAQ](./network/vpc/faq.md) mention it.

### December 10, 2026: VPC Firewall

- **VPC**: New [Firewall](./network/vpc/firewall.md) page: filtering principles, services, groups and policies, activation and statuses. The tutorial [Filtering traffic with the firewall](./network/vpc/tutorials/firewall_configuration.md) sets it up in the Console, and the [FAQ](./network/vpc/faq.md) explains why machines no longer have Internet access after activation.

### November 10, 2026: New layout and harmonized documentation

- **Layout**: The documentation adopts the cloud-temple.com site charter: colors, Montserrat font, dark mode by default, redesigned homepage, and search translated into five languages.
- **Navigation**: Each product presents the same sections (Overview, Concepts, Getting Started, Tutorials, Frequently Asked Questions) and its overview links to each of them. Managed products are grouped by families, like other products.
- **Concepts Pages**: Most product Concepts pages now follow a common template and are aligned with the product pages on cloud-temple.com.
- **New documentation**: [Anti-DDoS](./network/anti_ddos/anti_ddos.md), [Sovereign SOC](./sovereign_soc/sovereign_soc.md) and [AIOps](./aiops/aiops.md). A callout highlights managed services that cannot be ordered from the Console.
- **GPU**: GPUs are documented within the offerings that include them: IaaS VMware, IaaS OpenSource and Bare Metal. PaaS OpenShift offers a GPU H100 worker.
- **Console**: A single onboarding journey, the [Onboarding](./console/onboarding.md), labels aligned with Console 5.1, and screenshots of the new interface.
- **Common pages**: New [Block Storage](./storage/block/block_storage.md) page; the [Regions and Availability Zones](./additional_content/concepts_regional.md) page is reorganized and describes availability zones.
- **API**: The [API guide](./console/api.md) corrects authentication: the API key (Personal Access Token) is exchanged for a JWT token, to be used subsequently as a Bearer token; network prerequisites and troubleshooting clarified.
- **VM Instances**: The [FAQ](./public_cloud/vm_instances/faq.md) explains quotas (vCPU, RAM, storage), operations rejected when they are reached, the increase request process, and the difference between quotas and billing.
- **Product evolutions**: They are tracked on the [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2), filtered by product, and are no longer announced in the pages.
- **Translations**: The English, German, Spanish and Italian versions are resynchronized with the French.

### October 30, 2026: Console v5.1.0

- **Console**: The [product release notes](./changelog_produits.md) present versions 4.53.2 and 5.1.0: new "System" theme that follows the operating system's light or dark mode, consumption report integrated into the Cost Manager with filters by product, SKU and tenant, and Orders menu moved under the Marketplace.

### October 21, 2026: New Cloud Temple Console (v5.0.0)

- **Console**: The [product release notes](./changelog_produits.md) present versions 4.52.2 to 5.0.0, including the new console: complete interface redesign with dark theme, simplified navigation, new virtual machine detail page, redesigned Compute and Storage pages, and Object Storage file explorer. The previous console version remains accessible until early December 2026 from the "What's New" window.

### October 12, 2026: Console release notes up to v4.52.0

- **Console**: The [product release notes](./changelog_produits.md) present the new features of versions 4.50.0, 4.51.0 and 4.52.0, notably the evolutions of the VPC network, cloud-init deployment, and virtual machine restoration.

### September 10, 2026: Updated LLMaaS documentation

- **Choosing and tracking your models**: Direct access to the [catalog and lifecycle](https://llmaas.status.cloud-temple.app/lifecycle) to view available models, support end-of-life dates, and recommended migrations.
- **Getting started with the service**: Updated getting started guides and integration examples to facilitate first use and integration into your applications.
- **Understanding usage and billing**: Clarified documentation on batch processing, document search, and reranking billing terms.

### August 20, 2026: Harmonization of managed database maturity labels

- **Navigation — Databases**: Removal of the **Beta** badge on the **Managed MariaDB** and **Managed PostgreSQL** entries in the sidebar menu and on the Databases page cards. Both services were simultaneously displaying two contradictory maturity labels: *Beta* in the navigation, *Preview* on their product page titles. Only the **Preview** badge is retained, as the single source of truth for the maturity level of these services. Translations available in EN/DE/ES/IT.

### August 17, 2026: Security alert updates

- **Security**: New [security advisories](./console/security/security_alarms.md) are available for VMware, OpenShift, XCP-ng and Dell environments, to help you identify the affected products and recommended actions.

### August 14, 2026: Clarification of access management

- **Console — Access Management**: The [identities and permissions guide](./console/iam/concepts.md) distinguishes actions to be performed at the organization level and at each tenant level, to facilitate access assignment and owner management.

### August 7, 2026: Organization view guide

- **Console — Organization**: The [getting started guide](./console/console_quickstart.md) presents the organization view and tenant management. The documentation also clarifies the role of owners and the steps to evolve their access.

### July 15, 2026: Clarification on Object Storage encryption

- **Object Storage (Security)**: The section on data-at-rest encryption (D@RE) now specifies that the service uses AES 256-bit encryption certified FIPS 140-3, via the RSA BSAFE Crypto-J software library in version 7.x.

### April 30, 2026: Clarifications on storage performance

- **Storage (IaaS VMware, OpenSource, Bare Metal)**: Addition of absolute IOPS ceilings and maximum bandwidth for all storage classes. This information helps better size environments based on performance requirements.

### April 24, 2026: Enrichment of IaaS OpenSource backup documentation

- **IaaS OpenSource (Backup)**: Enrichment of the backup section with details on the technical architecture (incremental backup, impact of Thick provisioning on storage), security (AES-256 encryption, network isolation), monitoring, and scheduling constraints. Translations available in EN/DE/ES/IT.

### April 20, 2026: Managed Database sizing update

- **Managed MariaDB & PostgreSQL**: Update of the maximum available sizing templates for managed database services.

### April 17, 2026: VM Instances — illustrated documentation, tutorials and translations

- **VM Instances — Documentation enrichment**: Complete redesign and illustration of the VM Instances documentation. The getting started guide (`quickstart.md`) now covers the entire illustrated user journey: access to the section, VM list, 9-step creation wizard (instance family, availability zone, OS template, template, name/backup, Cloud Init, disks, network, summary), and management of the 4 tabs (Information, Disks, Network, Snapshots).
- **VM Instances — Tutorials**: Creation of 3 dedicated tutorials in a `tutorials/` folder: (1) **Create your first VM** (complete illustrated wizard + Cloud Init + additional disk), (2) **Manage disks** (addition from the console + Linux partitioning), (3) **Take and manage snapshots** (creation, restoration, deletion + best practices and snapshot/backup comparison). The sidebar navigation is updated with 3 individual entries in the Tutorials category.

### April 17, 2026: Contractual documents, translations and terminology harmonization

- **Contractual documents — Restructuring**: The `contracts.md` page is reorganized with the hierarchy of contractual documents at the top of the page, including the priority list of the 6 documents (CGVU, SecNumCloud Agreement, Specific Agreement ¹, PAS ², CPU, DPA) and a contractual clarifications callout.

### April 16, 2026: Navigation redesign, contractual documents and updates

- **Navigation — Compute**: Grouping of VM Instances (preview), IaaS OpenSource and IaaS VMware under a single **Compute** category in the navigation (PR #277).
- **Navigation — Network**: Grouping of VPC (preview) and Private Backbone under a single **Network** category in the navigation.
- **Contractual documents**: Complete restructuring of the contractual documentation — creation of a hub page `/contracts` (general terms, specific terms, SecNumCloud service agreements, VM instances SLA) and a hub page `/shared-responsibility` (RACI matrices by service: IaaS, S3, PaaS, Kubernetes, LLMaaS, Network). The contractual sidebar menu is replaced by a dedicated **Contractual** column in the footer. Translations available in EN/DE/ES/IT.
- **VM Instances**: Update of the service level agreement (SLA) from 99.9% to 99.95%.
- **IaaS OpenSource**: Addition of a note on the maximum backup retention period (24 months maximum).

### April 15, 2026: New VM Instances documentation (Cloud Public)

- **VM Instances**: Publication of the initial documentation for the VM Instances service (in preview), a new offering of shared virtual machines from Cloud Temple. The documentation covers the service overview, technical concepts (Development/General Purpose/Performance service classes, predefined and custom templates, storage, VPC network, backup), as well as a complete getting started guide. The service is organized under a new **Cloud Public** category in the navigation.

### April 15, 2026: IaaS VMware documentation improvement — cluster metrics

- **IaaS VMware**: Addition of detailed documentation on the metrics displayed in the VMware cluster view from the Cloud Temple Console. Covers the three cluster memory charts: **Allocated Memory** (total amount allocated to VMs), **Consumed Memory** (physical memory actually used by VMs) and **Worst-case Allocation** (projection of maximum simultaneous consumption), with a precise description of what each indicator represents to anticipate resource needs.

### April 15, 2026: Managed MariaDB, Managed PostgreSQL documentation

- **Managed MariaDB**: Publication of the initial documentation for the Managed MariaDB service (in preview): service presentation, technical concepts (StandAlone and Distributed architectures), getting started guide.
- **Managed PostgreSQL**: Publication of the initial documentation for the Managed PostgreSQL service (in preview): service presentation, technical concepts, getting started guide.

### April 15, 2026: New Cost Manager module

- **Console (Cost Manager)**: Addition of complete documentation for the new consumption tracking module accessible from the Cloud Temple Console. Covers the dashboard, global consumption (with end-of-month projection), breakdown by product and by service, line-by-line billing details, and the pricing catalog.

### March 26, 2026: Update of the subprocessor list (DPA)

- **Contractual**: Update of the Contractual Annex on Personal Data (DPA) - revision of the subprocessor list (removal of Microsoft Azure and Amazon Web Services, modification of the activity for Iron Mountain) and addition of the authorization date.

### March 19, 2026: IaaS and Terraform documentation improvements

- **IaaS OpenSource**: Addition of a complete guide to create a virtual machine. The tutorial covers the three available deployment methods (template, XVA import, Marketplace) with step-by-step instructions and best practice recommendations.
- **IaaS VMware**: Addition of a page grouping all available tutorials to facilitate navigation and discovery of the guides.
- **Terraform**: New section explaining how to automatically receive notifications of new Terraform Provider versions via GitHub.

### March 19, 2026: DPA update and HDS compliance

- **Contractual**: Update of the Contractual Annex on Personal Data (DPA) to version 1.0. Integration of the latest requirements of the HDS (Health Data Host) certification and update of the list of authorized subprocessors. Complete translation in English, German, Spanish and Italian.

### February 21, 2026: Advanced network concepts

- **Network (Internet)**: New **advanced concepts** page documenting BGP communities and Local Preference control on the Cloud Temple Internet backbone (AS33930). Includes a configuration guide with a Bird example.
- **LLMaaS**: Update of the model catalog and addition of the model lifecycle. Addition of LTS (Long Term Support) models.
- **IaaS Bare Metal**: Addition of details on the BFS (Boot from SAN) volume in the getting started guide: Volume 1 is dedicated to OS installation, not shareable within the same AZ, with a recommendation to store data on an additional LUN volume.
- **Object Storage (OSS)**: Addition of a **FAQ** page covering S3 access, IP whitelists, pre-signed URLs, and recommended usage scenarios.

### February 10, 2026: LLMaaS pricing update

- **LLMaaS**: Update of the API pricing terms. Current rates are available in the [official Cloud Temple pricing catalog](https://www.cloud-temple.com/en/our-public-rates/).

### February 5, 2026: Clarifications on service level agreements (SLA)

- **Managed Kubernetes**: Complete update and finalization of the service level agreements (SLA) for the Managed Kubernetes offering.

### January 19, 2026: Managed Kubernetes and VPC extension

- **Managed Kubernetes**: Addition of support for **Bare Metal** nodes and **GPUs** (NVIDIA).
- **Managed Kubernetes**: New tutorial on using GPUs in a Kubernetes cluster.
- **Managed Kubernetes**: Replacement of KubeCost with a more recent guide on **OpenCost**.
- **Network (VPC)**: Complete documentation of the Virtual Private Cloud (VPC) service, including high availability (HA) concepts, getting started guides, and tutorials.

### December 11, 2025: Managed Kubernetes Updates

- **Managed Kubernetes**: Added a new tutorial on using **Gateway API** for advanced traffic management.
- **Managed Kubernetes**: Updated documentation on quota management (Ceph) and optimization of cost management tools (OpenCost).

### November 22, 2025: LLMaaS Updates and Global Improvements

- **LLMaaS (OCR)**: Added complete documentation for **DeepSeek-OCR**, our new model specialized in document analysis (PDF, images), capable of extracting structured text, tables, and mathematical formulas.

### November 20, 2025: Major PaaS OpenShift Update

- **PaaS OpenShift (PR #194)**: Complete overhaul and update of the OpenShift documentation, including new screenshots and a full translation into English, Spanish, German, and Italian to support our international expansion.

### November 3, 2025: Kubernetes Tutorial Improvements

- **Managed Kubernetes**: Added a new tutorial on continuous deployment with **ArgoCD** and the GitOps approach.
- **Managed Kubernetes**: Review and improvement of existing tutorials. The guides on deployment, networking, permission management (Capsule), and backup (Kasten) have been enhanced to better address security, governance, and cost concerns, in response to the expectations of CISO and Buyer profiles.

### October 28, 2025: New Managed Kubernetes Documentation and Various Improvements

- **Managed Kubernetes (PR #193 & improvements)**: Added complete documentation for the new Managed Kubernetes service. The section includes a service presentation, technical concepts, a getting started guide, a first tutorial, and the responsibility matrix (RACI). The content has been enriched to better meet the expectations of different user profiles.
- **Object Storage (PR #190, #189)**: Added two new tutorials for the Object Storage service: one on managing access to S3 buckets and another on using Restic for backups.
- **Contractual (PR #191)**: Correction and update of the "Data Processing Agreement" (DPA) document.

### October 18, 2025: Maintenance and New Documentation

- **LLMaaS**: Added a new FAQ entry to present the public status page ([llmaas.status.cloud-temple.app](https://llmaas.status.cloud-temple.app/)), allowing real-time monitoring of the availability and performance of each model.
- **Contractual**: Major update of the Data Processing Agreement (DPA v2) to reflect the latest legal and compliance requirements.
- **Console**: Improvement and clarification of the documentation regarding order management.
- **Marketplace**: Added a detailed tutorial on customizing virtual machine (VM) images to create reusable templates.
- **LLMaaS**: Added a guide for configuring the VSCode CLINE extension to use Cloud Temple language models directly from the editor.
- **Object Storage (OSS)**: Added details on the lifecycle policy for data deletion.
- **Object Storage (OSS)**: Added a troubleshooting guide for checksum errors (`XAmzContentSHA256Mismatch`) with AWS CLI and Terraform.
- **LLMaaS**: Updated the list of available models and retranslated more than 50 documents to ensure consistency.

### August 14, 2025: Improvements and Corrections

- **LLMaaS**: Updated and clarified FAQ answers to better address technical and strategic questions. Added the FAQ to the navigation.

### July 2025: New Features and Major Updates

- **Object Storage (OSS)**:
  - Complete overhaul of the tutorials section with dedicated guides for popular tools: AWS CLI, Minio Client (`mc mirror`), Cloudberry Explorer, and the Python Boto3 SDK.
  - Added details on storage account concepts and Object Lock.
- **IaaS OpenSource**:
  - Added detailed documentation on High Availability (HA) management for resource pools and virtual machines.
- **Console**:
  - Updated the security alerts page with the latest vulnerabilities.
- **Network**:
  - Added new screenshots to illustrate IPv6 connectivity configuration.

### June 29, 2025: LLMaaS Documentation Finalization

- Validation of the complete test suite.
- Correction and validation of RAG pipelines with FAISS and Qdrant.
- Enrichment of tutorials with more detailed technical explanations.
- Added a section on prompt security and model lifecycle in the concepts.
- Improved the RAG explanation page with diagrams and details on embedding models.
- Updated the API documentation, getting started guide, and service presentation.
- Added pricing for the Audio Transcription endpoint.
- Added the planned lifecycle schedule for models.
- Added the responsibility matrix for the LLMaaS offering.
