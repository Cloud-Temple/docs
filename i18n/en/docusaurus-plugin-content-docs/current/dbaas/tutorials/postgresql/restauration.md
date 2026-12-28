---
slug: /dbaas/tutorials/restauration
title: Restore a PostgreSQL instance
sidebar_label: Recovery
description: Choose the date and time
---

import fiche from '@site/docs/dbaas/images/dbaas_fiche_001.png';
import restauration from '@site/docs/dbaas/images/dbaas_restauration_001.png';

# Restore PostgreSQL to a chosen point in time

A restore creates a **new instance** with all databases as they were at the chosen point in time. The source instance remains available and continues to receive writes from your applications.

The identifiers, addresses and connection settings visible in the screenshots are fictional. Use those of your own instances.

An import overwrote your product catalog at 16:59 UTC. You want to recover the previous prices without interrupting sales. All you need is an existing instance with a recovery window that covers the point in time you want. Choose a time after the last change you want to keep and before the import.

:::warning[Before confirming]
The new instance has the same offer, size and volume as the source: restoring a Duo creates another Duo. It is billed separately until it is deleted. If you only want to recover one database, plan to export it from this new instance.

An instance created by a restore does not offer a recovery window: you cannot restore it in turn. If you intend to switch your applications over to it, first read [Reconnect an application to the copy](#reconnexion).
:::

## Choose the recovery date

On the source instance, open **Information → Backup**. Check the **Recovery window** and the time zone displayed.

<img src={fiche} alt="Recovery window and Restore button on the source instance page" loading="lazy" />

Click **Restore**. Select a date and time within the window offered. If your logs are in UTC, convert the time of the incident to the browser’s time zone.

In this example, we restore `commandes-exemple` to 16:58 UTC, which is 17:58 in Paris, on December 16. Choose a name that has never been used for the copy, for example `commandes-copie`. Check the allowed sources offered, especially if you are restricting the restore to a recovery team.

<img src={restauration} alt="Restore to 17:58 Paris time on a new instance named commandes-copie" loading="lazy" />

Review the date, time and time zone in the summary. Confirm and follow the restore activity.

When the new instance shows **Running**, open its page. Use its own connection settings and get the password of its primary account from **Accounts**.

On **the new instance**, rotate the password of each secondary SQL account before using it again. Check for the expected data before changing your applications’ configuration.

If the service confirms that the chosen point in time cannot be restored, it automatically deletes the new instance. Its name remains reserved. If the result is still being verified, check the activity and the instance list before submitting another request. If the situation persists, contact support.

## Check the copy

Open a connection to the copy for reading with [that instance’s TLS settings](./quickstart.md#connexion). In `psql`, use `\conninfo` to check the host, port and database before doing anything else.

In our example, compare the price of a product changed by the import on the source and on the copy. The copy should show the old price. Also check that a change made before the chosen point in time is present.

If you only want to correct the prices, export the product references and prices from the copy. Check the changes made since the import before applying the correction to the source.

## Reconnect an application to the copy {/* #reconnexion */}

If you are recovering [a single database](#une-base), go straight to the next section. To use the copy in place of the original instance, first check all the databases concerned. Writes made to the source after the chosen point in time are not transferred automatically.

:::warning[The copy cannot be returned to a chosen point in time]
The copy is backed up automatically, but you cannot restore it to an earlier point in time. A mistake made after the switchover therefore cannot be undone by a restore.

To keep this option, import the recovered data into the original instance or into a new instance created from the form. For the original instance, follow [Recover a single database](#une-base) for each database. For a new instance, follow [Transfer recovered data](#transfert-copie).

If you use the copy, export its databases regularly with `pg_dump`. An export contains only the data present at the time it is made.
:::

1. Check the allowed sources and the application account’s privileges on the copy. From the application’s network, open a new connection with the copy’s host, port, TLS settings and password. Check the data with this account. For a Duo instance, also check the copy’s [failover mode](../../concepts.md#bascule) and change it if necessary.
2. Suspend writes on the source and deal with the changes to be kept since the chosen point in time. Update the configuration of each application and renew its pooled connections. Before resuming writes, check that no application is still writing to the source.

## Recover a single database {/* #une-base */}

Suppose the instance hosts `commandes` and `facturation`. Only the `commandes` database needs to return to an earlier state.

:::warning
Before the import, check the space available on the destination volume under **Metrics**. Allow room for data, indexes and temporary files. The size of the compressed archive is not enough to estimate this requirement. If there is not enough space, use another instance to avoid filling the volume shared with `facturation`.
:::

1. Restore the instance to the point in time you want and check the contents of `commandes` on the copy.
2. Export only this database with [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) in custom format.
3. On the destination instance, create an empty database under another name, for example `commandes_recuperees`. Import the archive into it with [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html), using the primary account. If the original roles are missing, use the `--no-owner` and `--no-acl` options, then grant the privileges from the Console.
4. Check the data and privileges. Before switching over, suspend writes on the database concerned and carry over the changes to be kept since the restored point in time.
5. Update the configuration of the applications and renew their connections. Check that they are using the new database before resuming writes.

The original `facturation` database remains up to date.

### Example with pg_dump and pg_restore {/* #pg-dump */}

In this example, you export `commandes` from **the restored copy**. You then import the archive into `commandes_recuperees`, an empty database created in the Console on **the original instance**. The two existing databases remain in place.

Use client tools of the same major version as the server. In a private directory, replace the values in angle brackets with the [connection settings](./quickstart.md#connexion) of each instance, including the SSL mode: it may differ between a Solo and a Duo. Enter the password of that instance’s primary account at the prompt.

```bash
umask 077
pg_dump --format=custom --file=commandes.dump \
  --dbname="host=<copy-host> port=<copy-port> dbname=commandes user=app_owner sslmode=<copy-sslmode> sslrootcert=<copy-ca> channel_binding=require"

pg_restore --single-transaction --no-owner --no-acl \
  --dbname="host=<original-host> port=<original-port> dbname=commandes_recuperees user=app_owner sslmode=<original-sslmode> sslrootcert=<original-ca> channel_binding=require" \
  commandes.dump
```

The import runs in a single transaction. The objects belong to `app_owner` and the original privileges are not carried over. Check that `commandes_recuperees` contains the values from before the incident and that `facturation` retains its more recent writes. Grant the necessary privileges again before connecting the application. Protect the archive, which contains the database’s data.

If a column uses a sequence, check that a new insert generates a unique identifier. After a restore, the sequence may have advanced beyond the last identifier present in the table. A gap in the numbering is not enough to conclude that rows have been lost.

## Transfer databases to another instance {/* #transfert */}

Follow this procedure to change the offer, size or volume, or to move from PostgreSQL 17 to PostgreSQL 18. The export is made from **the active instance**, without a prior restore: a restored copy does not contain the writes made after the chosen point in time.

1. Create the destination instance with the configuration you want. The `app` database is already present on it. Create the other databases, then the SQL accounts and their privileges.
2. Do a first trial export and import without interrupting your applications. Import into temporary databases, under other names, to leave the final databases empty. This lets you check the connection settings of both instances. Measure the duration, check the data, then delete these temporary databases.
3. Suspend writes from all applications on the active instance. Check that no session is still writing.
4. Export each database from the active instance and import it into the corresponding empty database, with the commands from the [previous example](#pg-dump). To move from PostgreSQL 17 to 18, use `pg_dump` and `pg_restore` version 18. The compatibility of a PostgreSQL 18 export with PostgreSQL 17 is not guaranteed.
5. Check the data and test a connection with each application account. Update the configuration of the applications, renew their connections, then resume writes on the destination.

Keep the old instance until you have finished your checks. It continues to be billed until it is deleted.

### Transfer recovered data {/* #transfert-copie */}

If you are starting from a restored copy, prepare the destination and do the trial as in steps 1 and 2, exporting from the copy. Then proceed in this order:

1. Suspend writes on the instance your applications are using, whether it is the original instance or the copy. Check that no session is still writing.
2. Export the databases from the copy and import them into the empty databases on the destination.
3. If your applications are still using the original instance, identify the writes to be kept since the chosen point in time and carry them over to the destination. The copy does not contain them.
4. Check the data and privileges. Wait for the recovery window to be displayed on the destination.
5. Update the configuration of the applications, renew their connections, then resume writes on the destination.

## After recovery

If you need to return to a point in time before the copy was created, keep the source and monitor its recovery window. The oldest points in time gradually drop out of it. The source does not contain the writes made on the copy. Deleting the source also deletes its restore history. An export only lets you recover the data it contains.

If the copy was only used to extract data, [delete the temporary copy](./administration.md#suppression) after validating the import. If your applications now use the copy, keep it and export its databases regularly. Check the name of the instance and the connections of each application before deleting anything.
