---
slug: /dbaas/tutorials/restauration
title: Restore a PostgreSQL instance
description: Choose a recovery time, compare the copy with the source and retrieve the data you need.
---

import fiche from '@site/docs/dbaas/images/dbaas_fiche_001.png';
import restauration from '@site/docs/dbaas/images/dbaas_restauration_001.png';

# Restore PostgreSQL to a point in time

Recovery creates a **new instance** with all databases as they were at the chosen time. The source stays available and accepts application writes.

The screenshots use fictional identifiers, addresses and connection settings. Use your own values.

An import overwrote your product catalog at 16:59 UTC. Recover the previous prices while sales continue. Use an existing instance with a recovery window covering the desired time. Choose a time after the last change to keep and before the import.

:::warning[Before confirming]
The new instance keeps the same size and storage. It is billed separately until deleted. To recover just one database, plan to export it from this instance.
:::

## Choose the recovery time

On the source, open **Information → Backup**. Check the **Recovery window** and time zone.

<img src={fiche} alt="Recovery window and Restore button on the source" loading="lazy" />

Click **Restore**. Select a date and time within the window. Convert UTC log times to the browser’s time zone.

Here we restore `commandes-exemple` to 16:58 UTC, or 17:58 in Paris on December 16. Choose an unused name such as `commandes-copie`. Check allowed sources, especially if only the recovery team should connect.

<img src={restauration} alt="Restore to 17:58 Paris time on commandes-copie" loading="lazy" />

Check the date, time and time zone in the summary. Confirm and follow the restore activity.

Once the new instance is **Running**, open it. Use its own connection settings and get its primary password under **Accounts**.

On the **new instance**, rotate each secondary SQL account’s password before using it. Verify the data before reconfiguring applications.

If recovery to that time fails, the service automatically deletes the new instance. Its name stays reserved.

## Check the copy

Connect for reading with the [copy’s TLS settings](./quickstart.md#connexion). In `psql`, check host, port and database with `\conninfo` first.

Compare an affected product on both instances. The copy should show its old price. Check that a change made before the selected time is present too.

To correct prices only, export product IDs and prices from the copy. Review changes since the import before correcting the source.

## Reconnect an application to the restored copy {/* #reconnexion */}

If you are recovering [one database](#une-base), skip to the next section. To replace the original instance with the restored copy, first check all affected databases. Writes made to the source after the selected point in time are not transferred automatically.

1. Check the allowed sources and the application account’s privileges on the copy. From the application network, open a new connection using the copy’s host, port, TLS settings and password. Check the data with that account.
2. Pause writes to the source and reconcile any changes you need to keep since the selected point in time. Update each application’s configuration and renew its pooled connections. Before resuming writes, check that no application is still writing to the source.

## Recover a single database {/* #une-base */}

Your instance hosts `commandes` and `facturation`. Only `commandes` needs recovery.

:::warning
Before importing, check the free space on the destination volume in **Metrics**. Allow space for data, indexes and temporary files. The compressed archive size alone cannot tell you how much space you need. If space is insufficient, use another instance to avoid filling the volume shared with `facturation`.
:::

1. Restore the instance to the chosen time and check `commandes` on the copy.
2. Export only this database with [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) in custom format.
3. Create an empty database with a new name such as `commandes_recuperees` on the destination. Import with [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) as the primary user. If original roles are missing, use `--no-owner` and `--no-acl` and grant privileges in the Console.
4. Check data and privileges. Decide how to handle later writes before redirecting the application.

The original `facturation` stays current.

### Example using pg_dump and pg_restore

In this example, export `commandes` from **the restored copy**. Then import the archive into `commandes_recuperees`, an empty database created in the Console on **the original instance**. Both existing databases remain in place.

Use client tools with the same major version as the server. In a private directory, replace the placeholders in angle brackets with each instance’s [connection settings](./quickstart.md#connexion). When prompted, enter the password for that instance’s primary account.

```bash
umask 077
pg_dump --format=custom --file=commandes.dump \
  --dbname="host=<copy-host> port=<copy-port> dbname=commandes user=app_owner sslmode=verify-full sslrootcert=<copy-ca> channel_binding=require"

pg_restore --single-transaction --no-owner --no-acl \
  --dbname="host=<original-host> port=<original-port> dbname=commandes_recuperees user=app_owner sslmode=verify-full sslrootcert=<original-ca> channel_binding=require" \
  commandes.dump
```

The import runs in a single transaction. The objects belong to `app_owner` and the original privileges are not copied. Check that `commandes_recuperees` contains the values from before the incident and that `facturation` retains its more recent writes. Grant the required privileges before connecting the application. Protect the archive, which contains the database contents.

If a column uses a sequence, check that a new insert generates a unique identifier. After recovery, the sequence may have advanced beyond the last identifier in the table. A gap in numbering alone does not indicate missing rows.

## After recovery

If you need to recover to a time before the copy was created, keep the source and monitor its recovery window. Deleting the source also deletes its recovery history. An export only recovers the data it contains.

If you only used the copy to extract data, [delete the temporary copy](./administration.md#suppression) after verifying the import. If your applications now use the copy, keep it. Check the instance name and each application’s connections before deleting anything.
