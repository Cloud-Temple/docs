---
title: Dokumentationshistorie
displayed_sidebar: docSidebar
---

# Dokumentationshistorie

### 31. Dezember 2026 – Firewall des VPC und öffentliche IPs

- **VPC**: Die Seiten [Firewall](./network/vpc/firewall.md) und [FAQ](./network/vpc/faq.md), das [Tutorial zur Firewall](./network/vpc/tutorials/firewall_configuration.md) und die [Verantwortlichkeitsmatrix](./contractual/network/raci_vpc.md) stellen klar, dass Maschinen im selben privaten Netzwerk über ihre privaten Adressen ungefiltert kommunizieren, eine Verbindung zur öffentlichen IP einer dieser Maschinen jedoch gefiltert wird.

### 23. Dezember 2026 – DBaaS

- Vergleichen Sie die [Angebote Solo und Duo](./dbaas/concepts.md#offres), wählen Sie einen [Umschaltmodus](./dbaas/concepts.md#bascule) und bereiten Sie die [Wiederaufnahme der Schreibvorgänge nach einer Umschaltung](./dbaas/faq.md#duo) vor.
- In den [DBaaS-Konzepten](./dbaas/concepts.md) finden Sie die [Grenzwerte des Dienstes](./dbaas/concepts.md#grenzwerte), die angebotenen PostgreSQL-Versionen, die Verfügbarkeitszusage, die Reversibilität und das Hosting des Dienstes.
- Bevor Sie Ihre Anwendungen auf eine wiederhergestellte Kopie umstellen, lesen Sie, [was diese Kopie nicht ermöglicht](./dbaas/tutorials/postgresql/restauration.md#reconnexion): Sie kann ihrerseits nicht zu einem bestimmten Zeitpunkt wiederhergestellt werden.

### 21. Dezember 2026 – DBaaS

- Die [technischen Daten von PostgreSQL Solo](./dbaas/concepts.md) und die [FAQ](./dbaas/faq.md) helfen Ihnen, den Netzwerkzugriff vorzubereiten, Dienstunterbrechungen einzuplanen und eine Kopie Ihrer Daten länger als sieben Tage aufzubewahren.
- Das [Beispiel für Export und Import](./dbaas/tutorials/postgresql/restauration.md#une-base) zeigt, wie Sie eine einzelne Datenbank aus einer wiederhergestellten Kopie übernehmen.
- Erfahren Sie, wie Sie [zusätzlichen Kapazitätsbedarf vorausplanen](./dbaas/faq.md#capacite), [einen laufenden Vorgang prüfen](./dbaas/faq.md#suivi) und [eine Anwendung nach der Wiederherstellung verbinden](./dbaas/tutorials/postgresql/restauration.md#reconnexion).
- Vergleichen Sie die [PostgreSQL-Größen](./dbaas/concepts.md#gabarits) und prüfen Sie die [DBaaS-Berechtigungen](./console/iam/concepts.md), die in Ihrem Mandanten zuzuweisen sind.

### 16. Dezember 2026 – DBaaS PostgreSQL

- Vergleichen Sie die sieben [PostgreSQL Solo-Größen](./dbaas/concepts.md#gabarits) von S bis 8XL. [Stellen Sie eine Instanz bereit](./dbaas/tutorials/postgresql/quickstart.md) und verbinden Sie sich über TLS.
- Erfahren Sie, wie Sie [SQL-Rechte und zugelassene Quellen verwalten](./dbaas/tutorials/postgresql/administration.md), [Lese- und Schreibzugriffe mit psql und Sequelize testen](./dbaas/tutorials/postgresql/connexion.md) und [eine Instanz zu einem bestimmten Zeitpunkt wiederherstellen](./dbaas/tutorials/postgresql/restauration.md).

### 16. Dezember 2026: Migration der VPC-Knoten

- **VPC**: Neues Tutorial [Einen Knoten des VPC migrieren](./network/vpc/tutorials/node_migration.md): wann Sie einen Knoten eines VPC vom Typ Dedicated migrieren, Voraussetzungen, Bestellung von der VPC-Liste oder von IaaS OpenSource aus, Nachverfolgung der Bestellung und Kontrollen nach der Migration. Die [FAQ](./network/vpc/faq.md) erklärt, wie Sie einen Pool freigeben, der einen Knoten hostet.

### 15. Dezember 2026: Import einer Disk in VM Instances

- **VM Instances**: Das Tutorial [Eine Disk aus dem Objektspeicher importieren](./public_cloud/vm_instances/tutorials/import_disks.md) beschreibt die Vorbereitung von VHD- und VMDK-Images, die Berechtigungen des Buckets, den Import in der Konsole und die Überprüfung der erhaltenen Disk.

### 11. Dezember 2026: Reverse-DNS der öffentlichen IPs des VPC

- **VPC**: Das Tutorial [Netzwerk-Konfiguration der VM](./network/vpc/tutorials/vm_configuration.md) erklärt, wie man den PTR-Eintrag einer öffentlichen IP in der Konsole definiert. Die Seite [Konzepte](./network/vpc/concepts.md) und die [FAQ](./network/vpc/faq.md) erwähnen dies.

### 10. Dezember 2026: Firewall des VPC

- **VPC**: Neue Seite [Firewall](./network/vpc/firewall.md): Filterprinzip, Dienste, Gruppen und Richtlinien, Aktivierung und Status. Das Tutorial [Datenströme mit der Firewall filtern](./network/vpc/tutorials/firewall_configuration.md) richtet dies in der Konsole ein, und die [FAQ](./network/vpc/faq.md) erklärt, warum die Maschinen nach der Aktivierung keinen Internetzugang mehr haben.

### 10. November 2026: Neue Präsentation und harmonisierte Dokumentation

- **Präsentation**: Die Dokumentation übernimmt das Corporate Design der Website cloud-temple.com: Farben, Schriftart Montserrat, dunkler Modus als Standard, überarbeitete Startseite und in fünf Sprachen übersuchte Suche.
- **Navigation**: Jedes Produkt präsentiert dieselben Rubriken (Übersicht, Konzepte, Schnellstart, Tutorials, Häufig gestellte Fragen) und seine Übersicht verweist auf jede davon. Verwaltete Produkte sind nach Familien gruppiert, wie die anderen Produkte.
- **Konzeptseiten**: Die meisten Konzeptseiten der Produkte folgen nun einem gemeinsamen Aufbau und sind mit den Produktseiten der Website cloud-temple.com abgestimmt.
- **Neue Dokumentationen**: [Anti-DDoS](./network/anti_ddos/anti_ddos.md), [Sovereign SOC](./sovereign_soc/sovereign_soc.md) und [AIOps](./aiops/aiops.md). Ein Hinweisfeld kennzeichnet verwaltete Dienste, die nicht über die Konsole bestellt werden können.
- **GPU**: GPUs werden innerhalb der Angebote dokumentiert, die sie enthalten: IaaS VMware, IaaS OpenSource und Bare Metal. PaaS OpenShift bietet einen GPU-Worker H100 an.
- **Konsole**: Ein einheitlicher Einstiegspfad, das [Onboarding](./console/onboarding.md), Beschriftungen, die mit der Konsole 5.1 abgestimmt sind, und Screenshots der neuen Oberfläche.
- **Gemeinsame Seiten**: Neue Seite [Block-Speicher](./storage/block/block_storage.md); die Seite [Regionen und Verfügbarkeitszonen](./additional_content/concepts_regional.md) wird neu strukturiert und beschreibt die Verfügbarkeitszonen.
- **API**: Der [API-Guide](./console/api.md) korrigiert die Authentifizierung: Der API-Schlüssel (Personal Access Token) wird gegen ein JWT-Token eingetauscht, das anschließend als Bearer-Token verwendet wird; Netzwerk-Voraussetzungen und Fehlerbehebung präzisiert.
- **VM Instances**: Die [FAQ](./public_cloud/vm_instances/faq.md) erklärt die Quotas (vCPU, RAM, Speicher), die abgelehnten Operationen bei Erreichen der Quotas, die Erhöhungsaufforderung und den Unterschied zwischen Quotas und Abrechnung.
- **Produktentwicklungen**: Sie werden auf der [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2) nachverfolgt, nach Produkt gefiltert, und werden nicht mehr in den Seiten angekündigt.
- **Übersetzungen**: Die englische, deutsche, spanische und italienische Versionen werden mit dem Französischen neu synchronisiert.

### 30. Oktober 2026: Konsole v5.1.0

- **Konsole**: Die [Versionshinweise der Produkte](./changelog_produits.md) präsentieren die Versionen 4.53.2 und 5.1.0: neues Thema „System", das den hellen oder dunklen Modus des Betriebssystems folgt, integrierter Verbrauchsbericht im Kostenmanager mit Filtern nach Produkt, SKU und Tenant, und das Menü Bestellungen unter den Marketplace verschoben.

### 21. Oktober 2026: Neue Cloud Temple Konsole (v5.0.0)

- **Konsole**: Die [Versionshinweise der Produkte](./changelog_produits.md) präsentieren die Versionen 4.52.2 bis 5.0.0, darunter die neue Konsole: vollständiges Redesign der Oberfläche mit dunklem Thema, vereinfachte Navigation, neue Detailseite der virtuellen Maschinen, überarbeitete Seiten Compute und Storage sowie Dateibrowser für Object Storage. Die alte Version der Konsole bleibt bis Anfang Dezember 2026 über das Fenster „Neuigkeiten" zugänglich.

### 12. Oktober 2026: Versionshinweise der Konsole bis v4.52.0

- **Konsole**: Die [Versionshinweise der Produkte](./changelog_produits.md) präsentieren die Neuigkeiten der Versionen 4.50.0, 4.51.0 und 4.52.0, insbesondere die Entwicklungen des VPC-Netzwerks, des cloud-init-Deployments und der Wiederherstellung virtueller Maschinen.

### 10. September 2026: Aktualisierte LLMaaS-Dokumentation

- **Modelle auswählen und verfolgen**: Direktzugriff auf [Katalog und Lebenszyklus](https://llmaas.status.cloud-temple.app/lifecycle) zur Einsicht der verfügbaren Modelle, der Support-Fristen und der empfohlenen Migrationen.
- **Den Dienst in die Hand nehmen**: Aktualisierte Schnellstart-Anleitungen und Integrationsbeispiele, um die ersten Anwendungen und die Integration in Ihre Anwendungen zu erleichtern.
- **Verwendungen und Abrechnung verstehen**: Klarere Dokumentation zu Batch-Verarbeitungen, Dokumentensuche und den Abrechnungsmodalitäten des Rerankings.

### 20. August 2026: Harmonisierung des Reifegrad-Labels der verwalteten Datenbanken

- **Navigation — Databases**: Entfernung des Badges **Beta** von den Einträgen **MariaDB Managé** und **PostgreSQL Managé** im Seitenmenü und auf den Karten der Databases-Seite. Beide Dienste zeigten gleichzeitig zwei widersprüchliche Reifegrad-Labels: *Beta* in der Navigation, *Preview* im Titel ihrer Produktseiten. Nur das Badge **Preview** wird beibehalten, als einzige Quelle der Wahrheit für den Reifegrad dieser Dienste. Übersetzungen verfügbar EN/DE/ES/IT.

### 17. August 2026: Aktualisierung der Sicherheitswarnungen

- **Sicherheit**: Neue [Sicherheitsmeldungen](./console/security/security_alarms.md) sind für die Umgebungen VMware, OpenShift, XCP-ng und Dell verfügbar, um Ihnen zu helfen, die betroffenen Produkte und die empfohlenen Maßnahmen zu identifizieren.

### 14. August 2026: Klarstellung der Zugriffsverwaltung

- **Konsole — Zugriffsverwaltung**: Der [Guide für Identitäten und Berechtigungen](./console/iam/concepts.md) unterscheidet die Aktionen, die auf Organisationsebene und auf Ebene jedes Tenants durchzuführen sind, um die Zuweisung von Zugriffen und die Verwaltung der Eigentümer zu erleichtern.

### 7. August 2026: Guide der Organisationsansicht

- **Konsole — Organisation**: Der [Schnellstart-Guide](./console/console_quickstart.md) präsentiert die Organisationsansicht und die Tenant-Verwaltung. Die Dokumentation präzisiert ebenfalls die Rolle der Eigentümer und die Schritte zur Erweiterung ihrer Zugriffe.

### 15. Juli 2026: Präzisierung zur Verschlüsselung von Object Storage

- **Object Storage (Sicherheit)**: Der Abschnitt zur Verschlüsselung der Daten im Ruhezustand (D@RE) präzisiert nun, dass der Dienst eine AES-256-Bit-Verschlüsselung mit FIPS 140-3-Zertifizierung verwendet, über die Softwarebibliothek RSA BSAFE Crypto-J in Version 7.x.

### 30. April 2026: Präzisierungen zu den Speicherleistungen

- **Speicher (IaaS VMware, OpenSource, Bare Metal)**: Hinzufügen der absoluten Obergrenzen für IOPS und maximale Bandbreite für alle Speicherklassen. Diese Informationen ermöglichen eine bessere Dimensionierung der Umgebungen anhand der Leistungsanforderungen.

### 24. April 2026: Anreicherung der IaaS OpenSource Backup-Dokumentation

- **IaaS OpenSource (Backup)**: Anreicherung des Backup-Abschnitts mit Präzisierungen zur technischen Architektur (inkrementelles Backup, Auswirkung des Thick Provisioning auf den Speicher), Sicherheit (AES-256-Verschlüsselung, Netzwerkisolation), Monitoring und Planungsbeschränkungen. Übersetzungen verfügbar EN/DE/ES/IT.

### 20. April 2026: Aktualisierung der Dimensionierung Managed Database

- **Managed MariaDB & PostgreSQL**: Aktualisierung der maximal verfügbaren Dimensionierungsvorlagen für die verwalteten Datenbankdienste.

### 17. April 2026: VM Instances — illustrierte Dokumentation, Tutorials und Übersetzungen

- **VM Instances — Dokumentarische Anreicherung**: Vollständiges Redesign und Illustration der VM-Instances-Dokumentation. Der Schnellstart-Guide (`quickstart.md`) deckt nun den gesamten illustrierten Benutzerpfad ab: Zugriff auf den Abschnitt, VM-Liste, Erstellungswizard in 9 Schritten (Instanzfamilie, Verfügbarkeitszone, OS-Template, Vorlage, Name/Backup, Cloud Init, Disks, Netzwerk, Zusammenfassung) und Verwaltung der 4 Tabs (Informationen, Disks, Netzwerk, Snapshots).
- **VM Instances — Tutorials**: Erstellung von 3 dedizierten Tutorials in einem Ordner `tutorials/`: (1) **Erste VM erstellen** (vollständiger illustrierter Wizard + Cloud Init + zusätzliche Disk), (2) **Disks verwalten** (Hinzufügen aus der Konsole + Linux-Partitionierung), (3) **Snapshots erstellen und verwalten** (Erstellung, Wiederherstellung, Löschung + Best Practices und Vergleich Snapshot/Backup). Die Seitennavigation wird mit 3 individuellen Einträgen in der Kategorie Tutorials aktualisiert.

### 17. April 2026: Vertragliche Dokumente, Übersetzungen und terminologische Harmonisierung

- **Vertragliche Dokumente — Umstrukturierung**: Die Seite `contracts.md` wird mit der Hierarchie der vertraglichen Dokumente oben auf der Seite neu organisiert, einschließlich der Prioritätsliste der 6 Dokumente (AGB, SecNumCloud-Vereinbarung, Spezifische Vereinbarung ¹, PAS ², CPU, DPA) und einem Kasten mit vertraglichen Präzisierungen.

### 16. April 2026: Redesign der Navigation, vertragliche Dokumente und Aktualisierungen

- **Navigation — Compute**: Gruppierung von VM Instances (Preview), IaaS OpenSource und IaaS VMware unter einer einzigen Kategorie **Compute** in der Navigation (PR #277).
- **Navigation — Network**: Gruppierung von VPC (Preview) und Private Backbone unter einer einzigen Kategorie **Network** in der Navigation.
- **Vertragliche Dokumente**: Vollständige Umstrukturierung der Vertragsdokumentation — Erstellung einer Hub-Seite `/contracts` (Allgemeine Geschäftsbedingungen, Besondere Bedingungen, SecNumCloud-Servicevereinbarungen, SLA VM Instances) und einer Hub-Seite `/shared-responsibility` (RACI-Matrizen pro Dienst: IaaS, S3, PaaS, Kubernetes, LLMaaS, Netzwerk). Das vertragliche Seitenmenü wird durch eine dedizierte Spalte **Vertraglich** im Footer ersetzt. Übersetzungen verfügbar EN/DE/ES/IT.
- **VM Instances**: Aktualisierung des Service-Level-Engagements (SLA) von 99,9 % auf 99,95 %.
- **IaaS OpenSource**: Hinzufügen eines Hinweises zur maximalen Aufbewahrungsdauer der Backups (maximal 24 Monate).

### 15. April 2026: Neue Dokumentation VM Instances (Cloud Public)

- **VM Instances**: Veröffentlichung der initialen Dokumentation des VM-Instances-Dienstes (in Preview), neues Angebot an gemuteten virtuellen Maschinen von Cloud Temple. Die Dokumentation umfasst die Gesamtübersicht des Dienstes, die technischen Konzepte (Service-Klassen Development/General Purpose/Performance, vordefinierte und benutzerdefinierte Vorlagen, Speicher, VPC-Netzwerk, Backup) sowie einen vollständigen Schnellstart-Guide. Der Dienst ist unter einer neuen Kategorie **Cloud Public** in der Navigation organisiert.

### 15. April 2026: Verbesserung der IaaS VMware-Dokumentation — Cluster-Metriken

- **IaaS VMware**: Hinzufügen einer detaillierten Dokumentation zu den Metriken, die in der Ansicht eines VMware-Clusters aus der Cloud Temple Konsole angezeigt werden. Deckt die drei Speicherdiagramme des Clusters ab: **Zugewiesener Speicher** (Gesamtmenge, die den VMs zugewiesen ist), **Verbrauchter Speicher** (physischer Speicher, der tatsächlich von den VMs verwendet wird) und **Zuweisung im Worst Case** (Projektion der maximalen gleichzeitigen Verbrauchsmenge), mit der präzisen Beschreibung dessen, was jeder Indikator für die Antizipation der Ressourcenbedarfe darstellt.

### 15. April 2026: Dokumentation Managed MariaDB, Managed PostgreSQL

- **Managed MariaDB**: Veröffentlichung der initialen Dokumentation des Managed-MariaDB-Dienstes (in Preview): Vorstellung des Dienstes, technische Konzepte (Architekturen StandAlone und Distributed), Schnellstart-Guide.
- **Managed PostgreSQL**: Veröffentlichung der initialen Dokumentation des Managed-PostgreSQL-Dienstes (in Preview): Vorstellung des Dienstes, technische Konzepte, Schnellstart-Guide.

### 15. April 2026: Neues Modul Kostenmanager

- **Konsole (Kostenmanager)**: Hinzufügen der vollständigen Dokumentation des neuen Verbrauchsverfolgungsmoduls, das aus der Cloud Temple Konsole zugänglich ist. Umfasst das Dashboard, den globalen Verbrauch (mit Monatsendeprojektion), die Aufteilung nach Produkt und nach Dienst, die zeilenweisen Abrechnungsdetails und den Preis-Katalog.

### 26. März 2026: Aktualisierung der Liste der Subunternehmer (DPA)

- **Vertraglich**: Aktualisierung der Vertraglichen Anlage zu den Personendaten (DPA) — Überarbeitung der Liste der Subunternehmer (Entfernung von Microsoft Azure und Amazon Web Services, Änderung der Tätigkeit für Iron Mountain) und Hinzufügen des Genehmigungsdatums.

### 19. März 2026: Verbesserungen der IaaS- und Terraform-Dokumentation

- **IaaS OpenSource**: Hinzufügen eines vollständigen Guides zur Erstellung einer virtuellen Maschine. Das Tutorial deckt die drei verfügbaren Bereitstellungsmethoden ab (Modell, XVA-Import, Marketplace) mit Schritt-für-Schritt-Anweisungen und Empfehlungen für Best Practices.
- **IaaS VMware**: Hinzufügen einer Seite, die alle verfügbaren Tutorials zusammenfasst, um die Navigation und Entdeckung der Guides zu erleichtern.
- **Terraform**: Neuer Abschnitt, der erklärt, wie man automatisch Benachrichtigungen über neue Versionen des Terraform-Providers über GitHub erhält.

### 19. März 2026: DPA-Aktualisierung und HDS-Konformität

- **Vertraglich**: Aktualisierung der Vertraglichen Anlage zu den Personendaten (DPA) auf Version 1.0. Integration der letzten Anforderungen der HDS-Zertifizierung (Hébergeur de Données de Santé) und Aktualisierung der Liste der genehmigten Subunternehmer. Vollständige Übersetzung in Englisch, Deutsch, Spanisch und Italienisch.

### 21. Februar 2026: Fortgeschrittene Netzwerk-Konzepte

- **Netzwerk (Internet)**: Neue Seite mit **fortgeschrittenen Konzepten**, die BGP-Communities und die Steuerung der Local Preference auf dem Cloud Temple Internet-Backbone (AS33930) dokumentiert. Enthält einen Konfigurationsguide mit Bird-Beispiel.
- **LLMaaS**: Aktualisierung des Modellkatalogs und Hinzufügen des Modell-Lebenszyklus. Hinzufügen der LTS-Modelle (Long Term Support).
- **IaaS Bare Metal**: Hinzufügen von Präzisierungen zum BFS-Volumen (Boot from SAN) im Schnellstart-Guide: Das Volume 1 ist der OS-Installation gewidmet, nicht innerhalb derselben AZ teilbar, mit Empfehlung, die Daten auf einem zusätzlichen LUN-Volumen zu speichern.
- **Objektspeicher (OSS)**: Hinzufügen einer **FAQ**-Seite, die S3-Zugriff, IP-Whitelists, vor-signierte Links und empfohlene Anwendungsszenarien abdeckt.

### 10. Februar 2026: Aktualisierung der LLMaaS-Tarife

- **LLMaaS**: Aktualisierung der Tarifbedingungen der API. Die geltenden Tarife sind im [offiziellen Tarifkatalog von Cloud Temple](https://www.cloud-temple.com/nos-tarifs-publics/) verfügbar.

### 5. Februar 2026: Präzisierungen zu den Service-Engagements (SLA)

- **Managed Kubernetes**: Vollständige Aktualisierung und Finalisierung der Service-Level-Engagements (SLA) für das Managed-Kubernetes-Angebot.

### 19. Januar 2026: Erweiterung Managed Kubernetes und VPC

- **Managed Kubernetes**: Hinzufügen der Unterstützung für **Bare Metal**-Knoten und **GPUs** (NVIDIA).
- **Managed Kubernetes**: Neues Tutorial zur Verwendung von GPUs in einem Kubernetes-Cluster.
- **Managed Kubernetes**: Ersetzung von KubeCost durch einen aktuelleren Guide zu **OpenCost**.
- **Network (VPC)**: Vollständige Dokumentation des Virtual Private Cloud (VPC)-Dienstes, einschließlich der Hochverfügbarkeits-Konzepte (HA), der Schnellstart-Guides und der Tutorials.

### 11. Dezember 2025: Neuerungen Managed Kubernetes

- **Managed Kubernetes**: Hinzufügung eines neuen Tutorials zur Nutzung der **Gateway API** für die erweiterte Traffic-Steuerung.
- **Managed Kubernetes**: Aktualisierung der Dokumentation zur Quota-Verwaltung (Ceph) und Optimierung der Kostenverwaltungs-Tools (OpenCost).

### 22. November 2025: Neuerungen LLMaaS und globale Verbesserungen

- **LLMaaS (OCR)**: Hinzufügung einer vollständigen Dokumentation für **DeepSeek-OCR**, unser neues Modell, das auf Dokumentenanalyse (PDF, Bilder) spezialisiert ist und in der Lage ist, strukturierten Text, Tabellen und mathematische Formeln zu extrahieren.

### 20. November 2025: Major Update PaaS OpenShift

- **PaaS OpenShift (PR #194)**: Überarbeitung und vollständige Aktualisierung der OpenShift-Dokumentation, einschließlich neuer Screenshots und einer vollständigen Übersetzung in Englisch, Spanisch, Deutsch und Italienisch zur Unterstützung unserer internationalen Expansion.

### 3. November 2025: Verbesserung der Kubernetes-Tutorials

- **Managed Kubernetes**: Hinzufügung eines neuen Tutorials zur kontinuierlichen Bereitstellung mit **ArgoCD** und dem GitOps-Ansatz.
- **Managed Kubernetes**: Überarbeitung und Verbesserung der bestehenden Tutorials. Die Guides zur Bereitstellung, zum Netzwerk, zur Berechtigungsverwaltung (Capsule) und zum Backup (Kasten) wurden erweitert, um die Themen Sicherheit, Governance und Kosten besser abzudecken, als Antwort auf die Erwartungen der Profile CISO und Einkäufer.

### 28. Oktober 2025: Neue Dokumentation Managed Kubernetes und diverse Verbesserungen

- **Managed Kubernetes (PR #193 & Verbesserungen)**: Hinzufügung einer vollständigen Dokumentation für den neuen Service Managed Kubernetes. Die Sektion umfasst eine Service-Präsentation, technische Konzepte, einen Getting-Guide, ein erstes Tutorial und die Verantwortungsmatrix (RACI). Der Inhalt wurde angereichert, um den Erwartungen der verschiedenen Nutzerprofile besser gerecht zu werden.
- **Objektspeicher (PR #190, #189)**: Hinzufügung von zwei neuen Tutorials für den Objektspeicher-Service: eines zur Zugriffsverwaltung auf S3-Buckets und ein weiteres zur Nutzung von Restic für Backups.
- **Vertraglich (PR #191)**: Korrektur und Aktualisierung des Dokuments „Data Processing Agreement" (DPA).

### 18. Oktober 2025: Wartung und neue Dokumentationen

- **LLMaaS**: Hinzufügung einer neuen Frage zur FAQ zur Vorstellung der öffentlichen Statusseite ([llmaas.status.cloud-temple.app](https://llmaas.status.cloud-temple.app/)), die es ermöglicht, die Verfügbarkeit und die Leistung jedes Modells in Echtzeit zu verfolgen.
- **Vertraglich**: Major Update des Data Processing Agreement (DPA v2), um die neuesten rechtlichen Anforderungen und Compliance-Vorgaben widerzuspiegeln.
- **Konsole**: Verbesserung und Klärung der Dokumentation zur Bestellverwaltung.
- **Marketplace**: Hinzufügung eines detaillierten Tutorials zur Anpassung von virtuellen Maschinen-Images (VM), um wiederverwendbare Vorlagen zu erstellen.
- **LLMaaS**: Hinzufügung eines Guides zur Konfiguration der VSCode-Erweiterung CLINE, um die Sprachmodelle von Cloud Temple direkt aus dem Editor zu nutzen.
- **Objektspeicher (OSS)**: Hinzufügung von Präzisierungen zur Lifecycle-Policy für die Löschung von Daten.
- **Objektspeicher (OSS)**: Hinzufügung eines Troubleshooting-Guides für Checksum-Fehler (`XAmzContentSHA256Mismatch`) mit AWS CLI und Terraform.
- **LLMaaS**: Aktualisierung der Liste der verfügbaren Modelle und Neuübersetzung von über 50 Dokumenten zur Sicherstellung der Konsistenz.

### 14. August 2025: Verbesserungen und Korrekturen

- **LLMaaS**: Aktualisierung und Klärung der FAQ-Antworten, um technische und strategische Fragen besser zu adressieren. Hinzufügung der FAQ zur Navigation.

### Juli 2025: Neuerungen und Major Updates

- **Objektspeicher (OSS)**:
  - Vollständige Überarbeitung der Tutorials-Sektion mit dedizierten Guides für beliebte Tools: AWS CLI, Minio Client (`mc mirror`), Cloudberry Explorer und das Python-SDK Boto3.
  - Hinzufügung von Präzisierungen zu den Konzepten von Speicherkonten und Object Lock.
- **IaaS OpenSource**:
  - Hinzufügung einer detaillierten Dokumentation zur Verwaltung der High Availability (HA) für Ressourcenpools und virtuelle Maschinen.
- **Konsole**:
  - Aktualisierung der Seite zu Sicherheitswarnungen mit den neuesten Schwachstellen.
- **Netzwerk**:
  - Hinzufügung neuer Screenshots zur Veranschaulichung der Konfiguration der IPv6-Konnektivität.

### 29. Juni 2025: Abschluss der LLMaaS-Dokumentation

- Validierung des vollständigen Testlaufs.
- Korrektur und Validierung der Pipelines RAG with FAISS und Qdrant.
- Anreicherung der Tutorials mit detaillierteren technischen Erklärungen.
- Hinzufügung einer Sektion zur Prompt-Sicherheit und zum Lebenszyklus der Modelle in den Konzepten.
- Verbesserung der Erklärungsseite zum RAG mit Schemata und Details zu den Embedding-Modellen.
- Aktualisierung der API-Dokumentation, des Getting-Guides und der Service-Präsentation.
- Hinzufügung der Preise für den Endpoint Audio-Transkription.
- Hinzufügung des geplanten Zeitplans für den Lebenszyklus der Modelle.
- Hinzufügung der Verantwortungsmatrix für das LLMaaS-Angebot.
