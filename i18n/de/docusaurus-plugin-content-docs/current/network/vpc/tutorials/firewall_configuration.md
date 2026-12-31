---
title: Datenflüsse mit der Firewall filtern
---
import vpcFirewallNewService from '@site/docs/network/vpc/images/vpc_firewall_new_service.png'
import vpcFirewallNewGroup from '@site/docs/network/vpc/images/vpc_firewall_new_group.png'
import vpcFirewallNewPolicySources from '@site/docs/network/vpc/images/vpc_firewall_new_policy_sources.png'
import vpcFirewallNewPolicySummary from '@site/docs/network/vpc/images/vpc_firewall_new_policy_summary.png'
import vpcFirewallPolicies from '@site/docs/network/vpc/images/vpc_firewall_policies.png'
import vpcFirewallMap from '@site/docs/network/vpc/images/vpc_firewall_map.png'
import vpcFirewallActivateModal from '@site/docs/network/vpc/images/vpc_firewall_activate_modal.png'
import vpcFirewallIpStatus from '@site/docs/network/vpc/images/vpc_firewall_ip_status.png'
import vpcFirewallPolicyActions from '@site/docs/network/vpc/images/vpc_firewall_policy_actions.png'

Dieses Tutorial richtet die Firewall eines VPC ein, der eine dreischichtige Anwendung hostet: aus dem Internet erreichbare Webserver, Anwendungsserver und eine Datenbank. Am Ende erhält jede Schicht nur die Datenflüsse, die sie benötigt.

Die Funktionsweise der Firewall ist unter [Firewall](../firewall.md) beschrieben.

## Voraussetzungen

* Ein VPC. Sein Gateway ist für die Aktivierung der Firewall nicht erforderlich: Es dient nur den Datenflüssen mit dem Internet. Dieses Tutorial verwendet es, um die Webserver aus dem Internet erreichbar zu machen, jeweils mit einer öffentlichen IP: siehe [Netzwerkkonfiguration der VM](./vm_configuration.md).
* Eine statische IP-Adresse, die für die Netzwerkschnittstelle jeder Maschine reserviert ist.
* Jede Schicht in ihrem eigenen privaten Netzwerk: Maschinen im selben privaten Netzwerk kommunizieren über ihre privaten Adressen immer miteinander.
* Die Rechte `vpc_firewall_read` und `vpc_firewall_write`.

## Zuzulassende Datenflüsse

| Quelle           | Ziel             | Dienste                             | Verwendung                           |
|------------------|------------------|-------------------------------------|--------------------------------------|
| **Internet**     | `web-frontend`   | `https` (tcp/443), `http` (tcp/80)  | Zugriff der Benutzer auf die Website |
| `web-frontend`   | `app-backend`    | `app-api` (tcp/8080)                | Aufrufe der Anwendungs-API           |
| `app-backend`    | `database`       | `postgresql` (tcp/5432)             | Zugriff auf die Datenbank            |
| **Entire VPC**   | **Internet**     | `https` (tcp/443)                   | Updates der Maschinen                |

Sobald die Firewall aktiviert ist, wird jeder andere Datenfluss zwischen privaten Netzwerken oder mit dem Internet blockiert: Die Webserver erreichen zum Beispiel die Datenbank nicht.

Die folgenden Schritte beschreiben den Datenfluss von `app-backend` nach `database`; die anderen Datenflüsse werden auf dieselbe Weise erstellt.

## Schritt 1: Dienst erstellen

Ein Dienst beschreibt ein Protokoll und seine Ports. Er ist allen VPC des Tenants gemeinsam: Prüfen Sie zuerst, ob er bereits existiert.

1. Wählen Sie im Navigationsmenü **Network** und dann **VPC**, und öffnen Sie den Tab **Firewall**.
2. Klicken Sie auf **New service**.
3. Geben Sie den Namen (`postgresql`), das Protokoll (`tcp`) und den Port (`5432`) ein. Mehrere Ports werden durch Kommas getrennt, ein Bereich wird `8000-8100` geschrieben; **All ports** deckt alle Ports des Protokolls ab.
4. Klicken Sie auf **Create**.

<img src={vpcFirewallNewService} alt="Erstellen eines Dienstes in der Konsole" />

:::tip
Das Anlegen eines Dienstes ist direkt im Assistenten zum Erstellen einer Policy verfügbar, im Schritt **Services**.
:::

## Schritt 2: Gruppe erstellen

Eine Gruppe fasst die statischen IP-Adressen der Maschinen zusammen, die dieselbe Rolle haben.

1. Öffnen Sie in der Detailansicht des VPC den Tab **Firewall** und dann die Ansicht **Groups**.
2. Klicken Sie auf **New group**.
3. Geben Sie den Namen (`database`) ein und wählen Sie die statischen IP-Adressen der Datenbankserver aus. Jede Adresse wird mit ihrem privaten Netzwerk angezeigt.
4. Bestätigen Sie die Erstellung.

