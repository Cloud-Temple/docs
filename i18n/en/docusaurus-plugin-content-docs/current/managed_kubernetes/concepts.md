---
title: Concepts
---
import cillium from '@site/docs/managed_kubernetes/images/cillium.png'
import grafana from '@site/docs/managed_kubernetes/images/grafana.png'
import archi_overview from '@site/docs/managed_kubernetes/images/archi_overview.png'
import archi_overview_1az from '@site/docs/managed_kubernetes/images/archi_overview_1az.png'
import arch_hld from '@site/docs/managed_kubernetes/images/archmk-prod.png'
import arch_lld from '@site/docs/managed_kubernetes/images/archmck-prod-LLD-FR.png'

:::info[Managed service, outside the Console]

Managed Kubernetes is subscribed through the Cloud Temple teams. It cannot be ordered from the Cloud Temple Console, which offers neither a view nor an API for this service.

:::

<a id="nos-offres-managed-kubernetes"></a>

## Overview

Managed Kubernetes is a fully managed container orchestration platform, based on open source standards validated by the CNCF. Each cluster is deployed in a customer-dedicated environment, on a single availability zone or on three. The platform is delivered ready to use, with a complete stack for networking, security, storage, continuous deployment, observability, backup, and cost management.

For teams that prefer to build their own platform on a minimal foundation, the [Managed Core Kubernetes](../managed_core_kubernetes/concepts.md) offering provides only the base components.

### Comparative table of offerings

| Component                        | Managed Core Kubernetes | Managed Kubernetes          |
| -------------------------------- | ----------------------- | --------------------------- |
| **OS**                           | ✅Talos                 | ✅Talos                     |
| **CNI**                          | ✅Cilium                | ✅Cilium                    |
| **Load Balancer**                | ✅MetalLB               | ✅MetalLB                   |
| **Distributed Storage**          | ✅Rook-Ceph             | ✅Rook-Ceph                 |
| **Local Storage**                | 🔵TopoLVM               | 🔵TopoLVM                   |
| **CNI Observability**            | ❌                      | ✅Hubble                    |
| **Ingress**                      | ❌                      | ✅Ingress Nginx             |
| **Observability**                | ❌                      | ✅Prometheus, Grafana, Loki |
| **Backup and Migration**         | ❌                      | ✅Veeam Kasten              |
| **Governance and Security**      | ❌                      | ✅Kyverno, Capsule          |
| **Certificate Management**       | ❌                      | ✅Cert-Manager              |
| **Continuous Deployment (GitOps)** | ❌                      | ✅ArgoCD (disableable)     |
| **Container Registry**           | ❌                      | ✅Harbor (disableable)     |
| **SSO Authentication**           | ❌                      | ✅OIDC Integration (disableable) |
| **Pod Autoscaling**              | ❌                      | 🔵Keda                      |
| **Cost Management (FinOps)**     | ❌                      | ✅OpenCost (disableable)   |
| **Observability (profiling)**    | ❌                      | 🔵Pyroscope + LLM           |

✅ : included
🔵 : optional
❌ : not included

Components marked ✅ are included in the offering. Those indicated as "disableable" (ArgoCD, Harbor, OpenCost, and SSO authentication) can be disabled.

### Target audiences and use cases

Managed Kubernetes is designed for DevOps teams, cloud-native application developers, architects migrating to containerized architectures, and public or regulated organizations. Typical use cases:

- **Cloud-native applications**: microservices architectures.
- **Migration to containers**: progressive modernization of existing applications.
- **Advanced CI/CD**: automated deployment pipelines in GitOps.
- **Multiple environments**: separation of development, test, and production.
- **Critical applications**: high availability across three availability zones.
- **Regulatory compliance**: deployments subject to sovereignty requirements.

## Benefits

| Benefit                      | Description                                                                                                        |
|-------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Fully managed            | Cluster configuration, deployment, and lifecycle are handled.                                         |
| High availability           | In production, the cluster is distributed across three availability zones.                                            |
| Security by design            | Minimalist and immutable OS, managed exclusively via API, with no shell or SSH access.                                      |
| Ready-to-use platform   | Networking, observability, backup, governance, and certificates are integrated from delivery.                      |
| CNCF compatible               | Open source standards avoid technological lock-in and guarantee the portability of your applications. |

