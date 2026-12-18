---
title: Geplante Operationen und Incident-Management
---
import shivaInterventionMenu01 from '@site/docs/console/images/shiva_intervention_menu01.png'
import shivaInterventionMenu03 from '@site/docs/console/images/shiva_intervention_menu03.png'
import shivaInterventionMenu04 from '@site/docs/console/images/shiva_intervention_menu04.png'
import shivaInterventionMenu05 from '@site/docs/console/images/shiva_intervention_menu05.png'
import consoleIncidentsAcces from '@site/docs/console/images/console_incidents_acces.jpg'
import shivaIncident_002 from '@site/docs/console/images/shiva_incident_002.png'
import shivaIncident_003 from '@site/docs/console/images/shiva_incident_003.png'
import shivaIncident_004 from '@site/docs/console/images/shiva_incident_004.png'
import shivaIncident_005 from '@site/docs/console/images/shiva_incident_005.png'
import shivaIncident_006 from '@site/docs/console/images/shiva_incident_006.png'

Wie jede Cloud-Infrastrukturplattform unterliegt die Cloud-Temple-Plattform regelmäßig Hardware- und Software-Wartungsarbeiten.

## Zugang zu laufenden Operationen und Incidents

Das Symbol für das Verfolgungsmodul ermöglicht die Anzeige geplanter Operationen auf der Cloud-Temple-Infrastruktur sowie offener Incidents auf dem Tenant. Dieses Symbol ist in der Symbolleiste oben links auf dem Bildschirm verfügbar und hat die Form eines __'Werkzeuge'__-Symbols.

<img src={shivaInterventionMenu01} />

Dieses Symbol dient dazu, eine Übersicht über geplante, laufende und abgeschlossene Eingriffe und/oder Incidents auf dem Tenant bereitzustellen.

Wenn Eingriffe und/oder Incidents laufen, wird eine Zahl auf dem Symbol angezeigt.

Durch Klick auf die Schnellansicht finden Sie die laufenden Eingriffe. Es ist ebenfalls möglich, auf __'Alle Eingriffe'__ oder __'Alle Incidents und Berichte des Tenants'__ zu klicken, um weitere Details anzuzeigen.

<img src={shivaInterventionMenu03} />

## Verfolgung geplanter Eingriffe

Die Seite Eingriffe besteht aus zwei Registerkarten. Die erste Registerkarte ermöglicht die Anzeige der in den nächsten 60 Tagen geplanten Eingriffe sowie der laufenden Eingriffe.

<img src={shivaInterventionMenu04} />

Die abgeschlossenen Eingriffe sind in der zweiten Registerkarte 'Abgeschlossen' einsehbar. Abgeschlossene Eingriffe werden 60 Tage in der Vergangenheit aufbewahrt und bleiben zugänglich, was eine vollständige Nachverfolgung des Wartungshistorik ermöglicht.

<img src={shivaInterventionMenu05} />

Der Zugang zu diesen Informationen erfordert für das Benutzerprofil die Berechtigung '__intervention_read__'.

## Incident-Management

Zwei Arten von Incidents sind zu unterscheiden: globale Incidents, die das gesamte System betreffen, und Incidents, die auf einen bestimmten Kundenbereich beschränkt sind und ausschließlich die mit einem bestimmten Kunden verbundenen Ressourcen oder Dienste betreffen.

### Globale Incidents

Die Abholung der Informationen zu globalen Incidents erfordert keine besondere Berechtigung. Ein roter Banner wird bereits bei der Anmeldung an der Konsole angezeigt, um auf das Vorhandensein eines globalen Incidents in Bearbeitung hinzuweisen. Der Benutzer hat die Möglichkeit, diesen Banner während seiner Sitzung vorübergehend auszublenden, er wird jedoch bei jeder neuen Anmeldung oder beim Aktualisieren der Seite erneut angezeigt, solange das Incident nicht behoben ist.

Das Warnsymbol im oberen Banner gibt Zugriff auf Informationen zu globalen Incidents.

<img src={consoleIncidentsAcces} alt="Icône d'alerte des incidents globaux dans le bandeau supérieur" />

Ein Button __'Weitere Informationen'__ leitet zur öffentlichen Incident-Verfolgungsseite weiter und ermöglicht den Zugriff auf zusätzliche Informationen zum laufenden Incident:

<img src={shivaIncident_002} />

Es ist möglich, die Berichte zu globalen Incidents abzurufen. Der Zugang zu diesen Berichten erfordert die spezifische Berechtigung '__incident_management__'. Die Berichte zu globalen Incidents werden archiviert und 60 Tage nach ihrer Behebung zugänglich gehalten, was eine vollständige Nachverfolgung der Systemereignisse gewährleistet.

Hier ist ein Beispiel der Registerkarte, die diese Berichte anzeigt:

<img src={shivaIncident_003} />

### Incidents im Kundenbereich

Die Sichtbarkeit von Incidents, die auf einen bestimmten Kundenbereich beschränkt sind, erfordert die Berechtigung __incident_read__. Diese Incidents werden durch ein dediziertes Symbol dargestellt, begleitet von einem roten Badge, das die Anzahl der laufenden Incidents anzeigt.

Das Symbol ist klickbar und ermöglicht die Auflistung der mit den Incidents verknüpften Tickets. Jedes Ticket enthält einen Link zu den Details des Incidents und bietet die Möglichkeit, den Fortschritt der Behebung zu verfolgen. Behobene Incidents und ihre Abschlussberichte (CRs) bleiben 60 Tage einsehbar, was eine retrospektive Analyse und die Nachverfolgung der eingeleiteten Korrekturmaßnahmen ermöglicht.

<img src={shivaIncident_004} />

Um die Details eines Incidents einzusehen, muss man der Autor des Incident-Tickets sein oder über die Berechtigung __support_management__ verfügen.

### Benachrichtigungsmanagement

Um Benutzer im Falle eines neuen Incidents schnell zu informieren, wurde ein E-Mail-Benachrichtigungssystem eingerichtet. Über ihr Benutzerprofil können Benutzer über eine Registerkarte mit der Bezeichnung '*Meine Abonnements*' Benachrichtigungen für beide Incident-Typen abonnieren. Sie erhalten somit eine E-Mail in sehr kurzer Zeit bei der Meldung oder Behebung eines Incidents.

<img src={shivaIncident_005} />

Der Betreff der E-Mail gibt den Incident-Typ an und, im Falle eines Incidents im Kundenbereich, den Namen des betroffenen Bereichs. Die Benachrichtigung enthält außerdem einen Link, der direkt auf die Details des Incidents verweist:

<img src={shivaIncident_006} />
