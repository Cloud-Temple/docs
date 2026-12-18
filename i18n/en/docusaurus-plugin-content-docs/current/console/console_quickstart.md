---
title: Console Tour
---
import shivaProfil_006 from '@site/docs/console/images/shiva_profil_006.png'
import shivaSupport from '@site/docs/console/images/console_support_acces.jpg'
import shivaSupport_01 from '@site/docs/console/images/shiva_support_01.png'
import shivaSupport_02 from '@site/docs/console/images/shiva_support_02.png'
import shivaSupport_03 from '@site/docs/console/images/shiva_support_03.png'
import consoleNavigation from '@site/docs/console/images/console_navigation.jpg'
import shivaLogs from '@site/docs/console/images/shiva_logs.png'
import shivaLogsDetail from '@site/docs/console/images/shiva_logs_detail.png'
import consoleNouveautes from '@site/docs/console/images/console_nouveautes.jpg'
import shivaSupportCriticities from '@site/docs/console/images/shiva_incident_criticities.png'
import imgSelector from '@site/docs/console/images/shiva_org_selector.png'
import imgDashboard from '@site/docs/console/images/shiva_org_dashboard.png'
import imgTenants from '@site/docs/console/images/shiva_org_tenants.png'
import imgUsers from '@site/docs/console/images/shiva_org_users.png'
import imgCostsOverview from '@site/docs/console/images/shiva_org_costs_overview.png'
import imgCostsConsumption from '@site/docs/console/images/shiva_org_costs_consumption.png'

This page provides a tour of the Cloud Temple Console interface: where to find each feature and what it enables.

:::tip[Getting started?]
Organization creation, login, two-factor authentication, authorized IP addresses, tenant creation, inviting your collaborators, product activation, and API access are described, in order, in [Onboarding](./onboarding.md).
:::

## Prerequisites

