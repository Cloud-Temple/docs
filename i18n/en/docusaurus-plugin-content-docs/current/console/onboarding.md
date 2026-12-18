---
title: Getting Started Guide (Onboarding)
description: "Create your organization, secure your access, open your environments, invite your teams, and activate your products. Setting up on the Cloud Temple platform, from registration to first deployment."
tags: [onboarding]
---
import shivaLogin from '@site/docs/console/images/shiva_login.png'
import dashboardPersonnaliser from '@site/docs/console/images/dashboard_personnaliser.jpg'
import imgSelector from '@site/docs/console/images/shiva_org_selector.png'
import tenantNew from '@site/docs/console/images/shiva_org_tenant_new.png'
import orgAccess from '@site/docs/console/images/shiva_org_access.png'
import shivaOnboard_004 from '@site/docs/console/iam/images/shiva_onboard_004.png'
import shivaOnboard_005 from '@site/docs/console/iam/images/shiva_onboard_005.png'
import supportSelectProduct from '@site/docs/console/images/console_support_new_ticket_select_product.png'
import tenantProductsEdit from '@site/docs/console/images/shiva_org_tenant_products_edit.png'
import shivaOnboard_008 from '@site/docs/console/images/shiva_onboard_008.png'

# Getting Started Guide (Onboarding)

You create your organization from an online form, in just a few minutes. Your environments are then created with a single click from the Console. You can activate and deactivate products with full autonomy, billed on a pay-as-you-go basis. All on a sovereign infrastructure, operated in France. The Console reports, per tenant and per product, what falls under the **SecNumCloud** qualification.


## What you get when you sign up

- **No delay**: a form is all it takes. Your organization is created automatically, in a few minutes, without any intervention from our teams.
- **No volume commitment**: self-service products are billed on a pay-as-you-go basis.
- **No amendment**: open new environments under your existing contract, under the terms it provides.
- **Sovereign by design**: infrastructure operated in France, and a **SecNumCloud** qualification scope identified in the Console.

<a id="les-trois-parcours"></a>

## The steps of your setup

This page describes your end-to-end setup, in the order you experience it. Each step is short and links to the reference documentation for details.

