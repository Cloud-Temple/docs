---
title: Documentation changelog
displayed_sidebar: docSidebar
---

# Documentation changelog

### December 16, 2026: VPC node migration

- **VPC**: New [Migrate a VPC node](./network/vpc/tutorials/node_migration.md) tutorial: when to migrate a node of a dedicated VPC, prerequisites, ordering from the VPC list or from IaaS OpenSource, order tracking and checks after the migration. The [FAQ](./network/vpc/faq.md) explains how to free up a pool that hosts a node.

### December 11, 2026: Reverse DNS for VPC public IPs

- **VPC**: The [Network Configuration of the VM](./network/vpc/tutorials/vm_configuration.md) tutorial explains how to set the PTR record of a public IP in the Console. The [Concepts](./network/vpc/concepts.md) page and the [FAQ](./network/vpc/faq.md) mention it.

### December 10, 2026: VPC firewall

- **VPC**: New [Firewall](./network/vpc/firewall.md) page: filtering principle, services, groups and policies, enabling and statuses. The [Filter traffic with the firewall](./network/vpc/tutorials/firewall_configuration.md) tutorial sets it up in the Console, and the [FAQ](./network/vpc/faq.md) explains why machines no longer reach the Internet once the firewall is enabled.

### November 10, 2026: New look and harmonized documentation

- **Look and feel**: The documentation adopts the cloud-temple.com website's visual identity: colors, Montserrat font, dark mode by default, a redesigned home page, and search translated into all five languages.
- **Navigation**: Every product offers the same sections (Overview, Concepts, Getting started, Tutorials, FAQ), and its overview links to each of them. Managed products are grouped into families, like the other products.
- **Concepts pages**: Most product Concepts pages now follow a common template and are aligned with the product pages of the cloud-temple.com website.
- **New documentation**: [Anti-DDoS](./network/anti_ddos/anti_ddos.md), [Sovereign SOC](./sovereign_soc/sovereign_soc.md) and [AIOps](./aiops/aiops.md). A notice identifies managed services that are not ordered from the Console.
- **GPU**: GPUs are documented within the offers that include them: IaaS VMware, IaaS OpenSource and Bare Metal. PaaS OpenShift offers an H100 GPU worker.
- **Console**: A single getting-started path, [Onboarding](./console/onboarding.md), labels aligned with Console 5.1, and screenshots of the new interface.
- **Shared pages**: New [Block storage](./storage/block/block_storage.md) page; the [Regions and availability zones](./additional_content/concepts_regional.md) page is reorganized and describes the availability zones.
- **API**: The [API guide](./console/api.md) corrects authentication: the API key (Personal Access Token) is exchanged for a JWT, which is then used as a Bearer token; network prerequisites and troubleshooting are detailed.
- **VM Instances**: The [FAQ](./public_cloud/vm_instances/faq.md) explains quotas (vCPU, RAM, storage), the operations refused when they are reached, how to request an increase, and the difference between quotas and billing.
- **Product changes**: Follow them on the [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2), filtered by product; they are no longer announced in the pages.
- **Translations**: The English, German, Spanish and Italian versions are resynchronized with the French source.

### October 30, 2026: Console v5.1.0

- **Console**: The [product release notes](./changelog_produits.md) cover versions 4.53.2 and 5.1.0: a new "System" theme that follows the operating system's light or dark mode, the consumption report integrated into the Cost Manager with filters by product, SKU and tenant, and the Orders menu moved under the Marketplace.

### October 21, 2026: New Cloud Temple Console (v5.0.0)

- **Console**: The [product release notes](./changelog_produits.md) cover versions 4.52.2 through 5.0.0, including the new console: a complete interface overhaul with a dark theme, simplified navigation, a new virtual machine detail page, redesigned Compute and Storage pages, and an Object Storage file explorer. The previous version of the console remains accessible until early December 2026 from the "What's New" window.

### October 12, 2026: Console Release Notes up to v4.52.0

- **Console**: The [product release notes](./changelog_produits.md) cover the new features in versions 4.50.0, 4.51.0, and 4.52.0, including improvements to VPC networking, cloud-init deployment, and virtual machine restoration.

### September 10, 2026: Updated LLMaaS Documentation

