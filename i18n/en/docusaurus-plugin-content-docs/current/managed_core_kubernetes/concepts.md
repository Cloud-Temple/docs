---
title: Managed Kubernetes (Core) Concepts
sidebar_label: (Core) Concepts
---
import archi_overview from '@site/docs/managed_kubernetes/images/archi_overview.png'

:::info[Managed service, outside the Console]

Managed Core Kubernetes is subscribed through the Cloud Temple teams. It is not ordered from the Cloud Temple Console, which offers neither a view nor an API for this service.

:::

## Overview

Managed Core Kubernetes is a managed container orchestration platform, based on open source standards validated by the CNCF. Each cluster is deployed in a dedicated client environment and distributed across three availability zones. Cloud Temple manages the Kubernetes foundations (OS, control plane, network, load balancer) and leaves you free to build your platform with your own continuous deployment, observability, backup, or security tools.

For a ready-to-use platform with these tools already integrated, see the [Managed Kubernetes](../managed_kubernetes/concepts.md) offering, which also compares the two offerings component by component.

### Target audiences and use cases

Managed Core Kubernetes is designed for teams that master Kubernetes and the cloud-native ecosystem: platform teams, cloud architects, organizations with their own technical stack, and regulated enterprises. Typical use cases:

- **Internal platforms (IDP)**: building a custom platform for developers.
- **Cloud-native applications**: microservices architectures with a custom stack.
- **Multiple environments**: separation of development, test, and production.
- **Regulatory compliance**: deployments on a sovereign and controlled foundation.

## Benefits

| Benefit               | Description                                                                                                        |
|------------------------|--------------------------------------------------------------------------------------------------------------------|
| Managed foundations    | The infrastructure, OS, and foundation components are managed for you.                                            |
| Freedom of construction | You install and configure your own stack (observability, CI/CD, security…).                                |
| High availability    | The cluster is distributed across three availability zones.                                                           |
| Security by design     | Minimalist and immutable OS, managed exclusively via API, with no shell or SSH access.                                      |
| CNCF compatible        | Open source standards avoid technological lock-in and guarantee the portability of your applications. |

## Features

