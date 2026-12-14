---
title: Konzepte
---

<a id="concepts-vpc"></a>
<a id="définition-et-positionnement"></a>

## Einführung

Der **VPC (Virtual Private Cloud)** ist ein verwalteter Netzwerkdienst, mit dem sich isolierte, sichere und über die Cloud Temple-Konsole steuerbare private Netzwerke erstellen lassen. Er bietet ein Cloud-native-Erlebnis: Die Konfiguration von Netzwerk und Sicherheit ist automatisiert, ohne dass Netzwerkgeräte installiert oder verwaltet werden müssen.

Die privaten Netzwerke des VPC verbinden die Dienste **IaaS OpenSource**, **IaaS VMware** und **VM Instances** miteinander.

### VPC vs Private Backbone

Es werden zwei Netzwerk-Nutzungsmodelle angeboten:

* **Private Backbone (historisches Angebot)**:
  * ideal für Experten, die maximale Autonomie und spezifische Netzwerkkonfigurationen (erweitertes L2) suchen;
  * erfordert die manuelle Installation und Verwaltung von Sicherheitsgeräten (Firewalls, Router);
  * manuelle Verwaltung des Adressplans.

* **VPC**:
  * konzipiert für ein Cloud-natives und automatisiertes Erlebnis;
  * integrierte Sicherheit (Gateway, Filterung, NAT) ohne Verwaltung von Drittanbietergeräten;
  * verwalteter, hochverfügbarer Dienst;
  * ideal für moderne Projekte, DevOps und das Hosting von Webanwendungen.

<a id="cas-dusage"></a>

### Zielgruppen und Anwendungsfälle

* **Hosting kritischer Anwendungen**, das eine starke Isolierung erfordert.
* **Multi-Projekt-Segmentierung** (Produktion, Vorproduktion, Entwicklung).
* **Testumgebungen**, kurzlebig und isoliert.
* **Souveräne Netzwerkgrundlagen** für sensible Daten.

## Vorteile

| Vorteil                     | Beschreibung                                                                                |
|-----------------------------|---------------------------------------------------------------------------------------------|
| Hochverfügbarkeit           | Die Datenebene ist für eine Verfügbarkeit von 99,99 % ausgelegt.                            |
| Multi-Zonen ohne Neukonfiguration | Ein einziger Adressplan erstreckt sich über mehrere Verfügbarkeitszonen, ohne IP-Neukonfiguration. |
| Integrierte Sicherheit      | Gateway, Filterung und NAT sind enthalten, ohne zu verwaltende Netzwerkgeräte.              |
| Einheitliche Steuerung      | Verwaltung über die Konsole oder per API.                                                   |
| Souveränität                | SecNumCloud-qualifizierter Dienst.                                                          |

<a id="fonctionnalités-principales"></a>

## Funktionen

