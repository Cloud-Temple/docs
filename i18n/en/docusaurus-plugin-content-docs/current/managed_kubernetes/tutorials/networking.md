---
title: Networking in Managed Kubernetes
---
import cillium from '@site/docs/managed_kubernetes/tutorials/images/cillium.png'

---

## Objectives

This tutorial aims to familiarize you with the fundamental networking concepts of the **Managed Kubernetes** offering. By the end of this guide, you will be able to:

- Understand the IP addressing plan of your cluster (nodes, pods, services).
- Know the different mechanisms for exposing your applications (Ingress, LoadBalancer).
- Visualize network flows and security policies with Hubble.

We will use as an **example** a cluster named **"ctodev"**, whose assigned range is **10.20.0.0/22**

:::warning[Range definitions]

This private IP range (RFC 1918) is defined with the client during cluster setup. It cannot be modified later.

:::

## IP Addressing Plan

Your Managed Kubernetes cluster has a multi-zonal VLAN with a private IPv4 address range: a /22 by default. A /23 also works, without loss of capacity; a /24 is reserved for small clusters.

The range of our **example** 10.20.0.0/22 is logically divided into sub-ranges.

    - 10.20.0.0/24 is assigned to cluster nodes:

    - 10.20.0.10 : ctodev-gitrunner (the machine that drives the infrastructure)

    - 10.20.0.20 : Virtual IP (load balanced) of the Kubernetes API service
        - 10.20.0.21 : ctodev-cp-01 (control plane 01)
        - 10.20.0.22 : ctodev-cp-02 (control plane 02)
        - 10.20.0.23 : ctodev-cp-03 (control plane 03)

    - 10.20.0.41 : ctodev-ceph-01 (Ceph Storage 01)
        - 10.20.0.42 : ctodev-ceph-02 (Ceph Storage 02)
        - 10.20.0.43 : ctodev-ceph-03 (Ceph Storage 03)

    - 10.20.0.51 : ctodev-wrk-01 (Worker 01)
        - 10.20.0.52 : ctodev-wrk-02 (Worker 02)
        - 10.20.0.53 : ctodev-wrk-03 (Worker 03)
        - ...
        - 10.20.0.151 : ctodev-wrk-100 (Worker 100)

    - Internal MetalLB: 10.20.1.1 – 10.20.1.127

    - 10.20.1.1 : ingress `nginx-internal`

    - External MetalLB: 10.20.1.128 – 10.20.1.254

    - 10.20.1.128 : ingress `nginx-external`
      - 10.20.1.129 : ingress `nginx-external-secured`

    - Pods: 10.241.0.0/16

    - Services: 10.95.0.0/12

:::warning[Pods and Services Ranges]

The Pods and Services ranges are defined with the client during cluster setup. They cannot be modified later.

:::

## Using MetalLB

MetalLB is the component that allows exposing layer 3 services (non-web / L7) directly on an IP address, whether internal or external, using the `LoadBalancer` service type. It is an alternative to Ingress for non-HTTP applications or for specific use cases.

To use MetalLB, you simply need to create a service of type `LoadBalancer`. MetalLB will automatically assign an IP address from the preconfigured ranges. The distinction between `internal` and `external` ranges is a security measure to ensure that an application intended for internal use is not accidentally exposed on a public network.

**Example: Exposing a service on the internal network**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mon-service-interne
  namespace: mon-namespace
spec:
  selector:
    app: mon-app
  ports:
    - protocol: TCP
      port: 8080
      targetPort: 80
  type: LoadBalancer
```

After applying this manifest, your service will be assigned an IP address in the `10.20.1.1 – 10.20.1.127` range and will be accessible from your internal network connected to the cluster.

**Example: Exposing a service on the external network**

To request an IP address from the external range (`10.20.1.128 – 10.20.1.254`), you must add the label `lb-type: external` to your service.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mon-service-externe
  namespace: mon-namespace
  labels:
    lb-type: external
spec:
  selector:
    app: mon-app
  ports:
    - protocol: TCP
      port: 8080
      targetPort: 80
  type: LoadBalancer
```

> **Important**: This range remains **within a private addressing space**. For **public exposure**, it is necessary to create a **NAT rule (DNAT)** on your infrastructure firewall to redirect traffic from one of your external public IPs to the private IP address assigned by MetalLB.

## Public IPs

Your Managed Kubernetes cluster was delivered with 2 public IPv4 addresses by default.

The 1st IP is used on port 6443 for the Kubernetes API (in our example ctodev.mk.ms-cloud-temple.com:6443)

