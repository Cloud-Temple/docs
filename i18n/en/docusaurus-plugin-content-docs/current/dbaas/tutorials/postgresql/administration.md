---
slug: /dbaas/tutorials
title: Manage a PostgreSQL instance
sidebar_label: Administration
description: Manage access
---

import base from '@site/docs/dbaas/images/dbaas_base_001.png';
import bases from '@site/docs/dbaas/images/dbaas_bases_001.png';
import compte from '@site/docs/dbaas/images/dbaas_compte_001.png';
import comptes from '@site/docs/dbaas/images/dbaas_comptes_001.png';
import rotation from '@site/docs/dbaas/images/dbaas_rotation_001.png';
import metriques from '@site/docs/dbaas/images/dbaas_metriques_001.png';

# Manage a PostgreSQL instance

Under **Databases → Instances**, open an instance whose status is **Running**. On any given instance, wait for each operation to finish before starting the next. The **Information** tab lets you view **Console activities** if you have the corresponding permissions.

- [Deploy an instance and connect](./quickstart.md)
- [Test access with psql and Sequelize](./connexion.md)
- [Restore an instance to a chosen point in time](./restauration.md)

## Create a database and an application account {/* #compte */}

An application needs to read and modify data in the `commandes` database. It uses the `service_commandes` account. The primary account remains reserved for creating SQL objects.

### Add a database

Under **Databases**, click **New database**, enter `commandes` and confirm. Wait for the activity to finish and check that the database appears in the list.

<img src={base} alt="Creating the commandes database" loading="lazy" />

Check that the database shows **Ready**. Connect to `commandes` with `app_owner` to create the schemas and tables your application needs.

<img src={bases} alt="app and commandes databases ready on the same instance" loading="lazy" />

### Grant access to the database

Under **Accounts**, click **New account** and enter `service_commandes`. Select the `commandes` database and the **Read/write** profile. For a read-only tool, choose **Read**. Click **Create**.

<img src={compte} alt="Assigning the Read/write profile to the service_commandes account on the commandes database" loading="lazy" />

Check that the account is **Enabled** and that only the intended database appears in its privileges.

<img src={comptes} alt="Primary account and application account with their respective privileges" loading="lazy" />

In the **Actions** menu, select **Rotate password** on the `service_commandes` row. Save the password as soon as it is displayed.

<img src={rotation} alt="Actions menu of the application account and password rotation option" loading="lazy" />

In the application’s configuration, use the instance’s host, port and [TLS settings](./quickstart.md#connexion). Replace the `app` database with `commandes` and the `app_owner` account with `service_commandes`. The [psql and Sequelize tutorial](./connexion.md) shows how to check this access.

Database and account names must start with a lowercase letter. After that, use lowercase letters, digits or the `_` character, up to a limit of 63 characters. The prefixes `pg_` and `dbaas_` are rejected.

### Change or revoke access

Under **Accounts**, select **Edit privileges** on the account’s row. Add a database, change its profile or remove it from the list. Check all the assignments before confirming, because the saved list replaces the previous one.

To suspend new connections for an account, select **Disable**. Sessions that are already open remain active. Select **Re-enable** to allow new connections.

### Rotate a password

1. Identify the applications that use the account and prepare to update their secrets.
2. Under **Accounts**, select **Rotate password** for this account.
3. Confirm and keep the window open. Copy the password to your secrets manager before closing the window.
4. Update the applications concerned and test a **new connection**. A session opened before the rotation may continue to work with its initial authentication.

:::warning
If you suspect that an account has been compromised, disable it if that action is available. Disabling the account and rotating its password do not close open sessions. Close the connections you control and contact support immediately about suspicious sessions. Before re-enabling the account, rotate its password and check the access allowed.
:::

## Change allowed sources

To move an application to a new gateway without interrupting its reconnections, proceed in two stages.

1. Under **Information → Allowed sources**, open **Edit allowed sources**.
2. Keep the sources you need and add the new gateway’s public egress IPv4 address in CIDR notation. Save the list and wait for the activity to finish.
3. Test a new SQL connection from the new gateway.
4. Remove the old address once no application uses it anymore. Keep at least one source.

The saved list replaces the previous list. Removing a source leaves established sessions open.

## Monitor instance usage

Open **Metrics** and check the date of the measurement. On a recent instance, some charts may be empty until the first readings arrive. A missing measurement does not mean that usage is zero.

<img src={metriques} alt="Period selection and first indicators on a new instance" loading="lazy" />

| Observation | What to check |
| --- | --- |
| The PostgreSQL volume is approaching its capacity | Identify the databases, tables and indexes that take up the most space. All databases share the same volume. If it is full, writes fail. |
| The number of connections is approaching the limit | Compare the number of active sessions with the size of your applications’ connection pools. |
| Sessions are waiting for a lock | Look for long transactions and concurrent operations in the application. |
| WAL archiving is failing | Check the recovery window under **Information**. If the alert persists, contact support. |

## Change the failover mode of a Duo instance {/* #mode-bascule */}

The [failover mode](../../concepts.md#bascule) can be changed on an existing instance. First check the state of the instance. If it is waiting for your instruction after the loss of the primary server, switching to automatic mode immediately triggers the failover when it is possible without data loss. Current connections are then dropped.

After a failover, also check that the active mode is the one you chose.

If writes might be lost, changing the mode does not trigger anything. Read [How do I resume writes after a Duo failover?](../../faq.md#duo) before giving your agreement.

## Delete an instance {/* #suppression */}

:::danger[Permanent deletion]
Deletion destroys the instance, all its databases and its backups. This data can no longer be restored. Export the data you need to keep and check that you can read your exports back.
:::

Check the name of the instance, especially if a restored copy exists. Stop the applications that use it and wait for operations in progress to finish, including restores started from this instance. Select **Delete instance**, confirm, then check that the activity has finished and that the instance has disappeared from the list.
