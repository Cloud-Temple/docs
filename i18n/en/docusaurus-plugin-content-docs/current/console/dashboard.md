---
title: Customizing the dashboard
---

import personnaliser from '@site/docs/console/images/dashboard_personnaliser.jpg'
import catalogue from '@site/docs/console/images/dashboard_catalogue.jpg'
import reglages from '@site/docs/console/images/dashboard_reglages_carte.jpg'
import onglets from '@site/docs/console/images/dashboard_onglets.jpg'
import alertesSelection from '@site/docs/console/images/dashboard_alertes_selection.jpg'
import consommation from '@site/docs/console/images/dashboard_consommation_options.jpg'
import commandes from '@site/docs/console/images/dashboard_commandes_options.jpg'
import compteurs from '@site/docs/console/images/dashboard_compteurs.jpg'
import activite from '@site/docs/console/images/dashboard_activite_options.jpg'

The Cloud Temple Console dashboard gathers your tenant's information in the form of **cards**: alerts, consumption, quotas, activity, support, and resources. You can choose which cards to display, configure their content, and distribute them across tabs.

This page describes the **tenant** dashboard. The [organization view](./console_quickstart.md#organization-view) has its own dashboard.

## Accessing the dashboard

1. Log in to the Console and [choose your working tenant](./onboarding.md#choosing-your-working-tenant).
2. Open **Dashboard** in the navigation.

The initial layout displays **My alerts**, **Consumption**, **My orders**, and **Last 24 hours activity**, depending on the available services and permissions. Use the **Refresh** button at the top of the page to reload the data.

:::info[Content adapted to your access]
The card catalog and the information provided depend on the products enabled on the tenant, the available resources, and your permissions. Customizing the dashboard does not grant any additional rights on the services.
:::

## Adding and configuring a card

<img src={personnaliser} alt="Customize button and dashboard refresh button" />

1. Click **Customize** at the top of the page.
2. Click **Add a card** in the grid.
3. In the **Card catalog**, click **Add** next to the desired type.
4. Configure the card in the panel that opens on the right side of the page.
5. Click **Done** to exit customization mode.

<img src={catalogue} alt="Excerpt from the catalog offering Alerts, Consumption, Quotas, Utilization, Support, Incidents, and Interventions cards" style={{maxWidth: 380}} />

The same card type can be added multiple times with different settings. For example, you can create a critical alerts card and a second one for all alerts, or separate open orders from closed orders.

In customization mode, the settings button above each card allows you to reopen its settings. Changes are applied as you make them. Closing the panel returns to the grid without undoing the modifications.

### Name, width, and density

- **Card name**: enter a title of up to 60 characters in its header or in the settings panel. Clear the custom title to restore the card type's default title.
- **Width**: choose the number of columns occupied or drag the right edge of the card. The grid has up to four columns, depending on the screen width.
- **Density**: choose **Compact** or **Comfortable** to adjust the presentation of figures, gauges, and lists.

The height follows the content. The **My orders** and **Last 24 hours activity** cards also allow you to choose a height of **4, 6, or 10 rows**.

<img src={reglages} alt="Card settings: name, width from one to four columns, and compact or comfortable density" style={{maxWidth: 380}} />

### Moving or removing a card

On a screen that supports dragging, drag the card by its handle or header to the desired location. On a narrow screen, cards stack and the width and movement options adapt to the available space.

To remove a card, click its trash icon and then confirm. The **Cancel** button in the displayed message allows you to undo this removal for a few seconds. It applies to the last undoable action and does not constitute a history of all your changes. You can also re-add this card type from the catalog.

Removing a card only modifies your dashboard: the resources it displays remain available on the service pages.

## Distributing cards across tabs

Tabs allow you to group cards by use case, for example for tracking alerts, consumption, or operations. The dashboard can contain up to **eight tabs**.

1. Enable **Customize**.
2. Click **Distribute into tabs** to create a second tab. The **+** button in the bar then allows you to add more.
3. Select a tab and use its pencil icon to rename it.
4. To move a card to another tab, choose the destination **Tab** in its settings. You can also drag and drop the card onto the destination tab.
5. Click **Done**.

<img src={onglets} alt="Main and Infrastructure tabs, with rename, delete, add tab, and add card commands" />

The trash icon of the selected tab allows you to delete it after confirmation, along with the cards it contains. The last tab cannot be deleted. When the layout no longer has more than one tab, the tab bar disappears after customization.

## Choosing the information to display

| Card | Displayed information | Specific settings |
| --- | --- | --- |
| **My alerts** | Alerts from accessible resources and services. | Monitored alerts, grouped by product; minimum level **Warning** or **Critical**; display **List** or **By domain**. |
| **Consumption** | Current month consumption or monthly trend, with access to the cost manager. | Period, end-of-month forecast, comparison with previous month; history of 3, 6, or 12 months, or automatic duration based on width; breakdown by product or total. |
| **Quotas** | Quota usage for products that expose this information. | Products to display. |
| **Infrastructure utilization** | CPU, RAM, and storage utilization rates for VMware and OpenIaaS infrastructures, when metrics are accessible. | Products to display. |
| **Support** | Open tickets, expected responses and validations, support incidents. | Counters to display. |
| **Incidents** | Open incidents on the tenant and shared incidents. | Counters to display. |
| **Interventions** | Ongoing and scheduled interventions. | Counters to display. |
| **My orders** | Latest open or closed orders and their status. | Status, products, and number of rows. |
| **Last 24 hours activity** | Activities created over the last 24 hours, with their status and available progress or failure information. | All activities or failures only; number of rows. |
| **My resources** | Resource counters for accessible products. | Counters to display, grouped by product. |

### Reading alerts

In the **My alerts** settings, check the alerts to monitor. Each product can be expanded to select alerts one by one; its checkbox allows you to select or deselect the entire group. You can thus monitor virtual machines in error without displaying all alerts for the product.

<img src={alertesSelection} alt="Selection of monitored alerts, with the VM Instances group expanded" style={{maxWidth: 380}} />

The **Warning** level includes warnings and critical alerts; the **Critical** level retains only critical alerts. With this latter level, the settings only offer alerts that are likely to be critical.

The **By domain** display groups alerts. Depending on the domain, a click either opens the relevant page directly or filters the list within the card. **Show all** removes this filter. Alerts that have a link allow you to access the corresponding page.

A **No active alerts** message only concerns monitored alerts and accessible data. If a load fails, the card reports the affected domains: this error should not be interpreted as an absence of alerts.

### Interpreting consumption, quotas, and utilization

- **Consumption**: choose **Current month** for a summary, or **Multiple months** to track the trend. Enable end-of-month forecast and previous month comparison information as needed. For the history, choose an automatic duration based on the card width, or set 3, 6, or 12 months, then a **By product** or **Total** display. The forecast is an estimate. To view the details, open the [Cost manager](./billing/concepts.md).
- **Quotas**: the gauges represent the usage of the product's limits. For VM Instances, the maximum quota remains subject to available stock.
- **Infrastructure utilization**: the figures correspond to the last available value, averaged across hosts and storage spaces. They describe infrastructure utilization, not the usage rate of a quota. A missing or errored measurement appears as unavailable, not as zero utilization.

<img src={consommation} alt="Consumption options: period, additional information, and history duration" style={{maxWidth: 380}} />

For the **Quotas** and **Infrastructure utilization** cards, check the desired products in the settings. Two separate cards can be used to compare products, each with its own title.

### Selecting counters

The **Support**, **Incidents**, **Interventions**, and **My resources** cards offer a list of counters to check. For resources, expand the product to choose each counter, or use the product's checkbox to select the group. For example, one card can display VMware virtual machines and another can display availability zones.

<img src={compteurs} alt="Resource counter selection, with VMware virtual machines and availability zones" style={{maxWidth: 380}} />

### Filtering orders

In **My orders**, choose the **Open** or **Closed** status, the products to track, and the number of rows to display. Add two cards if you want to keep both views side by side. The **View all** link provides access to the full orders page.

<img src={commandes} alt="Order settings: height of 4, 6, or 10 rows, density, and open or closed status" style={{maxWidth: 380}} />

### Viewing activities

Choose **All** or **Failures only** in the settings, then 4, 6, or 10 rows depending on the desired space.

<img src={activite} alt="Last 24 hours activity card settings: height, density, and failures filter" style={{maxWidth: 380}} />

When the card is set to **All**, the **All**, **Failures**, and **In progress** filters allow you to choose the listed activities. Click on an activity to view its details.

The scope is that of your permissions on the activity log. When it is limited to your operations, the card displays **Your activities only**. For a broader history, use the [Logs](./console_quickstart.md#logging---activity-tracking) page.

### Organization examples

- **Operations**: a tab with critical alerts at full width, failed activities, and scheduled interventions.
- **Capacity**: a tab grouping quotas, infrastructure utilization, and resource counters, with one card per product if needed.
- **Cost and request tracking**: a tab with 12-month consumption history, open orders, and tickets awaiting a response.

These examples are composed with the cards available for your user. They are not templates to import: add the cards and their filters from the catalog.

## Saving and retrieving your layout

The layout, tabs, and card settings are specific to **your user and the selected tenant**. They are saved automatically during customization. After making your changes, click **Done** and verify the message confirming the save.

A saved layout can be retrieved with the same account on the same tenant from another browser or device. Other users retain their own layout. Each tenant has its own settings.

:::warning[If saving fails]
A message indicates that the changes could not be saved and are, for now, only retained in this browser. They are then not guaranteed on another device. If the dashboard is reported as too large, remove a few cards or counters.
:::

On the next opening, the Console attempts to restore the changes retained locally. If another layout has been saved in the meantime on another device, it replaces the unsaved local changes; a message informs you of this.

## Reverting to the initial layout

In **Customize** mode, click **Reset**. This action restores the initial layout and its cards, according to your access, by replacing your custom tabs and settings. The **Cancel** button in the confirmation message allows you to return to the previous layout as long as this message is displayed.

## Understanding an empty state or an error

| Message or situation | Possible action |
| --- | --- |
| A card does not appear in the catalog. | Check the products enabled on the tenant and your permissions with its administrator. |
| **Nothing to display** in a card. | Open its settings and select the information to present. |
| No activity, order, or alert. | Check the period, status, and filters chosen. An empty result is distinct from a loading error. |
| Data could not be loaded. | Use the card's retry button, when offered, or **Refresh** at the top of the page. |
| **Your dashboard is empty**. | Click **Customize** to add cards or reset the layout. |

If an error persists, [contact support](./console_quickstart.md#technical-support-access) specifying the affected card and the displayed message.
