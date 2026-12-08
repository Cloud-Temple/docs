---
title: Domande frequenti
---

## Quali operazioni generano un'attività?

Tutte le operazioni eseguite dalla Console o tramite la sua API: le scritture (creazione, modifica, eliminazione) così come le letture. Ogni attività indica in particolare l'iniziatore, la data, il tipo di operazione, le risorse interessate e lo stato. Vedere [Attività](./concepts.md#attività).

## Quando un'attività passa da « Recenti » a « Archiviati »?

Una volta che l'operazione è terminata, riuscita o in errore, l'attività passa in **Archiviati** tra 24 e 30 ore dopo la sua creazione. Un'operazione più lunga resta in **Recenti** finché è in corso, poi passa in **Archiviati** nelle 6 ore successive alla sua fine.

## Per quanto tempo le attività archiviate sono conservate?

558 giorni, ovvero circa 18 mesi, a partire dalla loro archiviazione. Questa durata va oltre il minimo di 6 mesi associato alla qualificazione SecNumCloud della Console.

## Queste durate sono le stesse per tutti i tenants?

Sì. Sono fissate da Cloud Temple a livello della piattaforma, identiche per tutti i tenants, e non sono configurabili.

## Come consultare o recuperare le attività archiviate?

Nella Console, dal menu **Logs**, scheda **Archiviati**, con il permesso `activity_read`. Tramite l'API, con la route `GET /activity/v1/activities/archive`: vedere l'[API della Console](./api.md#le-attività).

Per conservare una copia dei vostri log, esportateli prima della chiusura del servizio. Vedere [Reversibilità](./concepts.md#reversibilità).

## Le attività coprono gli eventi di infrastruttura?

No. Tracciano le operazioni eseguite sulla Console e la sua API, non gli eventi dell'infrastruttura sottostante.
