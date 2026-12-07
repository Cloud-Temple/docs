---
title: Firewall
---
import vpcFirewallMap from '@site/docs/network/vpc/images/vpc_firewall_map.png'

## Übersicht

Die Firewall des VPC filtert die Datenflüsse, die den Router des VPC durchlaufen: zwischen seinen privaten Netzwerken sowie zwischen dem VPC und dem Internet. Sobald sie aktiviert ist, lehnt sie jeden Datenfluss ab, den keine Policy zulässt. Sie wird pro VPC konfiguriert, in der Cloud Temple-Konsole oder über die API.

## Funktionsprinzip

* **Alles wird abgelehnt, außer dem, was eine Policy zulässt.** Eine Policy erlaubt den Aufbau von Verbindungen von ihren Quellen zu ihren Zielen, für ihre Dienste. Die Antworten auf eine zugelassene Verbindung passieren ohne zusätzliche Regel.
* **Die Firewall filtert den gerouteten Verkehr.** Der Verkehr zwischen zwei Maschinen desselben privaten Netzwerks läuft nicht über den Router: Er wird nie gefiltert. Um zwei Maschinen voneinander zu trennen, platzieren Sie sie in unterschiedlichen privaten Netzwerken.
* **Die Dienste des Routers bleiben erreichbar.** DHCP, DNS, NTP und der Ping des Gateways antworten den Maschinen unabhängig vom Zustand der Firewall.

## Objekte der Firewall

| Objekt        | Geltungsbereich | Rolle |
|---------------|-----------------|-------|
| **Dienst**    | Tenant          | Ein Protokoll und, für TCP und UDP, Ports. Ein Dienst lässt sich in allen VPC des Tenants wiederverwenden. |
| **Gruppe**    | VPC             | Eine Menge statischer IP-Adressen des VPC, die zu mehreren privaten Netzwerken gehören können. |
| **Policy**    | VPC             | Eine Freigabe: Quellgruppen zu Zielgruppen, für einen oder mehrere Dienste. |

### Dienste

* Das Protokoll ist ein IANA-Schlüsselwort in Kleinbuchstaben (`tcp`, `udp`, `icmp`, `gre`, `esp` …) oder `tcp_udp`, das TCP und UDP abdeckt. Das Schlüsselwort entspricht nicht immer dem gängigen Namen: OSPF wird `ospfigp` geschrieben. Die Konsole bietet die Liste der akzeptierten Protokolle an.
* Ports werden nur für `tcp`, `udp` und `tcp_udp` angegeben: ein Port (`443`), ein Bereich (`8000-8100`) oder eine Liste aus beidem (`443,8000-8100`), mit höchstens 16 Elementen und ohne Überschneidung. Ohne Port deckt der Dienst alle Ports des Protokolls ab.
* Ein Dienst lässt sich jederzeit ändern: Die Änderung gilt für alle VPC, deren Policies ihn verwenden. Ein Dienst, den eine Policy verwendet, kann nicht gelöscht werden.

Die Dienste werden im Tab **Firewall** der VPC-Liste verwaltet, da sie allen VPC des Tenants gemeinsam sind. Auch im Assistenten zum Erstellen einer Policy lässt sich ein Dienst erstellen.

### Gruppen

* Ein Gruppenmitglied ist eine statische IP-Adresse eines privaten Netzwerks des VPC: Eine Maschine gehört über die IP-Adresse dazu, die für ihre Netzwerkschnittstelle reserviert ist.
* Eine Gruppe, die eine Policy verwendet, kann nicht gelöscht werden. Ein Mitglied lässt sich jederzeit entfernen: Dadurch können die zugelassenen Datenflüsse nur eingeschränkt werden.

Jeder VPC verfügt über zwei von der Plattform bereitgestellte Gruppen, die weder geändert noch gelöscht werden können:

| Gruppe | Bezeichnet |
|---|---|
| **Internet** | Alles außerhalb des VPC. |
| **Entire VPC** | Alle statischen IP-Adressen des VPC, einschließlich derer, die nach der Policy erstellt wurden. |