| Funktion                      | Beschreibung                                                                |
|-------------------------------|-----------------------------------------------------------------------------|
| **Regionale private Netzwerke** | Multi-AZ-Bereitstellung und transparente L2-Ausbreitung.                  |
| **Private Networks**          | Segmentierte Netzwerke, an die sich die Maschinen von IaaS OpenSource, IaaS VMware und VM Instances anbinden. |
| **Natives Routing**           | Routing zwischen den privaten Netzwerken desselben VPC, ohne Konfiguration. Bei aktivierter Firewall passieren nur die zugelassenen Flüsse. |
| **IPAM & DHCP**               | Reservierung der privaten IP-Adressen pro MAC-Adresse, die den Maschinen per DHCP zugewiesen werden. |
| **Internetzugang**            | Ausgang ins Internet, sobald das Gateway aktiviert ist: über die Floating IP der Maschine, sofern sie eine hat, andernfalls über die öffentliche IP-Adresse des VPC. |
| **Floating IPs**              | Öffentliche IP-Adresse, die einer privaten IP-Adresse zugeordnet ist, um eine Maschine im Internet zu exponieren (1:1-Adressübersetzung). |
| **Reverse DNS (PTR)**         | Anpassbarer PTR-Eintrag für jede Floating IP, in der Konsole und über die API: siehe [Netzwerkkonfiguration der VM](./tutorials/vm_configuration.md#3-ptr-eintrag-einer-öffentlichen-ip-adresse-optional). |
| **Firewall**                  | Filterung der Flüsse zwischen den privaten Netzwerken sowie mit dem Internet, anhand von Adressgruppen und Diensten. In der Konsole und über die API konfigurierbar: siehe [Firewall](./firewall.md). |

### Bereitstellungsmodi

Der Typ des VPC wird bei seiner Erstellung gewählt. Er bezeichnet die Infrastruktur, die die Instanzen des VPC hostet (Router, Gateway): In beiden Fällen gehört ein VPC einem einzigen Tenant.

* **Dedicated**: Die Instanzen des VPC werden auf Ihrer IaaS OpenSource-Infrastruktur bereitgestellt. Dieser Typ erfordert ein Abonnement des Angebots IaaS OpenSource und mindestens eine OpenIaaS-Verfügbarkeitszone.
* **Mutualized**: Die Instanzen des VPC werden auf der gemeinsam genutzten Infrastruktur von Cloud Temple gehostet. Dieser Typ erfordert keine vorherige Infrastruktur, für punktuelle Anforderungen oder Cloud-native-Umgebungen.

## Architektur

Der VPC beruht auf einer redundanten und hochverfügbaren Architektur, die sich auf den latenzarmen Inter-AZ-Backbone von Cloud Temple stützt.

### Schlüsselkomponenten

* **VPC-Router**: Im Zentrum jedes VPC routet er den Verkehr zwischen den verschiedenen Private Networks (Ost-West-Verkehr) und stellt den DHCP-Dienst und die Firewall bereit.
* **Private Networks (VLANs)**: Netzwerksegmente der Schicht 2, die Ihre virtuellen Maschinen verbinden. Sie erstrecken sich nativ über mehrere Verfügbarkeitszonen, ohne IP-Neukonfiguration.
* **Externes Gateway (External Gateway)**: optionaler Ein- und Ausgangspunkt für den Internetverkehr (Nord-Süd). Es übernimmt die Adressübersetzung: Ausgang über die Floating IP der Maschine oder, falls keine vorhanden ist, über die öffentliche IP-Adresse des VPC; Exposition der Maschinen per Floating IP.

## Regionen und Verfügbarkeitszonen

Der VPC ist in der Region FR1 verfügbar. Seine privaten Netzwerke erstrecken sich über mehrere Verfügbarkeitszonen, mit einem einzigen Adressplan.

## Technische Spezifikationen

| Parameter                 | Wert                            |
|---------------------------|---------------------------------|
| VPC pro Tenant            | 8                               |
| Private Netzwerke pro VPC | 16                              |
| IP-Adressierung           | Privates IPv4 (RFC 1918)        |
| Größe eines privaten Netzwerks | Mindestens `/24`           |
| Inter-AZ-Verkehr          | Inbegriffen                     |
| Eingehender Verkehr       | Inbegriffen                     |

### Grenzen

* 8 VPC pro Tenant und 16 private Netzwerke pro VPC.
* Die privaten Netzwerke verwenden IPv4, in den Bereichen gemäß RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), mit einer Größe von `/24` oder größer, ohne Überschneidung innerhalb desselben VPC.
* In jedem privaten Netzwerk beginnen die den Maschinen zuweisbaren Adressen bei der Netzwerkadresse + 10 (zum Beispiel `192.168.1.10` für `192.168.1.0/24`). Die vorhergehenden Adressen sind reserviert: Das Gateway verwendet die erste (`192.168.1.1`).

## Sicherheit und Compliance

Der VPC ist nach HDS und ISO 27001 zertifiziert und SecNumCloud-qualifiziert.

<a id="isolation-et-sécurité"></a>

### Isolierung und Sicherheit

Der VPC gewährleistet eine strikte Isolierung:

* jeder VPC ist eine unabhängige Netzwerkeinheit, logisch von den anderen Tenants isoliert;
* mit dem Typ Dedicated werden die Instanzen des VPC auf Ihren eigenen IaaS OpenSource-Ressourcen bereitgestellt;
* alle Konfigurationsvorgänge sind über die Konsole nachvollziehbar.

## Dienstverfügbarkeit

| Element                                                      | Verfügbarkeitsziel, gemessen über einen Monat |
|--------------------------------------------------------------|-----------------------------------------------|
| Datenebene (Routing zwischen Netzwerken, NAT, DNAT)          | 99,99 %                                       |
| Steuerungsebene (API, Konsole)                               | 99,9 %                                        |

## Verantwortlichkeiten

Die Aufteilung der Verantwortlichkeiten zwischen dem Kunden und Cloud Temple ist in der [Verantwortlichkeitsmatrix (RACI) VPC](../../contractual/network/raci_vpc.md) beschrieben.

## Reversibilität

Die Konfiguration des VPC (private Netzwerke, IP-Adressen, öffentliche IPs, Firewall) ist über die API lesbar: Sie können sie vor Ende des Dienstes exportieren.

## Kommende Entwicklungen

Verfolgen Sie die Entwicklung des Produkts auf der [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3AVPC).

## Preise

Die Preise des VPC sind auf der Produktseite auf der Cloud Temple-Website veröffentlicht:
[VPC — Preise](https://www.cloud-temple.com/produits/virtual-private-cloud-souverain/).