1. [Create your organization](#step-1-create-your-organization): the registration form, and what gets triggered behind the scenes.
2. [Log in and secure your access](#step-2-log-in-and-secure-your-access): login, two-factor authentication, and authorized IP addresses.
3. [Choose or create an environment](#step-3-choose-or-create-an-environment): one tenant per use case, created in a few minutes and with full autonomy.
4. [Invite your team members](#step-4-invite-your-team-members): their accounts and their permissions, per tenant.
5. [Activate your products](#step-5-activate-your-products): open, stop, or request a product.
6. [Automate](#step-6-automate): the Console API and the Terraform provider.

Once set up, the [Console tour](./console_quickstart) introduces the rest of the interface: dashboard, costs, logging, support.

## The vocabulary, in two words

The entire platform is built on two levels.

**Your organization** is you: your company. It holds your contract and your billing.

**A tenant** is a working environment within your organization. You can have several, isolated from one another.

```
Votre organisation
├── Tenant « production »
├── Tenant « recette »
└── Tenant « lab »
```

In practice: you sign **one** contract, and you open your environments under the terms it provides, without ever mixing your data between them. Isolating a staging environment, separating a subsidiary, or setting up a lab requires no amendment.

Two roles receive access:

- the **organization owner** has access to everything and invites other users
- the **tenant owner** has access to that environment

This can be the same person.

---

<a id="parcours-1-créer-votre-organisation"></a>

## Step 1. Create your organization

This is your entry point to the platform. It happens only once, and it is done online.

### The registration form

Your setup begins with an **online registration form**, to which your Cloud Temple contact provides you with access.

It is short and filled out in one go. It asks you four things.

**Who you are.** Your organization's name, legal form, country of establishment, and SIREN number.

**Who will manage the platform.** The name, first name, and professional email address of the person who will be the **organization owner**. This is the person who will receive access and then invite their team members.

**What you will put in it.** Your industry sector, and the nature of the data your project handles: health data, personal data, financial data, sensitive data.

**Where you will connect from.** The public IP addresses authorized to access your Console.

:::caution[IP addresses are not optional]
Only the addresses you declare will be able to access the Console.

Remember to include **all** your sites and VPN exits. An oversight is not permanent: the list can be enriched later from the Console, with full autonomy (see [Add an IP address](#adding-an-ip-address)).
:::

You finish by attesting that you are authorized to bind your organization, and by accepting the **[terms and conditions](https://www.cloud-temple.com/contracts)**.

### What happens next

Everything is automatic. Your organization is created from the information you entered, and your workspace is built in the minutes that follow: your identity directory, your first environment, your access.

You have nothing to do during this time.

:::tip[This first environment arrives empty]
The environment created by your registration has **no products activated**: it is set up by our automation, without a form, so no selection is possible. This is deliberate: nothing starts being billed until you have activated a product yourself.

The four self-service products are **available** in your Console from the moment it opens. Available does not mean activated: you activate them when you decide to, see [Products](#les-produits).
:::

### What you receive

An email for **account creation**, addressed to the designated owner. You set your password and activate your second authentication factor.

Details: [The emails you receive](#les-courriels-que-vous-recevez).

:::tip[And the contractual part?]
It does not block you. The administrative and billing information: billing details, payment method, purchase order reference are completed in parallel, with your Cloud Temple contact. You do not wait for them to be finalized to take the platform in hand.
:::

---

<a id="connexion-à-votre-tenant-cloud-temple"></a>

## Step 2. Log in and secure your access

<a id="vous-êtes-connecté"></a>

### Logging in

The Console is accessible at [shiva.cloud-temple.com](https://shiva.cloud-temple.com), or from the direct address that was communicated to you by email.

1. On the first page, specify the [organization](./iam/concepts.md#organizations) in which your account was created, then click **Log in**.
2. Authenticate with your password, then with the one-time code from your second factor.

<img src={shivaLogin} />

You arrive on the Console home page. After [choosing your working tenant](#choosing-your-working-tenant), the **Dashboard** gathers the information you have access to. The **Customize** button allows you to choose the cards, their settings, and their organization in tabs: see the [dashboard guide](./dashboard.md).

<img src={dashboardPersonnaliser} alt="Access to tenant dashboard customization" />

### Two-factor authentication is mandatory

Two-factor authentication (MFA) is **mandatory** for all Console accounts: after the password, the Console requests a one-time code. You activate it from the account creation email. If your organization is federated with your own directory, see the [authentication mechanisms](./iam/concepts.md#authentication-mechanisms).

### Adding an IP address

Since the Console is hosted on a SecNumCloud-qualified infrastructure, its access is limited to the public IP addresses you have authorized.

**Adding** is done from the Console, in **Administration > Access**. The page lists the authorized public addresses; the **"Add an IP"** button declares a new one, in CIDR notation, with a description.

You need the `console_public_access_read` permission to view the list, and `console_public_access_write` to enrich it.

Allow a **ten-minute** window before the new address is effective.

:::caution[This list is for your entire organization]
There is only one list for the entire organization. The page is reachable from a tenant, but **an address added there grants Console access for the entire organization**, not just for that tenant.
:::

**Removing** an address, on the other hand, requires a **support request** from the Console. This is deliberate: removing access is an irreversible operation for those connecting behind it.

<img src={orgAccess} />

To go further: [security recommendations](./security/security_recommendations.md) for Console access.

---

<a id="parcours-2-ajouter-un-environnement"></a>

## Step 3. Choose or create an environment

### Choosing your working tenant

Technical resources (compute, storage, network…) are **specific to each tenant** and are not shared between tenants. Before acting, choose the tenant in which you are working:

- from the banner at the top of the Console, open the **tenant selector** (it displays your organization and, when you are working in a tenant, that tenant) and click on the desired tenant in the **Tenants** section;
- or from **Administration > Tenants**, use the **"Connect to tenant"** action on a row.

The selector indicates qualified tenants with a **SecNumCloud** badge.

<img src={imgSelector} />

### Creating a new environment

You already have an organization and you want a new environment, for a staging setup, a new project, or a subsidiary.

**You do everything from the Console, under the terms of your contract. No action on our side is required.**

### The steps

1. From **Administration > Tenants**, click **"New tenant"**.
2. Give it a meaningful **name**: *production*, *staging*, the name of a project. The name is validated in real time; a description is optional.
3. The tenant creator becomes its owner by default. They can add other managers later, via the **Users** tab, once connected to the tenant.
4. Choose the **products** to activate in it, then confirm with **"Create"**.

<img src={tenantNew} />

### What happens next

Your environment is built automatically, in a few minutes. You have nothing to do.

If the tenant owner does not yet have an account, they receive their account creation email. If they already have one, they access the new environment without a new invitation.

:::tip[Nothing is activated by default]
You choose the tenant's products **from the creation form** (step 4 above), and you can evolve this scope at any time. No product opens unless you have checked it: you only pay for what you consume.
:::

---

## Step 4. Invite your team members

Accounts are **organization-wide**; permissions, however, are granted **per tenant**.

1. **Invite the team member.** From **Administration > Users**, the **"New user"** button asks for their email address. They receive a verification email; their account appears grayed out until they have validated it.
2. **Grant them permissions.** A newly created account has **no permissions**. In the user's **Actions** menu, choose **"Edit"**, then check the necessary permissions, in each tenant where they need to operate.

<img src={shivaOnboard_004} />

<img src={shivaOnboard_005} />

To invite a user or grant them a permission, you need the `iam_write` permission, and you can only grant a permission that you yourself possess.

The details of the procedures (re-registration, deletion, tenant owners) and the list of permissions are in the [IAM reference](./iam/concepts.md). If your organization uses its own identity directory, see the [identity federation tutorials](/console/iam/tutorials).

### Changing a manager

The organization owner manages users and their permissions directly from the Console: see [Identity and Access](/console/iam).

They can also **delegate** their permissions to an external partner or a Cloud Temple project manager: useful if you outsource operations to a third party.

---

<a id="parcours-3-faire-évoluer-un-environnement"></a>

## Step 5. Activate your products

Your needs change. Here is how to evolve the scope of an existing environment.

### Activating a product

If the product is part of your catalog and integrates with the Console, it appears there: **activate it with full autonomy** on the relevant tenant. Allow a few minutes before it is usable.

From your tenant list, the **"Edit products"** action opens the catalog. Check the ones you want to open, uncheck the ones you want to stop, then **Save**.

If it does not appear, it is either not yet in your catalog, or it is a managed service outside the Console: see [Request an additional product](#demander-un-produit-supplémentaire).

<img src={tenantProductsEdit} />

### Stopping a product

You can deactivate a product you no longer use, and billing stops with it.

A check takes place beforehand: if resources are still being consumed, deactivation is refused and the Console tells you what is blocking. Delete those resources, then try again.

This is a safeguard: it prevents cutting a service that is still in use and losing its data.

### Products {/* #les-produits */}

#### What you activate yourself

No product is activated by default, neither at the creation of your organization nor at the creation of a tenant. Four products are, however, **available** in your Console from the moment it opens: you activate them yourself, on the tenant of your choice. They are **billed on a pay-as-you-go basis**, with no volume commitment or tier to negotiate: you only pay for what you consume.

| Product | What it's for | Learn more |
| --- | --- | --- |
| **VM Instances** | On-demand virtual machines | [Documentation](/public_cloud/vm_instances) |
| **VPC** | A virtual private network | [Documentation](/network/vpc) |
| **LLMaaS** | Sovereign AI models | [Documentation](/llmaas) |
| **Object Storage** | S3-compatible storage | [Documentation](/storage/oss) |

#### The rest of the catalog

These products are opened under your contract, with your account manager:

- [IaaS VMware](/iaas_vmware) and [IaaS OpenSource](/iaas_opensource)
- [Bare Metal](/iaas_bare-metal)
- [PaaS OpenShift](/paas_openshift) and [Managed Kubernetes](/managed_kubernetes)
- Managed databases: [PostgreSQL](/managed_postgresql), [MariaDB](/managed_mariadb)
- [Bastion](/bastion)
- [Colocation](/housing)
- [Private Backbone](/network/private_backbone) and [Internet](/network/internet)
- [Marketplace](/marketplace)

Overview: [our products on cloud-temple.com](https://www.cloud-temple.com/produits/).

### Request an additional product {/* #demander-un-produit-supplémentaire */}

The product you want doesn't appear in your Console? Two cases:

- **Managed service outside the Console** (Managed Kubernetes, managed databases, AIOps): it won't appear in the Console. Request it from your account manager; the Cloud Temple teams will provision it.
- **Other product**: it's not yet in your catalog. Follow these steps:

1. From the Console, create a **support request**
2. Specify the **product** concerned, and the expected volume if you know it
3. We get back to you with the terms
4. Once approved, the product appears in your Console
5. You can enable it on one or more tenants

<img src={supportSelectProduct} />

#### Change support level

Three levels exist, presented on [our website](https://www.cloud-temple.com/produits/niveaux-de-support).

You can upgrade or downgrade: make the request through support from the Console, or to your account manager.

---

## Step 6. Automate

Everything you do in the Console can also be done programmatically.

- **The Console API** provides access to all its features. You authenticate with an API key, or *Personal Access Token* (PAT), linked to a tenant and the user who created it. Call details are available from the user menu (your avatar, top right), under **APIs**. See the [API documentation](./api.md).
- **The Terraform provider** drives your platform *as code*. See [Terraform Provider](/terraform).

<img src={shivaOnboard_008} />

---

## The emails you receive {/* #les-courriels-que-vous-recevez */}

Only one email requires action on your part.

### The account creation email

| | |
| --- | --- |
| **Sender** | `shiva.support@cloud-temple.com` |
| **Who receives it** | The organization owner, then any tenant owner who doesn't have an account yet |
| **What it contains** | A link to choose your password and enable your second factor (OTP) |
| **When** | A few minutes after creation |
| **Validity** | **96 hours** |

:::warning[Expired link?]
After 96 hours, the link no longer works. This is a security measure, not a failure.

Write to **`shiva.support@cloud-temple.com`**: we'll send you a new one.

This is the only channel available at this stage: without Console access, you can't yet open a request there.
:::

:::note[Nothing received?]
Check your spam folder: the message is sometimes filtered. It's sent from **`shiva.support@cloud-temple.com`**: allow this address in your email client. If you haven't received anything within the following hour, contact us at the same address.
:::

---

## Frequently asked questions

**How long does environment creation take?**
A few minutes. Creation is automatic, whether it's your first onboarding or a new environment.

**How many tenants can I create?**
As many as needed, under the terms of your contract.

**My project involves health data or sensitive data. Can I sign up online?**
Yes. Mention it in the form: your organization is created normally, and our teams will assist you with opening the relevant services.

**Can I delegate management to a third party?**
Yes. The organization owner can delegate their rights to an external partner or a Cloud Temple project manager.

**I forgot an IP address, I can no longer log in.**
If a colleague from your organization still has Console access, they can add the address from **Administration > Access**. If no one can access it anymore, write to **`shiva.support@cloud-temple.com`**: this is the fallback channel when the Console is unreachable.

**I just enabled a product, I don't see it yet.**
Wait a few minutes. If it still doesn't appear, contact support.

Other questions about accounts and permissions: see the [IAM frequently asked questions](./iam/quickstart.md).

---

## Go further

<div class="card-grid">
  <div class="card">
    <h3>Console tour</h3>
    <p>The rest of the interface: dashboard, costs, logging, support.</p>
    <a href="./console_quickstart" class="card-link">Take the tour &rarr;</a>
  </div>
  <div class="card">
    <h3>Identities and access</h3>
    <p>The reference for accounts, owners, and permissions, tenant by tenant.</p>
    <a href="./iam" class="card-link">Explore IAM &rarr;</a>
  </div>
  <div class="card">
    <h3>Order resources</h3>
    <p>Deploy your first resources and track their availability.</p>
    <a href="./orders" class="card-link">View orders &rarr;</a>
  </div>
  <div class="card">
    <h3>Billing</h3>
    <p>Track your consumption by tenant and by product, throughout the month.</p>
    <a href="./billing/concepts" class="card-link">Access the module &rarr;</a>
  </div>
  <div class="card">
    <h3>Shared responsibilities</h3>
    <p>What Cloud Temple operates, what remains your responsibility.</p>
    <a href="../shared-responsibility" class="card-link">Read the model &rarr;</a>
  </div>
  <div class="card">
    <h3>Commitments and SLA</h3>
    <p>Service levels, availability, and contractual terms.</p>
    <a href="https://www.cloud-temple.com/contracts" class="card-link">View commitments &rarr;</a>
  </div>
</div>
