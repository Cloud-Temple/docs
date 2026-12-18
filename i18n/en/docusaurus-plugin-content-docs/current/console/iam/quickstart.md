---
title: IAM Frequently Asked Questions
---
import shivaOnboard_001 from '@site/docs/console/iam/images/shiva_onboard_001.png'

# IAM Frequently Asked Questions

Common questions about accounts, permissions, and Console access. Step-by-step procedures are in [Onboarding](../onboarding.md); the full reference is in the [IAM concepts](concepts.md).

<a id="tenant"></a>
<a id="création-dun-tenant"></a>
<a id="selection-dun-tenant"></a>

## How to create or select a tenant?

Tenant creation is done __self-service__ from the Console, with no prior service request: __'Administration > Tenants'__, __'New tenant'__ button. The working tenant is selected from the __tenant selector__ in the banner.

See [Select or create an environment](../onboarding.md#step-3-choose-or-create-an-environment).

*__Note:__ A tenant's resources are exclusive to it and are not shared with other tenants.*

Deleting a tenant automatically removes the permissions granted on that tenant and deletes the personal access tokens (PAT) associated with it. User accounts and their permissions on other tenants are preserved.

<a id="comptes-daccès-à-la-console"></a>
<a id="création-dun-compte-utilisateur-dans-votre-organisation"></a>

## How to add a user?

By invitation, from __'Administration > Users'__, __'New user'__ button. Credentials are global to your [organization](concepts.md#organizations), regardless of the authentication directory.

*__Note__ : To add a user, you must have the __'iam_write'__ permission.*

See [Invite your collaborators](../onboarding.md#step-4-invite-your-team-members) and the [reference](concepts.md#creating-a-user-account-in-your-organization).

<a id="affectation-des-permissions-à-un-utilisateur"></a>

## How to add a permission?

By default, a user has no permissions. From the users page, open the user's __'Actions'__ menu and select __'Edit'__. Permissions are granted __per tenant__: there is no global assignment at the organization level.

See [assigning permissions in a tenant](concepts.md#assigning-permissions-within-a-tenant).

Permissions granted to a user have no configurable expiration date. [PATs](../api.md#create-an-api-key) have a mandatory expiration date and a maximum validity of 12 months.

## Why can't I add a permission?

To add a permission, you need to have the __'iam_write'__ permission as well as the __permission you wish to add__.

<a id="permissions"></a>

## What permissions are available for Console user accounts?

See the list of [available permissions](concepts.md#permissions-available-for-users-in-your-organization) and their definitions.

## How to audit user access/permissions?

Go to the __'Users'__ page and click the __'Export CSV'__ button: you get the list of users and their access.

## How to delete a user?

In the __'Administration'__ menu on the green banner on the left side of the screen, in the __'Users'__ submenu, click the target user's __'Actions'__ icon and select __'Delete'__.

Deleting the account automatically removes its permissions across all tenants in the organization and deletes its associated personal access tokens (PAT).

*__Note__ :*

- *You cannot delete yourself, nor delete a __'Owner'__ user.*
- *If it is a federated user, __make sure the user has also been deleted from the identity directory__.*

## Why are some users greyed out?

Greyed-out users are those who have not verified their account. When the account was created, the user received a verification email.

<img src={shivaOnboard_001} />

The account remains greyed out until verification is completed. If the link has expired, use the __'Re-register'__ action: see [user re-registration](concepts.md#user-re-registration).

## How to reset your password?

You can reset your password from the Console login page by clicking __'Forgot password?'__.

## What is MFA and is it mandatory?

MFA (multi-factor authentication) is a concept of verifying a user's identity in two steps, called __two-factor authentication__.

The user must provide two distinct proofs of identity. In the case of the Console, two-factor authentication is mandatory and requires entering a one-time code once the user has entered their account password.

## What is a Personal Access Token (PAT)?

Generating an API key, also called a __Personal Access Token (PAT)__, is a secure way to connect to the Console APIs without going through a graphical interface. See the [API documentation](../api.md).

<a id="gestion-des-accès-et-authentification"></a>
<a id="autorisation-daccès-à-la-console--ip-autorisées"></a>

## How to authorize a new IP address to access the Console?

Since the Console is hosted on a SecNumCloud-qualified infrastructure, its access is limited to authorized public IP addresses. The list is at the __organization__ level: it can be viewed and enriched from __'Administration > Access'__, with the `console_public_access_read` and `console_public_access_write` permissions. Deleting an address is done through a support request in the Console.

See [Add an IP address](../onboarding.md#adding-an-ip-address).

## How to federate authentication with our directory?

Identity federation is configured at the organization level: see the [authentication mechanisms](concepts.md#authentication-mechanisms) and the [identity federation tutorials](/console/iam/tutorials).

<a id="changer-la-langue-dun-utilisateur"></a>

## How to change a user's language?

In their __'Profile'__, at the top right of the screen, in __'User settings'__. See [Change a user's language](concepts.md#change-a-users-language).

<a id="abonnement-aux-notifications-thématiques"></a>

## How to receive email notifications?

In the user profile, __'My subscriptions'__ tab, enable the desired topics. See [subscription to thematic notifications](concepts.md#thematic-notification-subscriptions).
