---
title: DBaaS overview
description: Create and manage PostgreSQL Solo and Duo instances from the Cloud Temple Console.
---

import Link from '@docusaurus/Link';

# DBaaS

Use **DBaaS** (*Database as a Service*) to create and manage database instances from the Cloud Temple Console. Cloud Temple operates the servers, maintains the engine and runs the backups. You manage your databases, your data and your applications’ access.

The engine offered is **PostgreSQL**. You create your instances under **Databases → Instances**, with one of two offers:

- **Solo**: one server, restored to service from backups in the event of a failure;
- **Duo**: two servers in two availability zones, with failover to the second if the first is lost.

[Compare Solo and Duo](./concepts.md#offres).

If you run PostgreSQL on Kubernetes, see the <Link to="/managed_postgresql">Managed PostgreSQL</Link> documentation.

## Choose the scope of an instance

A PostgreSQL instance can host multiple databases. They share compute resources, storage and allowed network sources. You can grant different SQL privileges on each database.

**A restore covers every database on the instance.** If two applications have different recovery or network access requirements, plan for separate instances.

## Track usage

The creation form shows an estimate based on the configuration you choose. A restore creates a second instance that is billed separately. Prices are published on the [DBaaS PostgreSQL product page](https://www.cloud-temple.com/produits/database-as-a-service-postgresql/).

---

<div class="card-grid">
  <div class="card">
    <h3>Concepts</h3>
    <p>Discover the fundamentals and core principles to understand and master our infrastructure.</p>
    <a href="./dbaas/concepts" class="card-link">Explore concepts &rarr;</a>
  </div>
  <div class="card">
    <h3>Getting started</h3>
    <p>Get started quickly with our resources by following clear and straightforward instructions.</p>
    <a href="./dbaas/quickstart" class="card-link">Open the getting started guide &rarr;</a>
  </div>
  <div class="card">
    <h3>Tutorials</h3>
    <p>Learn step-by-step how to configure and use our services with detailed guides.</p>
    <a href="./dbaas/tutorials" class="card-link">Discover tutorials &rarr;</a>
  </div>
  <div class="card">
    <h3>Frequently asked questions</h3>
    <p>Find answers to the most common questions about this product.</p>
    <a href="./dbaas/faq" class="card-link">Read the FAQ &rarr;</a>
  </div>
</div>
