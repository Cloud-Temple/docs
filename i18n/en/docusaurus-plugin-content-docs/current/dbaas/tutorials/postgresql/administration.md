---
slug: /dbaas/tutorials
title: Manage a PostgreSQL Solo instance
description: Manage SQL accounts and networking, check metrics and recover PostgreSQL Solo to a point in time.
---

import base from '@site/docs/dbaas/images/dbaas_base_001.png';
import bases from '@site/docs/dbaas/images/dbaas_bases_001.png';
import compte from '@site/docs/dbaas/images/dbaas_compte_001.png';
import comptes from '@site/docs/dbaas/images/dbaas_comptes_001.png';
import rotation from '@site/docs/dbaas/images/dbaas_rotation_001.png';
import metriques from '@site/docs/dbaas/images/dbaas_metriques_001.png';

# Manage a PostgreSQL Solo instance

Under **Databases → Instances**, open a **Running** instance. Wait for each operation to finish before starting another on that instance. With the appropriate permissions, check **Console activities** under **Information**.

- [Deploy an instance and connect](./quickstart.md)
- [Test access with psql and Sequelize](./connexion.md)
- [Restore an instance to a point in time](./restauration.md)

## Create a database and application account {/* #compte */}

The application reads and updates `commandes` using `service_commandes`. Reserve the primary account for creating SQL objects.

### Add a database

Under **Databases**, click **New database**, enter `commandes` and confirm. Wait for the activity to finish and check the list.

<img src={base} alt="Creating the commandes database" loading="lazy" />

Check for **Ready**. Use `app_owner` on `commandes` to create application schemas and tables.

<img src={bases} alt="app and commandes ready on one instance" loading="lazy" />

### Grant access

Under **Accounts**, click **New account** and enter `service_commandes`. Select `commandes` and **Read/write**. For reporting tools, choose **Read**. Click **Create**.

<img src={compte} alt="Read/write access for service_commandes on commandes" loading="lazy" />

Check that the account is **Enabled** and has access only to the intended database.

<img src={comptes} alt="Primary and application account privileges" loading="lazy" />

Under **Actions** for `service_commandes`, select **Rotate password**. Save it as soon as it appears.

<img src={rotation} alt="Application account password rotation menu" loading="lazy" />

Use the instance host, port and [TLS settings](./quickstart.md#connexion). Replace `app` with `commandes` and `app_owner` with `service_commandes` in the application. Check access with the [psql and Sequelize tutorial](./connexion.md).

Database and account names start with a lowercase letter. Use lowercase letters, digits or `_`, up to 63 characters.

### Change or revoke access

In **Accounts**, choose **Edit privileges** for the account. Add a database, change its profile or remove it. Review all grants before saving. The list replaces the previous one.

**Disable** blocks new connections. Existing sessions stay open. Choose **Re-enable** to allow new connections.

### Rotate a password

1. Identify affected applications and prepare to update their secrets.
2. Under **Accounts**, choose **Rotate password** for the account.
3. Confirm. Save the password in your secrets manager before closing the window.
4. Update applications and test a **new connection**. Existing sessions may still work with the previous authentication.

:::warning
If you suspect an account has been compromised, disable it if that action is available. Disabling an account or changing its password does not close existing sessions. Close the connections you control and contact support immediately about suspicious sessions. Before reactivating the account, change its password and review access permissions.
:::

## Change allowed sources

Move an application to another gateway without interrupting reconnections.

1. Under **Information → Allowed sources**, select **Edit allowed sources**.
2. Keep required sources and add the new gateway’s public egress IPv4 in CIDR notation. Save and wait for completion.
3. Test a new SQL connection through the new gateway.
4. Remove the old address when unused. Keep at least one source.

Saving replaces the list. Removing a source leaves existing sessions open.

## Monitor usage

Open **Metrics** and check the timestamp. New instances may have empty charts until the first samples arrive. Missing data does not imply zero usage.

<img src={metriques} alt="Time range and first metrics" loading="lazy" />

| Observation | What to check |
| --- | --- |
| Volume nearly full | Find the largest databases, tables and indexes. All databases share storage. |
| Connection limit close | Compare active sessions with application connection pool sizes. |
| Sessions waiting for locks | Check for long transactions and concurrent operations. |
| WAL archiving failed | Check the recovery window in **Information**. Contact support if the alert persists. |

## Delete an instance {/* #suppression */}

:::danger[Permanent deletion]
After deletion you cannot recover the instance in the Console. Export required data and check that the files are readable.
:::

Check the name, especially if a restored copy exists. Stop applications using the instance and wait for pending operations. Select **Delete instance**, confirm, then verify activity completion and removal from the list.
