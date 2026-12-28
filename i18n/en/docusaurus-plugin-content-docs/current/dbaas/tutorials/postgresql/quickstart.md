---
slug: /dbaas/quickstart
title: Deploy a PostgreSQL instance
sidebar_label: Deployment
description: Create a Solo or Duo instance
---

import Link from '@docusaurus/Link';

import creation from '@site/docs/dbaas/images/dbaas_creation_001.png';
import placement from '@site/docs/dbaas/images/dbaas_placement_001.png';
import configuration from '@site/docs/dbaas/images/dbaas_configuration_001.png';
import acces from '@site/docs/dbaas/images/dbaas_acces_001.png';
import recap from '@site/docs/dbaas/images/dbaas_recap_001.png';
import suivi from '@site/docs/dbaas/images/dbaas_suivi_001.png';

# Create an instance and connect to PostgreSQL

By the end of this guide, you will have opened a session on the initial `app` database from an allowed machine.

## Before you start

- Select the tenant on which the service is enabled. Check that you have the `dbaas_read` and `dbaas_write` permissions.
- Identify the public egress IPv4 address of the machine that will run the SQL client. Your browser may use a different address.
- Have a PostgreSQL client ready that is compatible with the instance’s TLS settings, for example `psql` with libpq 16 or later.

## 1. Create the instance

**Step 1.** In the Console, open **Databases → Instances**, then **New instance**.

**Step 2.** Name the instance, for example `commandes-exemple`. Select **PostgreSQL** and one of the versions offered. The name of a deleted instance remains reserved.

<img src={creation} alt="New instance name and PostgreSQL selection in the Console" loading="lazy" />

**Step 3.** If your application does not depend on a specific zone, leave **Automatic** selected. The service chooses one availability zone for a Solo instance, or two distinct zones for a Duo instance. To choose yourself, select one zone for Solo or two different zones for Duo.

<img src={placement} alt="Automatic placement and availability zones offered" loading="lazy" />

**Step 4.** Under **Configuration**, enter the storage you want, select the **Solo** or **Duo** type, then choose a size. Duo is available from size M upwards. The form shows the limits that apply to the size. [Compare the offers](../../concepts.md#offres) and [the sizes](../../concepts.md#gabarits).

For a Duo instance, also choose the [failover mode](../../concepts.md#bascule). Leave **Automatic** selected, unless you want to decide on failover yourself if the primary server is lost.

<img src={configuration} alt="Selecting size Solo S from the sizes offered" loading="lazy" />

**Step 5.** Under **Access**, add at least one allowed source in CIDR notation. For a single address, use the `/32` suffix. The fictional example `203.0.113.42/32` must be replaced with your egress address.

<img src={acces} alt="Adding a single fictional IPv4 address with the /32 suffix" loading="lazy" />

**Step 6.** Under **Summary**, check the offer, size, storage, sources and estimated cost. Then click **Create**.

<img src={recap} alt="Order summary before confirmation" loading="lazy" />

In the list, find the name you chose. Follow the creation activity and wait for the status to change to **Running**. If the request is being verified, check its state before creating another instance.

<img src={suivi} alt="Instance list while a test instance is being created" loading="lazy" />

## 2. Get the primary account password

Open the instance, then the **Accounts** tab. On the `app_owner` row, select **Rotate password** and confirm. Keep the window open until the password is provided, and save it in a secrets manager before closing the window.

:::warning[Shown only once]
This action replaces the account’s password. On an instance already in use, applications that use this account will need the new password to reconnect.
:::

## 3. Configure the SQL client {/* #connexion */}

Under **Information → Connection**, note the instance’s settings. You can copy the **Connection URI** if your client supports it. It does not contain the password.

| Parameter | Value to use |
| --- | --- |
| Host | Host shown in the Console, kept exactly as is for certificate verification |
| Port | Port specified for this instance |
| Database | `app` |
| Account | `app_owner` for this first connection |
| SSL mode | Mode shown in the Console for this instance. `verify-full` verifies the certificate authority and the server name. `verify-ca` verifies the authority only |
| TLS channel binding | `channel_binding=require` |

In the URI shown in the Console, `sslrootcert=system` indicates a public certificate authority. If this parameter is missing, the URI alone does not specify which certificate to use. Check the `trust` field in the response to `GET /v1/instances/{id}/connection` in the <Link to="/console/api">Console API</Link> or ask your administrator for this information. Do not disable certificate verification.

- **Public certificate authority** (`public-ca`). With libpq 16 or later, `sslrootcert=system` uses the system trust store.
- **DBaaS certificate authority** (`dbaas-ca`). Download the [DBaaS root certificate](https://pki.dbaas.cloud-temple.app/pki/ca/root.pem). Set the client’s `sslrootcert` parameter to the path of this file.

Keep the verification mode specified by the Console. Do not use `verify-ca` with a public certificate authority: any certificate issued by that authority would be accepted. See the [PostgreSQL TLS documentation](https://www.postgresql.org/docs/current/libpq-ssl.html) if your client requires a specific configuration.

## 4. Test the connection

From the allowed machine, open a terminal. Replace the values in angle brackets with the instance’s settings, including the SSL mode shown in the Console. For an instance that uses the DBaaS certificate authority, use the path of the file downloaded in the previous step.

```bash
psql "host=<host> port=<port> dbname=app user=app_owner sslmode=<ssl-mode> sslrootcert=<root-ca-path> channel_binding=require" -W
```

For a public certificate authority with libpq 16 or later, replace `sslrootcert=<root-ca-path>` with `sslrootcert=system`. Enter the password at the client’s prompt. Avoid putting it in the command or in the URI.

In `psql`, enter `\conninfo`. Check that the connection uses TLS, that the database is `app` and that the account is `app_owner`. To switch to another database or account, exit with `\q` and run the command again with the appropriate `dbname` and `user`.

You can now [test access with psql and Sequelize](./connexion.md). If you created the instance only for this test, remember to [delete it](./administration.md#suppression) once you have finished your checks.
