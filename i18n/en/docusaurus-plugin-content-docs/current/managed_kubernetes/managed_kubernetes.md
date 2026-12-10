---
title: Managed Kubernetes Overview
---

import archiOverview from '@site/docs/managed_kubernetes/images/archi_overview.png'

# Managed Kubernetes Overview

**Managed Kubernetes** by Cloud Temple is a container orchestration solution based on open source standards (CNCF). It is designed to provide a high level of security, resilience, and automation, and is available on SecNumCloud-certified services. Each cluster is deployed in a Cloud-Temple IaaS environment fully dedicated to the client.

To best meet the needs of your teams, we offer two variants of this product: **Managed Core Kubernetes** (a minimalist foundation) and **Managed Kubernetes** (a complete "ready-to-use" platform).

---

## Two approaches for your clusters

### 1. Managed Core Kubernetes (The minimalist foundation)
This offering is designed for teams with **excellent Kubernetes expertise** and Cloud Native tools, who want to build their own platform on minimalist and robust foundations. It is aimed at open source enthusiasts looking for a streamlined, portable solution, without vendor overlay, on a minimalist and immutable OS designed for automation and security.

- **Managed by Cloud Temple**: Talos OS, Kubernetes control plane and etcd backup, Cilium (CNI), MetalLB (Load Balancer).
- **Installed at delivery, then operated by your teams**: Rook-Ceph (distributed storage, optional) and TopoLVM (local storage).
- **Philosophy**: From this high-performance and standardized foundation, you are free to integrate your own continuous deployment, observability, backup, or security tools.
- **Learn more**: [Managed Core Kubernetes Concepts](../managed_core_kubernetes/concepts.md).

### 2. Managed Kubernetes (The complete platform)
This turnkey offering is designed for teams looking for a **native, ready-to-use, all-in-one** solution, integrating the best open source standards to cover all application lifecycle needs without having to assemble and maintain the components yourself.

In addition to the foundation (Talos, Cilium, MetalLB), where the distributed storage Rook-Ceph is mandatory and managed by Cloud Temple, it natively integrates:
- **Network and Security**: Hubble, Ingress Nginx, Cert-Manager, platform protection through native admission control, tenant isolation and quotas with Capsule.
- **Continuous Deployment (GitOps)**: Harbor container registry; ArgoCD and KEDA, disabled by default and enabled on demand.
- **Observability**: Full stack (Prometheus, Grafana, Loki, Pyroscope).
- **Cost Management (FinOps)**: OpenCost.
- **Backup and Reversibility**: Veeam Kasten.
- **Identity**: SSO authentication with an External OIDC Identity Provider (Microsoft Entra, FranceConnect, Okta, AWS IAM, Google, Salesforce, ...).

---

## Key Common Benefits

Whichever offering you choose, our Kubernetes clusters share these fundamental benefits:

- **Sovereignty and Reversibility**: The solution is based on open source standards to avoid any technological dependency (*vendor lock-in*) and guarantee full portability of your applications. (With Veeam Kasten included in the complete version to facilitate cross-cloud migrations).
- **"Zero-Trust" Security by design**: The architecture is built on **Talos OS**, an immutable and ephemeral Linux operating system specifically designed for Kubernetes. It has no direct access (no shell, no SSH), which drastically reduces the attack surface.
- **Cost Control**: The economic model is transparent: the managed service is billed per cluster, in addition to the underlying IaaS resources, with no additional license cost for the orchestrator.

---

## Deployment Architectures

Both offerings are based on the same production architecture, distributed across three availability zones.

### Production Architecture (Multi-AZ)

Designed for production and critical applications, this architecture distributes resources across three availability zones (AZ) to ensure high availability and maximum resilience.

- **Use cases**: Production applications, critical services, platforms requiring an SLA.
- **Key points**:
  - **High Availability**: 3 Control Plane nodes distributed across 3 AZs.
  - **Dedicated Storage**: 3 dedicated storage nodes distributed for performance and resilience.
  - **Distributed Workers**: At least 3 worker nodes, one per AZ.
  - **Bare Metal Nodes (Optional)**: Possible integration of **"Bare Metal"** type worker nodes for specific performance needs, notably **GPU support**.
  - **99.95% SLA**, measured monthly.

<img src={archiOverview} alt="Multi-AZ Architecture" />

---

<div class="card-grid">
  <div class="card">
    <h3>Concepts</h3>
    <p>Discover the fundamentals and essential principles to understand and master our infrastructure.</p>
    <a href="./managed_kubernetes/concepts" class="card-link">Explore the concepts &rarr;</a>
  </div>
  <div class="card">
    <h3>Getting Started Guide</h3>
    <p>Get started quickly with our resources by following clear and simple instructions.</p>
    <a href="./managed_kubernetes/quickstart" class="card-link">Open the getting started guide &rarr;</a>
  </div>
  <div class="card">
    <h3>Tutorials</h3>
    <p>Learn step by step how to configure and use our services with detailed guides.</p>
    <a href="./managed_kubernetes/tutorials" class="card-link">Discover the tutorials &rarr;</a>
  </div>
  <div class="card">
    <h3>Frequently Asked Questions</h3>
    <p>Find answers to the most common questions about this product.</p>
    <a href="./managed_kubernetes/faq" class="card-link">View the FAQ &rarr;</a>
  </div>
</div>
