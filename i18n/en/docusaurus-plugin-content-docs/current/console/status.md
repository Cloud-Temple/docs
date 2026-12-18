---
title: Planned Operations and Incident Management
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

Like any Cloud infrastructure platform, the Cloud Temple platform is subject to regular hardware and software maintenance and upgrades.

## Access to Ongoing Operations and Incidents

The operations tracking icon allows you to view planned operations on the Cloud Temple infrastructure as well as open incidents on the tenant. This icon is accessible in the icon bar at the top left of the screen and is shaped like a __'Tools'__ icon.

<img src={shivaInterventionMenu01} />

This icon is intended to provide visibility on planned, ongoing, and completed interventions and/or incidents on the tenant.

When interventions and/or incidents are in progress, a number appears on the icon.

By clicking on quick view, you will find the ongoing interventions. It is also possible to click on __'All interventions'__ or __'All tenant incidents and reports'__ to display more details.

<img src={shivaInterventionMenu03} />

## Tracking Planned Interventions

The Interventions page is composed of two tabs. The first tab allows you to view interventions scheduled for the next 60 days and ongoing interventions.

<img src={shivaInterventionMenu04} />

Completed interventions, on the other hand, are visible in the second tab 'Completed'. Completed interventions are retained and accessible for 60 days in the past, allowing complete tracking of the maintenance operations history.

<img src={shivaInterventionMenu05} />

Access to this information requires the user profile to have the '__intervention_read__' permission.

## Incident Management

Two types of incidents should be distinguished: global incidents, which affect the entire system, and incidents specific to a client scope, which only impact the resources or services associated with a particular client.

### Global Incidents

Retrieving information about global incidents does not require any specific permission. A red banner is displayed upon logging in to the console to alert about the presence of a global incident currently being resolved. The user has the option to temporarily hide this banner during their session, but it will reappear at each new login or page refresh, as long as the incident remains unresolved.

The alert icon in the top banner provides access to information about global incidents.

<img src={consoleIncidentsAcces} alt="Global incidents alert icon in the top banner" />

A __'Learn more'__ button redirects to the public incident tracking page, allowing access to additional information about the ongoing incident:

<img src={shivaIncident_002} />

It is possible to obtain reports on global incidents. Access to these reports requires the specific '__incident_management__' permission. Global incident reports are archived and accessible for 60 days after their resolution, ensuring complete traceability of system events.

Here is an example of the tab displaying these reports:

<img src={shivaIncident_003} />

### Incidents on a Client Scope

Visibility of incidents specific to a client scope requires the __incident_read__ permission. These incidents are represented by a dedicated icon, accompanied by a red badge indicating the number of ongoing incidents.

The icon is clickable, allowing you to list the tickets associated with the incidents. Each ticket includes a link to the incident details, providing the ability to track the progress of their resolution. Resolved incidents and their reports (CRs) remain viewable for 60 days, enabling retrospective analysis and tracking of corrective actions implemented.

<img src={shivaIncident_004} />

To view the details of an incident, it is necessary to be the author of the incident ticket or to have the __support_management__ permission.

### Notification Management

In order to quickly inform users in the event of a new incident, an email notification system has been implemented. From their user profile, a tab titled '*My subscriptions*' allows users to subscribe to notifications for both types of incidents. Thus, they will receive an email within a very short time when an incident is declared or resolved.

<img src={shivaIncident_005} />

The email subject will indicate the type of incident and, in the case of an incident linked to a scope, the name of the affected scope. The notification will also contain a link allowing direct access to the incident details:

<img src={shivaIncident_006} />
