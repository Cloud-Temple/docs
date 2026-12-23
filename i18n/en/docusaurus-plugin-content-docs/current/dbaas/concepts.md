---
title: Concepts
description: Architecture, sizes, limits, backups and security of DBaaS PostgreSQL, Solo and Duo offers.
---

import Link from '@docusaurus/Link';

## Introduction

**DBaaS** (*Database as a Service*) provides PostgreSQL instances that you create and manage from the Cloud Temple Console. Cloud Temple operates the server, the engine and the backups. You manage your databases, your data and your applications’ access.

The service is intended for teams that use PostgreSQL but do not want to operate it themselves. The **Solo** offer is particularly suited to development, acceptance testing and applications that can tolerate an interruption. The **Duo** offer is intended for applications that cannot wait for a restore if a server is lost.

An **instance** is the resource you create, configure and delete in the Console. It can host multiple databases. The **offer** determines how many servers the instance has and how they are distributed across availability zones.

## Benefits

| Benefit | Description |
| --- | --- |
| Operations handled for you | The service maintains the server and the PostgreSQL engine |
| Sizing in two choices | At creation, you choose the size and the storage volume independently of each other |
| Your choice of continuity | You choose Solo or Duo for each instance, depending on how critical the application is |
| Return to a specific point in time | You recover the data as it was at a chosen point in time, including between two daily backups |
| Controlled access | You choose which addresses are allowed to connect and what privileges each account has on each database |
| Standard tools | Your usual PostgreSQL clients, drivers and tools connect without any proprietary component |

## Features

The engine offered is **PostgreSQL**. From the Console, you can:

- create and delete an instance, its databases and its SQL accounts;
- grant an account a **Read** or **Read/write** profile, database by database;
- change the addresses allowed to connect;
- restore an instance to a specific point in time, on a new instance;
- choose the failover mode of a Duo instance;
- view the instance’s metrics and activities.

Each setting applies to the entire instance or to a single database:

| Setting | Scope | Example |
| --- | --- | --- |
| Availability zone | Instance | Choose one zone for Solo, two distinct zones for Duo, or let the service choose |
| Size and storage | All databases | Two databases share the volume chosen at creation |
| Allowed sources | All connections to the instance | Allow your application’s Internet egress address |
| SQL privileges | Account and database | Grant read access on one database and read/write access on another |
| Restore | Entire instance | Recover all databases at the same point in time on a new instance |

## Architecture

A Solo instance runs on one server, located in one availability zone. A Duo instance runs on two servers, located in two distinct zones. The **size** determines the number of virtual processors and the memory of each server. The **storage** determines the space available to all databases combined. Adding a database to an existing instance does not reserve any separate memory or volume for it.

Your applications connect over the Internet, using TLS, with the instance’s own host and port. Only the addresses you allow can open a connection.

### Solo and Duo offers {/* #offres */}

| | Solo | Duo |
| --- | --- | --- |
| Servers | One server, in one zone | Two servers, in two zones |
| Copies of the data | One copy | Two copies, with synchronous replication |
| Loss of the primary server | Service restored from backups | Failover to the second server, depending on its state and the chosen mode |
| Sizes | S to 8XL | M to 8XL |
| Automatic backups and point-in-time restore | Yes | Yes |

On a Duo instance, your applications use a single connection endpoint, which leads to the **primary server**. The **second server** keeps a copy of the data and cannot be accessed for reads. When the two servers are synchronized, each write waits for confirmation from the second server, so it is slightly slower than on a Solo instance.

