---
title: Concepts
description: Learn how a PostgreSQL Solo instance, its databases, SQL access and recovery window work.
---

import Link from '@docusaurus/Link';

# Understanding PostgreSQL Solo instances

## Server, storage and databases

The **instance size** sets the number of vCPUs and the amount of RAM. **Storage** is the space available to all databases combined. Adding a database does not reserve separate memory or storage.

Solo runs on one server with no standby server. An outage can make all its databases unavailable.

| Setting | Scope | Example |
| --- | --- | --- |
| Availability zone | Instance | Select a listed zone or use automatic placement |
| Size and storage | All databases | Two databases share the volume selected at creation |
| Allowed sources | All connections to the instance | Allow your application’s public egress IP address |
| SQL privileges | Account and database | Grant read access on one database and read/write access on another |
| Restore | Entire instance | Recover all databases at the same point in time on a new instance |

## Three requirements for data access

1. **Network.** The SQL client’s public egress IPv4 address must be in an allowed range. If you use a gateway, use the address after network address translation (NAT).
2. **Encrypted connection.** The client checks the server certificate and hostname using the instance settings.
3. **SQL account.** The account must be active and have the required privileges on the database.

<Link to="/console/iam">Console permissions</Link> let you manage the service. To connect to PostgreSQL, use an SQL account on the instance.

## Primary and application accounts

The initial database is called `app`. The primary account `app_owner` can create schemas, tables and indexes in the instance’s managed databases. It has no PostgreSQL superuser privileges.

Create one account per application and grant only the required privileges on each database. **Read** lets you query data. **Read/write** also lets you insert, update and delete data. Neither profile allows table creation.

## Backups and recovery window

Automatic backups are scheduled daily between **03:00 and 03:30 UTC**. A full backup runs once a week, with differential backups on other days. Backups are retained for **seven days**.

Between backups, PostgreSQL records changes in its write-ahead log (WAL). For point-in-time recovery (PITR), the service restores a backup and replays the log up to the requested time.

The **recovery window** in the Console shows which times you can select. Its start depends on retained backups and its end on WAL archiving. A new instance may have less than seven days of history.

:::tip[Example]
An accidental deletion was committed at 14:12. If the window includes 14:11, you can restore to 14:11 even if the daily backup ran hours earlier. The new instance also excludes all other changes made after 14:11.
:::

See the [restore tutorial](./tutorials/restauration.md).
