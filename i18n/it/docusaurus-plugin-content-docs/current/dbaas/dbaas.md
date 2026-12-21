---
title: Panoramica di DBaaS
description: Scopri DBaaS, le offerte PostgreSQL Solo e Duo e le risorse condivise dai database di un’istanza.
---

import Link from '@docusaurus/Link';

# DBaaS

Con **DBaaS** (*Database as a Service*) puoi creare e amministrare istanze di database dalla Console Cloud Temple. Cloud Temple gestisce i server, cura la manutenzione del motore ed esegue i backup. Tu gestisci i database, i dati e l’accesso delle applicazioni.

**PostgreSQL** è attualmente l’unico motore disponibile. Puoi ordinare **Solo**. **Duo** è riservato alle organizzazioni che partecipano al progetto pilota. [Confronta Solo e Duo](./concepts.md#offres).

I tutorial riguardano **PostgreSQL Solo** in **Database → Istanze**. Per PostgreSQL su Kubernetes consulta <Link to="/managed_postgresql">PostgreSQL gestito</Link>.

## Quali database raggruppare in un’istanza?

Un’istanza PostgreSQL può ospitare più database. Condividono le risorse di calcolo, lo spazio di archiviazione e le origini di rete autorizzate. Puoi assegnare privilegi SQL diversi a ciascun database.

**Il ripristino include tutti i database dell’istanza.** Usa istanze separate per applicazioni con esigenze diverse di ripristino o accesso di rete.

## Da dove iniziare

| Obiettivo | Guida |
| --- | --- |
| Confrontare le configurazioni Solo e Duo | [Concetti](./concepts.md#gabarits) |
| Creare una Solo e stabilire una connessione cifrata | [Guida rapida](./tutorials/postgresql/quickstart.md) |
| Aggiungere un database, gestire privilegi e accessi o ripristinare dati | [Tutorial](./tutorials/postgresql/administration.md) |
| Risolvere problemi di connessione o recuperare un singolo database | [Domande frequenti](./faq.md) |
| Preparare un failover o un ripristino Duo | [FAQ](./faq.md#duo) |

## Monitorare i consumi

Il modulo stima il costo della configurazione. Il ripristino crea una seconda istanza fatturata separatamente. Consulta il [listino pubblico](https://www.cloud-temple.com/nos-tarifs-publics/).
