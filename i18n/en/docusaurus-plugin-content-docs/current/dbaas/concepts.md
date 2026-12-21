---
title: Concepts
description: Learn about DBaaS, the PostgreSQL Solo and Duo configurations and the resources shared by databases on an instance.
---

import Link from '@docusaurus/Link';

# Understanding a DBaaS instance

## Introduction

An **instance** is the resource you create, configure and delete in the Console. The **engine** determines how your applications access the data. The **offer** determines the number of servers and how they are distributed across availability zones.

## Benefits

You can select the instance size and storage independently. Automatic backups let you recover data to a specific point in time, even between daily backups.

## Features

**PostgreSQL** is currently the only available engine. The following settings apply to the instance or to individual databases.

| Setting | Scope | Example |
| --- | --- | --- |
| Availability zone | Instance | One zone for Solo, two distinct zones for Duo |
| Size and storage | All databases | Two databases share the volume selected at creation |
| Allowed sources | All connections to the instance | Allow your application’s public egress IP address |
| SQL privileges | Account and database | Grant read access on one database and read/write access on another |
| Restore | Entire instance | Recover all databases at the same point in time on a new instance |

## Architecture

The **instance size** sets the number of vCPUs and the amount of RAM. **Storage** is the space available to all databases combined. Adding a database does not reserve separate memory or storage.

### PostgreSQL configurations {/* #offres */}

**Solo** hosts your databases on one server. In the event of a failure, the databases may be unavailable while service is restored. Solo is suitable for development, testing and applications that can tolerate downtime.

**Duo (pilot)** runs two servers as a single instance. The primary server receives writes and replicates them to the second server. Failover is manual during the pilot. If the primary becomes unavailable, contact Cloud Temple support to assess failover with the pilot team. If the second server is behind, writes that have not been replicated could be lost.

Accidental deletions are also replicated. To recover earlier data, use point-in-time recovery when a recovery window is available in the Console.

## Regions and availability zones

For Solo, the service chooses one zone. For Duo, it selects two distinct zones. If you select zones for Duo yourself, choose two different zones from the catalog. Automatic placement determines where servers are created. Failover remains manual during the Duo pilot.

## Technical specifications

### PostgreSQL Solo and Duo sizes {/* #gabarits */}

The size defines the resources of each server. A Duo M instance has two servers with 2 vCPUs and 4 GiB each. Your application runs queries on the primary server.

| Solo | Duo (pilot) | vCPUs per server | Memory per server |
| --- | --- | --- | --- |
| Solo S | — | 1 | 2 GiB |
| Solo M | Duo M | 2 | 4 GiB |
| Solo L | Duo L | 2 | 8 GiB |
| Solo XL | Duo XL | 4 | 16 GiB |
| Solo 2XL | Duo 2XL | 8 | 32 GiB |
| Solo 4XL | Duo 4XL | 16 | 64 GiB |
| Solo 8XL | Duo 8XL | 32 | 128 GiB |

Choose storage independently of size. On a 100 GiB Duo, each server holds a copy of the same data. You have 100 GiB for your databases. Check the catalog for offers available to your organization.

For each size, you can select a volume from 5 to 1,024 GiB in 1 GiB increments, excluding 32 GiB.

For memory-intensive workloads, choosing L instead of M doubles the memory with the same vCPU count. XL is the smallest size with more than two vCPUs.

### Backups and recovery window (PostgreSQL Solo)

Automatic backups are scheduled daily between **03:00 and 03:30 UTC**. A full backup runs once a week, with differential backups on other days. Backups are retained for **seven days**.

Between backups, PostgreSQL records changes in its write-ahead log (WAL). For point-in-time recovery (PITR), the service restores a backup and replays the log up to the requested time.

The **recovery window** in the Console shows which times you can select. Its start depends on retained backups and its end on WAL archiving. A new instance may have less than seven days of history.

:::tip[Example]
An accidental deletion was committed at 14:12. If the window includes 14:11, you can restore to 14:11 even if the daily backup ran hours earlier. The copy retains the deleted data and excludes all changes made after 14:11.
:::

See the [restore tutorial](./tutorials/postgresql/restauration.md).

## Security and compliance

### Three requirements for data access

1. **Network.** The SQL client’s public egress IPv4 address must be in an allowed range. If you use a gateway, use the address after network address translation (NAT).
2. **Encrypted connection.** Use the host, port, certificate authority and TLS mode specified for your instance.
3. **SQL account.** The account must be active and have the required privileges on the database.

<Link to="/console/iam/concepts">Console permissions</Link> let you manage the service. To connect to PostgreSQL, use an SQL account on the instance.

### Primary and application accounts (PostgreSQL)

The initial database is called `app`. The primary account `app_owner` can create schemas, tables and indexes in the instance’s managed databases. It has no PostgreSQL superuser privileges.

Create one account per application and grant only the required privileges on each database. **Read** lets you query data. **Read/write** also lets you insert, update and delete data. Neither profile allows table creation.

Privileges also apply to tables that `app_owner` subsequently creates in that database, both in `public` and in schemas created by `app_owner`. The **Read/write** profile also allows the use of sequences created by this account, for example to generate an identifier when inserting a row.

## Responsibilities

Cloud Temple maintains the server and PostgreSQL engine, runs automatic backups and restores service if the server is lost.

You manage allowed sources, SQL accounts and privileges, schemas, tables and data. Monitor the free space on the volume shared by your databases.
