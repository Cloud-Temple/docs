---
title: Frequently asked questions
description: Troubleshoot common DBaaS PostgreSQL issues with creation, connections, SQL privileges and restores.
---

# DBaaS PostgreSQL FAQ

## I can’t create an instance. What should I check?

Check the tenant selected in the Console. If the menu is missing or you can only view instances, ask your administrator to check that DBaaS is enabled and review your [permissions](../console/iam/concepts.md). Viewing instances requires `dbaas_read` and creating them requires `dbaas_write`. An offer that is greyed out in the form is not available to order.

## How do I choose between Solo and Duo?

Choose **Solo** if your application can stay down for the duration of a restore, for example in development or acceptance testing. Choose **Duo** if it must resume without waiting for that restore. The offer cannot be changed after creation. [Compare the offers](./concepts.md#offres).

In both cases, export any data you need to keep for more than seven days. The second server of a Duo does not replace a backup: it reproduces deletions too.

## What happens if I select “Automatic” for the availability zone?

The service selects one zone for Solo, or two distinct zones for Duo. These zones do not change after the instance is created.

For a Duo, this choice is independent of the [failover mode](./concepts.md#bascule), which can be automatic or manual.

## Why is a size unavailable?

Availability depends on your organization and on the capacity available. Check the options offered in the form. If creation is refused due to lack of capacity, no instance is created. Try a smaller size or volume. If the request is still refused, contact [support](../console/console_quickstart.md#access-to-technical-support).

If the result is **being verified**, check the instance list and the activity first. A new request could create a second instance.

## The activity is still running. Should I submit the request again? {/* #suivi */}

Refresh the instance list and open the details of the resource concerned. After a creation or a restore, look for the requested name. If the instance is running, [test the connection](./tutorials/postgresql/quickstart.md#connexion) and check for the expected data. For a database or an account, check the corresponding list on the instance.

As long as the outcome is uncertain, avoid repeating the request. If the discrepancy persists, give support the tenant, the instance name, the action, the time with its time zone, and the activity ID if you have access to it. Do not include any passwords or tokens.

## Why does the form reject 32 GiB?

The catalog does not offer 32 GiB, whatever the instance size. If you need at least 32 GiB, choose 33 GiB.

## Can I change the offer, size or storage after creation? {/* #capacite */}

The offer, size and storage of an existing instance cannot be changed. You therefore cannot turn a Solo into a Duo. From the outset, allow room for data, indexes and their growth. If the volume is close to its limit, adding a database on the same instance does not free up any space.

To change the configuration, [create an instance](./tutorials/postgresql/quickstart.md) with the required resources. Plan the transfer of each database, the creation of the SQL accounts and the resumption of writes. A point-in-time restore keeps the source’s offer, size and volume. To choose a different configuration, [transfer your databases from the active instance](./tutorials/postgresql/restauration.md#transfert).

## How do I connect an application hosted on a private network?

Connections to PostgreSQL go over the Internet using TLS. The instance has no private endpoint. If your application uses a NAT gateway, add that gateway’s public egress IPv4 address to **Allowed sources**.

## Why does the connection time out when the instance is ready?

The state of the instance does not guarantee that your network allows the connection. Check the public egress address from the machine that opens the SQL session, the **Allowed sources** and your firewall’s outbound rules. Use the port shown on the instance page, which may differ from the usual PostgreSQL port.

## Why does my client reject the certificate?

Keep the host exactly as shown under **Connection**. An alias or another address may not match the certificate. Then check that the client uses the [correct certificate authority](./tutorials/postgresql/quickstart.md#connexion). If the client interprets `system` as a file name, check its version and configure the trust store supported by your driver. Keep the verification mode specified by the Console for your instance.

## Can I view a password again?

The password is shown only once. If you closed the window without saving it, rotate the password of the account concerned, then update the applications that use it.

## Why can’t my read/write account create a table?

The **Read/write** profile applies to data. Use `app_owner` to create tables and schemas in the database you want. Also check that you have selected the right database in your SQL client.

## What happens during an outage or maintenance?

**Solo** — If the server is lost, Cloud Temple restores service from backups. All databases on the instance remain unavailable during this operation. Engine maintenance can also interrupt connections. Make sure your applications can reconnect.

Writes made after the last recoverable point in time may be lost. Before resuming writes, check the connection settings in the Console and verify the application’s latest transactions.

**Duo** — If the primary server is lost and the second server is up to date, the second server takes over, automatically or on your instruction depending on the chosen mode. Connections are dropped during the failover. If the second server is lagging, or if its state cannot be confirmed, the decision is yours. See the [details of each situation](./concepts.md#bascule).

## How do I resume writes after a Duo failover? {/* #duo */}

:::danger[If you accepted data loss]
Do not resume writes right away. Transactions already confirmed to your application, for example an order or a payment, may be missing from the new primary server. The return of the former server does not bring them back.

1. Suspend the processes that write to your databases.
2. Compare the data present with your application’s logs and with your other systems. Start from the last known lag if it is displayed: it is an indication as of a given time, not a guaranteed limit.
3. Correct the discrepancies, then resume the processes.
:::

Your connection settings do not change. Open new sessions and renew pooled connections if your application does not do so itself.

If a connection was dropped during a commit, the write may or may not have been recorded. Check whether it is present before replaying it, to avoid a duplicate.

## My writes are waiting on a Duo instance. Is this an outage?

If the second server becomes unavailable, writes wait for a short time, without an error, before resuming on the primary server alone. Set your application’s timeouts so that it tolerates this pause. If it interrupts a waiting write, check the outcome before replaying it.

If the wait continues, look for a lock or a long transaction, then contact [support](../console/console_quickstart.md#access-to-technical-support).

## What does restoring a Duo instance create?

It creates a new Duo instance with the same size and volume. The service chooses two distinct zones. The source remains intact. As with a Solo, the new instance has its own connection settings and cannot itself be restored. Check its failover mode before connecting your applications to it.

## Can I run a backup on demand or extend the retention period?

No. Backups are automatic and their retention is set to seven days. To keep a copy of a database for longer or before making a change, export it directly from the active instance with `pg_dump`, adapting the [example command](./tutorials/postgresql/restauration.md#pg-dump). Check that you can import this archive into an empty test database. This export does not extend the recovery window in the Console.

## A backup succeeded. Why is restore unavailable?

After an instance is created, the initial backup may already be verified while the backup inventory is not yet available. Wait for the recovery window to appear before choosing a point in time.

The last backup shows that a copy was made. To offer a restore point, the service must also have the necessary transaction log. Check the **Recovery window** and the WAL archiving alerts. If the window remains unavailable, contact [support](../console/console_quickstart.md#access-to-technical-support).

An instance created by a restore does not offer a recovery window, even if its backups succeed. To return to a point in time before it was created, use the original instance if it still exists and if its window covers that point. See [Reconnect an application to the copy](./tutorials/postgresql/restauration.md#reconnexion).

## Can I go back exactly one week?

Only if the point in time you want is within the window displayed. An instance created less than seven days ago offers a shorter history. The window may also be missing if transaction log archiving is failing or if the instance was created by a restore.

## How do I restore one database without affecting the others?

A restore creates a copy of the entire instance. You can then [extract only the database you need](./tutorials/postgresql/restauration.md#une-base) and import it separately. Applications stay connected to the source until you change their configuration.

## Why is deletion of a database or account refused?

Close the sessions concerned and check that the previous operation has finished. For a database, revoke the privileges granted to secondary accounts. For an account, check the objects it owns and its dependencies. The Console protects the initial database and the primary account against individual deletion.
