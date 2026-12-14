---
title: Domande frequenti
---

## La reperibilità 24/24 e 7/7 copre solo l'IaaS?

La reperibilità copre gli incidenti di produzione di competenza di Cloud Temple su tutti i suoi prodotti cloud e sulla Console. Le richieste di assistenza ordinarie vengono gestite negli orari lavorativi in base al livello di supporto sottoscritto. I canali di contatto e le garanzie di intervento sono dettagliati nei [livelli di supporto](https://www.cloud-temple.com/produits/niveaux-de-support/).

## Quali tempi prevedere per la messa in servizio di un ambiente cloud?

Il tempo di disponibilità dipende dai prodotti ordinati e dalla capacità disponibile. Per un progetto con una data di avvio, verificare la disponibilità delle risorse necessarie nelle zone selezionate e concordare un calendario con il referente Cloud Temple. Prevedere inoltre il tempo di preparazione della landing zone, in particolare per configurare gli accessi e la rete. Consultare il [percorso di avvio](./onboarding.md) per identificare le fasi di messa in servizio.

## Quali operazioni generano un'attività?

Tutte le operazioni eseguite dalla Console o tramite la sua API: le scritture (creazione, modifica, eliminazione) e le letture. Ogni attività indica in particolare l'iniziatore, la data, il tipo di operazione, le risorse interessate e lo stato. Vedere [Attività](./concepts.md#attività).

## Quando un'attività passa da « Recenti » a « Archiviati »?

Una volta terminata l'operazione, con esito positivo o negativo, l'attività passa in **Archiviati** tra 24 e 30 ore dopo la sua creazione. Un'operazione più lunga rimane in **Recenti** finché è in corso, poi passa in **Archiviati** entro le 6 ore successive al suo completamento.

## Per quanto tempo le attività archiviate vengono conservate?

558 giorni, ovvero circa 18 mesi, a decorrere dalla loro archiviazione. Questo periodo va oltre il minimo di 6 mesi associato alla qualificazione SecNumCloud della Console.

## Queste durate sono le stesse per tutti i tenant?

Sì. Sono definite da Cloud Temple a livello di piattaforma, identiche per tutti i tenant e non configurabili.

## Come consultare o recuperare le attività archiviate?

Nella Console, dal menu **Logs**, scheda **Archiviati**, con il permesso `activity_read`. Tramite l'API, con la route `GET /activity/v1/activities/archive`: vedere l'[API della Console](./api.md#le-attività).

Per conservare una copia dei propri log, esportarli prima della chiusura del servizio. Vedere [Reversibilità](./concepts.md#reversibilità).

## Le attività coprono gli eventi di infrastruttura?

No. Tracciano le operazioni eseguite sulla Console e la sua API, non gli eventi dell'infrastruttura sottostante.
