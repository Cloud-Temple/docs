---
title: Frequently Asked Questions
---

## Which operations generate activity?

All operations performed from the Console or via its API: writes (creation, modification, deletion) as well as reads. Each activity indicates in particular the initiator, the date, the type of operation, the resources involved, and the status. See [Activités](./concepts.md#activities).

## When does an activity move from « Récents » to « Archivés »?

Once the operation is completed, successful, or failed, the activity moves to **Archived** between 24 and 30 hours after its creation. A longer operation remains in **Recent** as long as it is in progress, then moves to **Archived** within 6 hours following its completion.

## How long are archived activities retained?

558 days, i.e. approximately 18 months, from the date of archiving. This period exceeds the 6-month minimum associated with the SecNumCloud qualification of the Console.

## Are these durations the same for all tenants?

Yes. They are set by Cloud Temple at the platform level, identical for all tenants, and are not configurable.

## How to view or retrieve archived activities?

In the Console, from the **Logs** menu, **Archived** tab, with the `activity_read` permission. Via the API, with the `GET /activity/v1/activities/archive` route: see the [API de la Console](./api.md#activities).

To keep a copy of your logs, export them before the service is shut down. See [Réversibilité](./concepts.md#reversibility).

## Do activities cover infrastructure events?

No. They trace operations performed on the Console and its API, not events from the underlying infrastructure.
