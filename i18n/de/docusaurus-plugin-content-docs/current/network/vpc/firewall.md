---
title: Firewall
---
import vpcFirewallMap from '@site/docs/network/vpc/images/vpc_firewall_map.png'

## Übersicht

Die Firewall des VPC kontrolliert die Kommunikation zwischen Ihren privaten Netzwerken sowie zwischen Ihren Maschinen und dem Internet. Sie beschreiben die Datenflüsse, die Ihre Anwendungen benötigen: Sobald die Firewall aktiviert ist, wird alles andere blockiert.

Sie wird pro VPC im Tab **Firewall** der Konsole oder über die API konfiguriert, mit den Rechten `vpc_firewall_read` für das Lesen und `vpc_firewall_write` für Änderungen.

Für eine schrittweise Einrichtung folgen Sie dem Tutorial [Datenflüsse mit der Firewall filtern](./tutorials/firewall_configuration.md).

## Funktionsprinzip

* **Alles wird blockiert, außer dem, was Sie zulassen.** Eine Freigabe, Policy genannt, erlaubt Maschinen, für bestimmte Dienste Verbindungen zu anderen Maschinen aufzubauen. Die Antworten werden automatisch durchgelassen.
* **Maschinen im selben privaten Netzwerk kommunizieren über ihre privaten Adressen immer miteinander.** Die Firewall kontrolliert die Kommunikation zwischen privaten Netzwerken und mit dem Internet. Sie filtert auch eine Verbindung zur öffentlichen IP einer Maschine im selben privaten Netzwerk: Verwenden Sie stattdessen deren private Adresse. Um zwei Maschinen voneinander zu trennen, platzieren Sie sie in unterschiedlichen privaten Netzwerken.
* **Die Dienste des Gateways bleiben verfügbar**, unabhängig vom Zustand der Firewall: Adressvergabe (DHCP), Namensauflösung (DNS) über das Gateway und Ping des Gateways. Sobald die Firewall aktiviert ist, benötigt eine Maschine, die einen externen DNS-Server verwendet, für diesen Dienst eine Policy nach **Internet**: DNS (TCP und UDP, Port 53).

## Dienste, Gruppen und Policies

| Objekt        | Beantwortet die Frage | Beispiel |
|---------------|-----------------------|----------|
| **Dienst**    | Welcher Verkehr?      | `https`: TCP, Port 443 |
| **Gruppe**    | Welche Maschinen?     | `web-frontend`: die Webserver |
| **Policy**    | Wer darf wen erreichen und für welchen Verkehr? | `web-frontend` nach `app-backend`, für `app-api` |

### Dienste

Ein Dienst legt ein Protokoll fest (TCP, UDP, ICMP …) sowie bei TCP und UDP einen Port, einen Portbereich oder alle Ports.

Dienste sind allen VPC des Tenants gemeinsam: Ein Dienst wird einmal erstellt und lässt sich überall wiederverwenden. Eine Änderung des Dienstes gilt für alle Policies, die ihn verwenden. Die Dienste verwalten Sie im Tab **Firewall** der VPC-Liste oder direkt im Assistenten zum Erstellen einer Policy.

### Gruppen

Eine Gruppe fasst Maschinen zusammen, die dieselbe Rolle haben, und zwar über die statische IP-Adresse, die für ihre Netzwerkschnittstelle reserviert ist. Eine Gruppe kann Maschinen aus mehreren privaten Netzwerken umfassen, und eine Maschine kann mehreren Gruppen angehören. Nur statische IP-Adressen des VPC können Mitglied sein: Eine Gruppe bezeichnet nie eine Adresse oder einen Bereich außerhalb des VPC.

Jeder VPC verfügt außerdem über zwei von der Plattform bereitgestellte Gruppen:

| Gruppe | Bezeichnet |
|---|---|
| **Internet** | Alles außerhalb des VPC. |
| **Entire VPC** | Alle Maschinen, die im VPC eine reservierte statische IP-Adresse haben, einschließlich der später hinzugefügten. |

Eine Maschine ohne reservierte statische IP-Adresse gehört keiner Gruppe an, auch nicht **Entire VPC**: Sobald die Firewall aktiviert ist, kommuniziert sie nur noch mit den Maschinen ihres privaten Netzwerks und mit den Diensten des Gateways.

### Policies

Eine Policy erlaubt Quellgruppen, für einen oder mehrere Dienste Verbindungen zu Zielgruppen aufzubauen. Die Richtung ist entscheidend: Eine Policy von `app-backend` nach `database` erlaubt der Datenbank nicht, eine Verbindung zu den Anwendungsservern aufzubauen.

Einige häufige Anforderungen:

| Anforderung | Quelle | Ziel |
|---|---|---|
| Allen Maschinen Zugang zum Internet geben | **Entire VPC** | **Internet** |
| Eine Website im Internet veröffentlichen | **Internet** | Die Gruppe der Webserver |
| Einen Datenfluss zwischen zwei Schichten einer Anwendung öffnen | Die aufrufende Gruppe | Die aufgerufene Gruppe |
| Alle privaten Netzwerke des VPC miteinander kommunizieren lassen | **Entire VPC** | **Entire VPC** |

Einige Kombinationen sind nicht möglich:

* **Internet** und **Entire VPC** stehen allein auf ihrer Seite der Policy, und **Entire VPC** lässt sich nur mit **Internet** oder mit sich selbst kombinieren.
* Eine Quelle und ein Ziel dürfen keine Maschinen im selben privaten Netzwerk haben: Diese Maschinen kommunizieren bereits über ihre privaten Adressen miteinander, ohne die Firewall zu durchlaufen.

