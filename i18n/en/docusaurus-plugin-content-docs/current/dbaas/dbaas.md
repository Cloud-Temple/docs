---
title: DBaaS overview
description: Learn about DBaaS, the PostgreSQL Solo and Duo configurations and the resources shared by databases on an instance.
---

import Link from '@docusaurus/Link';

# DBaaS

Use **DBaaS** (*Database as a Service*) to create and manage database instances in the Cloud Temple Console. Cloud Temple operates the servers, maintains the database engine and runs backups. You manage your databases, data and application access.

**PostgreSQL** is currently the only database engine offered. **Solo** is available to order. **Duo** is restricted to organizations participating in the pilot. [Compare Solo and Duo](./concepts.md#offres).

The tutorials cover **PostgreSQL Solo** under **Databases → Instances**. For PostgreSQL on Kubernetes, see <Link to="/managed_postgresql">Managed PostgreSQL</Link>.

## Which databases should share an instance?

A PostgreSQL instance can host multiple databases. They share compute resources, storage and allowed network sources. You can assign different SQL privileges to each database.

**Recovery covers every database on the instance.** Use separate instances for applications with different recovery or network requirements.

## Where to start

| Goal | Guide |
| --- | --- |
| Compare Solo and Duo sizes | [Concepts](./concepts.md#gabarits) |
| Deploy Solo and establish an encrypted connection | [Quickstart](./tutorials/postgresql/quickstart.md) |
| Add a database, manage privileges and access or recover data | [Tutorials](./tutorials/postgresql/administration.md) |
| Troubleshoot a refused connection or recover one database | [FAQ](./faq.md) |
| Prepare for Duo failover or recovery | [FAQ](./faq.md#duo) |

## Track usage

The creation form estimates the cost of your configuration. Restoring creates a second instance billed separately. See [public pricing](https://www.cloud-temple.com/nos-tarifs-publics/) for details.
