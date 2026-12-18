---
title: Panoramica di DBaaS PostgreSQL
description: Crea un’istanza PostgreSQL Solo nella Console Cloud Temple, collega le applicazioni e ripristina i dati a un istante preciso.
---

import Link from '@docusaurus/Link';

# DBaaS PostgreSQL

Con **DBaaS PostgreSQL** crei un’istanza nella Console Cloud Temple e accedi con un client PostgreSQL. Cloud Temple gestisce il server, installa PostgreSQL ed esegue i backup. Tu controlli gli accessi di rete, crei database e account SQL e gestisci i dati delle applicazioni.

Questa guida riguarda **Solo** in **Database → Istanze**. Per PostgreSQL su Kubernetes consulta <Link to="/managed_postgresql">PostgreSQL gestito</Link>.

## Quali database raggruppare in un’istanza?

Un’istanza Solo include un server PostgreSQL in una zona di disponibilità. Può ospitare più database che condividono risorse, volume e origini di rete consentite. Puoi assegnare privilegi SQL diversi a ciascun database.

**Il ripristino include tutti i database dell’istanza.** Usa istanze separate per applicazioni con esigenze diverse di ripristino o accesso di rete.

## Da dove iniziare

| Obiettivo | Guida |
| --- | --- |
| Scegliere la configurazione e conoscere le risorse condivise | [Concetti](./concepts.md) |
| Creare una Solo e stabilire una connessione cifrata | [Guida rapida](./quickstart.md) |
| Aggiungere un database, gestire privilegi e accessi o ripristinare dati | [Tutorial](./tutorials.md) |
| Risolvere problemi di connessione o recuperare un singolo database | [Domande frequenti](./faq.md) |

## Monitorare i consumi

Il modulo stima il costo della configurazione. Il ripristino crea una seconda istanza fatturata separatamente. Consulta il [listino pubblico](https://www.cloud-temple.com/nos-tarifs-publics/).
