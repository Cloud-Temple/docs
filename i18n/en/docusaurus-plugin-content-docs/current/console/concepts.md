---
title: Console Concepts
---

## Overview

The **Cloud Temple Console** is the entry point to the Cloud Temple products it integrates: compute, storage, networking, security, AI, and others. Some managed services (managed Kubernetes, managed databases, AIOps) are subscribed to through Cloud Temple teams and are not managed from the Console. You order and manage your resources on a self-service basis, manage identities and access, monitor your operations, and submit support requests.

It is designed *API-first*: the web interface is built on top of the public API, which you can use directly, with the Terraform provider, or with the MCP server.

It is intended for IT teams that administer their platform, DevOps teams that automate it, security and compliance teams that control access and traceability, and production teams that monitor operations.

The model on which the Console is based (organization, tenants, users, and permissions) is described in the Architecture section; its reference documentation is the [IAM](./iam/concepts.md) module.

## Benefits

| Benefit | Description |
|---|---|
| Single entry point | Resources from products integrated into the Console in a single portal, with a single set of credentials. |
| Self-service | You create, configure, and delete your resources at any time, without Cloud Temple intervention. |
| Automation | The platform is managed via API or Terraform, with versionable configurations that can be integrated into your CI/CD pipelines. |
| Security and traceability | Access filtered by IP address, two-factor authentication, per-tenant permissions, and action logging. |

## Features

