---
title: Frequently asked questions
description: Troubleshoot PostgreSQL Solo and Duo creation, connectivity, SQL privileges and recovery.
---

# DBaaS PostgreSQL FAQ

## I can’t create an instance. What should I check?

Check the tenant selected in the Console. If the menu is missing or you can only view instances, ask your administrator to check that DBaaS is enabled and review your [permissions](../console/iam/concepts.md). Viewing instances requires `dbaas_read` and creating them requires `dbaas_write`. If an offer is greyed out, check whether it is available to your organization. Write permission alone does not grant access to a pilot.

## What happens if I select Automatic for the availability zone?

**Automatic** selects one zone for Solo and two distinct zones for Duo. Failover is a separate setting and remains manual during the pilot.

## Why is a size unavailable?

Options depend on your organization, PostgreSQL version and zone. Check the form. If capacity is insufficient and the request is rejected, no instance is created. Try another zone or size.

If the result is **being verified**, check the instance list and activity first. A new request could create a second instance.

## The activity is still running. Should I submit the request again? {/* #suivi */}

Refresh the instance list and open the resource details. After creation or recovery, look for the requested name. If the instance is running, [test the connection](./tutorials/postgresql/quickstart.md#connexion) and check the expected data. For a database or account, check the corresponding list on the instance.

Avoid repeating the request while the outcome is uncertain. If the discrepancy persists, give support the tenant, instance name, action, time and time zone, and activity ID if available. Never include passwords or tokens.

## Why can’t I select 32 GiB?

The catalog can exclude sizes within a range, such as 32 GiB within 5–1,024 GiB. If you need at least 32 GiB, select 33 GiB if available.

## Can I add storage or change the instance size after creation? {/* #capacite */}

The Console does not yet support these changes on an existing instance. For PostgreSQL Solo, allow room for data, indexes and growth. If the volume is nearly full, adding a database on the same instance will not free up space.

To change the configuration, [create an instance](./tutorials/postgresql/quickstart.md) with the required resources. Plan how to transfer each database and resume writes. Point-in-time recovery keeps the original size and storage. To use a different size, [export and import the data](./tutorials/postgresql/restauration.md#une-base).

## How do I connect an application hosted on a private network?

PostgreSQL connections use TLS over the Internet. The instance has no private endpoint. If your application uses a NAT gateway, add the gateway’s public outbound IPv4 address to **Allowed sources**.

## Why does my connection time out on a ready instance?

Check the SQL client machine’s public egress IP, **Allowed sources** and outbound firewall rules. Use the port on the instance page. It may differ from the PostgreSQL default.

## Why is the certificate rejected?

**Solo** — Use the DNS name under **Connection**. An IP or alias may not match the certificate. Check the [certificate authority](./tutorials/postgresql/quickstart.md#connexion). If the client treats `system` as a file, check its version and configure a trust store supported by the driver. Keep `verify-full` enabled.

For a pilot Duo, use the connection settings provided for that instance. The `verify-ca` mode validates the certificate chain without checking the hostname. If your application requires `verify-full`, check compatibility with support before deployment.

## Can I view a password again?

Passwords appear once. If you closed the window without saving yours, rotate it and update all applications that use it.

## Why can’t a read/write account create tables?

**Read/write** applies to data. Check the selected database in your SQL client and use `app_owner` to create tables and schemas.

## What happens during an outage or maintenance?

If the Solo server is lost, Cloud Temple restores service from backups. All databases on the instance remain unavailable during recovery. Engine maintenance can also interrupt connections. Configure your applications to reconnect.

If the server is lost, writes after the last recoverable point in time may be lost. Before resuming writes, check the connection settings in the Console and verify your application’s latest transactions.

**Duo** — If the primary is unavailable during the pilot, contact support. Before manual failover, check with support that the replica is up to date. Failing over to a lagging replica can lose recent writes.

## How do I resume writes after a Duo failover? {/* #duo */}

Failover changes the primary server and may interrupt SQL sessions. Once failover is confirmed, check the instance connection settings, open new sessions and check the last committed transactions before retrying a write whose outcome is uncertain.

## What happens when I restore a Duo instance?

If recovery is available for your Duo, it creates a new Duo with the same size and storage capacity. The service automatically selects two distinct zones. The source remains intact. To use the copy, connect with its own settings.

## Can I run a backup on demand or extend the retention period?

Backups run automatically and are retained for seven days. To keep a copy of a database for longer or before making a change, [export it with `pg_dump`](./tutorials/postgresql/restauration.md#une-base). This export does not extend the recovery window in the Console.

## Why is recovery unavailable after a successful backup?

On a new instance, the initial backup may already be verified while the backup inventory is still unavailable. Wait for the recovery window to appear before selecting a point in time.

A backup confirms a copy exists. Recovery also needs the transaction log. Check the **Recovery window** and WAL archiving alerts. Contact support if the window remains unavailable.

## Can I go back exactly one week?

Only if the time is within the window. Seven-day retention does not guarantee seven full days. The start depends on instance creation and retained backups.

## How do I restore just one database?

Restore the entire instance to a copy, then [export the database you need](./tutorials/postgresql/restauration.md#une-base) and import it separately. Applications stay on the source until you reconfigure them.

## Why can’t I delete a database or account?

Close related sessions and wait for pending operations. For databases, revoke secondary accounts’ privileges. For accounts, check owned objects and dependencies. You cannot delete the initial database or primary account individually.
