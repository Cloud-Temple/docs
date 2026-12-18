---
title: OpenShift Getting Started Guide
---
import oshiftMenu_001 from '@site/docs/console/images/console_navigation.jpg'
import oshiftSubMenu_001 from '@site/docs/paas_openshift/images/oshift_sub_menu_001.png'
import oshiftClusterDetail_001 from '@site/docs/paas_openshift/images/oshift_cluster_detail_001.png'
import oshiftMenu_002 from '@site/docs/paas_openshift/images/oshift_menu_002.png'
import oshiftMenu_003 from '@site/docs/paas_openshift/images/oshift_menu_003.png'
import oshiftOrder_001 from '@site/docs/paas_openshift/images/oshift_order_001.png'

# OpenShift Getting Started Guide

This page guides you through the initial steps to use the **OpenShift** product from the Cloud Temple console. Follow these instructions to discover the available menus and features.

---

## Prerequisites

Before getting started, make sure of the following:

1. **Subscription activated**: Your organization must have subscribed to the OpenShift product.
2. **User permissions**: Your user account must have the necessary rights to access and manage OpenShift resources.

---

## First access and ordering

During your first access to the OpenShift product, after subscription activation and permissions configuration, a welcome screen is displayed:

<img src={oshiftOrder_001} />

This screen indicates that you do not yet have any deployed OpenShift SecNumCloud clusters.

**To order your first OpenShift SecNumCloud cluster, please contact Cloud Temple support.**

Once your order has been processed by support and your cluster deployed, you will be able to access the OpenShift menu.

---

## Accessing the OpenShift interface

Once your first cluster is deployed, a new menu titled **OpenShift** appears in the Cloud Temple console. This menu contains a main sub-menu: **Clusters**.

<img src={oshiftMenu_001} alt="Console navigation containing the OpenShift entry" style={{maxWidth: 270}} />

---

### 1. Cluster list

The **Clusters** sub-menu presents a table listing all available OpenShift clusters deployed within your tenant. This table includes the key information for each cluster:

- **Cluster name**
- **Access URL**
- **API URL**
- **Version**
- **Status**
- **Last updated**

<img src={oshiftSubMenu_001} />

💡 **To access the full details of a cluster, click on its name in the table.**

---

### 2. Cluster details

When you click on the **name of a cluster** in the list, a detailed page is displayed with the complete cluster information:

**Connectivity information:**

- **Access URL**: Web interface of the cluster
- **API URL**: API entry point for CLI operations

**General information:**

- **Status**: Current state of the cluster
- **Last updated**: Date of the last modification
- **Version**: Deployed OpenShift version

**Cluster nodes:**

A table details each node with the following information:

- **Node name**
- **Type**
- **AZ** (Availability Zone)
- **Status**
- **CPU**
- **RAM**

<img src={oshiftClusterDetail_001} />

---

## Accessing the OpenShift administration interface

Click on the **Access URL** of the cluster you wish to administer. You will access the cluster administration environment:

<img src={oshiftMenu_002} />

After authentication, you can administer your cluster:

<img src={oshiftMenu_003} />

### Resources of your environment

Here are the connection and configuration details specific to your OpenShift environment.

#### Connection details

To access the various OpenShift components, make sure your tenant is whitelisted in the console (see documentation: [Cloud Temple Documentation](https://docs.cloud-temple.com/)).

- **Tenant Console URL**:
  [https://**your-tenant-id**.shiva.cloud-temple.com/](https://**votre-id-locataire**.shiva.cloud-temple.com/)

- **OpenShift UI**:
  [https://ui-ocp01-**your-id**.paas.cloud-temple.com/](https://ui-ocp01-**votre-id**.paas.cloud-temple.com/)

- **External API**:
  [https://api-ocp01-**your-id**.paas.cloud-temple.com](https://api-ocp01-**votre-id**.paas.cloud-temple.com)

- **GitOps (ARGOCD)**:
  [https://gitops-ocp01-**your-id**.paas.cloud-temple.com/applications](https://gitops-ocp01-**votre-id**.paas.cloud-temple.com/applications)

#### Connecting to the cluster via CLI

To connect via the command line (CLI), use the following command:

```bash
oc login https://api-ocp01-{votre-id}.paas.cloud-temple.com/ --web
```

#### Accessing the registry

To access the registry, log in using the following commands:

```bash
oc login https://api-ocp01-{votre-id}.paas.cloud-temple.com --web
docker login -u {votre-utilisateur} -p $(oc whoami -t) registry-ocp01-{votre-id}.paas.cloud-temple.com
```

Then, test building and pushing a Docker image:

```bash
docker build -t <namespace>/temp:latest .
docker tag <namespace>/temp:latest registry-ocp01-{votre-id}.paas.cloud-temple.com/<namespace>/temp:latest
docker push registry-ocp01-{votre-id}.paas.cloud-temple.com/<namespace>/temp:latest
```

#### Configuring routers and Load Balancers

The platform offers flexible options for **traffic routing** and **load balancing**:

- By default, private load balancers are used for routes and ingresses.
- Domains:
  - `*.apps-priv-ocp01-{votre-id}.paas.cloud-temple.com`
  - `*.apps-ocp01-{votre-id}.paas.cloud-temple.com`

Make sure your routes or ingresses are configured with the appropriate labels or ingress classes to ensure correct routing.

Example:

```yaml
metadata:
  labels:
    ct-router-type: public
```

#### IaaS Interconnection

Network configurations play a crucial role in securing communications with OpenShift.

- **Interconnection network**: 100.67.0.0/28
- **Private load balancer VIP**: 100.67.0.3

Verify that your firewall has a dedicated interface and allows traffic between the specified networks.
