---
title: Panoramica di DBaaS
description: Crea e amministra istanze PostgreSQL Solo e Duo dalla Console Cloud Temple.
---

import Link from '@docusaurus/Link';

# DBaaS

Con **DBaaS** (*Database as a Service*) puoi creare e amministrare istanze di database dalla Console Cloud Temple. Cloud Temple gestisce i server, cura la manutenzione del motore ed esegue i backup. Tu gestisci i database, i dati e l’accesso delle applicazioni.

Il motore disponibile è **PostgreSQL**. Puoi creare le istanze in **Database → Istanze**, con una delle due offerte:

- **Solo**: un server, rimesso in servizio a partire dai backup in caso di guasto;
- **Duo**: due server in due zone di disponibilità, con failover sul secondo in caso di perdita del primo.

[Confronta Solo e Duo](./concepts.md#offres).

Se gestisci PostgreSQL su Kubernetes, consulta la documentazione di <Link to="/managed_postgresql">PostgreSQL gestito</Link>.

## Scegliere il perimetro di un’istanza

Un’istanza PostgreSQL può ospitare più database. Condividono le risorse di calcolo, lo spazio di archiviazione e le origini di rete consentite. Puoi assegnare privilegi SQL diversi su ciascun database.

**Il ripristino riguarda tutti i database dell’istanza.** Se due applicazioni hanno esigenze diverse di ripristino o di accesso di rete, prevedi istanze separate.

## Monitorare i consumi

Il modulo di creazione presenta una stima in base alla configurazione scelta. Un ripristino crea una seconda istanza fatturata separatamente. I prezzi sono pubblicati nella [pagina prodotto DBaaS PostgreSQL](https://www.cloud-temple.com/produits/database-as-a-service-postgresql/).

---

<div class="card-grid">
  <div class="card">
    <h3>Concetti</h3>
    <p>Scoprite le basi e i principi essenziali per comprendere e padroneggiare la nostra infrastruttura.</p>
    <a href="./dbaas/concepts" class="card-link">Esplorate i concetti &rarr;</a>
  </div>
  <div class="card">
    <h3>Guida introduttiva</h3>
    <p>Iniziate rapidamente con le nostre risorse seguendo istruzioni chiare e semplici.</p>
    <a href="./dbaas/quickstart" class="card-link">Aprite la guida introduttiva &rarr;</a>
  </div>
  <div class="card">
    <h3>Tutorial</h3>
    <p>Imparate passo dopo passo a configurare e utilizzare i nostri servizi con guide dettagliate.</p>
    <a href="./dbaas/tutorials" class="card-link">Scoprite i tutorial &rarr;</a>
  </div>
  <div class="card">
    <h3>Domande frequenti</h3>
    <p>Trovate le risposte alle domande più frequenti su questo prodotto.</p>
    <a href="./dbaas/faq" class="card-link">Consultate le domande frequenti &rarr;</a>
  </div>
</div>