Duo protects your databases against the loss of a server. Deletions and data entry errors are replicated too: to go back in time, use [point-in-time restore](#sauvegardes).

## Regions and availability zones

DBaaS PostgreSQL is available in the **FR1** region. Data is hosted in France.

At creation, you choose one availability zone for Solo or two distinct zones for Duo. You can also leave **Automatic** selected: the service then makes this choice for you. An instance’s zones do not change after it is created.

See [Regions and availability zones concepts](../additional_content/concepts_regional.md).

## Technical specifications

### Sizes {/* #gabarits */}

| Solo | Duo | vCPUs per server | Memory per server |
| --- | --- | --- | --- |
| Solo S | — | 1 | 2 GiB |
| Solo M | Duo M | 2 | 4 GiB |
| Solo L | Duo L | 2 | 8 GiB |
| Solo XL | Duo XL | 4 | 16 GiB |
| Solo 2XL | Duo 2XL | 8 | 32 GiB |
| Solo 4XL | Duo 4XL | 16 | 64 GiB |
| Solo 8XL | Duo 8XL | 32 | 128 GiB |

Your applications’ queries run on the primary server: a Duo M instance therefore gives your databases the same computing power as a Solo M instance.

If your application needs more memory, size L offers twice as much memory as M with the same number of vCPUs. XL is the smallest size with more than two vCPUs.

### Storage

You choose the volume independently of the size. The catalog offers 5 to 1,024 GiB, in 1 GiB increments, with the exception of 32 GiB. Creation is refused if there is not enough capacity available at the time of the request.

On a Duo instance, each server keeps a full copy of the data. If you choose 100 GiB, you have 100 GiB for your databases.

### Limits

| Item | Limit |
| --- | --- |
| Offer, size, storage, zones and major version | Cannot be changed after the instance is created |
| Allowed sources | 1 to 16 IPv4 ranges in CIDR notation per instance. IPv6 and `0.0.0.0/0` are not accepted |
| Network access | Over the Internet only, with no private endpoint |
| Simultaneous connections | Limited number per instance: size your applications’ connection pools no larger than necessary |
| Instance name | 128 characters maximum. The name of a deleted instance remains reserved |
| Database or account name | 63 characters maximum. The prefixes `pg_` and `dbaas_` are rejected |
| Privileges of a secondary account | 16 databases maximum |
| Backups | Automatic only, with retention set to seven days |
| Instance created by a restore | Cannot itself be restored to a specific point in time |
| Second server of a Duo instance | No read access |
| `UNLOGGED` tables on a Duo instance | Contents not replicated, lost during a failover |
| PostgreSQL privileges | No superuser account |

To change the offer, size or volume, see the [FAQ](./faq.md#capacite).

## Security and compliance

DBaaS PostgreSQL is hosted on infrastructure that is SecNumCloud-qualified and HDS and ISO 27001 certified. The DBaaS service itself is not SecNumCloud-qualified.

### Three requirements for data access

1. **Network.** The SQL client’s public egress IPv4 address must belong to a range allowed on the instance. If the client goes through a gateway, the address that counts is the one after network address translation (NAT).
2. **Encrypted connection.** Use the host, port, certificate authority and TLS mode specified for your instance.
3. **SQL account.** The account must be active and have the required privileges on the requested database.

<Link to="/console/iam/concepts">Console permissions</Link> let you manage the service. To open a PostgreSQL session, use an SQL account on the instance.

### Primary account and application accounts

The initial database is called `app`. The primary account `app_owner` can create schemas, tables and indexes in the instance’s managed databases. It does not have PostgreSQL superuser privileges.

For day-to-day operation, create one account per application and grant it the required privileges on each database. **Read** lets the account query data. **Read/write** also lets it insert, update and delete data. Neither profile allows the account to create a table or to empty one with `TRUNCATE`.

Privileges also apply to tables that `app_owner` subsequently creates in the database concerned, both in `public` and in schemas created by `app_owner`. The **Read/write** profile also allows the use of sequences created by this account, for example to generate an identifier when inserting a row.

## Backup and continuity

### Backups and recovery window {/* #sauvegardes */}

An automatic backup is scheduled every day between **03:00 and 03:30 UTC**. If a scheduled backup is missed, it may run later, outside this time slot. A full backup is planned every week, followed by differential backups on the other days. Retention is set to **seven days**.

Between two backups, PostgreSQL records changes in its transaction log (WAL). For a point-in-time restore (*Point-in-Time Recovery*, or PITR), the service starts from a backup and then replays this log up to the requested time.

The **recovery window** shown in the Console indicates the points in time you can select. Its start depends on the backups retained and its end on log archiving. A recent instance therefore offers less than seven days of history.

A restore creates a new instance with the same offer, size, volume and major version as the source. This new instance is backed up automatically, but it does not offer a recovery window.

:::tip[Example]
An accidental deletion was committed at 14:12. If the window offered covers 14:11, you can restore the instance to 14:11, even if the daily backup ran several hours earlier. The copy retains the deleted data and excludes all changes made after 14:11.
:::

See the [restore tutorial](./tutorials/postgresql/restauration.md).

### Server loss or maintenance on a Solo instance {/* #panne-solo */}

If the server is lost, service is restored from backups. All databases on the instance remain unavailable during this operation, and writes made after the last recoverable point in time may be lost. Engine maintenance can also interrupt connections: make sure your applications reconnect automatically.

### Failover of a Duo instance {/* #bascule */}

During a **failover**, the second server becomes the primary server. You choose the failover mode:

- **Automatic** (default). If the primary server is lost and the second server is up to date, the second server takes over without intervention.
- **Manual**. If the primary server is lost, failover waits for your instruction. Your databases remain unavailable until then. Cloud Temple may nevertheless fail the instance over without data loss during announced maintenance, or to protect it if its volume is close to full.

| Situation | Consequence |
| --- | --- |
| The primary server is lost, the second is up to date | The second server takes over, automatically or on your instruction depending on the chosen mode. Confirmed writes are preserved. If the former primary server does not come back, Cloud Temple recreates it |
| The primary server is lost, the second is lagging or its state cannot be confirmed | No automatic failover, whatever the mode. You choose: wait for the primary server to come back, or fail over and accept the loss of writes that were already confirmed. Your databases remain unavailable until you decide or the server comes back |
| The second server is lost | Writes are suspended for a short time, then resume on the primary server alone. Cloud Temple recreates the second server |
| The zone that carries network access to the databases is lost | Cloud Temple restores access through manual intervention. Your databases remain unreachable until then. Data that has already been replicated is preserved in the other zone. If the primary server is lost too, the failover rules above apply |
| Both servers are lost | Service is restored from backups, as for a Solo instance |

After a server is lost, the instance runs with a single copy of the data until the second server is back. If another failure occurs during this period, failover is not possible.

After a failover or an intervention, the active mode may temporarily differ from the mode you chose. If you use manual mode, check that it is active again: until then, another failure can trigger an automatic failover without data loss.

A failover drops current connections. Your applications reconnect with the same settings: plan for automatic reconnection and check any transactions whose outcome remained unknown.

:::warning[Changing mode during an outage]
If your instance is waiting for your instruction and failover is possible without data loss, switching to automatic mode triggers it immediately. If writes might be lost, changing mode is not enough: your explicit agreement is still required.
:::

:::warning[Preserving the guarantee on writes]
A session that sets `synchronous_commit` to `local` or `off` no longer waits for confirmation from the second server. Its latest writes may be lost during a failover, even if PostgreSQL confirmed them. Keep the default setting for important data.
:::

See the [FAQ](./faq.md#duo) to find out how to resume writes after a failover.

## Versions and lifecycle

You choose the PostgreSQL major version at creation: **18** or **17**. The form shows the versions available for the chosen offer. A restore keeps the source’s major version. To move from PostgreSQL 17 to PostgreSQL 18, create an instance in version 18, then [transfer your databases to it](./tutorials/postgresql/restauration.md#transfert).

## Service availability

Cloud Temple commits to 99.5% availability per calendar month, for both the Solo and Duo offers. The measurement methods and exclusions are specified in your contractual terms.

## Responsibilities

Cloud Temple maintains the server and the PostgreSQL engine, runs automatic backups and restores service if a server is lost. On a Duo instance, Cloud Temple also recreates the lost server.

You choose the failover mode of a Duo instance and decide on any failover that would result in the loss of writes. You manage allowed sources, SQL accounts and their privileges, schemas, tables and data. Monitor the space available on the volume shared by your databases.

## Reversibility

You can export your databases at any time, on your own, with standard PostgreSQL tools and without any proprietary format. The tutorial [Transfer databases to another instance](./tutorials/postgresql/restauration.md#transfert) describes the procedure with `pg_dump` and `pg_restore`. SQL accounts and their passwords are not part of a database export: recreate them on the destination instance.

Deleting an instance also destroys its backups. Export your data and check your exports before requesting deletion.

## Pricing

The service is billed by the hour; any hour started is charged in full. Storage for a Duo instance is counted once, covering both copies. For both offers, backups are included up to twice the allocated storage, after compression. Any additional volume is billed separately. Prices are published on the product page of the Cloud Temple website:
[DBaaS PostgreSQL — pricing](https://www.cloud-temple.com/produits/database-as-a-service-postgresql/).