Clusters are built on Talos Linux ([https://www.talos.dev/](https://www.talos.dev/)), a Kubernetes-dedicated operating system, lightweight and secure. It is immutable, with no shell or SSH access, and configured exclusively in a declarative manner via a gRPC API.

| Component                   | Description                                                                                                   |
|-----------------------------|---------------------------------------------------------------------------------------------------------------|
| CNI Cilium                  | Container networking and network policies.                                                           |
| MetalLB                     | Load balancer to expose services internally or on public IPs.                                   |
| Distributed storage Rook-Ceph (optional) | Installed at delivery, then operated by you (lifecycle, maintenance, capacity expansion). Replicated persistent volumes, block, and file. |
| Local storage TopoLVM | Installed at delivery, then operated by you. Local storage on Worker Nodes, non-replicated, for applications that replicate their own data. Without Ceph, this is the only persistent storage in the cluster. |

Application components (ingress, observability, backup, certificate management, governance) are not included: you choose and operate them.

## Architecture

### Production (multi-zonal)

<img src={archi_overview} />

The production cluster is distributed across three availability zones:

- **Control Plane**: three nodes, one per zone;
- **storage nodes** (if Ceph is selected): three dedicated Rook-Ceph nodes, one per zone, with data replicated across the three zones;
- **Worker nodes**: at least three, one per zone, adjustable according to your needs;
- **Bare Metal Worker nodes** (optional): physical servers, with or without GPU, added in groups of three;
- **Git Runner**: one node for CI/CD pipelines;
- **managed firewall**: a pair of firewalls in high availability (active-passive), one member per zone, filtering public IPs of the Kubernetes API. If the active member fails, the other takes over its addresses, sessions, and routing within seconds. An existing client firewall can be reused.

A cluster can also host multiple **dedicated node pools**, each with its own sizing and Kubernetes labels and taints. Since nodes are provisioned by Cloud Temple, any pool changes go through a request.

A **staging** environment equivalent to production is strongly recommended, though not mandatory: it allows validating each foundation update (Talos, Kubernetes, Cilium, MetalLB) before production.

### Integrations

- **Identity providers**: optional integration via OIDC.
- **Cloud Temple IaaS**: interconnection of clusters with virtualized resources, such as databases or middleware components.

## Regions and availability zones

Managed Core Kubernetes is available in the FR1 region. Each cluster is distributed across three availability zones. Data is hosted in France.

## Technical specifications

### Nodes of a production cluster

| **Machine**         | **Count**  | **vCores** | **RAM** | **Local storage**                                 |
| ------------------- | ----------- | ---------- | ------- | -------------------------------------------------- |
| Git Runner          | 1           | 4          | 8 GB    | OS: 30 GB                                          |
| Control Plane       | 3 (1 per AZ) | 8         | 12 GB   | OS: 128 GB                                         |
| Storage Node (if Ceph) | 3 (1 per AZ) | 12     | 24 GB   | OS: 128 GB + Ceph 500 GB minimum                   |
| Worker Node         | 3 and up (1 per AZ minimum) | 12 and up | 24 GB and up | OS: 128 GB + data 100 GB (TopoLVM) |

### Minimum templates

Below the default template, a cluster can go down to one of these two templates:

| Role | Count | Minimum size |
| --- | --- | --- |
| Control Plane | 3 | 4 vCPU, 8 GB RAM |
| Ceph Node (if Ceph) | 3 | 6 vCPU, 16 GB RAM |
| Worker Node | 3 | 4 vCPU, 8 GB RAM |

With Ceph, the total is 9 nodes, 42 vCPU, and 96 GB RAM; without Ceph, 6 nodes, 24 vCPU, and 48 GB RAM. The platform uses less than 1 vCPU and 2 GB RAM per Worker Node.

### Limits

| Parameter                        | Value                              |
|----------------------------------|-------------------------------------|
| Number of Worker Nodes           | 3 minimum (1 per zone), 100 maximum recommended |
| Pods per Worker Node             | 110 by default                      |

## Security and compliance

Managed Core Kubernetes is HDS and ISO 27001 certified, and available on SecNumCloud-qualified and C5-compliant services.

- **Immutable OS**: no shell or SSH access, managed exclusively via API.
- **Encryption**: data encrypted at rest and in transit, physical encryption of links between availability zones.
- **Access**: you have full administrator access (`cluster-admin`) on all your environments. No policy is imposed by Cloud Temple; you are responsible for misconfigurations that would compromise cluster stability, for example a faulty webhook blocking the API.
- **Traffic encryption between nodes**: the control plane and etcd are always protected by TLS. Traffic between pods on different nodes can additionally be encrypted by WireGuard, carried by Cilium. This option is disabled by default and is enabled per cluster, upon request to Cloud Temple.
- **Auditability**: full audit log.
- **Data residency**: France (FR1), in standard Kubernetes formats.

## Versions and lifecycle

Reference versions (November 2026): **Kubernetes** v1.36.6, **Talos** v1.14.6. The exact deployed versions are listed in the technical architecture document (DAT) of each cluster.

- **Supported Kubernetes:** N-2, with a new supported release approximately every four months.
- **Updates:** Cloud Temple manages Talos patching and Kubernetes version upgrades. These operations are scheduled in coordination with you, to limit their impact on your operations.
  - **major** (Kubernetes, Talos OS): scheduled three times a year, as rolling upgrades;
  - **minor and security patches**: applied automatically within 30 to 60 days.
- **Deprecation:** version N-3 is deprecated 90 days after the release of version N.

## Service availability

The availability target for a production cluster (Kubernetes API) is 99.95%, measured over a month.

## Responsibilities

The responsibility split is detailed in the [Managed Kubernetes RACI matrix](../contractual/kubernetes/raci.md). For the Core offering:

- **Cloud Temple** is responsible for the foundation: infrastructure, Talos OS, Kubernetes control plane and etcd backup, Cilium and MetalLB, and their updates. Any modification of Cilium or MetalLB configuration goes through a request to Cloud Temple. Level 1, 2, and 3 support is included for this scope; response times depend on the incident severity (P1 to P4).
- **The client** is fully autonomous and responsible for what they deploy on the foundation: applications, operators, ingress, monitoring, backup, and security tools. They also manage the lifecycle of Rook-Ceph and TopoLVM after their installation, including the recovery of a Ceph OSD after a disk replacement by Cloud Temple.

## Reversibility

Clusters are built on open source standards and standard Kubernetes formats, which guarantees the portability of your applications.

| Operation                 | Deliverable                   | Timeline       | Cost       |
|---------------------------|----------------------------|-------------|------------|
| Application export   | Kubernetes YAML manifests | 15 days    | No charge |
| Migration assistance | Technical support          | On request | Quoted  |

## Pricing

The managed service is billed monthly, per cluster; the underlying IaaS infrastructure (compute, storage, network) is billed separately, according to sizing. Pricing is published on the Cloud Temple product page:
[Managed Kubernetes — pricing](https://www.cloud-temple.com/produits/managed-kubernetes/).
