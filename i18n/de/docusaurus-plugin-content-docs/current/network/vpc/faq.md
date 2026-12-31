---
title: Häufig gestellte Fragen
---

## Was ist der Unterschied zwischen den Typen Dedicated und Mutualized?

Der Typ bezeichnet die Infrastruktur, die die Instanzen des VPC hostet (Router, Gateway). Beim Typ **Dedicated** werden sie auf Ihrer IaaS OpenSource-Infrastruktur bereitgestellt: Dieser Typ erfordert ein Abonnement des Angebots IaaS OpenSource und mindestens eine OpenIaaS-Verfügbarkeitszone. Beim Typ **Mutualized** werden sie auf der gemeinsam genutzten Infrastruktur von Cloud Temple gehostet. In beiden Fällen gehört ein VPC zu einem einzigen Tenant. Siehe [Bereitstellungsmodi](./concepts.md#bereitstellungsmodi).

## Wie viele VPC und private Netzwerke kann ich erstellen?

8 VPC pro Tenant und 16 private Netzwerke pro VPC. Siehe [Grenzen](./concepts.md#grenzen).

## Welche Adressbereiche kann ich für ein privates Netzwerk verwenden?

Einen privaten IPv4-Bereich gemäß RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) mit einer Größe von `/24` oder größer. Die privaten Netzwerke eines VPC dürfen sich nicht überschneiden.

## Warum beginnen die Adressen meiner Maschinen bei .10?

In jedem privaten Netzwerk beginnen die den Maschinen zuweisbaren Adressen bei der Netzwerkadresse + 10 (`192.168.1.10` für `192.168.1.0/24`). Die vorhergehenden Adressen sind für den VPC reserviert: Das Gateway verwendet die erste (`192.168.1.1`).

## Welche Maschinen kann ich an ein privates Netzwerk des VPC anbinden?

Virtuelle Maschinen von IaaS OpenSource, IaaS VMware und VM Instances. Für eine virtuelle Maschine von IaaS OpenSource oder IaaS VMware siehe das Tutorial [Netzwerkkonfiguration der VM](./tutorials/vm_configuration.md).

## Meine Maschine erhält ihre reservierte IP-Adresse nicht: Was ist zu prüfen?

Zwei Punkte:

- Die Netzwerkschnittstelle des Betriebssystems der Maschine muss im **DHCP**-Modus konfiguriert sein: Der DHCP-Dienst des VPC weist ihr die reservierte Adresse zu.
- Die reservierte IP-Adresse muss der MAC-Adresse dieser Netzwerkschnittstelle zugeordnet sein.

## Können die Maschinen zweier privater Netzwerke desselben VPC miteinander kommunizieren?

Ja. Der VPC routet den Verkehr zwischen seinen privaten Netzwerken, ohne Konfiguration. Bei aktivierter Firewall des VPC passieren nur die von ihren Policies zugelassenen Datenflüsse.

## Wie greifen meine Maschinen auf das Internet zu?

Über das Gateway des VPC, sobald es aktiviert ist: Die Aktivierung ist unter [Erste Schritte mit VPC](./quickstart.md) beschrieben. Welche Adresse der entfernte Dienst sieht, hängt von der Maschine ab:

- ohne Floating IP ist es die öffentliche IP-Adresse des VPC;
- mit einer Floating IP, die ihrer privaten IP-Adresse zugeordnet ist, ist es diese Floating IP.

Diese Adresse muss ein Partner freigeben, der eingehende Verbindungen filtert.

## Wie mache ich eine Maschine aus dem Internet erreichbar?

Aktivieren Sie das Gateway des VPC und ordnen Sie anschließend der privaten IP-Adresse der Maschine eine öffentliche IP (Floating IP) zu: Die Adressübersetzung erfolgt automatisch. Eine öffentliche IP wird jeweils nur einer einzigen privaten IP-Adresse zugeordnet. Solange die Firewall des VPC deaktiviert ist, erreichen alle eingehenden Verbindungen zur öffentlichen IP die Maschine, unabhängig vom Port: Beschränken Sie sie vor der Zuordnung mit der [Firewall des VPC](./firewall.md) oder der Firewall der Maschine auf die Dienste, die Sie veröffentlichen möchten. Siehe das Tutorial [Netzwerkkonfiguration der VM](./tutorials/vm_configuration.md).

## Wie lege ich das Reverse DNS (PTR) einer öffentlichen IP-Adresse fest?

Wählen Sie im Tab **Public IPs** des VPC im Aktionsmenü der IP **Edit** und füllen Sie dann das Feld **PTR record** aus. Eine nicht zugeordnete öffentliche IP finden Sie in der Liste **Public IPs** an der Wurzel des VPC-Menüs. Cloud Temple prüft nicht, ob dieser Name auf die Adresse verweist: Legen Sie auch den passenden A-Eintrag in Ihrer DNS-Zone an. Die Veröffentlichung des PTR-Eintrags kann bis zu einer Stunde dauern: Prüfen Sie sie mit `dig -x <öffentliche IP>`. Siehe [PTR-Eintrag einer öffentlichen IP-Adresse](./tutorials/vm_configuration.md#3-ptr-eintrag-einer-öffentlichen-ip-adresse-optional).

## Wie gebe ich einen Pool frei, der einen Knoten des VPC hostet?

Beim Typ **Dedicated** werden die Knoten des VPC (seine Router und sein Gateway) auf Ihren IaaS OpenSource-Pools bereitgestellt. Bestimmte Vorgänge an einem Pool, etwa der Neustart seines Master-Hosts oder das Versetzen seines letzten verfügbaren Block Storage in den Wartungsmodus, schlagen fehl, solange er einen davon hostet: Migrieren Sie den Knoten zuerst auf einen anderen Pool. Siehe [Einen Knoten des VPC migrieren](./tutorials/node_migration.md).

## Wie konfiguriere ich die Firewall des VPC?

Im Tab **Firewall** des VPC in der Konsole oder über die API: Dort definieren Sie IP-Adressgruppen, Dienste und die Policies, die die Datenflüsse zwischen diesen Gruppen zulassen. Siehe [Firewall](./firewall.md) und das Tutorial [Datenflüsse mit der Firewall filtern](./tutorials/firewall_configuration.md).

## Meine Maschinen erreichen das Internet seit der Aktivierung der Firewall nicht mehr: Warum?

Sobald die Firewall aktiviert ist, lehnt sie auch die ausgehenden Datenflüsse ab. Erstellen Sie eine Policy, deren Ziel die Gruppe **Internet** ist, für die benötigten Dienste: zum Beispiel **Entire VPC** nach **Internet** für `https`. Siehe [Datenflüsse mit dem Internet](./firewall.md#datenflüsse-mit-dem-internet).

## Filtert die Firewall die Datenflüsse innerhalb eines privaten Netzwerks?

Nicht zwischen privaten Adressen: Diese Datenflüsse durchlaufen die Firewall nicht. Eine Verbindung zur öffentlichen IP einer Maschine im selben privaten Netzwerk läuft dagegen über das Gateway des VPC: Sobald die Firewall aktiviert ist, blockiert sie diese Verbindung standardmäßig. Verwenden Sie innerhalb eines privaten Netzwerks daher die private Adresse. Eine feinere Segmentierung liegt in der Verantwortung des Kunden (Firewall der Maschinen oder dedizierte Sicherheitsausrüstung). Siehe die [Verantwortlichkeitsmatrix (RACI) VPC](../../contractual/network/raci_vpc.md).

## Bietet der VPC Peering zwischen VPC, ein VPN, IPv6 oder statische Routen?

Derzeit nicht. Verfolgen Sie die Entwicklung des Produkts auf der [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3AVPC).