| Feature | Description |
|---|---|
| Web console | Dashboard, resource inventory, self-service commands, access to subscribed products integrated into the Console. |
| Identity and access management | Organization, tenants, users, and permissions: see the [IAM](./iam/concepts.md) module. |
| REST API | API documented in OpenAPI 3.0 format, viewable from the Console: see the [Console API](./api.md). |
| Terraform provider | Provider `Cloud-Temple/cloudtemple`, published on the Terraform Registry: see the [Terraform provider](../terraform/terraform.md). |
| MCP server | Connection of an MCP-compatible AI client (*Model Context Protocol*) to your tenant, to query your environment. |
| Operations monitoring | [Scheduled operations and incidents](./status.md), [activity log](#activities). |
| Support | Creation and tracking of support requests from the Console. |

## Architecture

### Organization and tenants

The entire platform is based on two levels.

**The organization** represents your entity: company, department, or team. It holds your contract and billing, and gathers all user accounts. It also defines the authentication mechanism common to these accounts: local to the Console, or federated to your own directory.

**A tenant** is a working environment within the organization. An organization has at least one. Ordered resources are assigned to a specific tenant and are not shared with other tenants.

```
Votre organisation
├── Tenant « production »
├── Tenant « recette »
└── Tenant « lab »
```

The tenant breakdown is up to you: by environment (production, staging), by application, or by criticality. You can add tenants at any time, and no product is enabled by default: you choose those for each tenant. The details are in [Organizations](./iam/concepts.md#organizations) and [Tenant](./iam/concepts.md#tenant).

Tenant resources are deployed in [regions and availability zones](../additional_content/concepts_regional.md).

### Users and permissions

A user's **credentials** are global to the organization. Their **permissions**, however, are defined per tenant: an account may be authorized to order resources in one tenant but not in another.

Two roles should be distinguished:

- the **organization owner** manages accounts, tenants, and authorized IP addresses. By default, they are the owner of all tenants in the organization;
- the **tenant owner** receives all permissions related to the products enabled on that tenant.

The same person can hold both roles. The complete rules are in [Permission assignment within a tenant](./iam/concepts.md#assigning-permissions-within-a-tenant) and the [list of permissions](./iam/concepts.md#permissions).

### The interface and the API

Everything you do in the Console is also possible through its [API](./api.md). It authenticates using an **API key** (*Personal Access Token*), linked to a tenant and the user who created it. The [Terraform provider](../terraform/terraform.md), which manages your platform *as code*, also authenticates with API credentials generated from the Console.

### Activities

Every operation performed from the Console or via the API generates an **activity**: writes (creation, modification, deletion) as well as reads. The set of all activities forms the Console log. You can view it in the **Logs** menu with the `activity_read` permission, or via the [API](./api.md#activities).

The log records in particular the deletion of a user and the modification of their permissions, including the revocation of a permission.

For a write operation, the activity also serves to track the progress of the operation: the API returns its identifier as soon as the request is accepted.

#### Recent and Archived

The log presents two tabs:

- **Recent**: ongoing and most recent activities;
- **Archived**: the history. Once the operation is completed, successful, or failed, the activity moves there between 24 and 30 hours after its creation, or within 6 hours following the end of a longer operation.

Archived activities are retained for **558 days** (approximately 18 months) from their archiving. These durations are set by Cloud Temple, identical for all tenants, and are not configurable.

#### Activity content

| Information | Description |
|---|---|
| Identifier | Unique identifier (UUID) of the activity. |
| Tenant | Tenant or organization on which the operation is performed. |
| Initiator | Identifier of the user who initiated the operation. |
| Operation type | Read (`read`) or write (`write`). |
| Module | Product concerned, for example `ComputeActivity`, `IAMActivity`, or `BackupActivity`. |
| Description and tags | Label of the operation and associated keywords. |
| Resources concerned | Identifiers and types of the resources targeted by the operation. |
| Creation date | Date and time of the request. |
| Status | Pending, in progress (with its progress), completed (with its result, for example the identifier of the created resource), or failed (with the reason). Start and end dates are indicated. |

The complete model is described in the [Console API](./api.md#activities).

Activities trace operations performed on the Console and its API. They do not cover events from the underlying infrastructure.

## Regions and availability zones

The Console and the API are hosted in France. They manage the resources of your tenants, deployed in the regions and availability zones specific to each product.

## Technical characteristics

### Interface

The Console is available in French, English, German, Spanish, and Italian.

### API and Terraform provider

- The API follows the OpenAPI 3.0 format; its interactive documentation is accessible from the Console. Each write request generates an [activity](./api.md) that allows you to track its status.
- The Terraform provider is compatible with Terraform 1.0 and later versions, as well as with OpenTofu.

### MCP server

The MCP server is built on the public API and inherits its controls: authentication by personal access token, permissions, IP address filtering, and action logging. An AI client acts only within the limits of the permissions of the token used.

### Limits

- API rate limits are defined per product; beyond that, the API responds with an HTTP 429 error: see the [Console API](./api.md).

## Security and compliance

### Accessing the Console

Access to the Console is protected at two levels:

- **authorized IP addresses**: only public IP addresses declared by your organization can reach the Console. The list is unique for the entire organization, regardless of the tenant from which it is modified;
- **two-factor authentication**: it is mandatory for all Console accounts. If your organization is federated to your own directory, see the [authentication mechanisms](./iam/concepts.md#authentication-mechanisms).

The procedure is described in [Logging in and securing your access](./onboarding.md#step-2-log-in-and-secure-your-access).

### Traceability

Every operation, whether read or write, is logged as an [activity](#activities): identity of the initiator, date, operation type, and status. Archived activities are retained for 558 days (approximately 18 months), beyond the 6-month minimum associated with the SecNumCloud qualification of the Console.

### Certifications

The Console is certified HDS and ISO 27001, and included in the services qualified SecNumCloud and compliant with C5.

## Reversibility

The Console and the API do not store your application data: they retain configuration metadata and logs.

- **Terraform configurations**: your configuration files and your state file belong to you.
- **Activity logs**: exportable in CSV format from the **Logs** menu of the Console or retrievable via the [API](./api.md#activities).

**Before the service is closed**, export your activity logs yourself if you wish to keep a copy. In the **Logs** menu, click **Export CSV** in each tab whose data you wish to retain (**Recent**, **Archived**). The logs for the affected scope are deleted upon service closure and are no longer retrievable thereafter.

## Pricing

The Console, the API, the MCP server, and the Terraform provider are included at no extra cost in any Cloud Temple subscription. The resources you order are billed according to the rate of each product. See the product page on the Cloud Temple website:
[Console – API – Terraform Provider](https://www.cloud-temple.com/produits/console-api-provider-terraform/).
