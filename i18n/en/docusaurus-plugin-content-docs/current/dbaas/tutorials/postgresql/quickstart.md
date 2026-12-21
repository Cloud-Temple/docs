---
slug: /dbaas/quickstart
title: Deploy a PostgreSQL instance
description: Deploy PostgreSQL Solo in the Console and test a TLS connection to app.
---

import Link from '@docusaurus/Link';

import creation from '@site/docs/dbaas/images/dbaas_creation_001.png';
import placement from '@site/docs/dbaas/images/dbaas_placement_001.png';
import configuration from '@site/docs/dbaas/images/dbaas_configuration_001.png';
import acces from '@site/docs/dbaas/images/dbaas_acces_001.png';
import recap from '@site/docs/dbaas/images/dbaas_recap_001.png';
import suivi from '@site/docs/dbaas/images/dbaas_suivi_001.png';

# Create an instance and connect to PostgreSQL

This guide connects you to the initial `app` database from an allowed machine.

## Before you start

- Select the tenant with the service enabled. Check your `dbaas_read` and `dbaas_write` permissions.
- Find the SQL client machine’s public egress IPv4 address. Your browser may use another address.
- Use a PostgreSQL client compatible with the instance’s TLS settings, such as `psql` with libpq 16 or later.

## 1. Create the instance

**Step 1.** In the Console, open **Databases → Instances**, then **New instance**.

**Step 2.** Name the instance, for example `commandes-exemple`. Choose **PostgreSQL** and an available version. Deleted instance names remain reserved.

<img src={creation} alt="Instance name and PostgreSQL selection" loading="lazy" />

**Step 3.** Leave **Automatic** selected unless your application requires a specific zone. The service chooses one of the availability zones offered at creation. If your application and database must share a zone, select it from the list.

<img src={placement} alt="Automatic placement and available zones" loading="lazy" />

**Step 4.** Under **Configuration**, select **Solo** if several offers appear. Choose a size and enter storage within the limits shown. [Compare sizes](../../concepts.md#gabarits).

<img src={configuration} alt="PostgreSQL Solo S with 5 GiB of storage" loading="lazy" />

**Step 5.** Under **Access**, allow at least one source in CIDR notation. Use `/32` for one address. Replace `203.0.113.42/32` with your egress IP and prefix.

<img src={acces} alt="Example IPv4 address with /32" loading="lazy" />

**Step 6.** In **Summary**, check size, storage, sources and estimated cost. Click **Create**.

<img src={recap} alt="Order summary before confirmation" loading="lazy" />

Find your instance in the list. Follow the activity until the instance is **Running**. If verification is pending, check the outcome before submitting another request.

<img src={suivi} alt="Instance list during creation" loading="lazy" />

## 2. Get the primary account password

Open the instance’s **Accounts** tab. Select **Rotate password** for `app_owner` and confirm. Keep the window open until the password appears and save it in a secrets manager before closing.

:::warning[Shown only once]
This replaces the password. Applications using this account need the new password to reconnect.
:::

## 3. Configure the SQL client {/* #connexion */}

Find the settings under **Information → Connection**. You can copy the **Connection URI** if supported. It contains no password.

| Parameter | Value |
| --- | --- |
| Host | Exact DNS name in the Console for certificate verification |
| Port | Instance port |
| Database | `app` |
| Account | `app_owner` for the first connection |
| SSL mode | `verify-full` checks the certificate chain and hostname |
| TLS channel binding | `channel_binding=require` |

In the URI shown in the Console, `sslrootcert=system` indicates a public CA. If the parameter is missing, the URI alone does not identify the certificate to use. Check the `trust` field returned by `GET /v1/instances/{id}/connection` in the <Link to="/console/api">Console API</Link> or ask your administrator. Keep certificate verification enabled.

- **Public CA** (`public-ca`). With libpq 16 or later, `sslrootcert=system` uses the system trust store.
- **DBaaS CA** (`dbaas-ca`). Download the [DBaaS root certificate](https://pki.dbaas.cloud-temple.app/pki/ca/root.pem) and set `sslrootcert` to its path.

Keep hostname verification enabled. See the [PostgreSQL TLS documentation](https://www.postgresql.org/docs/current/libpq-ssl.html) for client-specific settings.

## 4. Test the connection

Open a terminal on the allowed machine. Replace the placeholders in angle brackets with the instance settings. For the DBaaS CA, use the downloaded file path.

```bash
psql "host=<host> port=<port> dbname=app user=app_owner sslmode=verify-full sslrootcert=<root-ca-path> channel_binding=require" -W
```

For a public CA with libpq 16+, replace `sslrootcert=<root-ca-path>` with `sslrootcert=system`. Enter the password at the prompt. Keep it out of commands and URIs.

In `psql`, run `\conninfo`. Check TLS, database `app` and account `app_owner`. To switch, exit with `\q` and rerun with the desired `dbname` and `user`.

Next, [test access with psql and Sequelize](./connexion.md). If this was a temporary instance, [delete it](./administration.md#suppression) after testing.