This same IP is also NATed on the ingress controller *"nginx-external-secured"* for port 443. This allows the exposure of the various consoles made available to you (see the getting started guide). Access to this public IP is **filtered** with an allowlist of IPs.

---

The 2nd public IP is NATed on the ingress controller *"nginx-external"*, on ports 80 and 443.

Applications exposed with the ingress class *"nginx-external"* will therefore be directly accessible from the Internet on this IP.

*If you wish to modify firewall rules (add/remove allowed IPs), you must submit a support request.*

*It is possible to add other public IPs if you wish.*

## DNS

For internal DNS (CoreDNS), the cluster will have the following parameters:

- Cluster name: `<identifiant du cluster>`
- Internal domain: `<identifiant du cluster>-cluster.local` (in our example: ctodev-cluster.local)

This internal domain is crucial for inter-service communication within the cluster. It allows an application to contact another application by simply using its Kubernetes service name, without needing to know its internal IP address.

For example, a service named `api-backend` in the `production` namespace will be automatically resolvable at the address `api-backend.production.svc.ctodev-cluster.local`.

---

The public DNS zone used for Managed Kubernetes clusters is `.mk.ms-cloud-temple.com`

The ingress *"nginx-external"* (mapped to public IP #2) is accessible at `"*.external.<votre identifiant de cluster>.mk.ms-cloud-temple.com"`.
If you publish an application with this ingress-class, you will be able to access it directly via this domain name. See the tutorial: [Deploy your first application](./firstdeploy)

## Hubble: Network observability at your fingertips

Hubble is a graphical and command-line interface for visualizing and understanding the network flows of your cluster. Based on Cilium, it provides you with a detailed mapping of services, dependencies, and network policies in real time.

With Hubble, you can:

- **Visualize traffic flows** between your pods and services.
- **Identify connectivity issues** and network errors.
- **Verify the application of your security policies** (Network Policies).
- **Explore dependencies** between your different applications.

### Accessing the Hubble interface

The Hubble graphical interface is exposed on an internal URL of your cluster. Access is not possible via `kubectl` port-forwarding because users do not have sufficient permissions on the `kube-system` namespace.

To access it, you must be connected to the cluster's internal network (for example, via a bastion or a VPN). The URL to use is as follows:

`http://hubble.internal.<votre-identifiant-de-cluster>.mk.ms-cloud-temple.com`

For this URL to be resolvable from your workstation, you will probably need to add an entry in your `hosts` file or in your internal DNS. You can obtain the internal IP address of the Hubble Ingress with the following command:

```bash
kubectl get ingress hubble-ui -n kube-system
```

<img src={cillium} />

### Creating internal DNS zones (private cluster)

To enhance security and simplify access to your services and the Kubernetes API from your internal network, it is recommended to create an internal DNS zone. This zone will allow resolving the domain names of your Ingresses and the Kubernetes API to their respective private IP addresses, thus avoiding transit through public networks.

**Example configuration with our "ctodev" cluster, whose assigned range is** **10.20.0.0/22 :**

Based on the URLs provided in the getting started guide, you can configure your internal DNS as follows:

1. **Create the private DNS zone** on your internal DNS servers for `.<identifiant du cluster>.mk.ms-cloud-temple.com`
2. **Add the following A records**:

   - **For the Kubernetes API:**

     - `@` (zone root) `-> 10.20.0.20` (virtual IP of the API)
   - **For internal services (via the `nginx-internal` Ingress):**

     - `hubble.internal -> 10.20.1.1`
     - `argocd.internal -> 10.20.1.1`
     - `ceph.internal -> 10.20.1.1`
   - **For secured services (via the `nginx-external-secured` Ingress):**

     - `k10.external-secured -> 10.20.1.129`
     - `grafana.external-secured -> 10.20.1.129`
     - `harbor.external-secured -> 10.20.1.129`
     - `opencost.external-secured -> 10.20.1.129`
     - `opencost-mcp.external-secured -> 10.20.1.129`

This configuration ensures that traffic to the API and internal services remains confined to your private network, in accordance with security best practices.

<div class="card">
  <div class="card__header">
    <h3>Tutorial: Deploy your first application</h3>
  </div>
  <div class="card__body">
    <p>Follow our detailed guide to learn how to expose an application using an Ingress.</p>
  </div>
  <div class="card__footer">
    <a href="./firstdeploy" class="button button--primary button--block">View the tutorial →</a>
  </div>
</div>