### Policies

Eine Policy lässt jeden ihrer Dienste zu, von jeder ihrer Quellen zu jedem ihrer Ziele. Sie kann deaktiviert werden, ohne gelöscht zu werden: Sie lässt dann nichts mehr zu und behält ihre Konfiguration.

Kombinationsregeln:

* **Internet** und **Entire VPC** stehen allein auf ihrer Seite der Policy.
* **Entire VPC** lässt sich nur mit **Internet** oder mit sich selbst kombinieren:
  * **Entire VPC** nach **Internet**: Ausgang ins Internet für alle Maschinen des VPC;
  * **Internet** nach **Entire VPC**: Eingang zu allen Maschinen des VPC, die eine öffentliche IP haben;
  * **Entire VPC** nach **Entire VPC**: Datenflüsse zwischen allen privaten Netzwerken des VPC.
* Dieselbe Gruppe kann nicht gleichzeitig Quelle und Ziel sein, außer **Entire VPC**.
* Eine Quelle und ein Ziel dürfen keine Mitglieder im selben privaten Netzwerk haben: Dieser Verkehr läuft nicht über den Router, die Regel würde nie greifen. Diese Prüfung gilt auch für das Hinzufügen eines Mitglieds zu einer Gruppe, die bereits von einer Policy verwendet wird.

## Datenflüsse mit dem Internet

* **Eingehend**: Eine Policy, deren Quelle **Internet** ist, erreicht nur die Zielmitglieder, die eine öffentliche IP (Floating IP) haben. Die anderen sind aus dem Internet nicht erreichbar: Die Konsole weist bei der Erstellung der Policy darauf hin, und die betroffenen Gruppen tragen den Hinweis **Open to the internet**.
* **Ausgehend**: Sobald die Firewall aktiviert ist, erfordert auch der Ausgang ins Internet eine Policy, deren Ziel **Internet** ist. Zum Beispiel ermöglicht **Entire VPC** nach **Internet** für `https` allen Maschinen, ihre Updates herunterzuladen.