Eine Policy lässt sich deaktivieren, ohne sie zu löschen: Sie lässt dann nichts mehr zu und kann unverändert wieder aktiviert werden. Das Deaktivieren oder Löschen einer Policy blockiert neue Verbindungen; eine bereits aufgebaute Verbindung besteht fort, solange sie Verkehr überträgt.

## Datenflüsse mit dem Internet

Datenflüsse mit dem Internet laufen über das Gateway des VPC, das aktiviert sein muss.

* **Eingehend**: Nur Maschinen mit einer öffentlichen IP (Floating IP) sind aus dem Internet erreichbar. Die Konsole weist auf eine Policy von **Internet** zu Maschinen ohne öffentliche IP hin, und die aus dem Internet erreichbaren Gruppen tragen den Hinweis **Open to the internet**.
* **Ausgehend**: Sobald die Firewall aktiviert ist, erfordert auch der Internetzugang eine Policy nach **Internet**. Zum Beispiel ermöglicht **Entire VPC** nach **Internet** für `https` allen Maschinen, ihre Updates herunterzuladen.

Welche IP-Adresse ein entfernter Dienst sieht, ist in der [FAQ](./faq.md#wie-greifen-meine-maschinen-auf-das-internet-zu) beschrieben.

## Aktivierung

Bereiten Sie Ihre Policies vor, bevor Sie die Firewall aktivieren: Solange sie deaktiviert ist, wird nichts blockiert, und die Ansicht **Map** der Konsole zeigt die Datenflüsse, die Ihre Policies zulassen werden.

<img src={vpcFirewallMap} alt="Ansicht Map der Firewall: die Gruppen und die Datenflüsse zwischen ihnen" />

Bevor Sie die Aktivierung bestätigen, zieht die Konsole Bilanz: die Maschinen, die in ihrem privaten Netzwerk isoliert würden, die öffentlichen IPs, die aus dem Internet nicht mehr erreichbar wären, und die wirkungslosen Policies.

:::warning[Policies vor der Aktivierung vorbereiten]
Wird die Firewall ohne Policy aktiviert, blockiert sie die gesamte Kommunikation zwischen privaten Netzwerken und mit dem Internet, einschließlich des Internetzugangs. Erstellen Sie vor der Aktivierung die Policies, die Ihre Maschinen benötigen, insbesondere für:

* den administrativen Zugriff (SSH, RDP);
* die Namensauflösung, wenn Ihre Maschinen externe DNS-Server verwenden;
* Updates und Monitoring;
* die Datenflüsse Ihrer Anwendungen.
:::

Die Filterung beginnt bereits mit dem Start der Aktivierung und kann bis zum Abschluss der Deaktivierung andauern. Wird einer der beiden Vorgänge nicht abgeschlossen, starten Sie ihn erneut, um ihn zu beenden, oder starten Sie den umgekehrten Vorgang, um darauf zu verzichten.

## Status

### Status einer Policy

| Status | Bedeutung |
|---|---|
| **Enabled** | Die Policy wird angewendet. |
| **Paused** | Die Policy ist aktiviert, aber die Firewall des VPC ist deaktiviert: Die Policy wird bei der Aktivierung der Firewall angewendet. |
| **Disabled** | Die Policy lässt nichts zu. |
| **Ineffective** | Neben dem Status angezeigt: Die Policy lässt faktisch keinen Datenfluss zu, zum Beispiel weil eine ihrer Gruppen leer ist. Der Grund erscheint, wenn Sie mit der Maus darüberfahren. |

### Status einer Maschine

Bei aktivierter Firewall zeigt die Spalte **Firewall** für jede Maschine an, ob sie **Allowed** oder **Blocked** ist: in der Liste der IP-Adressen eines privaten Netzwerks und in den Netzwerkadaptern der virtuellen Maschinen. Eine blockierte Maschine kommuniziert nur noch mit den Maschinen ihres privaten Netzwerks und mit den Diensten des Gateways.

Die Details des Zustands zeigen die möglichen Datenflüsse mit dem Internet und mit den anderen privaten Netzwerken. Für eine blockierte Maschine nennen sie die Ursache und schlagen eine Aktion zur Abhilfe vor, etwa das Hinzufügen zu einer Gruppe. Eine Maschine ist blockiert, wenn:

* keine Policy ihre Gruppen verwendet;
* alle Policies, die ihre Gruppen verwenden, deaktiviert sind;
* sie nur von Datenflüssen aus dem Internet betroffen ist, aber keine öffentliche IP hat;
* die Policies, die ihre Gruppen verwenden, wirkungslos sind, zum Beispiel weil die Gruppe auf der Gegenseite leer ist.

Dieser Status beschreibt, was die Konfiguration vorsieht, nicht den tatsächlich beobachteten Verkehr.

## Firewall per API konfigurieren

Die Vorgänge der Konsole sind über die API verfügbar, die im [API-Portal](../../console/api.md#zugriff-auf-das-api-portal) der Konsole beschrieben ist.

## Verantwortlichkeiten

Die Definition der Policies liegt in der Verantwortung des Kunden. Die Aufteilung der Verantwortlichkeiten ist in der [Verantwortlichkeitsmatrix (RACI) VPC](../../contractual/network/raci_vpc.md) beschrieben.
