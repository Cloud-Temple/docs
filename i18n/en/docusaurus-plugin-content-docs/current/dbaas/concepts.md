---
title: Concepts
description: Learn how a PostgreSQL Solo instance, its databases, SQL access and recovery window work.
---

import Link from '@docusaurus/Link';

# Understanding PostgreSQL Solo instances

## Introduction

A PostgreSQL Solo instance hosts one or more databases on a single server. It is suitable for development and testing environments and for applications that can tolerate downtime.

## Benefits

You can select the instance size and storage independently. Automatic backups let you recover data to a specific point in time, even between daily backups.

## Features

| Setting | Scope | Example |
| --- | --- | --- |
| Availability zone | Instance | Select a listed zone or use automatic placement |
| Size and storage | All databases | Two databases share the volume selected at creation |
| Allowed sources | All connections to the instance | Allow your application’s public egress IP address |
| SQL privileges | Account and database | Grant read access on one database and read/write access on another |
| Restore | Entire instance | Recover all databases at the same point in time on a new instance |

## Architecture

The **instance size** sets the number of vCPUs and the amount of RAM. **Storage** is the space available to all databases combined. Adding a database does not reserve separate memory or storage.

Solo runs on one server with no standby server. An outage can make all its databases unavailable.

## Regions and availability zones

Each Solo instance runs in one availability zone. When creating the instance, select a zone in the Console or choose **Automatic** to let the service select one.

## Technical specifications

### PostgreSQL Solo sizes {/* #gabarits */}

Choose storage separately for any of the seven sizes. Check the creation form for the sizes offered to your organization in the selected zone.

| Size | vCPU | Memory |
| --- | --- | --- |
| Solo S | 1 | 2 GiB |
| Solo M | 2 | 4 GiB |
| Solo L | 2 | 8 GiB |
| Solo XL | 4 | 16 GiB |
| Solo 2XL | 8 | 32 GiB |
| Solo 4XL | 16 | 64 GiB |
| Solo 8XL | 32 | 128 GiB |

For each size, you can select a volume from 5 to 1,024 GiB in 1 GiB increments, excluding 32 GiB.

For memory-intensive workloads, choosing L instead of M doubles the memory with the same vCPU count. XL is the smallest size with more than two vCPUs.

### Backups and recovery window

Automatic backups are scheduled daily between **03:00 and 03:30 UTC**. A full backup runs once a week, with differential backups on other days. Backups are retained for **seven days**.

Between backups, PostgreSQL records changes in its write-ahead log (WAL). For point-in-time recovery (PITR), the service restores a backup and replays the log up to the requested time.

The **recovery window** in the Console shows which times you can select. Its start depends on retained backups and its end on WAL archiving. A new instance may have less than seven days of history.

:::tip[Example]
An accidental deletion was committed at 14:12. If the window includes 14:11, you can restore to 14:11 even if the daily backup ran hours earlier. The copy retains the deleted data and excludes all changes made after 14:11.
:::

See the [restore tutorial](./tutorials/restauration.md).

## Security and compliance

### Three requirements for data access

1. **Network.** The SQL client’s public egress IPv4 address must be in an allowed range. If you use a gateway, use the address after network address translation (NAT).
2. **Encrypted connection.** The client checks the server certificate and hostname using the instance settings.
3. **SQL account.** The account must be active and have the required privileges on the database.

<Link to="/console/iam">Console permissions</Link> let you manage the service. To connect to PostgreSQL, use an SQL account on the instance.

### Primary and application accounts

The initial database is called `app`. The primary account `app_owner` can create schemas, tables and indexes in the instance’s managed databases. It has no PostgreSQL superuser privileges.

Create one account per application and grant only the required privileges on each database. **Read** lets you query data. **Read/write** also lets you insert, update and delete data. Neither profile allows table creation.

## Responsibilities

Cloud Temple maintains the server and PostgreSQL engine, runs automatic backups and restores service if the server is lost.

You manage allowed sources, SQL accounts and privileges, schemas, tables and data. Monitor the free space on the volume shared by your databases.
