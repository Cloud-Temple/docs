---
title: Konzepte
---

## Vorstellung

Der Service **VM Instances** ist ein geteiltes Compute-Produkt, das das Bereitstellen virtueller Maschinen auf Abruf ermöglicht, ohne die zugrunde liegende Infrastruktur verwalten zu müssen. Er bietet mehrere Serviceklassen, von der kostengünstigen Entwicklung bis hin zur kritischen Produktion, und integriert sich nativ in die Cloud-Temple-Netzwerke. Sie können mit einer einzelnen VM starten und Ihren Bedarf ohne Mindestmenge skalieren.

### Zielgruppen und Anwendungsfälle

- **Entwicklungsteams**: Test- und Abnahmeanwenderungen mit kontrollierten Kosten.
- **Web- und Anwendungsbetrieb**: Hosting von Business-Anwendungen und Websites.
- **Datenaufwändige Anwendungen**: Datenbanken, Datenverarbeitung.
- **Unternehmen und öffentlicher Sektor**: Hosting von Daten in einer souveränen Umgebung.

## Vorteile

| Vorteil               | Beschreibung                                                                                         |
|------------------------|-----------------------------------------------------------------------------------------------------|
| Flexibilität und Auswahl   | Mehrere Serviceklassen und Vorlagen, um die Kosten an jeden Anwendungsfall anzupassen.                       |
| Einfache Verwaltung  | Die Infrastruktur wird vollständig verwaltet; VMs werden in wenigen Minuten aus der Marketplace bereitgestellt. |
| Souveränität           | Daten werden in Frankreich gehostet, auf einem SecNumCloud-zertifizierten Service.                                   |
| Vollständige Integration   | Kompatibel mit VPC und Private Backbone, steuerbar per API und Terraform.                  |
| Skalierbarkeit            | Keine Mindestmenge: Sie starten mit einer einzelnen VM.                                                   |

## Funktionen

| Funktion             | Beschreibung                                                                                       |
|----------------------------|---------------------------------------------------------------------------------------------------|
| Serviceklassen         | Development, General Purpose und Performance (dedizierte vCPU).                                        |
| Vordefinierte und benutzerdefinierte Vorlagen | Fertige Vorlagen oder frei wählbare Anzahl an vCPU und RAM-Menge.             |
| Marketplace-Bereitstellung    | Erstellung von VMs aus den offiziellen Images der Cloud-Temple-Marketplace.                      |
| Cloud-init                 | Automatische Vorkonfiguration der Instanzen beim Start.                                         |
| Zonenauswahl           | Auswahl der Verfügbarkeitszone bei der Bereitstellung.                                             |
| Snapshots                  | Erstellung und Verwaltung von Snapshots über die Konsole.                                               |
| Persistenter Speicher        | Systemdisk und zusätzliche Flash-Volumes in der Klasse Standard oder Enterprise.                   |
| Netzwerk                     | Bis zu 7 Netzwerkkarten, VPC mit Floating IP, Private Backbone.                                 |
| Backup (optional)   | Tägliche automatische Sicherung mit einer Aufbewahrungsfrist je nach VM-Familie.                    |

### Bereitstellung und Images

