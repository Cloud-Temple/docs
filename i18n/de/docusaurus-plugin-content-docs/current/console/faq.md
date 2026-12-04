---
title: Häufig gestellte Fragen
---

## Deckt der 24/7-Bereitschaftsdienst ausschließlich IaaS ab?

Der Bereitschaftsdienst deckt Produktionsvorfälle ab, die in die Verantwortung von Cloud Temple fallen, über alle Cloud-Produkte und die Konsole hinweg. Regelmäßige Unterstützungsanfragen werden während der Geschäftszeiten gemäß dem abonnierten Support-Level bearbeitet. Die Kontaktkanäle und die Reaktionsgarantien sind in den [Support-Level](https://www.cloud-temple.com/produits/niveaux-de-support/) im Detail beschrieben.

## Welche Frist ist für die Inbetriebnahme einer Cloud-Umgebung einzuplanen?

Die Bereitstellungsdauer hängt von den bestellten Produkten und der verfügbaren Kapazität ab. Für ein Projekt mit einem Startdatum prüfen Sie den Bestand der erforderlichen Ressourcen in den gewählten Zonen und vereinbaren Sie einen Zeitplan mit Ihrem Ansprechpartner bei Cloud Temple. Planen Sie zusätzlich Zeit für die Vorbereitung der Landing Zone ein, insbesondere für die Konfiguration der Zugriffe und des Netzwerks. Konsultieren Sie den [Onboarding-Prozess](./onboarding.md), um die Inbetriebnahmeschritte zu identifizieren.

## Welche Operationen erzeugen eine Aktivität?

Alle Operationen, die über die Konsole oder deren API ausgeführt werden: Schreibvorgänge (Erstellung, Änderung, Löschung) sowie Lesevorgänge. Jede Aktivität zeigt unter anderem den Initiator, das Datum, den Operationstyp, die betroffenen Ressourcen und den Status an. Siehe [Aktivitäten](./concepts.md#aktivitäten).

## Wann wechselt eine Aktivität von „Recent" zu „Archiviert"?

Sobald die Operation abgeschlossen, erfolgreich oder fehlgeschlagen ist, wechselt die Aktivität zwischen 24 und 30 Stunden nach ihrer Erstellung in **Archiviert**. Eine längere Operation verbleibt in **Recent**, solange sie läuft, und wechselt dann innerhalb der 6 Stunden nach ihrem Abschluss in **Archiviert**.

## Wie lange werden archivierte Aktivitäten aufbewahrt?

558 Tage, also etwa 18 Monate, ab dem Zeitpunkt ihrer Archivierung. Diese Dauer geht über das Minimum von 6 Monaten hinaus, das mit der SecNumCloud-Zertifizierung der Konsole verbunden ist.

## Gilt diese Dauer für alle Tenant?

Ja. Sie wird von Cloud Temple auf Plattformebene festgelegt, ist für alle Tenant identisch und nicht konfigurierbar.

## Wie kann man archivierte Aktivitäten einsehen oder abrufen?

In der Konsole über das Menü **Logs**, Registerkarte **Archiviert**, mit der Berechtigung `activity_read`. Über die API mit der Route `GET /activity/v1/activities/archive`: siehe die [API der Konsole](./api.md#die-aktivitäten).

## Decken die Aktivitäten Infrastrukturereignisse ab?

Nein. Sie protokollieren die Operationen, die auf der Konsole und deren API ausgeführt werden, nicht jedoch die Ereignisse der zugrunde liegenden Infrastruktur.
