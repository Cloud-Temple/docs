---
title: Frequently Asked Questions
---

## Does the 24/7 on-call service cover IaaS only?

The on-call service covers production incidents falling under Cloud Temple's responsibility across all its cloud products and the Console. Routine assistance requests are handled during business hours according to the subscribed support level. Contact channels and response guarantees are detailed in the [niveaux de support](https://www.cloud-temple.com/produits/niveaux-de-support/).

## What lead time should be expected to provision a cloud environment?

The provisioning lead time depends on the ordered products and available capacity. For a project with a start date, verify the stock of required resources in the selected zones and agree on a schedule with your Cloud Temple contact. Also allow time for landing zone preparation, particularly for configuring access and networking. See the [parcours de démarrage](./onboarding.md) to identify the provisioning steps.

## Which operations generate activity?

All operations performed from the Console or via its API: writes (creation, modification, deletion) as well as reads. Each activity indicates in particular the initiator, the date, the operation type, the affected resources, and the status. See [Activités](./concepts.md#activities).

## When does an activity move from « Récents » to « Archivés »?

Once the operation is completed, successful, or failed, the activity moves to **Archived** between 24 and 30 hours after its creation. A longer-running operation remains in **Recent** while it is in progress, then moves to **Archived** within 6 hours of its completion.

## How long are archived activities retained?

558 days, approximately 18 months, from the date of archiving. This period exceeds the 6-month minimum associated with the SecNumCloud qualification of the Console.

## Are these retention periods the same for all tenants?

Yes. They are set by Cloud Temple at the platform level, identical for all tenants, and are not configurable.

## How to view or retrieve archived activities?

In the Console, from the **Logs** menu, **Archived** tab, with the `activity_read` permission. Via the API, using the `GET /activity/v1/activities/archive` route: see the [API de la Console](./api.md#activities).

To keep a copy of your logs, export them before the service is shut down. See [Réversibilité](./concepts.md#reversibility).

## Do activities cover infrastructure events?

No. They trace operations performed on the Console and its API, not events from the underlying infrastructure.