Welche IP-Adresse ein entfernter Dienst sieht, ist in der [FAQ](./faq.md#wie-greifen-meine-maschinen-auf-das-internet-zu) beschrieben.

## Aktivierung

Die Firewall wird pro VPC aktiviert und deaktiviert. Die Policies lassen sich vor der Aktivierung vorbereiten: Solange die Firewall deaktiviert ist, filtern sie nichts, und die Ansicht **Map** der Konsole zeigt die Datenflüsse, die nach der Aktivierung der Firewall zugelassen sein werden.

<img src={vpcFirewallMap} />

Vor der Bestätigung der Aktivierung zeigt die Konsole die Maschinen an, die in ihrem privaten Netzwerk isoliert würden, die öffentlichen IPs, die aus dem Internet nicht mehr erreichbar wären, und die wirkungslosen Policies.

:::warning[Policies vor der Aktivierung vorbereiten]
Ohne Policy aktiviert, lehnt die Firewall alle gerouteten Datenflüsse ab, einschließlich des Ausgangs ins Internet. Erstellen Sie zuerst die Policies, die Ihre Anwendungen benötigen.
:::

Aktivierung und Deaktivierung gelten für alle Instanzen des VPC:

* während der Aktivierung filtert der VPC bereits, als wäre die Firewall aktiviert;
* während der Deaktivierung kann die Filterung noch greifen;
* wird der Vorgang nicht auf allen Instanzen abgeschlossen, bleibt der VPC in diesem Zwischenzustand: Starten Sie den Vorgang erneut, um ihn abzuschließen, oder den umgekehrten Vorgang, um darauf zu verzichten.

## Status

### Status einer Policy

| Status | Bedeutung |
|---|---|
| **Enabled** | Die Policy wird angewendet. |
| **Paused** | Die Policy ist aktiviert, aber die Firewall des VPC ist deaktiviert: Die Policy wird bei der Aktivierung der Firewall angewendet. |
| **Disabled** | Die Policy lässt nichts zu. |
| **Ineffective** | Neben dem Status angezeigt: Die Policy erzeugt keine Regel, zum Beispiel weil eine ihrer Gruppen leer ist. Der Grund erscheint, wenn Sie mit der Maus darüberfahren. |

### Status einer Maschine

Bei aktivierter Firewall zeigt eine Spalte **Firewall** an, ob jede statische IP-Adresse **Allowed** oder **Blocked** ist: in den Netzwerkadaptern der virtuellen Maschinen und in der Liste der IP-Adressen eines privaten Netzwerks. Eine blockierte Maschine ist in ihrem privaten Netzwerk isoliert. Die Details des Zustands nennen die Ursache einer Blockierung sowie die möglichen Datenflüsse mit dem Internet und mit den anderen privaten Netzwerken und schlagen eine Abhilfe vor, etwa das Hinzufügen zu einer Gruppe.

Die API liefert diesen Status für jede statische IP-Adresse, mit der ersten Ursache einer Ablehnung:

| Ursache | Bedeutung |
|---|---|
| `not_a_group_member` | Die Adresse gehört zu keiner Gruppe. Da jede Adresse Mitglied von **Entire VPC** ist, weist diese Ursache auf eine Anomalie hin: Wenden Sie sich an den Support. |
| `groups_have_no_policy` | Keine Policy verwendet die Gruppen dieser Adresse. |
| `policies_disabled` | Alle Policies, die ihre Gruppen verwenden, sind deaktiviert. |
| `floating_ip_missing` | Die Adresse ist das Ziel einer Policy, deren Quelle **Internet** ist, hat aber keine öffentliche IP. |
| `policies_have_no_effect` | Die Policies, die ihre Gruppen verwenden, erzeugen keine Regel, zum Beispiel weil die Gruppe auf der Gegenseite leer ist. |

Dieser Status beschreibt, was die Konfiguration vorsieht, nicht den tatsächlich beobachteten Verkehr.

## Gut zu wissen

* **Bestehende Verbindungen überdauern den Widerruf.** Das Löschen oder Deaktivieren einer Policy lehnt neue Verbindungen ab, eine bereits geöffnete Verbindung besteht jedoch fort, solange sie Verkehr überträgt.
* **Gleichzeitige Änderungen über die API.** Die Änderung einer Policy ist nicht gegen gleichzeitige Schreibvorgänge geschützt: Der letzte Schreibvorgang setzt sich durch. Lesen Sie die Policy unmittelbar vor der Änderung erneut.

## Firewall per API konfigurieren

Die Vorgänge der Firewall sind im [API-Portal](../../console/api.md#zugriff-auf-das-api-portal) der Konsole beschrieben. Sie erfordern die Rechte `vpc_firewall_read` für das Lesen und `vpc_firewall_write` für Änderungen, Aktivierung inbegriffen. Die folgenden Pfade gehören zum Modul `vpc`: zum Beispiel `https://shiva.cloud-temple.com/api/vpc/v1/firewall/services`.

| Ressource | Pfad |
|---|---|
| Dienste des Tenants | `/v1/firewall/services` |
| Akzeptierte Protokolle | `/v1/firewall/protocols` |
| Gruppen und Mitglieder | `/v1/vpc/{vpcId}/firewall/groups` |
| Policies | `/v1/vpc/{vpcId}/firewall/policies` |
| Aktivierung | `/v1/vpc/{vpcId}/firewall/secure_mode` |
| Status der IP-Adressen | `/v1/vpc/{vpcId}/firewall/static_ips` |

In der API heißen die von der Plattform bereitgestellten Gruppen `INTERNET` und `VPC`. Die Änderungen sind asynchron: Sie geben eine [Aktivität](../../console/api.md#die-aktivitäten) zurück, deren Endzustand das Ergebnis oder die Ursache einer Ablehnung angibt.

## Verantwortlichkeiten

Die Definition der Policies liegt in der Verantwortung des Kunden. Die Aufteilung der Verantwortlichkeiten ist in der [Verantwortlichkeitsmatrix (RACI) VPC](../../contractual/network/raci_vpc.md) beschrieben.