- Have access to the Console: see [Onboarding](./onboarding.md).
- Connect from an authorized public IP address: see [Add an IP address](./onboarding.md#adding-an-ip-address).

<a id="connexion-à-votre-tenant-cloud-temple"></a>

## Organization view

:::info
The **organization view** is reserved for **organization owners**.
:::

The **organization view** groups the management functions for your entity in the Cloud Temple Console: tenant management, user and permission management, access control, and consumption tracking. An organization federates one or more **tenants** (isolated cloud environments), and user permissions are subject to **per-tenant segregation**.

:::info
This section describes the **interface**. Procedures are in [Onboarding](./onboarding.md); the **reference** documentation for the organization/tenant model and permissions is in the [IAM](iam/concepts.md) module.
:::

### Banner and working tenant selection

At the top of the Console, the **tenant selector** displays your organization and, when you are working within a tenant, that tenant. Its menu presents the organization and, below it, the list of your **tenants**, from which you choose your working tenant: see [Choose your working tenant](./onboarding.md#choosing-your-working-tenant).

<img src={imgSelector} />

### Dashboard

The **Dashboard** is the organization's home page. It presents a cross-cutting overview:

- the status of **support tickets** (open, responses required, customer validation, incidents);
- the **number of tenants** in the organization;
- a **cost overview** (current month cost, breakdown by tenant and by service).

<img src={imgDashboard} />

### Organization administration

The **Administration** section of the left navigation groups the organization's governance pages.

| Page | Role | To act |
|---|---|---|
| **Tenants** | Create and evolve tenants | [Create an environment](./onboarding.md#creating-a-new-environment), [activate a product](./onboarding.md#activating-a-product) |
| **Users** | Manage accounts and their permissions | [Invite your collaborators](./onboarding.md#step-4-invite-your-team-members) |
| **Access** | List of authorized public IPs | [Add an IP address](./onboarding.md#adding-an-ip-address) |
| **Logs** | Activity journal (audit trail) | [Logging](#logging---activity-tracking) |
| **Support** | Organization tickets | [Technical support](#technical-support-access) |

The **Cost Manager** (outside the Administration section) provides consumption tracking.

### Tenants

The **Tenants** page lists all tenants in the organization. A search bar and pagination facilitate navigation when there are many tenants. The **"New tenant"** button creates an environment: see [Create a new environment](./onboarding.md#creating-a-new-environment).

#### Actions on a tenant

The action menu for each row offers:

- **Connect to tenant** — sets this tenant as the working tenant;
- **Modify products** — enables or disables products on the tenant to evolve its scope;
- **Copy UUID** — copies the tenant's technical identifier (useful for the API or a support ticket).

Each tenant has at least one owner. The rules (recommended number, propagation delay, removal upon support request, owner permissions) are detailed in the [IAM](iam/concepts.md#managing-owners-on-a-tenant) module.

:::info
Operations on tenants are tracked in the **Logs** page (for example "*Creating tenant…*" or "*Updating features on tenant…*").
:::

<img src={imgTenants} />

### Users and permissions

The **Users** page lists the organization's accounts. Credentials are **organization-wide**; permissions, however, are defined **per tenant**. The **"New user"** button invites a collaborator: see [Invite your collaborators](./onboarding.md#step-4-invite-your-team-members).

For each account, the **name**, **e-mail**, **type** of account — **Federated account** (external identity directory) or **Local account** — and visual indicators are displayed: **Organization owner**, **Me**, or **Unverified email** (unfinished account).

#### Page tools

- **Filters**: by **Organization owners**, **Type**, **Source**, and **Status**.
- **Export CSV**: export of the user list and their access, useful for auditing.

#### Actions on an account

The action menu offers, depending on the account's state:

- **Add as organization owner**;
- **Re-invite** — resends the invitation to an unfinished account;
- **Copy UUID**;
- **Delete**.

:::note
You cannot delete yourself.
:::

#### Organization owner and tenant owner

These are two distinct concepts:

- the **organization owner** is added from the **Users** page (action "Add as organization owner"); their **removal is performed upon support request**;
- the **tenant owner** falls within the scope of a tenant; its rules are described in the [IAM](iam/concepts.md#managing-owners-on-a-tenant) module.

:::info
As an **organization owner**, you are by default the **owner of all tenants** in the organization. In this capacity, you have all permissions on each of these tenants. Conversely, if this role is removed from you, you **do not lose** these permissions: they remain granted on the affected tenants.
:::

<img src={imgUsers} />

<a id="accès--whitelist-ip"></a>

### Consumption report — Cost Manager

The **Cost Manager** provides a view of the organization's consumption, broken down by tenant. It offers two tabs.

#### "Overview" tab

Synthetic view of the current month:

- key indicators: **current month cost**, **current year cost**, **number of active products**;
- **Cost by tenant** — cost distribution among tenants;
- **Current cost by service** and **Current cost by product** — main consumption items.

#### "Consumption" tab

Detailed and historical report:

- selection of the **period** (start and end month) and the **"Display by"** axis;
- **Monthly consumption**, **Total**, **Forecast**, and **Trend** views;
- expandable table by **Month / Tenant / Service / Product / Amount**, with the **trend** compared to the previous month.

:::info
The current month's amount is **forecast**: it is estimated based on the days already consumed.
:::

<img src={imgCostsOverview} />

<img src={imgCostsConsumption} />

### Logging and support

- **Logs** — the **Activities** page traces the organization's read and write operations (tabs **Recent** / **Archived**, filters, CSV export) for audit trail purposes. See the [Logging — Activity Tracking](#logging---activity-tracking) section below.
- **Support** — the **Support** page centralizes the **organization's tickets** (indicators, ticket creation, filters, export). The creation and tracking of requests are described in the [Technical support access](#technical-support-access) section below.

## Tenant dashboard

After choosing your tenant, the **Dashboard** gathers the information accessible to your user in the form of cards. The initial layout presents alerts, consumption, orders, and recent activities, according to your permissions.

The **Customize** button allows you to add and configure cards, move them, change their width, and distribute them across tabs. The layout is saved for your user and the selected tenant.

See [Customize the dashboard](./dashboard.md) to discover the cards, their settings, and how saving works.

## Access to user features via the web interface

The features accessible to your user are grouped in the left-side navigation. The entries offered depend on the activated products and your permissions. They provide access to, among other things:

- The __inventory__ of your resources,
- The __tracking of operations__,
- The __management of IaaS resources__ (Compute, storage, network, ...)
- The __management of OpenIaaS resources__ (Compute, storage, network, ...)
- Access to __ancillary services__ (Bastion, monitoring, ...)
- The __administration of your organization__ (Tenant management, rights management, ...)

<img src={consoleNavigation} alt="Console navigation: dashboard, cost manager, marketplace and products" style={{maxWidth: 270}} />

- **Dashboard**: gathers the tenant's [customizable cards](./dashboard.md).
- **Cost Manager**: allows tracking consumption.
- **Marketplace**: provides access to the catalog and order tracking.
- **Products**: groups the accessible services, including VM Instances, VMware, OpenIaaS, OpenShift, Bare Metal, Bastion, Storage, Databases, Network, AI, and Colocation.
- **Administration**, further down in the navigation: groups, among other things, Support, Users, Logs, and Access.

## Language management

The console is available in __French__, __English__. You can change the working language using the __language__ icon located in the top right of the screen.

The language change for a user must be done in their __'Profile'__, in the top right of the screen, in the __'User settings'__.

<img src={shivaProfil_006} />

The configuration is done for each tenant [tenant](iam/concepts.md#tenant).

## Technical support access

At any time, you can contact __the Cloud Temple support team__ via __the 'lifebuoy' icon__ located in the top right of the screen. The **Support** page is also accessible in the **Administration** section of the navigation.

<img src={shivaSupport} alt="Lifebuoy icon providing access to support" />

You will be guided throughout the entire support request process.

The first step is identifying the type of support request:

- Request advice on the use of a product (non-incident),
- Request assistance related to your customer account,
- Report an incident or request technical support.
- Request the assistance of a professional service (provision of a Cloud Temple engineer on a specific issue).

<img src={shivaSupport_01} />

You then have the option to provide details and include files (images or logs, for example).

The requester can also specify a criticality level (P1 to P5) in the ticket description, in the case of a security incident, such as:

<img src={shivaSupportCriticities} />

__CRITICAL (P1)__:

- Suspected leak of sensitive data
- Detection of unauthorized access to your data
- Compromise of your administrative credentials
- Total unavailability of your critical services
- Abnormal behavior on sensitive data
- Violation of personal data

__HIGH (P2)__:

- Malfunction of user access
- Anomaly in the encryption of your data
- Loss of access to certain critical features
- Data inconsistency
- Major slowdowns impacting operations

__MEDIUM (P3)__:

- Localized performance issue
- Incident on a non-critical function
- Configuration error with limited impact
- Occasional access difficulty

__LOW (P4)__:

- Investigation request
- Anomaly without direct impact
- Compliance question
- Need for technical clarification

__OPERATIONAL SERVICE (P5)__:

- Service operational with no immediate risk

<img src={shivaSupport_02} />

Once your request has been submitted, you can find your requests via __the 'lifebuoy' icon__ located in the top right of the screen:

<img src={shivaSupport_03} />

## Logging - Activity Tracking

The activities page is designed to provide full visibility on all read and write operations performed within the console, thereby ensuring enhanced audit trail and security. It highlights the two main tabs: Recent and Archived.

<img src={shivaLogs} />

It is possible to open the details of a log by expanding its row.

<img src={shivaLogsDetail} />

### __Page Structure__

#### __Tabs__

- __Recent__

- Recent operations
- Real-time tracking

- __Archived__

- Operations over a longer period
- Archived operations for audit trail and compliance

#### __Displayed Information__

- Date and Time

- Operation type
  - Status
- User
- Operation description

#### __Feature__

- Search/Filtering for specific operations

### __Usage__

- __Access:__ `activity_read` permission
- __Navigation:__
  - Select the "Recent" tab for real-time operations.
  - Choose "Archived" to consult the history.
  - Use the search and filtering features to locate specific operations.

#### __Compliance Note__

Once an operation is completed, an activity moves to the "Archived" tab between 24 and 30 hours after its creation. Archived activities are retained for __558 days__ (approximately 18 months), beyond the 6-month minimum associated with the SecNumCloud qualification of the Console. See [Activities](./concepts.md#activities).

## Viewing the latest updates

Click on **What's New**, at the bottom left of the navigation. You will find the details of changes for each version of the Cloud Temple Console.

<img src={consoleNouveautes} alt="What's New button located at the bottom of the navigation" />

<a id="accès-aux-fonctionnalités-utilisateur-via-lapi"></a>
<a id="provider-terraform"></a>

## Automate

The Console API and the Terraform provider are presented in [Onboarding](./onboarding.md#step-6-automate), and detailed in the [documentation de l'API](./api.md) and in [Terraform Provider](/terraform).