<img src={vpcFirewallNewGroup} alt="Erstellen einer Gruppe in der Konsole" />

Erstellen Sie auf dieselbe Weise die Gruppen `web-frontend` und `app-backend`. Die Gruppen **Internet** und **Entire VPC** werden von der Plattform bereitgestellt.

## Schritt 3: Policy erstellen

1. Klicken Sie in der Ansicht **Policies** auf **New policy**.
2. Schritt **Sources**: Wählen Sie die Gruppe `app-backend`. **Add a group** fügt eine weitere Quelle hinzu; **New group** erstellt eine Gruppe, ohne den Assistenten zu verlassen.
   <img src={vpcFirewallNewPolicySources} alt="Assistent zum Erstellen einer Policy, Schritt Sources" />
3. Schritt **Destinations**: Wählen Sie die Gruppe `database`.
4. Schritt **Services**: Wählen Sie den Dienst `postgresql`.
5. Schritt **Summary**: Prüfen Sie die Richtung des Datenflusses. Die Option **Enable the policy as soon as it is created** ist standardmäßig angehakt; entfernen Sie das Häkchen, um die Policy vorzubereiten, ohne sie anzuwenden.
   <img src={vpcFirewallNewPolicySummary} alt="Assistent zum Erstellen einer Policy, Schritt Summary" />
6. Klicken Sie auf **Create the policy**.

Die Policy erlaubt `app-backend`, Verbindungen zu `database` aufzubauen, nicht umgekehrt. Die Antworten der Datenbank passieren ohne weitere Policy.

Eine Policy, deren Quelle und Ziel Maschinen im selben privaten Netzwerk haben, wird nicht angenommen: Diese Maschinen kommunizieren bereits über ihre privaten Adressen miteinander, ohne die Firewall zu durchlaufen.

Erstellen Sie anschließend die Policies der anderen Datenflüsse aus der Tabelle. Die Ansicht **Policies** listet sie mit ihren Diensten und ihrem Status auf: Solange die Firewall deaktiviert ist, hat eine aktivierte Policy den Status **Paused**.

<img src={vpcFirewallPolicies} alt="Liste der Firewall-Policies" />

## Schritt 4: Mit der Karte prüfen

Vor der Aktivierung zeigt die Ansicht **Map** die Datenflüsse, die zugelassen sein werden: Jede Gruppe erscheint dort mit ihren privaten Netzwerken, und jeder Pfeil stellt eine Policy dar.

<img src={vpcFirewallMap} alt="Ansicht Map der Firewall: die Gruppen und die Datenflüsse zwischen ihnen" />

Der Rahmen **In no group** fasst die Maschinen zusammen, die zu keiner Gruppe gehören: Nur die Policies mit **Entire VPC** betreffen sie.

## Schritt 5: Firewall aktivieren

1. Klicken Sie im Tab **Firewall** des VPC auf **Enable firewall**.
2. Das Bestätigungsfenster beschreibt die Wirkung der Aktivierung:
   * die in ihrem privaten Netzwerk isolierten Maschinen, für die keine Policy einen Datenfluss öffnet;
   * die aus dem Internet nicht erreichbaren öffentlichen IPs, da keine Policy den Eingang zu ihnen zulässt;
   * die wirkungslosen Policies.
   <img src={vpcFirewallActivateModal} alt="Bestätigungsdialog für die Aktivierung der Firewall" />
3. Wenn diese Bilanz Ihrer Absicht entspricht, bestätigen Sie mit **Enable firewall**. Andernfalls brechen Sie ab und ergänzen die Policies.

Nach Abschluss der Aktivierung ist die Firewall des VPC **Enabled**, und die Policies mit dem Status **Paused** wechseln in den Status **Enabled**.

## Schritt 6: Zustand einer Maschine prüfen

Klappen Sie im Tab **Private networks** des VPC ein Netzwerk auf: Die Spalte **Firewall** zeigt an, ob jede statische IP-Adresse **Allowed** oder **Blocked** ist. Klicken Sie auf den Zustand, um die Details anzuzeigen: die Ursache einer Blockierung, die möglichen Datenflüsse mit dem Internet und mit den anderen privaten Netzwerken, die Gruppen der Adresse und die Aktionen zur Abhilfe, etwa **Add to a group** oder **Write a policy**.

<img src={vpcFirewallIpStatus} alt="Firewall-Status einer statischen IP-Adresse" />

## Schritt 7: Policy bearbeiten oder deaktivieren

Das Menü **⋮** einer Policy bietet **Edit**, **Disable** und **Delete**. Eine deaktivierte Policy lässt nichts mehr zu, behält aber ihre Konfiguration: Dasselbe Menü bietet dann **Enable**.

<img src={vpcFirewallPolicyActions} alt="Aktionsmenü einer Policy" />

:::info
Das Deaktivieren oder Löschen einer Policy blockiert neue Verbindungen. Eine bereits aufgebaute Verbindung besteht fort, solange sie Verkehr überträgt.
:::
