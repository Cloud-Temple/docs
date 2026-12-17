---
title: Restore an instance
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

Connect for reading with the [copy’s TLS settings](../quickstart.md#connexion). In `psql`, check host, port and database with `\conninfo` first.

Compare an affected product on both instances. The copy should show its old price. Check that a change made before the selected time is present too.

To correct prices only, export product IDs and prices from the copy. Review changes since the import before correcting the source. [Delete the copy](../tutorials.md#suppression) after verification.

## Recover a single database {/* #une-base */}

Your instance hosts `commandes` and `facturation`. Only `commandes` needs recovery.

1. Restore the instance to the chosen time and check `commandes` on the copy.
2. Export only this database with [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) in custom format.
3. Create an empty database with a new name such as `commandes_recuperees` on the destination. Import with [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) as the primary user. If original roles are missing, use `--no-owner` and `--no-acl` and grant privileges in the Console.
4. Check data and privileges. Decide how to handle later writes before redirecting the application.

The original `facturation` stays current. Delete the temporary copy when finished.
