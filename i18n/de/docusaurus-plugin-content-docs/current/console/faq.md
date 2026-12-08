---
title: Häufig gestellte Fragen
---

## Welche Operationen erzeugen eine Aktivität?

Alle Operationen, die über die Konsole oder deren API ausgeführt werden: Schreibvorgänge (Erstellung, Änderung, Löschung) ebenso wie Lesevorgänge. Jede Aktivität zeigt unter anderem den Initiator, das Datum, den Operationstyp, die betroffenen Ressourcen und den Status an. Siehe [Activités](./concepts.md#aktivitäten).

## Wann wechselt eine Aktivität von „Letzte" zu „Archiviert"?

Sobald die Operation abgeschlossen, erfolgreich oder fehlgeschlagen ist, wechselt die Aktivität zwischen 24 und 30 Stunden nach ihrer Erstellung in **Archiviert**. Eine längere Operation verbleibt in **Letzte**, solange sie läuft, und wechselt dann innerhalb der 6 Stunden nach ihrem Abschluss in **Archiviert**.

## Wie lange werden archivierte Aktivitäten aufbewahrt?

558 Tage, also etwa 18 Monate, ab dem Zeitpunkt ihrer Archivierung. Diese Dauer überschreitet das Minimum von 6 Monaten, das mit der SecNumCloud-Zertifizierung der Konsole verbunden ist.

## Gilt diese Dauer für alle Tenant?

Ja. Sie werden von Cloud Temple auf Plattformebene festgelegt, sind für alle Tenant identisch und nicht konfigurierbar.

## Wie kann man archivierte Aktivitäten einsehen oder abrufen?

In der Konsole über das Menü **Logs**, Registerkarte **Archiviert**, mit der Berechtigung `activity_read`. Über die API mit der Route `GET /activity/v1/activities/archive`: siehe [API de la Console](./api.md#die-aktivitäten).

Um eine Kopie Ihrer Protokolle zu bewahren, exportieren Sie diese vor der Stilllegung des Dienstes. Siehe [Réversibilité](./concepts.md#reversibilität).

## Erfassen die Aktivitäten Infrastrukturereignisse?

Nein. Sie protokollieren die Operationen, die auf der Konsole und deren API ausgeführt werden, nicht die Ereignisse der zugrunde liegenden Infrastruktur.
