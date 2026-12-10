---
title: Back up your applications with Veeam Kasten
---


import k10dashboard from '@site/docs/managed_kubernetes/tutorials/images/k10dashboard.png'
import k10s3location from '@site/docs/managed_kubernetes/tutorials/images/k10s3location.png'
import k10infrabackups from '@site/docs/managed_kubernetes/tutorials/images/k10infrabackups.png'
import k10policies from '@site/docs/managed_kubernetes/tutorials/images/k10policies.png'

## Introduction

Veeam Kasten K10 is a backup and restore solution designed specifically for Kubernetes environments. In the Cloud Temple Managed Kubernetes product, Kasten is integrated to allow you to protect your applications, restore data when needed, and ensure business continuity.

This tutorial will guide you through the basic steps to back up and restore an application using Kasten.

## Prerequisites

Before you begin, make sure you have the following:

- An active Managed Kubernetes cluster.
- Your cluster identifier (for example, `ctodev`).
- An application deployed in your cluster that you want to back up.

## 1. Accessing the Kasten Dashboard

The Kasten dashboard is accessible via a secure URL, built from your cluster identifier.

1. **Build the access URL**:
   The URL is based on the following template: `https://k10.external-secured.<identifiant>.mk.ms-cloud-temple.com/k10/`
   Replace `<identifiant>` with your cluster identifier. For example, if your identifier is `ctodev`, the URL will be: `https://k10.external-secured.ctodev.mk.ms-cloud-temple.com/k10/`.
2. **Access the URL** in your browser.

   :::info[Security note]

   Access to this URL is restricted to the public IP addresses you have declared. If you are unable to connect, make sure your IP address is authorized by contacting Cloud Temple support.

   :::

<img src={k10dashboard} alt="Kasten Dashboard"/>

:::info[Built-in quick start guide]

The Kasten console includes an interactive quick start guide on its home page. Feel free to follow it for a first hands-on experience directly from the interface.

:::

## 2. Understanding backup storage

By default, Kasten is preconfigured to use the Cloud Temple object storage service (S3) to store your backups in a secure and durable manner.

You have no configuration to perform. The storage location is already defined in the Kasten dashboard, under **Settings > Locations**. This configuration ensures that your data is stored on a sovereign infrastructure.

<img src={k10s3location} alt="Kasten S3 configuration"/>

:::info[Cost model]

The Veeam Kasten service is included in the Managed Kubernetes product. Backup storage on our sovereign S3 is billed on a pay-as-you-go basis. See the [public pricing on the Cloud Temple website](https://www.cloud-temple.com/en/our-public-rates/) for more details.

:::

## 3. Creating a backup policy

A backup policy (`Policy`) is a set of rules that define when and how to back up your applications.

:::warning[Existing backup policy]

A backup policy named `infra-backups` is already configured in your Kasten instance. This policy ensures the backup of essential components delivered with the cluster.

etcd, which contains the cluster state, is not backed up by Kasten: Cloud Temple takes a daily snapshot, outside of Kasten, which is used to rebuild the control plane. The targets for the platform foundation are a maximum RPO of 24 hours and a maximum RTO of 4 hours.

:::

<img src={k10infrabackups} alt="Kasten infra backups"/>

**Do not modify or delete this policy.**

You must create your own policies to back up the applications you deploy.

1. In the Kasten dashboard, go to the **Policies** section and click **Create New Policy**.
2. **Name your policy**: Give it a descriptive name, for example `backup-my-app-daily`.
3. **Define the frequency (Action)**:

   - **Action**: `Snapshot`.
   - **Frequency**: Choose the frequency that suits you (for example, `Daily` at `02:00`).
4. **Select the resources to back up**:

   - **Select resources by**: You can select applications by name (`Application Name`), by namespace (`Namespace`), or by labels.
   - To back up all applications in a namespace, choose `Namespace` and select the desired namespace.
5. **Click `Create Policy`** to save.

The policy will run automatically at the defined frequency. You can also trigger a manual run by clicking the "Play" (▶️) button next to the policy.


### Quick backup policies

To facilitate getting started with Kasten, Cloud Temple has delivered *24 backup policies*, which perform a backup at a fixed time, with a 7-day retention in S3.

<img src={k10policies} alt="Kasten policies"/>

These policies apply to **namespaces that have a label indicating which policy(ies) to apply.**

For example, a namespace with the label **kasten-daily05-r7d = true** will be backed up to S3 every day at 05:00 UTC, with 7 days of retention.


## 4. Restoring an application

Kasten makes it easy to restore an application to its previous state from a restore point.

1. In the dashboard, go to the **Applications** section. You will see the list of your applications and their compliance status with respect to backup policies.
2. **Select the application** you want to restore.
3. **Choose a restore point**:
   The application page displays a list of available restore points. Choose the one you want to use and click **Restore**.
4. **Configure the restore**:

   - You can choose to restore into a new namespace or replace the existing application. For this tutorial, we will replace the existing application.
   - Click **Restore** to start the process.

Kasten will now restore the application to the state captured in the snapshot. You can track the progress in the dashboard.

## 5. Backup security

Protecting your backup data is a priority. The integration of Kasten in the Managed Kubernetes product meets the highest security standards.

- **Encryption**: In accordance with SecNumCloud requirements, all your backups are encrypted. Data is encrypted in transit to S3 storage using the **TLS 1.3** protocol and at rest in storage buckets using the **AES-256** algorithm.
- **Permission management**: Access to the Kasten interface and its features is controlled by a permission system based on Kubernetes RBAC. Only authorized users can create, modify, or execute backup and restore policies, ensuring strict governance of your backup operations.

## Conclusion

You have learned how to use Veeam Kasten to perform basic backup and restore operations in your Managed Kubernetes cluster. Kasten offers many advanced features, such as application migration between clusters and granular retention policies, which you can explore to strengthen your data protection strategy.

For more information, see the [official Kasten K10 documentation](https://docs.kasten.io/latest/).
