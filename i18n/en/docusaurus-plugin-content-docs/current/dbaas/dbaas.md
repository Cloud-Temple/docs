---
title: DBaaS PostgreSQL overview
description: Create a PostgreSQL Solo instance in the Cloud Temple Console, connect your applications and recover data to a specific time.
---

import Link from '@docusaurus/Link';

# DBaaS PostgreSQL

With **DBaaS PostgreSQL**, create an instance in the Cloud Temple Console and connect with a PostgreSQL client. Cloud Temple runs the server, installs PostgreSQL and manages backups. You control network access, create databases and SQL accounts and manage application data.

This guide covers **Solo** under **Databases → Instances**. For PostgreSQL on Kubernetes, see <Link to="/managed_postgresql">Managed PostgreSQL</Link>.

## Which databases should share an instance?

A Solo instance runs one PostgreSQL server in one availability zone. Multiple databases can share its resources, storage volume and allowed network sources. You can set different SQL privileges for each database.

**Recovery covers every database on the instance.** Use separate instances for applications with different recovery or network requirements.

## Where to start

| Goal | Guide |
| --- | --- |
| Choose a size and understand shared resources | [Concepts](./concepts.md) |
| Deploy Solo and establish an encrypted connection | [Quickstart](./quickstart.md) |
| Add a database, manage privileges and access or recover data | [Tutorials](./tutorials.md) |
| Troubleshoot a refused connection or recover one database | [FAQ](./faq.md) |

## Track usage

The creation form estimates the cost of your configuration. Restoring creates a second instance billed separately. See [public pricing](https://www.cloud-temple.com/nos-tarifs-publics/) for details.
