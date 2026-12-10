---
title: Getting Started Guide
---
Welcome to the **Managed Kubernetes** Cloud Temple getting started guide.

The purpose of this section is to guide you toward the resources needed to get up and running with your cluster.

---

## Before you begin

To interact with your cluster, several elements are essential:

1. **The `kubeconfig` file**: This file, provided to you by the Cloud Temple teams upon service delivery, contains all the information needed to connect securely.
2. **The `kubectl` tool**: This is the standard command-line interface for managing a Kubernetes cluster.
3. **The `kubelogin` tool** (if OIDC is used): If your cluster is configured to authenticate via an OIDC identity provider (such as Entra ID/Azure AD), you must install the `kubelogin` tool to handle the authentication flow. Follow the [kubelogin installation guide](https://github.com/int128/kubelogin).

:::tip[Recommended GUI tools]

For a more visual experience and simplified resource management, we recommend **Lens**. This tool allows you to explore your cluster, manage your applications, and visualize their status graphically. Some tutorials use it to illustrate operations. You can download it from [https://k8slens.dev/](https://k8slens.dev/).

:::

---

## Accessing your cluster

Your cluster is identified by a short code. This code is used to build the URLs of the various interfaces. In the tutorials, we use **"ctodev"**.

The Kubernetes API, used in the `kubeconfig` file, is accessible at the following address:

- **Managed Kubernetes**: `<identifiant>.mk.ms-cloud-temple.com:6443`, so in our example `https://ctodev.mk.ms-cloud-temple.com:6443`;
- **Managed Core Kubernetes**: `<identifiant>.mck.ms-cloud-temple.com:6443`.

In Managed Kubernetes, the interfaces of managed services are published at the following URLs:

- k10.external-secured.**identifiant**.mk.ms-cloud-temple.com
- grafana.external-secured.**identifiant**.mk.ms-cloud-temple.com
- harbor.external-secured.**identifiant**.mk.ms-cloud-temple.com
- opencost.external-secured.**identifiant**.mk.ms-cloud-temple.com
- opencost-mcp.external-secured.**identifiant**.mk.ms-cloud-temple.com

:::info[Secured URLs]

The URLs above are only accessible from known public IPs, configured in the solution's firewall. To add a public IP, submit a support request.

:::

:::info[Internal URLs]

The following URLs are not exposed on the Internet. They are only accessible from the cluster's internal network:

- ceph.internal.**identifiant**.mk.ms-cloud-temple.com
- argocd.internal.**identifiant**.mk.ms-cloud-temple.com
- hubble.internal.**identifiant**.mk.ms-cloud-temple.com

:::

---

## Your permissions

### Managed Kubernetes

You have **administrator access** to the cluster. All your actions are **audited** to ensure traceability and compliance.

Components managed by Cloud Temple remain protected by a native admission control (`ValidatingAdmissionPolicy`), evaluated directly by the Kubernetes API server:

- platform and system namespaces, including `kube-system`, cannot be modified by your identities;
- the priority classes `system-cluster-critical` and `system-node-critical` are reserved for platform components;
- you remain free to manage the admission webhooks of your own operators, except those that call a service in a platform or system namespace.

If a legitimate action is blocked, Cloud Temple can grant, upon your request, a named exception for a specific resource in a protected namespace.

The service account entrusted to you is also the **owner of a first Capsule *tenant***. The namespaces you create are attached to it, and Capsule applies resource quotas within it. You can use Capsule to restrict the permissions of your teams or third-party providers, for example with the `view` or `edit` roles on certain namespaces. External accounts (OIDC) are members of this tenant. See the tutorial [Managing permissions with Capsule](./tutorials/usingcapsule.md).

You can install the CRDs of your own operators and applications, for example using an operator's Helm chart. Depending on your managed services contract, Cloud Temple can also support them.

Tools managed by Cloud Temple remain subject to the following usage limits:

| Tool or namespace | What you can do |
| --- | --- |
| Capsule | Manage permissions and isolation for your teams, create groups and new tenants. |
| ArgoCD | Use it for your application deployments, once installed. |
| cert-manager | Add `ClusterIssuer` resources and manage your certificates, without modifying the tool itself. |
| Harbor | Store your images or use it as a cache. |
| Kasten | Add labels to your objects to manage your application backups, without modifying Kasten's configuration. |
| Kyverno | No direct policy addition: all requests are directed to Cloud Temple. |
| Monitoring | View monitoring and all cluster logs in read-only mode. |
| OpenCost | View costs, without modification rights. |
| Rook-Ceph | No access to the storage backend. |
| System namespaces (`owner=cloud-temple`) | Read-only; any modification (for example of CoreDNS) must go through a request to Cloud Temple. |

### Managed Core Kubernetes

You have full administrator access (`cluster-admin`) on all your environments. No policy is imposed by Cloud Temple: you are entirely free, but responsible for configuration errors that could compromise cluster stability, for example a faulty webhook that blocks the API.

---

<div class="row">
  <div class="col col--4">
    <div className="card">
      <div className="card__header">
        <h3>Tutorial: Deploy your first application</h3>
      </div>
      <div className="card__body">
        <p>Follow a detailed guide to connect, deploy a "Hello World" application, and expose it on the Internet.</p>
      </div>
      <div className="card__footer">
        <a href="./tutorials/firstdeploy" className="button button--primary button--block">Start the tutorial →</a>
      </div>
    </div>
  </div>
  <div class="col col--4">
    <div className="card">
      <div className="card__header">
        <h3>Tutorial: Understanding networking</h3>
      </div>
      <div className="card__body">
        <p>Discover the addressing plan, Ingress Controllers, and how to expose your services securely.</p>
      </div>
      <div className="card__footer">
        <a href="./tutorials/networking" className="button button--primary button--block">View the networking tutorial →</a>
      </div>
    </div>
  </div>
  <div class="col col--4">
    <div className="card">
      <div className="card__header">
        <h3>Tutorial: Managing permissions with Capsule</h3>
      </div>
      <div className="card__body">
        <p>Learn how to use Capsule to create tenants and delegate permissions to your teams.</p>
      </div>
      <div className="card__footer">
        <a href="./tutorials/usingcapsule" className="button button--primary button--block">Discover Capsule →</a>
      </div>
    </div>
  </div>
</div>