- **Choosing and tracking your models**: Direct access to the [catalog and lifecycle](https://llmaas.status.cloud-temple.app/lifecycle) to view available models, support end-of-life dates, and recommended migrations.
- **Getting started with the service**: Updated quick-start guides and integration examples to ease initial usage and integration into your applications.
- **Understanding usage and billing**: Clarified documentation on batch processing, document retrieval, and reranking billing methods.

### August 20, 2026: Harmonization of Managed Database Maturity Labels

- **Navigation — Databases**: Removal of the **Beta** badge from the **Managed MariaDB** and **Managed PostgreSQL** entries in the sidebar menu and on the Databases page cards. Both services were simultaneously displaying two contradictory maturity labels: *Beta* in the navigation and *Preview* on their product page titles. Only the **Preview** badge is retained as the single source of truth for the maturity level of these services. Translations available in EN/DE/ES/IT.

### August 17, 2026: Security Alert Updates

- **Security**: New [security advisories](./console/security/security_alarms.md) are available for VMware, OpenShift, XCP-ng, and Dell environments, to help you identify affected products and recommended actions.

### August 14, 2026: Clarification of Access Management

- **Console — Access Management**: The [identities and permissions guide](./console/iam/concepts.md) now distinguishes between actions to be performed at the organization level and at each tenant level, to facilitate access assignment and owner management.

### August 7, 2026: Organization View Guide

- **Console — Organization**: The [quick-start guide](./console/console_quickstart.md) presents the organization view and tenant management. The documentation also clarifies the role of owners and the steps to evolve their access.

### July 15, 2026: Clarification on Object Storage Encryption

- **Object Storage (Security)**: The section on data-at-rest encryption (D@RE) now specifies that the service uses AES 256-bit encryption certified FIPS 140-3, via the RSA BSAFE Crypto-J software library in version 7.x.

### April 30, 2026: Storage Performance Details

- **Storage (IaaS VMware, OpenSource, Bare Metal)**: Addition of absolute IOPS ceilings and maximum bandwidth for all storage classes. This information helps better size environments based on performance requirements.

### April 24, 2026: Enrichment of IaaS OpenSource Backup Documentation

- **IaaS OpenSource (Backup)**: Enrichment of the backup section with details on the technical architecture (incremental backup, impact of Thick provisioning on storage), security (AES-256 encryption, network isolation), monitoring, and scheduling constraints. Translations available in EN/DE/ES/IT.

### April 20, 2026: Managed Database Sizing Update

- **Managed MariaDB & PostgreSQL**: Update of the maximum available sizing templates for managed database services.

### April 17, 2026: VM Instances — Illustrated Documentation, Tutorials, and Translations

- **VM Instances — Documentation Enrichment**: Complete overhaul and illustration of the VM Instances documentation. The quick-start guide (`quickstart.md`) now covers the entire illustrated user journey: accessing the section, VM list, 9-step creation wizard (instance family, availability zone, OS template, sizing template, name/backup, Cloud Init, disks, network, summary), and management of the 4 tabs (Information, Disks, Network, Snapshots).
- **VM Instances — Tutorials**: Creation of 3 dedicated tutorials in a `tutorials/` folder: (1) **Create your first VM** (complete illustrated wizard + Cloud Init + additional disk), (2) **Manage disks** (addition from the console + Linux partitioning), (3) **Take and manage snapshots** (creation, restoration, deletion + best practices and snapshot/backup comparison). The sidebar navigation is updated with 3 individual entries in the Tutorials category.

### April 17, 2026: Contractual Documents, Translations, and Terminology Harmonization

- **Contractual Documents — Restructuring**: The `contracts.md` page is reorganized with the contractual document hierarchy at the top of the page, including the priority list of the 6 documents (Terms of Service, SecNumCloud Agreement, Specific Agreement ¹, PAS ², CPU, DPA) and a contractual clarifications box.

### April 16, 2026: Navigation Overhaul, Contractual Documents, and Updates

- **Navigation — Compute**: Grouping of VM Instances (preview), IaaS OpenSource, and IaaS VMware under a single **Compute** category in the navigation (PR #277).
- **Navigation — Network**: Grouping of VPC (preview) and Private Backbone under a single **Network** category in the navigation.
- **Contractual Documents**: Complete restructuring of the contractual documentation — creation of a hub page `/contracts` (general terms, specific terms, SecNumCloud service agreements, VM instances SLA) and a hub page `/shared-responsibility` (RACI matrices by service: IaaS, S3, PaaS, Kubernetes, LLMaaS, Network). The contractual sidebar menu is replaced by a dedicated **Contractual** column in the footer. Translations available in EN/DE/ES/IT.
- **VM Instances**: Update of the service level agreement (SLA) from 99.9% to 99.95%.
- **IaaS OpenSource**: Addition of a note on the maximum backup retention period (24 months maximum).

### April 15, 2026: New VM Instances Documentation (Cloud Public)

- **VM Instances**: Publication of the initial documentation for the VM Instances service (in preview), a new offering of shared virtual machines from Cloud Temple. The documentation covers the service overview, technical concepts (Development/General Purpose/Performance service classes, predefined and custom sizing templates, storage, VPC network, backup), as well as a complete quick-start guide. The service is organized under a new **Cloud Public** category in the navigation.

### April 15, 2026: IaaS VMware Documentation Improvement — Cluster Metrics

- **IaaS VMware**: Addition of detailed documentation on the metrics displayed in the VMware cluster view from the Cloud Temple Console. Covers the three cluster memory charts: **Allocated Memory** (total amount allocated to VMs), **Consumed Memory** (physical memory actually used by VMs), and **Worst-Case Allocation** (projection of maximum simultaneous consumption), with a precise description of what each indicator represents to anticipate resource needs.

### April 15, 2026: Managed MariaDB, Managed PostgreSQL Documentation

- **Managed MariaDB**: Publication of the initial documentation for the Managed MariaDB service (in preview): service presentation, technical concepts (StandAlone and Distributed architectures), quick-start guide.
- **Managed PostgreSQL**: Publication of the initial documentation for the Managed PostgreSQL service (in preview): service presentation, technical concepts, quick-start guide.

### April 15, 2026: New Cost Manager Module

- **Console (Cost Manager)**: Addition of complete documentation for the new consumption tracking module accessible from the Cloud Temple Console. Covers the dashboard, overall consumption (with end-of-month projection), breakdown by product and by service, line-by-line billing details, and the pricing catalog.

### March 26, 2026: Sub-processor List Update (DPA)

- **Contractual**: Update of the Contractual Annex on Personal Data (DPA) — revision of the sub-processor list (removal of Microsoft Azure and Amazon Web Services, modification of the activity for Iron Mountain) and addition of the authorization date.

### March 19, 2026: IaaS and Terraform Documentation Improvements

- **IaaS OpenSource**: Addition of a complete guide for creating a virtual machine. The tutorial covers the three available deployment methods (template, XVA import, Marketplace) with step-by-step instructions and best practice recommendations.
- **IaaS VMware**: Addition of a page grouping all available tutorials to facilitate navigation and discovery of guides.
- **Terraform**: New section explaining how to automatically receive notifications of new Terraform Provider versions via GitHub.

### March 19, 2026: DPA Update and HDS Compliance

- **Contractual**: Update of the Contractual Annex on Personal Data (DPA) to version 1.0. Integration of the latest HDS (Health Data Host) certification requirements and update of the list of authorized sub-processors. Complete translation in English, German, Spanish, and Italian.

### February 21, 2026: Advanced Network Concepts

- **Network (Internet)**: New **advanced concepts** page documenting BGP communities and Local Preference control on the Cloud Temple Internet backbone (AS33930). Includes a configuration guide with a Bird example.
- **LLMaaS**: Update of the model catalog and addition of the model lifecycle. Addition of LTS (Long Term Support) models.
- **IaaS Bare Metal**: Addition of details on the BFS (Boot from SAN) volume in the quick-start guide: Volume 1 is dedicated to OS installation, not shareable within the same AZ, with a recommendation to store data on an additional LUN volume.
- **Object Storage (OSS)**: Addition of a **FAQ** page covering S3 access, IP whitelists, pre-signed URLs, and recommended usage scenarios.

### February 10, 2026: LLMaaS Pricing Update

- **LLMaaS**: Update of the API pricing terms. Current rates are available in the [official Cloud Temple pricing catalog](https://www.cloud-temple.com/en/our-public-rates/).

### February 5, 2026: Service Level Agreement (SLA) Clarifications

- **Managed Kubernetes**: Complete update and finalization of the service level agreements (SLA) for the Managed Kubernetes offering.

### January 19, 2026: Managed Kubernetes and VPC Extensions

- **Managed Kubernetes**: Addition of support for **Bare Metal** nodes and **GPUs** (NVIDIA).
- **Managed Kubernetes**: New tutorial on using GPUs in a Kubernetes cluster.
- **Managed Kubernetes**: Replacement of KubeCost with a more recent guide on **OpenCost**.
- **Network (VPC)**: Complete documentation of the Virtual Private Cloud (VPC) service, including high availability (HA) concepts, quick-start guides, and tutorials.

### December 11, 2025: Managed Kubernetes New Features

- **Managed Kubernetes**: Addition of a new tutorial on using **Gateway API** for advanced traffic management.
- **Managed Kubernetes**: Update of the documentation on quota management (Ceph) and optimization of cost management tools (OpenCost).

### November 22, 2025: LLMaaS New Features and Global Improvements

- **LLMaaS (OCR)**: Addition of complete documentation for **DeepSeek-OCR**, our new model specialized in document analysis (PDF, images), capable of extracting structured text, tables, and mathematical formulas.

### November 20, 2025: Major PaaS OpenShift Update

- **PaaS OpenShift (PR #194)**: Overhaul and complete update of the OpenShift documentation, including new screenshots and a full translation in English, Spanish, German, and Italian to support our international expansion.

### November 3, 2025: Kubernetes Tutorial Improvements

- **Managed Kubernetes**: Addition of a new tutorial on continuous deployment with **ArgoCD** and the GitOps approach.
- **Managed Kubernetes**: Review and improvement of existing tutorials. The guides on deployment, networking, permission management (Capsule), and backup (Kasten) have been enriched to better address security, governance, and cost concerns, in response to the expectations of CISO and Procurement profiles.

### October 28, 2025: New Managed Kubernetes Documentation and Various Improvements

- **Managed Kubernetes (PR #193 & improvements)**: Addition of complete documentation for the new Managed Kubernetes service. The section includes a service presentation, technical concepts, a quick-start guide, a first tutorial, and the responsibility matrix (RACI). The content has been enriched to better meet the expectations of different user profiles.
- **Object Storage (PR #190, #189)**: Addition of two new tutorials for the Object Storage service: one on managing S3 bucket access and another on using Restic for backups.
- **Contractual (PR #191)**: Correction and update of the "Data Processing Agreement" (DPA) document.

### October 18, 2025: Maintenance and New Documentation

- **LLMaaS**: Addition of a new FAQ entry to present the public status page ([llmaas.status.cloud-temple.app](https://llmaas.status.cloud-temple.app/)), allowing real-time tracking of the availability and performance of each model.
- **Contractual**: Major update of the Data Processing Agreement (DPA v2) to reflect the latest legal and compliance requirements.
- **Console**: Improvement and clarification of the documentation regarding order management.
- **Marketplace**: Addition of a detailed tutorial on customizing virtual machine (VM) images to create reusable templates.
- **LLMaaS**: Addition of a guide to configure the VSCode CLINE extension to use Cloud Temple language models directly from the editor.
- **Object Storage (OSS)**: Addition of details on the lifecycle policy for data deletion.
- **Object Storage (OSS)**: Addition of a troubleshooting guide for checksum errors (`XAmzContentSHA256Mismatch`) with AWS CLI and Terraform.
- **LLMaaS**: Update of the list of available models and re-translation of more than 50 documents to ensure consistency.

### August 14, 2025: Improvements and Corrections

- **LLMaaS**: Update and clarification of FAQ answers to better address technical and strategic questions. Addition of the FAQ to the navigation.

### July 2025: Major New Features and Updates

- **Object Storage (OSS)**:
  - Complete overhaul of the tutorials section with dedicated guides for popular tools: AWS CLI, Minio Client (`mc mirror`), Cloudberry Explorer, and the Boto3 Python SDK.
  - Added details on storage account concepts and Object Lock.
- **Open Source IaaS**:
  - Added detailed documentation on High Availability (HA) management for resource pools and virtual machines.
- **Console**:
  - Updated the security alerts page with the latest vulnerabilities.
- **Network**:
  - Added new screenshots to illustrate IPv6 connectivity configuration.

### June 29, 2025: LLMaaS Documentation Finalization

- Validation of the complete test suite.
- Fix and validation of RAG with FAISS and Qdrant pipelines.
- Enriched tutorials with more detailed technical explanations.
- Added a section on prompt security and model lifecycle in the concepts.
- Improved the RAG explanation page with diagrams and details on embedding models.
- Updated the API documentation, getting started guide, and service overview.
- Added pricing for the Audio Transcription endpoint.
- Added the projected model lifecycle schedule.
- Added the responsibility matrix for the LLMaaS offering.