<a id="présentation-des-produits-managed-core-kubernetes"></a>

## Features

Clusters are built on Talos Linux ([https://www.talos.dev/](https://www.talos.dev/)), a Kubernetes-dedicated operating system that is lightweight and secure. It is immutable, with no shell or SSH access, and configured exclusively in a declarative manner via a gRPC API. The standardized installation includes a set of components, mostly open source and validated by the CNCF.

### Networking and service exposure

- **Cilium CNI**, with the **Hubble** observability interface: Cilium manages container networking (*Container Network Interface*): security, load balancing, service mesh, observability, encryption. The **Hubble** graphical interface allows visualizing Cilium flows.

  <img src={cillium} alt="Visualisation des flux réseau dans Hubble" />

  The CNI manages traffic between pods. When pods are located on different nodes, Cilium encapsulates this traffic to transport it over the node network.

- **Gateway API**. Gateway API CRDs (≥ v1.6.1) are installed before Cilium. They are required to use Gateway API with Cilium ≥ 1.20.

- **MetalLB** and **nginx**: for exposing web applications, three *ingress-class* **nginx** are integrated:
  - *nginx-external-secured*: exposure on a public IP, filtered at the firewall to allow only known IPs (used for the graphical interfaces of the various products and for the Kubernetes API);
  - *nginx-external*: exposure on a second unfiltered public IP (or with customer-specific filtering);
  - *nginx-internal*: exposure on an internal IP only.

  For "non-web" services, the **MetalLB** load balancer exposes services internally or on public IPs, which allows deploying other ingress, for example a WAF.

> Note: the open source version of nginx used is the one *maintained by F5 Networks*, and not the original version, which is deprecated.

### Storage

- **Rook-Ceph distributed storage**: open source **Ceph** storage for persistent volumes (PV). It provides the *storage-classes* *ceph-block* (block, multi-zone replicated), *ceph-block-norepl* (block, non-replicated), and *ceph-filesystem* (file, multi-zone replicated). The storage used offers **7,500 IOPS**.
- **TopoLVM local storage** (optional): the *storage-class* *topolvm-ssd* stores data locally *on Worker nodes*. This option is useful for applications that replicate their own data (Kafka, MongoDB, PostgreSQL…) and benefit from ultra-fast, low-latency storage. It is typically used to dedicate *Worker nodes* to a specific workload.

### Observability

The open source **Prometheus** stack is delivered as standard:

- **Prometheus**, for metrics collection;
- **Grafana**, with numerous dashboards;
- **Alloy**, for log and metrics collection, replacing Promtail;
- **Loki**: platform logs are exported to Cloud Temple Object Storage and integrated into Grafana;
- **Pyroscope** (optional): continuous profiling platform, queryable via an LLM.

<img src={grafana} />

### Governance and security

- **Kyverno** ([https://kyverno.io/](https://kyverno.io/)): admission controller that applies security and governance policies.
- **Capsule** ([https://projectcapsule.dev/](https://projectcapsule.dev/)): permission management with the concept of *tenant*, which centralizes and delegates rights across multiple namespaces. Platform users thus have rights restricted to their own namespaces only.
- **Cert-Manager**: natively integrated open source certificate manager.
- **SSO Authentication** (included, disableable): integration with an external OIDC identity provider (Microsoft Entra, FranceConnect, Okta, AWS IAM, Google, Salesforce…).

### Deployment and automation

- **ArgoCD** (included, disableable): automated GitOps deployments, within a **CI/CD** pipeline.
- **Harbor** (included, disableable): **container registry** that stores your container images and Helm charts directly in the cluster. It performs **vulnerability scans** on your images and synchronizes with other registries ([https://goharbor.io/](https://goharbor.io/)).
- **Keda** (optional): pod autoscaling based on advanced metrics, for example a number of HTTP connections.
- **OpenCost** (included, disableable, [https://github.com/opencost/opencost](https://github.com/opencost/opencost)): FinOps tracking of Kubernetes resource consumption and chargeback by project or namespace.

### Backup

**Veeam Kasten** (also known as K10) backs up a complete deployment (manifests, volumes…) to Cloud Temple Object Storage. It relies on **Kanister** for consistent application-level backups, for example for databases ([https://docs.kasten.io/latest/usage/blueprints/](https://docs.kasten.io/latest/usage/blueprints/)).

## Architecture

### Production (multi-zone)

<img src={archi_overview} />

The production cluster is distributed across three availability zones:

- **Control Plane**: three nodes, one per zone;
- **Storage nodes**: three dedicated Rook-Ceph nodes, one per zone;
- **Worker nodes**: at least three, one per zone, adjustable according to your needs;
- **Bare Metal Worker nodes** (optional): for specific performance requirements, notably GPUs;
- **Git Runner**: one node for CI/CD pipelines;
- **Managed firewall**: two virtual machines, which filter the public IPs of the Kubernetes API and secured ingress.

#### Architecture diagrams

<img src={arch_hld} alt="Vue d'ensemble de l'architecture Managed Kubernetes" />

<img src={arch_lld} alt="Vue détaillée de l'architecture Managed Kubernetes" />

<a id="devtest-mono-ou-dual-zone"></a>

### Dev/test (single zone)

<img src={archi_overview_1az} />

The development and test cluster is deployed on a single availability zone, with a Control Plane, a minimum of three Worker nodes, and a Git Runner. Ceph storage is shared across the Worker nodes.

### Integrations

- **Cloud Temple Object Storage**: logs (Loki) and backups (Kasten).
- **Identity providers**: integration via OIDC, included and disableable.
- **Cloud Temple IaaS**: interconnection of clusters with virtualized resources, such as databases or middleware components.

## Regions and availability zones

Managed Kubernetes is available in the FR1 region. A production cluster is distributed across three availability zones; a development and test cluster is deployed on a single zone. Data is hosted in France.

<a id="noeuds-kubernetes"></a>

## Technical specifications

### Nodes of a production cluster

| **AZ** | **Machine**         | **vCores** | **RAM** | **Local Storage**                    |
| ------ | ------------------- | ---------- | ------- | ------------------------------------- |
| AZ07   | Git Runner          | 4          | 8 GB    | OS: 256 GB                            |
| AZ05   | Control Plane 1     | 8          | 12 GB   | OS: 128 GB                             |
| AZ06   | Control Plane 2     | 8          | 12 GB   | OS: 128 GB                             |
| AZ07   | Control Plane 3     | 8          | 12 GB   | OS: 128 GB                             |
| AZ05   | Storage Node 1 (**) | 12         | 24 GB   | OS: 128 GB + Ceph 500 GB minimum (***) |
| AZ06   | Storage Node 2 (**) | 12         | 24 GB   | OS: 128 GB + Ceph 500 GB minimum (***) |
| AZ07   | Storage Node 3 (**) | 12         | 24 GB   | OS: 128 GB + Ceph 500 GB minimum (***) |
| AZ05   | Worker Node 1 (*)   | 12         | 24 GB   | OS: 128 GB                             |
| AZ06   | Worker Node 2 (*)   | 12         | 24 GB   | OS: 128 GB                             |
| AZ07   | Worker Node 3 (*)   | 12         | 24 GB   | OS: 128 GB                             |

(*) : The size and number of Worker Nodes adapt to your compute capacity needs. It is recommended to increase their number in batches of 3 to maintain a consistent multi-zone distribution, and to have Worker Nodes of identical size, as recommended by the CNCF.

(**) : The size of Storage Nodes can be increased depending on the size of the associated Ceph storage (for example 24 cores and 128 GB of RAM for 10 TB of Ceph).

(***) : Each storage node is delivered with a minimum of 500 GB of disk space, for a useful distributed Ceph storage of 500 GB (data is replicated on each zone, therefore three times). The free space available to the customer is approximately 350 GB. This initial size can be increased at build time or later. Quotas are applied on Ceph, with a block / file split.

### Nodes of a development and test cluster

| **AZ** | **Machine**       | **vCores** | **RAM** | **Local Storage**                   |
| ------ | ----------------- | ---------- | ------- | ------------------------------------ |
| AZ0n   | Git Runner        | 4          | 8 GB    | OS: 256 GB                           |
| AZ0n   | Control Plane     | 8          | 12 GB   | OS: 128 GB                            |
| AZ0n   | Worker Node 1 (*) | 12         | 24 GB   | OS: 128 GB + Ceph 300 GB minimum (**) |
| AZ0n   | Worker Node 2 (*) | 12         | 24 GB   | OS: 128 GB + Ceph 300 GB minimum (**) |
| AZ0n   | Worker Node 3 (*) | 12         | 24 GB   | OS: 128 GB + Ceph 300 GB minimum (**) |

(*) : The size and number of Worker Nodes adapt to your needs. The minimum of three Worker Nodes is imposed by storage replication.

(**) : Three Worker Nodes serve as storage nodes and are delivered with a minimum of 300 GB of disk space, for a useful distributed storage of 300 GB (data is replicated three times). The free space available to the customer is approximately 150 GB. This initial size can be increased at build time or later.

### Limits

| Parameter                          | Production                         | Development and test              |
|------------------------------------|------------------------------------|------------------------------------|
| Number of Worker Nodes             | 3 minimum (1 per zone), 100 maximum | 3 minimum, 100 maximum            |
| Minimum Worker Node size           | 12 cores, 24 GB of RAM             | 12 cores, 24 GB of RAM             |
| Maximum Worker Node size           | Hypervisor size, up to 112 cores and 1,536 GB of RAM (Performance 3 blades) | Same |
| Pods per Worker Node               | 110                                | 110                                |

### Storage classes and quotas

The platform occupies approximately 180 Gi on the Ceph cluster, in both production and staging.

The table details the usage of replicated storage classes and local storage. The [tutorial on persistent volumes](./tutorials/usingstorage.md) also describes non-replicated block storage.

| StorageClass | Backend | Access mode | Typical usage |
| --- | --- | --- | --- |
| `ceph-block` | Ceph RBD (distributed block) | ReadWriteOnce | Databases, single-pod workloads |
| `ceph-filesystem` | CephFS (distributed file system) | ReadWriteMany | Volumes shared between pods |
| `topolvm-ssd` | TopoLVM (node-local LVM) | ReadWriteOnce | Low-latency local storage, non-replicated, backed up by Kasten **in blueprint mode** only (see [Backup and continuity](#backup-and-continuity)) |

The following quotas apply by default. They are adjustable per cluster on demand and over the cluster's lifetime.

| Scope | RBD (block) | CephFS |
| --- | --- | --- |
| Pool ceiling, all tenants combined | 300 Gi | 125 Gi |
| Default tenant ceiling, applied by Capsule | 115 Gi | 100 Gi |

With the default production sizing, three Ceph nodes of 500 GB provide 1,500 GB raw, or 500 GB usable after replication across three nodes.

### Managed Helm packages (as of 11/2026)

The tables indicate the versions of the reference deployment model. Optional or disableable components are identified in the comparative table of offerings. A cluster in service may use earlier versions between two maintenance windows.

#### Core components

| **Component** | **Version** | **Repository** | **Primary role** |
| --- | --- | --- | --- |
| **Cilium** | 1.20.4 | https://helm.cilium.io/ | Advanced CNI, network policies and observability (Hubble), API Gateway |
| **Gateway API** | v1.6.1 | https://gateway-api.sigs.k8s.io/ | Gateway API CRDs, installed before Cilium (Cilium ≥ 1.20 requires ≥ v1.6.1) |
| **MetalLB** | 0.16.1 | https://metallb.github.io/metallb | BGP LoadBalancer (BFD) exposing two ranges, internal and external, in TCP/UDP |
| **Rook-Ceph** | 1.20.1 | https://charts.rook.io/release | High-availability distributed storage (RBD block + CephFS) |
| **TopoLVM** | 17.3.0 | https://github.com/topolvm/topolvm | Node-local LVM storage for low-latency workloads |
| **Metrics Server** | 3.13.1 | https://github.com/kubernetes-sigs/metrics-server | Resource metrics API (`kubectl top`, HPA) |
| **kubelet-cert-approver** | v0.12.0 | https://github.com/alex1989hu/kubelet-serving-cert-approver | Automatic approval of kubelet certificates |

#### Managed platform services

| **Component** | **Version** | **Repository** | **Primary role** |
| --- | --- | --- | --- |
| **Cert-Manager** | v1.21.3 | https://charts.jetstack.io | Automated TLS certificate management (ZeroSSL integrated) |
| **NGINX Ingress** | 2.8.0 | https://helm.nginx.com/stable | Ingress controllers: internal, external and external-secured (with IP filtering) |
| **Kyverno** | 3.9.2 | https://kyverno.github.io/kyverno/ | Security policy enforcement |
| **Capsule** | 0.13.11 | https://projectcapsule.github.io/charts/ | Multi-tenancy and namespace isolation with security policies |
| **ArgoCD** | 10.11.6 | https://argoproj.github.io/argo-helm | GitOps / continuous deployment |
| **Prometheus Stack** | 87.21.0 | https://prometheus-community.github.io/helm-charts | Monitoring & alerting |
| **Alloy** | 1.11.0 | https://grafana.github.io/helm-charts | Log/metrics collection agent (replaces Promtail) |
| **Loki** | 18.7.0 | https://grafana.github.io/helm-charts | Log centralization (logs stored on S3 Cloud Temple) |
| **Pyroscope** | 2.1.0 | https://grafana.github.io/helm-charts | Continuous profiling & performance analysis (flamegraphs in Grafana) |
| **Harbor** | 1.19.4 | https://helm.goharbor.io | Image registry (images stored on S3 Cloud Temple) |
| **Kasten K10** | 9.0.9 | https://charts.kasten.io/ | Backup & restore (backups exported to S3 Cloud Temple) |
| **OpenCost** | 2.5.28 | https://opencost.github.io/opencost-helm-chart/ | Cost observability and tracking |
| **KEDA** | 2.21.0 | https://kedacore.github.io/charts | Event-driven autoscaling (Beta) |

## Security and compliance

Managed Kubernetes is HDS and ISO 27001 certified, and available on SecNumCloud-qualified and C5-compliant services.

- **Immutable OS**: no shell or SSH access, managed exclusively via API.
- **Encryption**: data encrypted at rest and in transit, physical encryption of links between availability zones.
- **Governance**: Kyverno policies, per-tenant permissions with Capsule, full audit log.
- **Data residency**: France (FR1), in standard Kubernetes formats.

## Backup and continuity

- **Workload backup**: Veeam Kasten backs up your deployments (manifests and volumes) to Cloud Temple Object Storage, with application-consistent backups.
- **Storage replication**: in production, replicated Ceph volumes are copied across the three availability zones.
- **High availability**: in production, the Control Plane and storage nodes are distributed across three zones.

### Infrastructure backup (managed scope)

- **Cluster backup via Kasten K10** (Disaster Recovery and Infrastructure portion), with disaster recovery tests.
- **Core scope**: namespaces & PVCs (Ceph RBD), critical infra CRD objects, observability, standard operators.
- **etcd (cluster state)**: daily snapshot taken by Cloud Temple outside of Kasten, along with Talos node configuration; it is used to rebuild the control plane. Snapshots are retained for 2 days on the management VM, which is itself backed up at the IaaS level by a daily policy with 35 days of retention.
- **Frequency**: daily (7-day retention) and weekly (4-week retention).
- **Production commitments on three zones**. The RPO is a maximum of 24 h and the RTO is a maximum of 4 h. Cluster reconstruction and component restoration via Kasten are automated. Single-AZ clusters have backups without RTO commitments.
- **Target**: S3 Cloud Temple (FR), server-side encryption.

### Client workload backup

Labels allow you to register your workloads to a backup policy.

- **Mechanism**: register resources (namespaces, PVCs, etc.) to a backup policy via specific labels.
- **Available policies**: 24 hourly policies, covering each hour of the day (00 to 23 UTC).
- **Label format**: `kasten-dailyHH-r7d: "true"` (where `HH` is the hour in 24-hour format, e.g. `00`, `14`, `23`).
- **Frequency**: daily at the specified time (UTC). **Retention**: 7 days on S3.
- **Example**: to back up a namespace every day at 14:00 UTC, add the label `kasten-daily14-r7d: "true"` to the namespace.
- **TopoLVM volumes**: `topolvm-ssd` does not support snapshots; without precautions, a backed-up namespace containing a TopoLVM volume will have **its entire** backup fail, including Ceph volumes. These volumes are backed up with Kasten **in blueprint mode** (Kanister): Kasten performs an application backup (database dump, data export) sent to S3, and the restore replays the reverse operation. The blueprint is specific to each application and is set up **on a case-by-case basis**, at the client's request.
- **Application scope**: RPO and RTO defined by the client.

<a id="politique-de-versions--cycle-de-vie"></a>

## Versions and lifecycle

### Reference versions (November 2026)

- **Kubernetes** v1.36.6
- **Talos** v1.13.12

The exact deployed versions are listed in the technical architecture document (DAT) of each cluster. Reference versions evolve with core updates.

### Support policy

- **Supported Kubernetes:** N-2 (three major releases per year, approximately every four months). Each release is officially supported for 12 months, resulting in a support window of approximately 16 months maximum per version.
- **Talos OS:** aligned with stable Kubernetes versions.
  - Each branch is maintained for approximately 12 months, including security patches.
  - Recommended upgrade cadence: three times per year, in line with Kubernetes upgrades.
  - Critical patches (CVE, kernel) are applied via rolling upgrade, without service interruption.
- **Updates:**
  - **major** (Kubernetes N+1, Talos X+1): scheduled three times per year, via rolling update;
  - **minor**: applied automatically within 30 to 60 days.
- **Deprecation:** version N-3 reaches end of support 90 days after the release of version N.

<a id="sla--information-sur-le-support"></a>

## Service availability

| Element                     | Availability target, measured over one month |
|-----------------------------|-----------------------------------------------|
| Production cluster (Kubernetes API) | 99.95 %                            |
| Production storage (Ceph volumes)  | 99.90 %                            |

Development and test clusters have no availability target.

### Support response times

| Level | Definition | Acknowledgment | Target resolution |
| --- | --- | --- | --- |
| **P1** | Production unavailable | Immediate (24/7) | ≤ 4 h |
| **P2** | Major degradation | ≤ 1 h (24/7) | ≤ 8 h |
| **P3** | Minor degradation | ≤ 4 h (business hours) | ≤ 2 business days |
| **P4** | Question / improvement | ≤ 1 business day | To be scheduled |

<a id="raci"></a>

## Responsibilities

The division of responsibilities between the client and Cloud Temple is detailed in the [Managed Kubernetes RACI matrix](../contractual/kubernetes/raci.md). In summary:

- **Cloud Temple** is responsible for the Kubernetes core and managed services: security, cluster backup, monitoring, updates and included operators.
- **The client** is responsible for its application projects, business operators, CI/CD pipelines and application backups.
- **Support**: levels 1, 2 and 3 included for the core (infrastructure and standard operators). Response times depend on the [incident severity](#support-response-times).
- **Maintenance**: regular patching of Talos, Kubernetes and standard operators, via rolling upgrade, without service interruption.

## Reversibility

Clusters are based on open source standards and standard Kubernetes formats, which guarantees the portability of your applications.

| Operation                | Deliverable                    | Timeline       | Cost       |
|--------------------------|-----------------------------|-------------|------------|
| Application export  | Kubernetes YAML manifests  | 15 days    | No charge |
| Volume backup   | Veeam Kasten backups    | Continuous  | Included     |
| Migration assistance | Technical support          | On request | Quoted  |

**Veeam Kasten** also works with other Kubernetes clusters (OpenShift, hyperscalers…). It can therefore be used for reversibility or migration scenarios, managing the necessary adaptations via *transformations* (for example a change of ingress-class), but also for "refresh" scenarios, such as the scheduled restoration of a production environment to pre-production.

## Pricing

The managed service is billed monthly, per cluster; the underlying IaaS infrastructure (compute, storage, network) is billed separately, according to the sizing. Pricing is published on the Cloud Temple product page:
[Managed Kubernetes — pricing](https://www.cloud-temple.com/produits/managed-kubernetes/).