Die VM Instances werden aus den **offiziellen Images der Cloud-Temple-Marketplace** bereitgestellt. Die verfügbaren Templates sind diejenigen der [für OpenIaaS gefilterten Marketplace](https://www.cloud-temple.com/marketplace/?m_deployment%5B%5D=openiaas&post_type=marketplace). Dieses Katalog ausgewählter Images gewährleistet getestete, gewartete und einsatzbereite Umgebungen für jedes unterstützte Betriebssystem.

Der Service unterstützt **Cloud-init** für die automatische Vorkonfiguration der Instanzen beim Start (Einspeisung von SSH-Schlüsseln, Netzwerkkonfiguration, Initialisierungsskripte usw.).

### Migration eines OS außerhalb der Marketplace

Ein Betriebssystem, das in der Marketplace nicht verfügbar ist, kann unter Vorbehalt der technischen Validierung durch eine Migration per **Veeam im Bare-Metal-Recovery-Modus** migriert werden. Die Funktionsweise der VM-Infrastruktur ist dann gewährleistet, jedoch nicht die des Gast-Betriebssystems, seiner Anwendungen oder der erforderlichen Agenten, wenn diese nicht korrekt installiert oder konfiguriert sind. Der Support für das Gast-Betriebssystem ist dann eingeschränkt.

### Automatisierung

Der Service ist vollständig steuerbar über:

- **Cloud-Temple-Konsole**: grafische Oberfläche für die tägliche Verwaltung und die Visualisierung der Metriken (CPU, RAM, Disk);
- **Cloud-Temple REST API**: programmatische Steuerung des VM-Lebenszyklus;
- **Cloud-Temple Terraform Provider**: Infrastructure as Code.

## Architektur

Die VM Instances werden auf einer geteilten Infrastruktur ausgeführt, mit strikter logischer Isolation zwischen den Kunden. Alle Volumes sind **persistente Flash-Volumes, die per Netzwerk eingehängt werden** (*network-attached*): Es gibt keinen ephemeren lokalen Speicher, und Ihre Daten werden unabhängig vom Zustand der virtuellen Maschine aufbewahrt.

Jede VM verbindet sich über ihre Netzwerkkarten mit dem **VPC** oder dem **Private Backbone** und kann aus der Marketplace in der von Ihnen gewünschten Verfügbarkeitszone bereitgestellt werden.

## Regionen und Verfügbarkeitszonen

Der Service VM Instances wird in der Region **FR1** bereitgestellt. Bei der Erstellung einer virtuellen Maschine können Sie die **Verfügbarkeitszone (AZ)** auswählen, in der sie gehostet werden soll. Diese Auswahl erfordert keine Aktivierung der Verfügbarkeitszonen des IaaS-Angebots.

Weitere Informationen zu Verfügbarkeitszonen und Cloud-Temple-Regionen finden Sie unter:

- [Konzepte der Verfügbarkeitszonen](../../additional_content/concepts_regional.md#verfügbarkeitszonen)
- [Konzepte der Regionen](../../additional_content/concepts_regional.md)

## Technische Merkmale

### Serviceklassen

Der Service bietet drei Serviceklassen, die an verschiedene Workload-Typen angepasst sind:

| Klasse | Beschreibung | Ressourcen |
|--------|-------------|------------|
| **Development** | Kostenoptimiert, für Test-, Integrations- und Abnahmeanwenderungen. Geeignet für nicht kritische Workloads mit variabler Auslastung. | Geteilt |
| **General Purpose** | Optimales vCPU/RAM-Verhältnis für Standard-Workloads (Webanwendungen, Microservices, Datenbanken mittlerer Größe). | Geteilt |
| **Performance** | Entwickelt für anspruchsvolle Workloads, die hohe CPU-Leistung erfordern. **Die vCPUs sind dediziert**, um konstante Leistung zu gewährleisten. | Dedizierte vCPU |

### Vorlagen (Flavors)

Für jede Serviceklasse werden vordefinierte Vorlagen angeboten. Es ist ebenfalls möglich, **benutzerdefinierte Vorlagen** zu erstellen, indem Sie frei die Anzahl der vCPUs und die RAM-Menge wählen.

#### Development

Optimiert für Test-, Integrations- und Abnahmeanwenderungen mit kontrollierten Kosten.

| Flavor | vCPU | RAM | Typischer Anwendungsfall |
|--------|------|-----|------------|
| dev.small | 1 | 2 GB | Unit-Test, leichte CI |
| dev.medium | 2 | 4 GB | Integration, interne Tools |
| dev.large | 4 | 8 GB | Abnahmeanwenderung |

#### General Purpose

Geeignet für Webanwendungen, Microservices und Datenbanken mittlerer Größe.

| Flavor | vCPU | RAM | Typischer Anwendungsfall |
|--------|------|-----|------------|
| gp.small | 1 | 4 GB | Microservice, Funktionstest |
| gp.medium | 2 | 8 GB | Webserver, leichte Anwendung |
| gp.large | 4 | 16 GB | Standardanwendung |
| gp.xlarge | 8 | 32 GB | Mittlere Datenbank |
| gp.2xlarge | 16 | 64 GB | Kritische Anwendung |

#### Performance

Die **vCPUs sind dediziert**, um konstante Leistung auch unter hoher Last zu gewährleisten.

| Flavor | vCPU | RAM | Typischer Anwendungsfall |
|--------|------|-----|------------|
| perf.medium | 2 | 4 GB | Leichte Berechnung, CI/CD |
| perf.large | 4 | 8 GB | Batch-Verarbeitung, Encoding |
| perf.xlarge | 8 | 16 GB | Intensive Berechnung |
| perf.2xlarge | 16 | 32 GB | Simulation, Analytics |

#### Benutzerdefinierte Vorlagen

Es ist möglich, eine benutzerdefinierte Vorlage zu erstellen, indem Sie frei auswählen:

- Die Anzahl der vCPUs
- Die RAM-Menge

Diese Flexibilität ermöglicht es, die Dimensionierung präzise an die Anwendungserfordernisse anzupassen und gleichzeitig die Kosten zu optimieren.

:::note
Die Spezifikationen der Vorlagen können sich ändern. Bitte konsultieren Sie die Cloud-Temple-Konsole für die aktuelle Liste.
:::

### Speicher

Alle Volumes des Services VM Instances sind **persistente Flash-Volumes, die per Netzwerk eingehängt werden** (*network-attached*). Es gibt keinen ephemeren lokalen Speicher: Ihre Daten werden unabhängig vom Zustand der virtuellen Maschine aufbewahrt.

#### Systemdisk

Jede virtuelle Maschine verfügt automatisch über eine **Flash-Systemdisk** zur Aufnahme des Betriebssystems. Diese Disk ist eine Speicherressource des Services und ist nicht kostenlos; ihre Größe hängt vom gewählten Betriebssystem ab:

- Größe: zwischen **15 und 100 GB** je nach ausgewähltem OS.

Die Systemdisk wird pro **GB** abgerechnet. Ihre automatische Erstellung mit der VM bedeutet, dass sie für die Bereitstellung des OS erforderlich ist, und nicht, dass sie kostenlos enthalten ist.

#### Zusätzliche Volumes

Es ist möglich, zusätzliche Speichervolumes zu jeder virtuellen Maschine hinzuzufügen:

- **Größe**: von **1 bis 2.048 GB** pro Volume
- **Maximale Anzahl**: 16 Volumes pro VM
- **Obergrenze pro Familie**: **2 TB pro VM** in Development und General Purpose; **16 TB pro VM** in Enterprise
- **Granularität**: Allokation pro GB
- **Abrechnung**: pro zugeordnetem GB, mit Wahl der Speicherklasse

#### Speicherklassen

Zwei Block-Speicherklassen sind für die zusätzlichen Volumes verfügbar:

| Klasse | Verwendung | Leistung | Minimale Größe | Maximale Größe |
| --- | --- | --- | --- | --- |
| **Enterprise** | Hochleistungs-Block-Speicher für latenzsensible Workloads. | **7.500 IOPS/TB** | **1 GB** | **2.048 GB** |
| **Standard** | Standard-Block-Speicher, geeignet für die meisten Workloads. | **1.500 IOPS/TB** | **1 GB** | **2.048 GB** |

Diese Klassen basieren auf dem [Block-Speicher](../../storage/block/block_storage.md) von Cloud Temple, dessen Seite die Technologie und die Architektur beschreibt.

### Netzwerk

#### Netzwerkschnittstelle

Jede VM-Instanz kann über **1 bis 7 Netzwerkkarten** verfügen. Jede Netzwerkkarte ist mit **einem einzigen Netzwerk** assoziiert.

#### Netzwerk-Kompatibilität

Diese Schnittstelle kann mit zwei Typen von Cloud-Temple-Netzwerken verbunden werden:

- **Privates Backbone-Netzwerk**: geteiltes privates Netzwerk mit strikter logischer Isolation zwischen den Tenants. Ideal, um Ihre Cloud-Temple-Ressourcen in einer kontrollierten Umgebung zu interconnecten. [Mehr erfahren](../../network/private_network/private_network.md)
- **VPC (Virtual Private Cloud)**: vollständig verwaltetes privates Netzwerk, das eine erweiterte Segmentierung und eine feingranulare Netzwerkkonfiguration Ihrer Umgebungen ermöglicht. [Mehr erfahren](../../network/vpc/vpc.md)

#### Floating IP

Auf einem **VPC**-Netzwerk ist es möglich, eine **Floating IP** einer VM-Instanz zuzuordnen. Eine Floating IP ist eine öffentliche IP-Adresse, die Sie unabhängig von ihrem Lebenszyklus frei an eine Instanz anhängen oder lösen können.

#### Virtuelle Appliances

Die virtuellen Appliances **Stormshield** und **FortiVM** sind mit der **Enterprise-Familie** kompatibel, vorbehaltlich der Einhaltung der technischen Voraussetzungen und des anwendbaren Support-Umfangs.

### Grenzen

- **Volumes**: 16 zusätzliche Volumes pro VM, jeweils von 1 bis 2.048 GB.
- **Netzwerkkarten**: 7 pro VM, mit einem einzigen Netzwerk pro Karte.
- **Nicht reservierte Kapazität**: Die Erstellung und der Neustart einer VM sind an die verfügbare Kapazität gebunden. Nur eine reservierte Instanz garantiert die Kapazität, im Rahmen ihrer Reservierung.

## Sicherheit und Konformität

VM Instances ist HDS- und ISO-27001-zertifiziert und SecNumCloud-qualifiziert.

- **Isolation**: geteilte Umgebung mit strikter logischer Isolation zwischen den Kunden.
- **Verschlüsselung**: Die Verschlüsselung der zugrunde liegenden Speicherinfrastruktur im Ruhezustand wird vom Service gewährleistet. Die anwendungsspezifische Verschlüsselung der Daten (Dateisystem, Datenbank) liegt in Ihrer Verantwortung.
- **Datenresidenz**: Daten werden in Frankreich gehostet.

<a id="protection-des-données"></a>

## Backup und Kontinuität

### Backup (optional)

Das automatische Backup ist eine optionale, zusätzlich berechnete Funktion. Wenn es aktiviert ist, wird es einmal täglich zwischen **20:00 und 22:00 Uhr** ausgeführt. Die automatische Frequenz ist fest. Die Politik `No Backup` deaktiviert das automatische Backup.

| VM-Familie | Aufbewahrungsrichtlinien |
| --- | --- |
| **Development (DEV)** und **General Purpose (GP)** | 7, 30 oder 90 Wiederherstellungspunkte. |
| **Enterprise** | 7, 30 oder 90 Tage. |

Bei **DEV** und **GP** zählen mehrere am selben Tag durchgeführte Backups jeweils als ein Wiederherstellungspunkt. Zum Beispiel: Bei einer Politik von **30 Wiederherstellungspunkten** und 30 am selben Tag durchgeführten Backups entsprechen die 30 aufbewahrten Punkte diesem einzigen Tag.

Die Backups werden in dedizierten Buckets des S3-Services von Cloud Temple gespeichert. Diese Buckets sind nicht direkt für Kunden zugänglich. Die VM-Instance-Backups unterstützen weder die Unveränderlichkeit über S3 Object Lock noch die Datei-für-Datei-Wiederherstellung.

:::info
Die VM-Replikation ist nicht enthalten.
:::

<a id="sla-et-disponibilité"></a>

## Serviceverfügbarkeit

Das Verfügbarkeitsziel beträgt **99,95 % pro VM-Instanz**, gemessen über einen Monat. Es deckt die Compute-Ressourcen (CPU, RAM) ab; die Netzwerk-Konnektivität und der persistente Speicher haben eigene Verpflichtungen. Die Ressourcen-Garantie hängt von der gewählten Serviceklasse ab.

Die VM-Tools, die auf den Marketplace-Images vorinstalliert sind, sind für die Verfügbarkeitsmessung erforderlich: Es wird empfohlen, sie nicht zu deaktivieren oder zu löschen.

## Verantwortlichkeiten

Die Aufteilung der Verantwortlichkeiten zwischen dem Kunden und Cloud Temple ist in der [Verantwortungsmatrix (RACI) VM Instances](../../contractual/vm-instances/raci.md) detailliert beschrieben.

Der Zugang zum Service für einen **Direktkunden** erfordert mindestens den **Standard-Support**, selbst wenn der Kunde das OS und die Anwendungen selbst verwaltet. Der **Basic-Support** ist für Kunden bestimmt, die von einem geschulten Partner begleitet werden.

## Reversibilität

| Operation                 | Lieferbare                              | Frist       | Kosten       |
|---------------------------|---------------------------------------|-------------|------------|
| Datenexport        | Disk-Images in Standardformaten | 30 Tage | Kostenlos |
| Migrationsunterstützung | Technischer Support                     | Auf Anfrage | Auf Angebot  |
| Sichere Löschung           | Zertifikat über die Zerstörung             | 7 Tage     | Enthalten     |

## Preisgestaltung

Der Compute wird stündlich abgerechnet, ohne monatliche Bindung; jede begonnene Stunde ist geschuldet. Das Stoppen einer VM suspendiert die Abrechnung der vCPUs und des RAM, aber nicht die des Speichers. Die Details der Abrechnungsregeln und der Kontingente sind in der [FAQ VM Instances](./faq.md) beschrieben. Die Preise werden auf der Produktseite der Cloud-Temple-Website veröffentlicht:
[VM Instances — Preise](https://www.cloud-temple.com/produits/vm-instances/).
