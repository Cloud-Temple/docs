---
title: Produktneuheiten
sidebar_position: 999
---

# Produktneuheiten & Weiterentwicklungen

> Dieses Changelog listet ausschließlich neue Funktionen und wesentliche Weiterentwicklungen der Cloud Temple-Plattform auf.
> Bugfixes sind bewusst nicht enthalten.

## v5.6.0 — 2026-12-09

### [Console](/console)
- Seiten Compute und Storage (VMware, OpenIaaS): neues Seitenmenü mit Filter, ein einklappbares Karten-Element pro Zone und direkter Zugriff auf die Ressourcen jedes Clusters oder Pools
- Snapshots (VMware, OpenIaaS, VM Instances): Aktionen für Benutzer mit der neuen dedizierten Snapshot-Berechtigung, ohne vollständige Verwaltung der virtuellen Maschine
- Angezeigte Daten im Format der Konsolensprache auf allen Bildschirmen und Exporten: TT/MM/JJJJ auf Französisch, MM/DD/JJJJ auf Englisch
- Profil: eine Benachrichtigung bestätigt den Versand der E-Mail zur Profilaktualisierung, zur Zurücksetzung des Passworts oder des MFA

### [Console — Organisation](/console/iam/concepts)
- Tenant-Liste: nur eine Erfolgsmeldung nach der Änderung der Produkte eines Tenants

### [Console — Aktivitäten](/console)
- Chronologie einer Aktivität: Datum der Aktivität im Kopfbereich angezeigt

### Tags
- Karte einer virtuellen Maschine (VMware, OpenIaaS): Tags als Schlüssel/Wert-Aufzählungspunkte angezeigt, Hinzufügen in einer Blase mit Vorschlag bestehender Schlüssel und ihrer bekannten Werte
- Gruppengesteuerte Tag-Verwaltung (virtuelle Maschinen VMware und OpenIaaS, Bastion-Geräte): Anwesenheit jedes Schlüssels in der Auswahl und Warnung vor dem Ersetzen eines bestehenden Werts
- Listen der virtuellen Maschinen und Bastion-Geräte: die ersten zwei Tags auf jeder Zeile sichtbar, vollständige Liste mit einem Klick und Filterung nach Tag per Klick auf einen Aufzählungspunkt

### [Bestellungen](/console/orders)
- Bestellungen: Daten der Liste, des CSV-Exports und der Detailansicht einer Bestellung im Format der Konsolensprache

### [Metriken](/console/metrics/concepts)
- Karten Host, Datastore und Block Storage (VMware, OpenIaaS): Metrikdiagramme direkt auf der Karte angezeigt; die Detailansicht eines Block Storage ist in die Registerkarten Metriken und Laufwerke unterteilt

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Speicherwahl (Erstellung und Bereitstellung einer virtuellen Maschine, Laufwerk hinzufügen, Migration, Replikation, Klonen): ein Storage-Cluster (SDRS) mit null Kapazität ist ausgegraut und nicht mehr auswählbar
- Laufwerk hinzufügen: die Zusammenfassung zeigt den tatsächlich gewählten Speicher
- Klonen einer virtuellen Maschine: Vorauswahl des Storage-Clusters der Quellmaschine

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Laufwerk hinzufügen: Vorauswahl des Block Storage, der alle Laufwerke der virtuellen Maschine hostet
- Virtuelle Maschine ausgeschaltet oder suspendiert: eine Hilfe erklärt, dass sie keinem Host zugeordnet ist, im Host-Filter der Liste und in der Registerkarte Informationen

### [VM Instances](/public_cloud/vm_instances)
- Laufwerkgröße: die maximale Größe ist die des Speichertyps und wird nicht mehr auf 2048 GiB begrenzt

### [Netzwerk](/network/network_overview)
- Propagation eines Netzwerks aus der Registerkarte Netzwerke der Seite Compute (VMware, OpenIaaS): bereits propagierte Netzwerke sind ausgegraut und können nicht mehr ausgewählt werden

### [VPC](/network/vpc)
- Neuer VPC-Firewall, in Beta: Aktivierung aus der Detailansicht eines VPC, mit dessen Status in der VPC-Liste und im VPC-Kopfbereich angezeigt
- VPC-Firewall: Erstellung von Gruppen, Diensten und Richtlinien, die Datenflüsse erlauben, wobei standardmäßig alles abgelehnt wird, mit topologischer Ansicht der Regeln und geführten Touren
- VPC-Firewall: Erreichbarkeitsstatus jeder statischen IP und jedes Netzwerkadapters, mit Meldung öffentlicher IPs, die abgerechnet, aber nicht erreichbar sind
- VPC-Firewall: dedizierte Lese- und Schreibberechtigungen, getrennt von denen des VPC
- Konfiguration der PTR-Eintragung (umgekehrter DNS) öffentlicher IPs
- Anzeige des PTR der zugeordneten öffentlichen IP in der Liste der statischen IPs eines privaten Netzwerks
- Möglichkeit, die Beschreibung einer öffentlichen IP zu löschen

### [Object Storage](/storage/oss)
- Bucket-Karte: Hilfen und Buttons per Tastatur bedienbar und für Screenreader benannt
- Ablauf alter Versionen: die FAQ beschreibt das Verhalten, wenn das Versioning suspendiert ist

### [Verwaltete Datenbanken](/databases_overview)
- Wiederherstellung einer Instanz in eine neue Instanz, zu einem Datum und einer Uhrzeit innerhalb ihres Wiederherstellungszeitraums, aus der Karte Sicherung der Registerkarte Informationen; die Registerkarte Sicherungen wird entfernt

## v5.5.0 — 2026-11-30

### [Console — Organisation](/console/iam/concepts)
- Tenant-Liste: Öffnen der Konsole über einen expliziten Link in einem neuen Tab
- Tenant-Liste: Zugriff auf die Produktänderung durch Klick auf die Zeile eines aktiven Tenants
- Tenant-Liste: Umorganisation des Aktionsmenüs mit UUID kopieren, Produkte ändern und Beim Tenant anmelden

### [Kostenmanager](/console/billing/concepts)
- Verbrauchsbericht: Auswahl eines Monats aus den letzten 24 Monaten, um Fehler bei Perioden zu vermeiden, die zwei Monate überschneiden; am ersten Tag des Monats öffnet sich der Bericht auf dem vorherigen Monat

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Blockierung der Löschung des letzten ESX-Hosts eines Clusters, der noch mit einem Storage-Cluster verknüpft ist, mit Angabe der zu bearbeitenden Elemente

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Möglichkeit, die Löschung eines Pools zu bestellen, mit Überprüfung der Voraussetzungen und Schutz der Ressourcen während der Löschung
- Meldung von Operationen, die erfordern, dass die auf einem Pool gehosteten VPC-Knoten zuvor verschoben werden

### [IaaS OpenSource — Backup](/iaas_opensource)
- Wiederherstellung eines Replikats: Vorausfüllen der Netzwerke aus den Netzwerkkarten der Quellmaschine
- PRA-Wiederherstellung: Möglichkeit, die statische VPC-IP der Quellmaschine beizubehalten, mit Warnung vor Konflikt, wenn beide Maschinen gleichzeitig laufen

### [VM Instances](/public_cloud/vm_instances)
- Unterscheidung zwischen einer vorübergehend für Wartung nicht verfügbaren Zone und einem Lagerausfall
- Laufwerkimport: Möglichkeit, die Zugriffsrechte für Konsole und VM Instances auf den Bucket in einem einzigen Schritt zu erteilen
- Laufwerkimport: Ersetzung der Speicherkostenschätzung durch eine Information, die erklärt, dass die tatsächliche Kapazität des Laufwerks erst nach dem Import bekannt sein wird

### [Bare Metal](/iaas_bare-metal)
- Aktion UUID kopieren auch ohne Verwaltungs- oder Konsolenzugriffsberechtigung des Servers verfügbar

### [Netzwerk](/network/network_overview)
- Anzeige der DNS- und NTP-Server der Internet Private Backbone-Zugänge, mit Möglichkeit, deren Werte zu kopieren

### [VPC](/network/vpc)
- Anzeige des Standorts der Knoten dedizierter VPCs, mit ihrer Verfügbarkeitszone und ihrem Pool
- Möglichkeit, die Migration eines VPC-Knotens in einen anderen qualifizierten Pool zu bestellen
- Identifizierung statischer IPs, die zwischen einer OpenIaaS-Maschine und ihrer PRA-Kopie geteilt werden

### [Object Storage](/storage/oss)
- Anzeige und Konfiguration des automatischen Ablaufs alter Versionen eines Buckets
- Zugriff auf gelöschte Elemente und auf die Versionshistorie, wenn das Versioning des Buckets suspendiert ist

### [Marketplace](/marketplace)
- VMware-Bereitstellung: Beibehaltung des ausgewählten Images und der Netzwerkzuordnungen bei Hin- und Rückfahrten im Assistenten
- OpenIaaS-Bereitstellung: Anzeige eines Fehlers mit Möglichkeit zum erneuten Versuch, wenn die Details eines Images nicht geladen werden können

## v5.4.0 — 2026-11-24

### [Metriken](/console/metrics/concepts)
- Metrikdiagramme: die Alarmgrenzen werden nun gestrichelt dargestellt

### [Verwaltete Datenbanken](/databases_overview)
- Neues Produkt Verwaltete Datenbanken, in Beta und auf Aktivierung verfügbar: verwaltete Instanzen mit ihren Datenbanken, SQL-Konten, autorisierten Netzwerkquellen, Sicherungen, Wiederherstellung und Metriken

## v5.3.1 — 2026-11-23

### [VM Instances](/public_cloud/vm_instances)
- Aktualisierung des Laufwerkimports gemäß Instanzfamilie

## v5.3.0 — 2026-11-23

### [Console](/console)
- Redesign: visuelle Feinschliffe der Modale, der Assistenten zur Erstellung virtueller Maschinen und des Bestell-Tunnels
- Ressourcenwähler: Löschen der Suche mit dem Kreuz zeigt die gesamte Liste erneut an
- Guest Tools: ihr Status wird automatisch nach dem Start oder Neustart einer virtuellen Maschine aktualisiert (VMware, OpenIaaS, VM Instances)

### [Console — Aktivitäten](/console)
- Aktivitäten: genauere Chronologie der durchgeführten Aktionen, nun aus der Detailansicht einer Aktivität abrufbar
- Jeder Benutzer kann nun seine eigenen Aktivitäten einsehen und deren Aktualisierung in Echtzeit verfolgen, ohne besondere Berechtigung; die Berechtigung activity_read ermöglicht das Einsehen aller Aktivitäten des Tenants

### [Kostenmanager](/console/billing/concepts)
- Verbrauchsbericht: neue Darstellung in Tabellenform, mit einklappbaren Gruppen nach Produkt, Suche und CSV-Export

### [Bestellungen](/console/orders)
- CSV-Export der Bestellliste, optional mit den ausgelieferten öffentlichen IP-Adressen

### [Support](/console)
- Eingriffe: neue Darstellung nach Tag gruppiert, mit Filtern nach Kategorie und Status sowie der Auswahl des Zeitraums

### [Metriken](/console/metrics/concepts)
- Registerkarte Virtuelle Maschinen: neue Unterregisterkarte Diagramme (eine Kurve pro virtueller Maschine), mit Datumsfilter und Filtern nach virtueller Maschine, Host, Cluster oder Pool (VMware, OpenIaaS)

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Laufwerk hinzufügen: der Datastore-Cluster (SDRS) der virtuellen Maschine ist vorausgewählt
- Dashboard: der Zähler „VMs mit duplizierten MAC-Adressen" zählt die virtuellen Maschinen und nicht mehr deren Netzwerkkarten

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Dashboard: der Zähler „VMs mit duplizierten MAC-Adressen" zählt die virtuellen Maschinen und nicht mehr deren Netzwerkkarten

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Compute: die Host-Liste kann nach Verfügbarkeitszone sortiert werden
- Löschung eines Block Storage: die Konsole verlangt, dass er im Wartungsmodus ist und ein anderer Block Storage des Pools aktiv bleibt
- Löschung eines Block Storage: der Button Löschen wird aktiviert, sobald der eingegebene Name übereinstimmt, ohne das Feld zu verlassen

### [VM Instances](/public_cloud/vm_instances)
- Möglichkeit, ein Laufwerk aus dem Object Storage zu importieren; wenn der Bucket den Zugriff von VM Instances noch nicht erlaubt, ermöglicht der Assistent, ihn zu erteilen
- Registerkarte Informationen: Anzeige des Status der Guest Tools
- Quotas: die Beschriftungen präzisieren, dass das Quota innerhalb des verfügbaren Bestands gilt und dass ein Lagerausfall unabhängig vom Quota auftreten kann
- Die Registerkarten einer virtuellen Maschine sind in der Liste und in der Detailansicht in derselben Reihenfolge
- Aktualisieren einer virtuellen Maschine lädt die angezeigte Registerkarte neu (Netzwerkkarten oder Snapshots)

### [VPC](/network/vpc)
- VPC-Bestellung: Das Angebot „Gemeinsam genutzte" ist weiterhin verfügbar, das Angebot „Dediziert" erfordert eine OpenIaaS-Umgebung

### [Object Storage](/storage/oss)
- Private oder benutzerdefinierte Buckets: Möglichkeit, der Konsole und VM-Instanzen Zugriff zu gewähren, ohne deren IP-Adressen einzugeben
- Whitelist eines Buckets: Die von der Plattform hinzugefügten Adressen (Cloud Temple-Zugriff, verwaltete Adressen) sind nach Herkunft gruppiert, getrennt von den von Ihnen eingegebenen Adressen

### [Marketplace](/marketplace)
- Erstellung einer virtuellen Maschine aus dem Marketplace: Eine Meldung erinnert daran, das Passwort des möglichen Standardkontos des Images zu ändern, mit einem Link zu dessen Datenblatt

## v5.2.0 — 2026-11-06

### [Console](/console)
- Liste der virtuellen Maschinen: Der Button zum Öffnen der Konsole befindet sich nun direkt auf jeder Zeile, außerhalb des Aktionsmenüs
- Konsole der virtuellen Maschinen: Die Aktionen der Symbolleiste sind hinter einem schwebenden Button zusammengefasst, der in dem Fenster verschoben werden kann
- Netzwerkkarten (OpenIaaS, VM Instances): Die Meldung über die IP-Adressabweichung benennt das private Netzwerk und gibt bei einer ausgeschalteten Maschine an, dass die konfigurierte Adresse beim ersten Start per DHCP zugewiesen wird
- Seiten Berechnung und Speicher (VMware, OpenIaaS): Der auf- oder zugeklappte Zustand des Menüs für Cluster und Pools wird für jede Seite gespeichert, und das zugeklappte Menü zeigt die aktuelle Auswahl bei der Mausbewegung
- Beendigung der Wartung eines VMware-Datastores oder eines OpenIaaS-Block-Speichers: blockiert, solange eine Löschung auf der Ressource oder einem ihrer übergeordneten Elemente (Cluster, Pool, Verfügbarkeitszone) läuft
- Datumsfilter: Ein Zeitraum kann auf einen einzigen Tag beschränkt werden, indem die Start- und Endzeiten eingestellt werden
- Tenant-Auswahl: Der aktuelle Tenant wird nun aufgelistet und mit „Aktuell" markiert

### [Console — Aktivitäten](/console)
- Protokolle: Der Filter „Erstellungsdatum" ist nun in den Registerkarten „Letzte" und „Archiviert" identisch und ermöglicht die Auswahl der Stunden

### [Console — Benachrichtigungen](/console)
- Möglichkeit, Erfolgsmeldungen zu verstecken, entweder direkt aus der Benachrichtigung oder aus dem Benutzerprofil

### [Support](/console)
- Vorfälle: Hinzufügung der Paginierung

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- CSV-Export der virtuellen Maschinen: Neue Spalte VLAN in den detaillierten Informationen

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Änderung der vCPU: Die Anzahl der vCPU kann die Anzahl der Kerne des kleinsten Hosts im Pool nicht mehr überschreiten, und es werden nur kompatible Kerne-pro-Socket-Werte angeboten

## v5.1.0 — 2026-10-30

### [Console](/console)
- Neues Thema „System", das automatisch den hellen oder dunklen Modus des Betriebssystems folgt, standardmäßig angewendet, wenn kein Thema ausgewählt wurde
- Kopieren der UUID aus dem Aktionsmenü jeder Zeile der Liste der virtuellen Maschinen
- Banner für Dateiübertragungen: Erweiterte Fortschrittsleiste, Titel und Beschriftungen an den Zustand der Übertragungen angepasst
- CSV-Export der Diagramme: Daten im Format der Sprache der Konsole

### [Console — Organisation](/console/iam/concepts)
- Liste der Tenants: Der Name eines Tenants, der gerade erstellt wird, wird nun nach einem Neuladen der Seite beibehalten und anderen Eigentümern der Organisation angezeigt

### [Kostenmanager](/console/billing/concepts)
- Der Verbrauchsbericht wird zu einer Registerkarte des Kostenmanagers, die allein angezeigt wird, wenn die Kostenverfolgung nicht aktiviert ist
- Anzeige des Markennamens der SKU in Diagrammen, Tabellen und im Verbrauchsbericht; der technische Name bleibt in den Tabellen und im Bericht angegeben
- Filter nach Produkt, SKU und Tenant im Diagramm „Monatlicher Verbrauch", automatisch angewendet beim Klick auf einen Anteil eines Kreisdiagramms in der Vorschau
- Farben werden jedem Produkt, SKU und Tenant zugewiesen, statt nach ihrer Position in den Diagrammen: Filter ändern die Farben nicht mehr
- Vergleichsmodus: Die Entwicklung über den Zeitraum beginnt mit dem ersten verbrauchten Monat und weist auf neue Verbrauchsmengen hin

### [Bestellungen](/console/orders)
- Das Menü Bestellungen wird unter den Marketplace verschoben, nach dem Katalog
- Auswahlfelder für Bestelltypen (Verfügbarkeitszonen, Cluster, Datastores, Pools, Block-Speicher, Bare-Metal-Server und -Volumes): Anzeige des Markennamens und seiner Beschreibung

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Migration zwischen Clustern: Ein Fehlschlag der Kompatibilitätsprüfung zeigt keine technische Detailinformation mehr an

### [VM Instances](/public_cloud/vm_instances)
- Anzeige des begrenzten Bestands bei Speichertypen, in der Liste und, für den ausgewählten Typ, direkt im Feld
- Größe einer Festplatte: Eine Überschreitung des Maximums zeigt nun einen Fehler an, der die Ursache erklärt (Limit des Speichertyps oder verbleibendes Kontingent)

### [LLMaaS](/llmaas)
- Test eines Modells: Fehler bei Senden, Transkription und Mikrofon zeigen die Meldung des Dienstes oder eine übersetzte Beschriftung an, statt eines technischen Codes

## v5.0.0 — 2026-10-15

### [Console](/console)
- Neue Konsole: Komplettes Redesign der Oberfläche, mit neuem Design und dunklem Thema
- Auswahl des hellen oder dunklen Themas aus dem Profil, mit Vorschauen
- Geführter Rundgang durch die neue Konsole bei der ersten Anmeldung
- Rückkehr zur vorherigen Version der Konsole möglich, aus dem Fenster „Neuigkeiten", solange diese verfügbar bleibt
- Navigation: Die Produkte sind in einer einzigen Sektion zusammengefasst, der Marketplace ist unter dem Kostenmanager platziert und „Public Cloud" wird zu „VM Instances"
- SecNumCloud-Hinweis im Kopf der Seiten der zertifizierten Produkte
- Mehrstufige Formulare schließen sich nicht mehr durch einen Klick außerhalb des Fensters
- Neue Detailseite der virtuellen Maschinen VMware, OpenIaaS und VM Instances, die Informationen, Verbrauch und letzte Aktivitäten zusammenfasst
- Aktionsmenü auf jeder Zeile der Liste der virtuellen Maschinen

### [Console — Aktivitäten](/console)
- Detail der Aktivitäten angereichert mit den betroffenen Ressourcen im Verlauf ihres Fortschritts

### [Kostenmanager](/console/billing/concepts)
- Kreisdiagramme der Vorschau klickbar, um direkt zum Detail des Verbrauchs zu gelangen

### [Bestellungen](/console/orders)
- Neue Darstellung des Details einer Bestellung

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Seiten Berechnung und Speicher überarbeitet: Cluster-Kopf mit dessen Verbrauch und neue Host- und Datastore-Karten

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Seiten Berechnung und Speicher überarbeitet: Pool-Kopf mit dessen Verbrauch und neue Host-, Block-Speicher- und Verfügbarkeitszonen-Karten

### [VM Instances](/public_cloud/vm_instances)
- Die Informationen einer virtuellen Maschine bleiben während einer laufenden Operation einsehbar

### [Object Storage](/storage/oss)
- Überarbeiteter Datei-Explorer: Verzeichnisbaum, Detailpanel, Drag-and-Drop und Verfolgung der Übertragungen in der Liste
- Anzeige und Wiederherstellung gelöschter Dateien auf versionierten Buckets

### [Bastion](/bastion)
- Button „Alles kopieren" für das Deployment-YAML im Detail einer Appliance

### [Marketplace](/marketplace)
- Karte eines Marketplace-Elements: Inhaltsverzeichnis und rechte Spalte beim Scrollen sichtbar

## v4.53.2 — 2026-10-23

### [Console](/console)
- Kleinere technische Verbesserungen

## v4.53.1 — 2026-10-15

### [Console](/console)
- Kleinere technische Verbesserungen

## v4.53.0 — 2026-10-14

### [Console](/console)
- Schutz laufender Dateiübertragungen bei Ablauf der Sitzung: Unterbrechung der automatischen Umleitung, Anzeige des Fortschritts und Möglichkeit, sich in einem neuen Tab erneut anzumelden

### [Console — Organisation](/console/iam/concepts)
- Löschung eines Tenants: Die Bestätigungsanweisung wird nun über dem Eingabefeld angezeigt

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Möglichkeit, den Neustart eines ESX-Hosts aus der Host-Liste anzufordern

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Möglichkeit, den Neustart eines XCP-Hosts aus der Host-Liste anzufordern, mit einer Warnung zur Pool-Verfügbarkeit, wenn der letzte aktive Host betroffen ist

### [VM Instances](/public_cloud/vm_instances)
- Anzeige der Beta-Badges auf den betroffenen Instanzfamilien und Speicherklassen
- Anzeige der Verfügbarkeits- und niedrigen-Bestands-Indikatoren nach ausgewählter Familie, Zone und Speicherung, mit Deaktivierung der nicht verfügbaren Optionen
- Import einer VHD- oder VMDK-Datenfestplatte aus dem Object Storage des Tenants, mit Dateiauswahl und Fortschrittsverfolgung
- Beschränkung auf 8 Netzwerkkarten pro virtuelle Maschine, mit Angabe des Limits bei der Erstellung und beim Hinzufügen einer Karte
- Anzeige des Speicherpreises und der geschätzten Kosten beim Hinzufügen einer Festplatte sowie der Kosten nach Erweiterung
- Identifizierung virtueller Maschinen im Fehlerzustand durch einen dedizierten Status und Hinzufügen des entsprechenden Filters
- Erstellung, Wiederherstellung und Änderung der Sicherungsrichtlinie einer virtuellen Maschine: Nur mit der Instanzfamilie kompatible Richtlinien werden angeboten
- Wiederherstellung einer Sicherung: Nur Instanzfamilien, auf die die Sicherung wiederhergestellt werden kann, werden angeboten

## v4.52.2 — 2026-10-09

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Möglichkeit, den letzten Speichercluster von einem Hypervisor-Cluster zu trennen

## v4.52.0 — 2026-10-06

### [IaaS VMware — Backup](/iaas_vmware)
- Wiederherstellung einer virtuellen Maschine, deren Festplatten auf mehreren Datastores verteilt sind: Auswahl eines Ziel-Datastores für jeden Quell-Datastore

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Registerkarte Snapshots: Identifizierung des Typs jedes Snapshots (manuell, Sicherung, Replikation, verwaist)
- Neuverlegung einer virtuellen Maschine: Möglichkeit, den Quell-Host beizubehalten, um nur den Speicher zu migrieren, nun auch auf einem Ein-Host-Pool verfügbar

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Master-Host: Entfernung der Wartungsaktionen und Angabe des Weges für dessen Löschung (Löschung seines Pools)
- Speicher: Wartungsmodus und Beendigung des Wartungsmodus eines Block-Speichers aus der Konsole

### [IaaS OpenSource — Backup](/iaas_opensource)
- Sicherungsberichte: Die Ausführungen einer Richtlinie sind nach Startdatum sortiert, von der neuesten zur ältesten

### [Marketplace](/marketplace)
- Deployment eines Images: Vorausfüllen der cloud-init-Konfiguration (user-data und Netzwerkkonfiguration), die vom Image bereitgestellt wird, vor dem Deployment änderbar

## v4.51.0 — 2026-09-18

### [Console — Organisation](/console/iam/concepts)
- Hinzufügen einer Spalte „Typ" (SecNumCloud / Legacy) in der Tenant-Liste
- Der Favorit eines Tenants wird nun durch ein „Favorit"-Badge in der Tenant-Liste angezeigt

### [Identität & Zugriff (IAM)](/console/iam)
- Klärung der Auswirkungen der erneuten Registrierung eines Benutzers: Das Bestätigungsdialogfeld gibt an, dass eine neue Registrierungs-E-Mail gesendet wird

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Senden von System-Tastenkürzeln (Alt+Tab, ⌘, Esc…) an die Konsole der virtuellen Maschine im Vollbildmodus (API Keyboard Lock, Chromium-Browser)

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Klärung der Warnung bei der Verschiebung einer virtuellen Festplatte: Die zugehörigen virtuellen Maschinen werden nicht mehr als ausgesetzt gemeldet, nur bestimmte Aktionen sind vorübergehend nicht verfügbar

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Details eines Pools: Anzeige und Verwaltung von Block Storage aus Compute und der Hosts aus Storage (kreuzverweisende Tabs)

## v4.50.0 — 2026-09-10

### [Console](/console)
- Aktualisierung der angezeigten Quoten-Einheiten (GiB)

### [Console — Organisation](/console/iam/concepts)
- Anzeige des Vorbereitungsfortschritts eines Tenants bei seiner Erstellung

### [Bestellungen](/console/orders)
- Hinzufügung des Befehls zur Löschung einer öffentlichen VPC-IP
- Hinzufügung des Befehls zur Löschung einer Private-Backbone-IP

### [VPC](/network/vpc)
- Anzeige des Konfigurationsstatus und Auswahl einer statischen IP bei Operationen an virtuellen Maschinen
- Möglichkeit, ein VPC-Netzwerk auszuwählen und darin eine statische IP zu konfigurieren, in allen Formularen, die eine Netzwerkkonfiguration für eine virtuelle Maschine erfordern (Erstellung, Bereitstellung, Migration, Wiederherstellung, Export)

## v4.49.3 — 2026-09-09

### [Bare Metal](/iaas_bare-metal)
- Hinzufügen der Spalte „Fabric" im Netzwerk-Tab eines Bare-Metal-Servers

## v4.49.1 — 2026-09-03

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Die Aktion „Öffentliche IP zuordnen" im Tab „Netzwerkkarten" ist ausgegraut, wenn das Gateway des VPC nicht aktiviert ist

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Die Aktion „Öffentliche IP zuordnen" im Tab „Netzwerkkarten" ist ausgegraut, wenn das Gateway des VPC nicht aktiviert ist

### [VM Instances](/public_cloud/vm_instances)
- Die Aktion „Öffentliche IP zuordnen" im Tab „Netzwerkkarten" ist ausgegraut, wenn das Gateway des VPC nicht aktiviert ist

## v4.49.0 — 2026-08-31

### [Console](/console)
- Automatischer Start des Willkommens-Tutorials bei der ersten Anmeldung eines Benutzers
- Entfernung der Fehlerbenachrichtigungen beim Laden des Dashboards, wenn die Umgebungen nicht provisioniert sind

### [Console — Organisation](/console/iam/concepts)
- Anzeige des Aktivierungspreises eines Tenants im Erstellungsdialog im Organisationsmodus

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Zuordnung und Entzug einer öffentlichen IP über den Tab „Netzwerkkarten" einer an ein VPC angeschlossenen virtuellen Maschine

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Anzeige des Blade-Typs statt dessen Beschreibung in der „Klasse" der Cluster

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Die bei der Größenanpassung einer virtuellen Maschine angebotene Anzahl an vCPUs ist nun durch ihre maximale Kapazität begrenzt
- Zuordnung und Entzug einer öffentlichen IP über den Tab „Netzwerkkarten" einer an ein VPC angeschlossenen virtuellen Maschine

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Anzeige des Blade-Typs statt dessen Beschreibung in der „Klasse" der Pools

### [IaaS OpenSource — Backup](/iaas_opensource)
- Hinweis bei der Wiederherstellung, dass die ursprüngliche virtuelle Maschine nicht ersetzt wird: Eine neue, mit Datum versehene virtuelle Maschine wird erstellt

### [VM Instances](/public_cloud/vm_instances)
- Ausblenden der Felder und explizite Meldung, wenn kein Speicher verfügbar ist, beim Hinzufügen und Erweitern einer Festplatte
- Zuordnung und Entzug einer öffentlichen IP über den Tab „Netzwerkkarten" einer an ein VPC angeschlossenen virtuellen Maschine
- Möglichkeit, ein benutzerdefiniertes Template auszuwählen (freie vCPU und RAM, innerhalb der Grenzen der Instanzfamilie) bei der Erstellung, Wiederherstellung und Größenanpassung einer VM-Instanz

### [Bare Metal](/iaas_bare-metal)
- Anzeige des Blade-Typs statt dessen Beschreibung in der „Klasse" der Bare-Metal-Server

### [Netzwerk](/network/network_overview)
- Reservierung von Interco-IPs: Blockierung der Netzwerk- und Broadcast-Adressen sowie Indikator „Reserviert" bei reservierten IPs

### [VPC](/network/vpc)
- Der Button „Neues VPC" in der Liste ist nun ausgegraut, wenn die VPC-Grenze erreicht ist

## v4.48.0 — 2026-08-13

### [Console](/console)
- Verbesserung der Persistenz der Sprachauswahl, nun an das Benutzerprofil gebunden

### [Console — Organisation](/console/iam/concepts)
- Die Produkte eines Tenants werden nun danach gruppiert, ob sie modifizierbar, nicht deaktivierbar oder nicht verfügbar sind, mit dem Grund der Sperre

### [Kostenmanager](/console/billing/concepts)
- Die Sektion Kostenmanager wird nicht mehr auf dem Organisations-Dashboard angezeigt, wenn die Organisation nicht dafür qualifiziert ist
- Anzeige einer Fehlerkarte statt eines Nullwerts, wenn das Abrufen der Verbräuche auf dem Organisations-Dashboard fehlschlägt
- Die Zeilen des Support-Plans werden nun unter „Support" in den Kosten pro Tenant zusammengefasst, statt unter einem Tenant „Unbekannt"

### [Bestellungen](/console/orders)
- Explizite Meldung, wenn nicht genügend Speicherplatz für einen Speichertyp verfügbar ist, bei der Bestellung einer Verfügbarkeitszone oder eines Pools

### [Support](/console)
- Die Beschreibungen und die Incident-Nachberichte werden nun formatiert (Markdown) auf der Seite Incidents
- Die globalen Support-Meldungen werden nun im Organisationsmodus angezeigt

### [VM Instances](/public_cloud/vm_instances)
- Die bei der Erstellung einer VM-Instanz angezeigte geschätzte Kostenangabe ist nun monatlich, auf Basis von 730 h/Monat

### [VPC](/network/vpc)
- Der Name des VPC wird nun vor dem des Netzwerks in den Netzwerk-Auswahlfeldern angezeigt
- Der Name des VPC steht nun vor dem des Netzwerks im Tab Netzwerkkarten der virtuellen Maschinen
- Angleichung der Farben der VPC-Typ-Labels (gemeinsam genutzte, dedizierte) mit denen der Netzwerke
- Die Option VM-Instanzen ist nun über das Formular zur Zuordnung einer statischen IP verfügbar
- Bereits mit einer statischen IP verbundene Netzwerkkarten sind nun im Zuordnungsformular ausgegraut

### [Object Storage](/storage/oss)
- Auswahl des Adressierungsstils (path-style oder virtual-hosted) bei der Generierung eines Freigabelinks für eine Datei
- Warnung für Buckets, deren Name nicht DNS-kompatibel ist: nur der path-style-Zugriff ist möglich

### [Marketplace](/marketplace)
- Nur die mit dem ausgewählten Image kompatiblen Verfügbarkeitszonen werden nun bei der Bereitstellung aus dem Marketplace angeboten
- Der Preis eines aus dem Marketplace bereitgestellten Produkts als VM-Instanz weist nun darauf hin, dass er nach CPU, RAM und Speicher berechnet wird

### [Housing (Colocation)](/housing)
- Hinzufügen der Schnittstellentypen 1000BASE-SX und 10GBASE-SR zur Platzreservierung in der Colocation

## v4.47.0 — 2026-07-30

### [Console](/console)
- Die Swagger-Dokumentation des Moduls Bestellungen ist nun verfügbar

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Bei der Bereitstellung einer virtuellen Maschine werden nun nur die bereitstellungsfähigen Elemente des Katalogs (OVF und virtuelle Maschinen-Templates) angeboten

### [VM Instances](/public_cloud/vm_instances)
- Die geschätzte Kostenangabe (stündlich) wird nun bei der Erstellung einer Instanz angezeigt, mit der Aufschlüsselung nach Position (vCPU, RAM, Festplatten)

### [VPC](/network/vpc)
- Bei der Bestellung eines neuen VPC können Sie nun eine Bereitstellung auf einer dedizierten Umgebung (Ihre OpenIaaS-Infrastruktur) oder auf einer gemeinsam genutzten Umgebung (unter Vorbehalt eines Abonnements des Produkts VM-Instanzen) wählen

### [Object Storage](/storage/oss)
- Großbuchstaben werden nun im Namen eines Buckets abgelehnt, gemäß den Benennungsregeln

### [Marketplace](/marketplace)
- Sie können nun eine VM-Instanz (Public Cloud) direkt aus der Produktseite des Marketplaces bereitstellen

## 2026-07-27 — Managed Datenbanken (Preview)

### [Managed MariaDB](/managed_mariadb)
- Das Bereitstellungsmodell Distributed wurde in MultiAZ umbenannt
- Die Instanz-Templates reichen nun bis 6X-Large (32 vCPU und 128 Gio Speicher) und der Speicher ist hot-swappable bis 512 Gio erweiterbar
- Veröffentlichung von Dimensionierungsempfehlungen, die das Kalibrieren der Engine-Parameter erklären, mit einer Warnung zur Aktivierung von `performance_schema` unterhalb des Templates X-Large
- Die Wiederherstellung zu einem bestimmten Zeitpunkt wird nicht mehr angeboten: Die Backups basieren nun auf täglichen physischen Backups und logischen Exports, ohne kontinuierliche Archivierung der Transaktionsprotokolle

### [Managed PostgreSQL](/managed_postgresql)
- Neue Architektur basierend auf dem Kubernetes-Operator CloudNative-PG und dem Backup-Plugin Barman Cloud
- Drei Bereitstellungsmodelle: StandAlone als Einzelinstanz, Replica als drei asynchron replizierte Instanzen mit automatischem Failover, und Enterprise als drei synchron replizierte Instanzen auf mindestens zwei Knoten, wobei die Ausdauer ohne Blockade bei Knotenverfügbarkeit garantiert ist
- Deklarative Bereitstellung über benutzerdefinierte Kubernetes-Ressourcen, nutzbar über Terraform oder Helm, und nativer Export der Metriken nach Prometheus

## v4.46.0 — 2026-07-24

### [Console — Organisation](/console/iam/concepts)
- Sie können nun einen Tenant direkt von der Seite Tenants aus erstellen, indem Sie die zugehörigen Produkte auswählen

### [Console — Aktivitäten](/console)
- Die Aktivitätsprotokolle können nun nach Modul gefiltert werden

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Die öffentliche IP-Adresse wird nun in der Liste der Netzwerkschnittstellen einer an ein VPC angeschlossenen virtuellen Maschine angezeigt
- Ein Tab „Status" ist nun in den Details einer virtuellen Maschine verfügbar, erreichbar aus der Liste

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Sie können nun eine VMware-Replikation zwischen Verfügbarkeitszonen bestellen

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Die Liste der Netzwerkschnittstellen einer an ein VPC angeschlossenen virtuellen Maschine zeigt nun die öffentliche IP-Adresse an
- Ein Tab „Status" ist nun in den Details einer virtuellen Maschine verfügbar, die aus der Liste geöffnet wurde

### [VM Instances](/public_cloud/vm_instances)
- Die öffentliche IP-Adresse wird nun in der Liste der Netzwerkkarten einer an ein VPC angeschlossenen Instanz angezeigt
- Ein Tab „Status" ist nun in den Details einer Instanz verfügbar, erreichbar aus der Liste

### [Housing (Colocation)](/housing)
- Die Colocation-Bestellungen sind nun verfügbar: Platzreservierung, Installation und Rückbau von Geräten
- Die Colocation-Eingriffsbestellungen sind nun verfügbar: technische Begleitung und Smart Hands
- Die Colocation-Bestellungen für Verkabelung und Entkabelung (CPE) sind nun verfügbar
- Die von der Konsole nicht unterstützten Colocation-Bestellungen werden nun klar gekennzeichnet, mit einer Aufforderung, den Support zu kontaktieren

## v4.45.5 — 2026-07-23

### [VM Instances](/public_cloud/vm_instances)
- Die Erstellung einer Instanz basiert nun auf der Auswahl eines Systemimages, das die Vorlagen ersetzt

## v4.45.4 — 2026-07-22

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Bei der Konfiguration der Kerne pro Socket einer OpenIaaS-Virtual Machine wird die Prozessor-Topologie (nombre de sockets et cœurs par socket) nun explizit angezeigt

### [LLMaaS](/llmaas)
- Der Mindestbetrag für LLMaaS-Guthaben wurde geändert; siehe das [catalogue tarifaire officiel Cloud Temple](https://www.cloud-temple.com/nos-tarifs-publics/).

## v4.45.3 — 2026-07-21

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Beim Bereitstellen einer Virtual Machine wird nun die Meldung „Kein Modell verfügbar" angezeigt, wenn der Katalog leer ist

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Beim Bereitstellen einer Virtual Machine wird nun die Meldung „Kein Modell verfügbar" angezeigt, wenn der Katalog leer ist

## v4.45.2 — 2026-07-17

### [Console](/console)
- Kleinere technische Verbesserungen

## v4.45.0 — 2026-07-10

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Während einer blockierenden Operation zeigen Virtual Machines nun einen expliziten Status an: Backup, Snapshot oder Wiederherstellung läuft
- Die CPU-Bearbeitung passt sich nun an die Option zum Hinzufügen von CPU im laufenden Betrieb (CPU hot add) und an den Zustand der Virtual Machine an

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Während einer blockierenden Operation zeigen Virtual Machines nun einen expliziten Status an (sauvegarde, snapshot ou restauration en cours)
- Die Detailansicht einer Virtual Machine zeigt nun eine Nutzungsübersicht (CPU, RAM, stockage)

### [VM Instances](/public_cloud/vm_instances)
- Instanzen zeigen während einer blockierenden Operation nun einen expliziten Status an (sauvegarde, snapshot ou restauration en cours)
- Die Nutzungs-Metriken in Echtzeit (CPU, RAM, stockage) werden nun für jede Instanz angezeigt
- Die Eindeutigkeit des Namens wird nun sowohl bei der Erstellung als auch bei der Wiederherstellung einer Instanz überprüft

### [Netzwerk](/network/network_overview)
- Bei einer Bestellung mit einem Propagations-Schritt werden neue Netzwerke erst bei der endgültigen Bestätigung der Bestellung erstellt

## v4.44.2 — 2026-07-03

### [VM Instances](/public_cloud/vm_instances)
- Der Netztyp (backbone privé) wird nun auf den Netzwerkkarten einer Instanz angezeigt, einschließlich ohne die VPC-Funktion

## v4.44.1 — 2026-07-02

### [Console](/console)
- Kleinere technische Verbesserungen

## v4.44.0 — 2026-07-02

### [Bestellungen](/console/orders)
- Die Provisionierungsaktionen für Infrastruktur berücksichtigen nun die Geschäftsbereiche (calcul, réseau, VPC, bare metal…) ergänzend zu den Bestellrechten

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Das Tracking des Sendens von ISO- und OVF-Dateien wurde verbessert und es ist nun möglich, ein laufendes Senden abzubrechen

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Das Tracking des Sendens von ISO- und XVA-Dateien wurde verbessert und es ist nun möglich, ein laufendes Senden abzubrechen

### [VM Instances](/public_cloud/vm_instances)
- Die Datenträgergrößen akzeptieren keine Dezimalwerte mehr, weder bei der Erstellung einer Instanz noch beim Hinzufügen oder Erweitern eines Datenträgers

### [VPC](/network/vpc)
- Von der Netzwerkkarte einer Virtual Machine, die einem VPC-Netzwerk zugeordnet ist, können Sie nun direkt auf das betreffende VPC zugreifen (VMware, OpenIaaS et VM Instances)
- Bestimmte VPC-Bestellungen können nun parallel ausgeführt werden: Hinzufügen eines Gateways während der Erstellung eines privaten Netzwerks (et inversement), und gleichzeitige Löschung mehrerer privater Netzwerke

## 2026-06-30 — Metriken-API

### [Metriken](/console/metrics/concepts)
- Ein Zugriffstoken kann nun die Verfügbarkeit des Metrik-Dienstes über den API-Endpunkt `HEAD /v1/configuration` überprüfen

## v4.43.0 — 2026-06-30

### [Console](/console)
- Die Netzwerkauswahlelemente unterscheiden nun visuell zwischen VPC-Netzwerken und Backbone privé
- Ein interaktives Tutorial ist nun auf der Seite Utilisateurs verfügbar

### [Console — Aktivitäten](/console)
- Sie können nun die Details einer Aktivität anzeigen, indem Sie deren Zeile in den Listen Récents und Archivés aufklappen
- Jede Aktivität verfügt nun über eine eigene Detailseite, die über einen direkten Link erreichbar ist
- Die Details einer Aktivität sind nun aus den Erfolgs- und Fehlerbenachrichtigungen erreichbar
- Sie können nun das vollständige JSON einer Aktivität anzeigen, kopieren oder herunterladen
- Die Liste der archivierten Aktivitäten kann nun nach Erstellungsdatum sortiert werden

### [Bestellungen](/console/orders)
- Die Anzeige des Fortschritts einer Bestellung wurde überarbeitet

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Die Detailansicht einer Virtual Machine wird nun in einer neuen Ansicht angezeigt
- Bei der Änderung im laufenden Betrieb wird die Konsistenz zwischen CPU und Kernen pro Socket überprüft: Warnungen werden angezeigt und ungültige Werte werden nicht akzeptiert

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Sie können nun die Löschung einer IaaS-Umgebung anfordern

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Eine neue Detailansicht ist für Virtual Machines verfügbar
- Sie können nun die Liste der Virtual Machines nach Verfügbarkeitszone (AZ) filtern

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Die Seite eines Storage Repository zeigt nun das Datum des Snapshots eines Datenträgers an

### [VM Instances](/public_cloud/vm_instances)
- Die Detailansicht einer Instanz wird in einer neuen Ansicht angezeigt
- Der Button „Jetzt ein Backup starten" ist nun deaktiviert, wenn das Backup nicht verfügbar ist

### [VPC](/network/vpc)
- Die Beschreibung der öffentlichen IP-Adresse wird nun bei ihrer Zuordnung zu einem privaten Netzwerk angezeigt

### [Object Storage](/storage/oss)
- Sie können nun eine Beschreibung zu den erlaubten IP-Adressen (whitelist) eines Buckets hinzufügen

## v4.42.0 — 2026-06-22

### [Console](/console)
- Der Abschnitt „Datenschutz" wurde aktualisiert

### [Object Storage](/storage/oss)
- Die Verfügbarkeit des TLS-Wildcard-Zertifikats für den S3-Zugriff im Host-Stil wird nun angezeigt
- Sie können nun eine Datei über eine vorab signierte URL auf S3 hochladen
- Sie können nun die Versionierung auf einem Bucket aktivieren
- Sie können nun die Versionen einer Datei verwalten

## v4.41.1 — 2026-06-11

### [Bestellungen](/console/orders)
- Das Maximum bei der Bestellung eines Block Storage wurde aktualisiert

## v4.41.0 — 2026-06-08

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Die Meldungen zu den Beständen sind nun präziser bei der Bestellung von Hypervisoren oder der Erhöhung des RAM eines Clusters

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Beim Hinzufügen eines vorhandenen Datenträgers zu einer Virtual Machine wird die UUID des Datenträgers nun angezeigt, wenn mehrere Datenträger denselben Namen tragen

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Eine Warnung wird nun bei der Anfrage zur Aktualisierung des Master-Hosts eines Pools angezeigt

### [VPC](/network/vpc)
- Die Bestellung eines VPC erfordert nun, dass eine OpenIaaS-Verfügbarkeitszone bereitgestellt ist

## 2026-06-06 — MCP-Server der Console

- Hilfe-Ressource zur Authentifizierung, die die Erlangung eines persönlichen Zugriffstokens und das erwartete Header-Format beschreibt; Authentifizierungsfehler geben nun die Ursache und die Vorgehensweise an
- Konfigurationsänderung mit Auswirkungen: Die in der Serverkonfiguration eingetragene API-URL muss nun das Segment `/api` enthalten, dies muss vor dem Deployment dieser Version aktualisiert werden, andernfalls treten 404-Fehler auf. Die URL wird beim Start überprüft und die Infrastruktur für private öffentliche Schlüssel wird unterstützt

## 2026-06-05 — MCP-Server der Console

- Abfrage des Namens und der Version des bereitgestellten Servers

## v4.40.0 — 2026-06-02

### [Console](/console)
- Ein interaktiver Onboarding-Pfad ist nun verfügbar

### [Console — Organisation](/console/iam/concepts)
- Der Kostenmanager ist nun in der Organisationsansicht verfügbar
- Die Organisationsansicht verfügt nun über eine dedizierte Darstellung

### [Bestellungen](/console/orders)
- Der Netzwerkschritt erscheint nicht mehr in Bestellungen, wenn nur das Produkt VPC aktiviert ist

### [Support](/console)
- Die Support-Pläne und -Kontakte wurden aktualisiert

### [Support-Tickets](/console)
- Die Managed-Service-Funktionen wurden aus den Support-Tickets entfernt

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Die Funktionen der öffentlichen Content-Bibliothek wurden entfernt

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Der Standardwert des CloudInit-Schritts wurde für OpenIaaS-Deployments aus der Marketplace aktualisiert
- Das Senden von Sonderzeichen aus der Zwischenablage der Virtual-Machine-Konsole wurde verbessert

### [Netzwerk](/network/network_overview)
- Sie können nun die Beschreibung einer IP-Adresse löschen
- Sie können nun das Feld `description` bei der Erstellung eines virtuellen Netzwerks ausfüllen
- Sie können nun das Feld `description` bei der Änderung eines virtuellen Netzwerks ausfüllen

### [VPC](/network/vpc)
- Die Beschreibung einer VPC-Floating-IP wird nun angezeigt
- Sie können nun die Beschreibung einer VPC-Floating-IP ändern

## 2026-05-25 — MCP-Server der Console

- Jede Berechtigungsverweigerung gibt nun das betreffende Produkt und den exakten Namen der Berechtigung an, die auf dem persönlichen Zugriffstoken aktiviert werden muss

## 2026-05-24 — MCP-Server der Console

- Support-Verwaltung von einem Agenten aus: Liste und Details von Tickets, Erstellung, Kommentar, Schließung, Abfrage geplanter Wartungen und ihrer Kategorien, Tenant-Inzidenzen und Plattform-Inzidenzen
- Option zur Zerstörung nach dem Start beim Deployment aus der Marketplace
- Geführter Pfad für das Deployment einer Linux-Virtual Machine
- Direkt abrufbare Ressourcen: Glossar der IaaS OpenSource-Begriffe, Topologie eines Pools, der Hosts, Storage-Repositories, Netzwerke und Kennzahlen in einer einzigen Ansicht vereint, und Marketplace-Katalog, gefiltert auf IaaS OpenSource

## 2026-05-23 — MCP-Server der Console

- Durchsuchung des Marketplace-Katalogs mit Filtern, und technische Datenblätter IaaS OpenSource (XVA) und VMware (OVF) mit Details zu Prozessoren, Speicher, Datenträgern und exakten Namen der Netzwerkschnittstellen
- Deployment einer IaaS OpenSource Virtual Machine aus einem Katalogelement, idempotent nach Name
- Steuerung der Stromversorgung von IaaS OpenSource Virtual Machines — Einschalten, Ausschalten, Neustart, Pause, Suspendierung und Wiederaufnahme — idempotent nach Zustand
- Tracking langer Operationen über die Aktivitäten

## 2026-05-22 — MCP-Server der Console

- Erweiterte Abfrage der OpenSource-IaaS: Pools, Hosts, virtuelle Maschinen, Snapshots, Netzwerkadapter mit Erkennung doppelter MAC-Adressen, virtuelle Disks und Replikationsstatus, all diese Operationen sind nur leselbar
- Serverseitig anwendbare Filter auf all diesen Listen

## v4.39.2 — 2026-05-22

### [Netzwerk](/network/network_overview)
- Sie können nun den PTR-Eintrag einer öffentlichen IP-Adresse oder einer Interconnect-IP-Adresse löschen

## v4.39.1 — 2026-05-20

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Die Benennungskonventionen für Snapshots virtueller Maschinen wurden geändert

### [Bare Metal](/iaas_bare-metal)
- Sie können nun die Beschreibung einer Blade ändern

### [Netzwerk](/network/network_overview)
- Sie können nun den PTR-Eintrag einer Interconnect-IP-Adresse ändern

## v4.39.0 — 2026-04-23

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Bestehende Disks werden nun beim Hinzufügen einer neuen Disk angezeigt
- Bei der Verschiebung (vMotion) einer virtuellen Maschine im Modus „nur Compute-Ressource" ist es nun möglich, einen Cluster auszuwählen

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Bestehende Disks werden nun beim Hinzufügen einer neuen Disk angezeigt

### [VM Instances](/public_cloud/vm_instances)
- Die Liste der VM Instances kann nun im CSV-Format exportiert werden
- Die Anzeige der Häufigkeit einer Backup-Richtlinie wurde überarbeitet

### [Bare Metal](/iaas_bare-metal)
- Die Auswahl der Netzwerke ist nun bei der Propagation eines Netzwerks auf einen Bare Metal obligatorisch

## 2026-04-20 — Managed Datenbanken (Preview)

### [Managed MariaDB](/managed_mariadb)
- Veröffentlichung der Engine-Parameter, die mit jedem Instanz-Template verknüpft sind: `innodb_buffer_pool_size`, `innodb_buffer_pool_instances`, `max_allowed_packet` und `table_open_cache`
- Überarbeitung der Instanz-Templates: Die Obergrenze wird auf 3X-Large (8 vCPU und 32 Gio Speicher) reduziert und der maximal hot-expandierbare Speicher wird von 512 Gio auf 128 Gio reduziert

### [Managed PostgreSQL](/managed_postgresql)
- Veröffentlichung der Engine-Parameter, die mit jedem Instanz-Template verknüpft sind: `shared_buffers`, `effective_cache_size`, `work_mem` und `max_connections`
- Überarbeitung der Instanz-Templates: Die Obergrenze wird auf 3X-Large (8 vCPU und 32 Gio Speicher) reduziert und der maximal hot-expandierbare Speicher wird von 512 Gio auf 128 Gio reduziert

## v4.38.1 — 2026-04-18

### [VM Instances](/public_cloud/vm_instances)
- Die angebotenen Netzwerke werden nun bei der Erstellung einer Instance wie bei der Änderung eines Netzwerkadapters gefiltert

## v4.38.0 — 2026-04-17

### [Identität & Zugriff (IAM)](/console/iam)
- Sechs neue Berechtigungen sind verfügbar: `billing_read`, `vpc_read`, `vpc_write`, `public_cloud_vm_instances_read`, `public_cloud_vm_instances_management` und `public_cloud_vm_instances_console_access`
- Der Name des betroffenen Produkts wird nun oben in der Beschreibung jeder Berechtigung angezeigt

### [Kostenmanager](/console/billing/concepts)
- Die Oberfläche des Kostenmanagers wurde verbessert
- Die in den Verbrauchsdiagrammen angezeigte Einheit wurde aktualisiert

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Bei der Bereitstellung einer virtuellen Maschine wurde der Schritt zur Auswahl eines Marketplace-Images überarbeitet

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Sie können nun die Anzeige der Katalogseite zwischen Raster und Tabelle umschalten
- Der Schritt zur Auswahl eines Marketplace-Images bei der Bereitstellung einer virtuellen Maschine wurde aktualisiert

### [VM Instances](/public_cloud/vm_instances)
- Das Dashboard zeigt nun die Quota-Nutzung der VM Instances an
- Eine neue Seite zeigt die Liste der VM Instances
- Sie können nun eine neue Instance erstellen
- Sie können nun die Disks, Netzwerkadapter und Snapshots einer Instance einsehen und verwalten
- Sie können nun die Kapazitäten einer Instance aktualisieren und ihren Status ändern
- Sie können nun auf die Konsole einer Instance zugreifen

### [LLMaaS](/llmaas)
- Die Preisanzeige in der Verbrauchsansicht und das Formular für die Kreditaufladung wurden aktualisiert

## 2026-04-15 — Managed Datenbanken (Preview)

### [Managed MariaDB](/managed_mariadb)
- Öffnung in Preview für MariaDB Managé: StandAlone- und Distributed-Modelle als Cluster mit drei Knoten hinter einem Proxy, replizierter Speicher über drei Verfügbarkeitszonen und Verfügbarkeitszusicherung von 99,9 %

### [Managed PostgreSQL](/managed_postgresql)
- Öffnung in Preview für PostgreSQL Managé: StandAlone- und Distributed-Modelle als Cluster mit drei Knoten hinter einem Proxy, synchrone Multi-Zone-Replikation ohne Datenverlust und Punkt-in-Time-Restore

## v4.37.0 — 2026-04-02

### [Kostenmanager](/console/billing/concepts)
- Hinzufügen des voraussichtlichen Betrags auf der Verbrauchsseite für das Diagramm und den Trend
- Visuelle Verbesserung, wenn ein Fehler vorliegt oder zu wenige Daten zum Verbrauch des aktuellen Monats vorhanden sind

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Verbesserung des Formulars zum Bereitstellen einer virtuellen Maschine aus einem Katalogeintrag
- Hinzufügen der Möglichkeit, den Anzeigetyp (Raster oder Tabelle) von der Katalogseite aus zu ändern

## v4.36.0 — 2026-03-27

### [Console](/console)
- Aktualisierung der Diagramme für Metriken und Verbrauch

### [Kostenmanager](/console/billing/concepts)
- Hinzufügen der Seite Kostenmanager
- Möglichkeit, die Kosten des aktuellen Monats anzuzeigen
- Möglichkeit, die Kosten über einen Zeitraum anzuzeigen und die Trends zu vergleichen

### [Bestellungen](/console/orders)
- Blockierung der Deprovisionierung eines Hypervisor-Clusters, wenn ein Storage-Cluster angehängt ist

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Hinzufügen von Filtern und Sortierungen auf der Disk-Liste aus den Details eines Block Storage

### [VPC](/network/vpc)
- Verbesserung der Oberfläche beim Laden der Daten in den Formularen

## v4.35.4 — 2026-03-18

### [Console](/console)
- Verbesserung der Wiederverbindung zu Websockets

### [Support](/console)
- Hinzufügen einer Fallback-Lösung für die Erstellung eines Support-Tickets, wenn die Websockets getrennt sind

## v4.35.3 — 2026-03-17

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Aktualisierung der Wiederherstellung der Disks beim Laden der Replikate aus dem Tab Replikation

## v4.35.0 — 2026-03-11

### [Bestellungen](/console/orders)
- Hinzufügen der Bestellung zur Löschung eines cpool/spool-Mappings
- Hinzufügen der Bestellung zur Deprovisionierung eines privaten VPC-Netzwerks
- Änderungen an der Bestellung zur Deprovisionierung eines Bare-Metal-Volumes, es ist möglich, die Löschung aus der Volume-Liste zu bestellen
- Hinzufügen der Bestellung zur Löschung eines Bare-Metal-Volume-Mappings
- Hinzufügen der Bestellung zur Deprovisionierung eines VPC
- Blockierung der Deprovisionierung eines Datastores, wenn er der letzte eines Datastore-Clusters ist

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Möglichkeit, eine RAM-Begrenzung auf einer virtuellen Maschine hinzuzufügen

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Aktualisierung des Multi-vMotion für VMware, um VMs von einem Cluster in einen anderen zu verschieben

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Hinzufügen der Möglichkeit, einen Host zu aktualisieren
- Anzeige der Update-Informationen eines Hosts

### [Netzwerk](/network/network_overview)
- Deaktivierung des Buttons zur Löschung der Netzwerk-Propagation, wenn keine Propagation ausgeliefert ist

### [LLMaaS](/llmaas)
- Anzeige des Verbrauchs, gruppiert nach Token-Typ

## v4.34.0 — 2026-02-18

### [Console](/console)
- Major-Update der Rendering-Engine der Anwendung
- Die Menüs VMware und OpenIaaS werden nicht angezeigt, wenn nur das Metrik-Modul aktiviert ist

### [Metriken](/console/metrics/concepts)
- Möglichkeit, von den Seiten Metriken VMware und OpenIaaS im CSV-Format zu exportieren

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Bei einer Verschiebung einer virtuellen Maschine ist es nicht möglich, denselben Ziel-Host wie den aktuellen Host der virtuellen Maschine auszuwählen
- Hinzufügen des Buttons „Neuer Katalog" auf der Seite Katalog VMware

## 2026-02-04 — MCP-Server der Console

- Abfrage der Modelle virtueller Maschinen, der Netzwerke, der Hosts und der Storage-Depots der OpenSource-IaaS

## 2026-02-03 — MCP-Server der Console

- Bereitstellung des MCP-Servers (Model Context Protocol) der Konsole, authentifiziert über ein persönliches Zugriffstoken
- Abfrage und Steuerung der virtuellen Maschinen VMware von einem Agenten aus: Liste, Details, virtuelle Datacenters, Einschalten und Ausschalten

## v4.33.0 — 2026-01-21

### [Bestellungen](/console/orders)
- Hinzufügen der Bestellung zur Löschung einer Netzwerk-Propagation auf OpenIaaS

### [Metriken](/console/metrics/concepts)
- Hinzufügen von Filtern für die Metrik-Seiten VMware und OpenIaaS

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Hinzufügen der Metrik-Seite „Virtuelle Maschinen"
- Hinzufügen der Seite mit den Metrik-Details für jede VM

## v4.32.0 — 2026-01-14

### [Support](/console)
- Aktualisierung des Modals zum Schließen eines Support-Tickets

### [IaaS VMware — Backup](/iaas_vmware)
- Bei der Zuweisung einer Backup-Richtlinie auf eine Disk wird nun vorgeschlagen, die Disk zu inventarisieren, wenn sie von der Backup-Lösung nicht erkannt wird

### [Bare Metal](/iaas_bare-metal)
- Die Löschung eines BFS-Volumes auf einem Bare Metal ist nun blockiert, das Volume wird bei der Löschung des Bare Metal gelöscht
- Bei der Bestellung eines Bare Metal wird das erste Volume nun in „volume BFS" umbenannt

## v4.31.0 — 2026-01-07

### [IaaS VMware — Backup](/iaas_vmware)
- Aktualisierung der Tooltip-Erklärungen zu den verfügbaren Optionen bei der Wiederherstellung einer virtuellen Maschine

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Die Snapshots, die mit Backup-Richtlinien verknüpft sind, sind nun sichtbar
- Anzeige des mit dem Speicherort eines ISO verknüpften Hosts beim Upload und von der Katalogseite aus

### [Object Storage](/storage/oss)
- Anzeige einer erklärenden Karte aus dem Tab unvollständige MPU, wenn die IP der Konsole nicht autorisiert ist und die Anzeige des Tabs verhindert

### [Marketplace](/marketplace)
- Anzeige der Fehlerkarte beim Zugriff auf eine nicht existierende Marketplace-Seite

## v4.30.1 — 2025-12-16

### [Console](/console)
- Verbesserung der Anzeige leerer Fehler durch Standardanzeige des zurückgegebenen HTTP-Status

## v4.30.0 — 2025-12-12

### [VPC](/network/vpc)
- Möglichkeit, eine statische IP an eine benutzerdefinierte MAC-Adresse zu binden

### [LLMaaS](/llmaas)
- Bei den Verbrauchsmetriken: Filterung der Zeitreihen mit Werten gleich 0

## v4.29.0 — 2025-12-09

### [VPC](/network/vpc)
- Verbesserung der Synchronisation der Aktionen auf den VPC-Seiten
- Hinzufügen der Zuordnung einer statischen IP an eine öffentliche IP aus der Liste der statischen IPs

### [Speicher](/storage/oss)
- Hinzufügen unvollständiger MPU von der Bucket-Seite
- Möglichkeit, eine unvollständige MPU zu löschen

## v4.28.0 — 2025-11-21

### [Console](/console)
- Hinzufügen der Möglichkeit, globale Informationsmeldungen anzuzeigen, die in der gesamten Anwendung sichtbar sind

### [Bestellungen](/console/orders)
- Möglichkeit, eine LLMaaS-Kreditaufladung für den Tenant zu bestellen
- Möglichkeit, ein VPC zu bestellen
- Möglichkeit, ein privates Netzwerk in einem VPC zu bestellen
- Möglichkeit, eine öffentliche IP für das Produkt VPC zu bestellen
- Möglichkeit, die Gateway für ein VPC zu aktivieren
- Hinzufügen der Möglichkeit, die Löschung eines Tenants zu bestellen

### [Metriken](/console/metrics/concepts)
- Verbesserung der Tooltip-Anzeige auf den Metrik-Diagrammen: Es ist nun möglich, auf einen Punkt zu klicken, um das Tooltip zu fixieren und alle Daten anzuzeigen

### [Netzwerk](/network/network_overview)
- Zusammenführung der Seiten Netzwerke und Internet unter einem einzigen Produkt: Private Backbone
- Hinzufügen der PTR-Eintragungsverwaltung bei der Änderung einer öffentlichen IP
- Blockierung der Freigabe für bestimmte Netzwerktypen

### [VPC](/network/vpc)
- Integration des Produkts VPC
- Hinzufügen einer Seite mit der Liste der VPCs
- Hinzufügen einer Detailseite eines VPC
- Möglichkeit, private Netzwerke, öffentliche IPs und die Gateway eines VPC zu verwalten
- Möglichkeit, eine statische IP eines privaten VPC-Netzwerks einem VMware- oder OpenIaaS-Netzwerkadapter zuzuordnen
- Möglichkeit, eine statische IP mit einer öffentlichen IP eines VPC zu verknüpfen

### [LLMaaS](/llmaas)
- Hinzufügen eines Tabs Abrechnung auf der LLMaaS-Seite für Tenants mit aktivierter Prepaid-Funktion
- Anzeige des verbleibenden Kredits für Tenants im Prepaid-Modus, auf dem Dashboard und über den Tab Abrechnung

## v4.27.0 — 2025-11-12

### [Bestellungen](/console/orders)
- Hinzufügen einer Überprüfung des verfügbaren Bestands bei der Bestellung von Ressourcen
- Hinzufügen eines Filters nach Bestelltyp und Produkt in der Bestellliste

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Verbesserung der Konsole der virtuellen Maschinen. Bessere Tastatursteuerung und Hinzufügen einer Zwischenablage

### [IaaS VMware — Backup](/iaas_vmware)
- Hinzufügen einer Warnung auf dem Dashboard für SPP-Sicherungsvsnaps mit zu hoher Auslastung

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Verbesserung der Konsole der virtuellen Maschinen. Bessere Tastatursteuerung und Hinzufügen einer Zwischenablage

### [Marketplace](/marketplace)
- Hinzufügen der Möglichkeit, die technischen Details eines Images anzuzeigen

## v4.26.5 — 2025-11-04

### [Console](/console)
- Verbesserung der Größe der Diagramme des Dashboards beim Ändern der Fenstergröße

## v4.26.3 — 2025-10-31

### [Metriken](/console/metrics/concepts)
- Änderung der Namen der Metrik-Exports, die in den Diagrammen angezeigt werden

## v4.26.0 — 2025-10-22

### [Console](/console)
- Hinzufügen eines Buttons zum Kopieren der UUID des aktuellen Bereichs aus dem Benutzerprofil
- Komplette Überarbeitung des Dashboards
- Hinzufügen einer automatischen Wiederherstellung der Aktivitätsüberwachung, wenn die Verbindung unterbrochen wird

### [Bestellungen](/console/orders)
- Aktualisierung der Bestellformulare, um sie auf den jeweiligen Seiten bereitzustellen (Beispiel: neuer Datastore von der Seite Speicher)

### [Support](/console)
- Hinzufügen der E-Mail-Adresse der Person, die den Ticket geschlossen hat, in die Ticket-Bewertung

### [Metriken](/console/metrics/concepts)
- Überarbeitung der Erfassung der VMware-Metriken, die URL der Seite lautet nun /iaas/metrics
- Hinzufügen eines Tabs VMware-Infrastrukturmetriken auf der Rechenleistung
- Hinzufügen eines Tabs VMware-Infrastrukturmetriken auf dem Speicher
- Hinzufügen einer Metrikseite für OpenIaaS
- Hinzufügen eines Tabs OpenIaaS-Infrastrukturmetriken auf der Rechenleistung
- Hinzufügen eines Tabs OpenIaaS-Infrastrukturmetriken auf dem Speicher

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Hinzufügen der neuen extra_config-Schlüssel (guestinfo.metadata, guestinfo.metadata.encoding, guestinfo.userdata, guestinfo.userdata.encoding)
- Blockierung der Auswahl eines Hostclusters ohne aktiven Host
- Bei der Erstellung einer VMware-Virtuellen Maschine erfolgt die Auswahl des Vcenters nun basierend auf der gewählten Verfügbarkeitszone
- Hinzufügen von Beschränkungen für Namen und Beschreibungen beim Hochladen einer Datei auf VMware

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Beim Hinzufügen einer OpenIaaS-Festplatte werden Speicher, die nicht zum Pool der virtuellen Maschine gehören, nun gefiltert
- Bei einem Snapshot ist die Option zur Aufnahme des Speichers nun standardmäßig deaktiviert

### [IaaS OpenSource — Backup](/iaas_opensource)
- Hinzufügen der Möglichkeit, eine Sicherung über den Tab Sicherungen einer OpenIaaS-Virtuellen Maschine auszuführen

### [Netzwerk](/network/network_overview)
- Entfernung der Einschränkung, die die Auswahl mehrerer Netzwerktypen auf der Seite der virtuellen Netzwerke verhinderte

### [Object Storage](/storage/oss)
- Optimierung der Abrufung der Dateien eines Buckets

### [PaaS OpenShift](/paas_openshift)
- Hinzufügen einer Seite mit der Liste der OpenShift-Cluster
- Hinzufügen einer Detailseite eines OpenShift-Clusters

### [Marketplace](/marketplace)
- Hinzufügen eines Filters nach UUID und Möglichkeit, die UUID eines Elements zu kopieren

## v4.25.0 — 2025-10-16

### [Marketplace](/marketplace)
- Aktualisierung der Verwendung der erweiterten Konfiguration und der OVF-Eigenschaften bei der Bereitstellung einer VMware-Virtuellen Maschine

## v4.24.0 — 2025-09-24

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Möglichkeit, ein Image einer virtuellen Maschine aus der Liste der virtuellen Maschinen bereitzustellen

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Möglichkeit, ein Image einer virtuellen Maschine aus der Liste der virtuellen Maschinen bereitzustellen

### [Netzwerk](/network/network_overview)
- Hinzufügen einer Validierung, um die Löschung der Freigabe eines Netzwerks zu blockieren, wenn das Netzwerk in einem anderen Tenant propagiert wird

### [Marketplace](/marketplace)
- Hinzufügen des Produkts Marketplace
- Hinzufügen einer Seite mit der Liste der im Katalog verfügbaren Lösungen
- Hinzufügen einer Seite zur Anzeige der Details einer Lösung
- Möglichkeit, ein Image einer virtuellen Maschine in einer OpenIaaS- oder VMware-Umgebung aus den Details einer Lösung bereitzustellen
- Möglichkeit, einen Partner für eine Managed-Services-Lösung zu kontaktieren

## v4.23.0 — 2025-09-12

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Hinzufügen der Unterstützung für 4 neue extra_config-Werte

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Nicht die HA-Warnung auf den betroffenen VMs anzeigen, wenn das lokale ISO nicht eingebunden ist
- Beim Hinzufügen oder Vergrößern einer Festplatte anzeigen, ob das verknüpfte SR für eine Replikationskonfiguration verwendet wird

### [IaaS OpenSource — Backup](/iaas_opensource)
- Hinzufügen des AZ-Namens auf dem Sicherungsbericht

### [Object Storage](/storage/oss)
- Aktualisierung der Informationen zum Lebenszyklus eines Buckets

### [LLMaaS](/llmaas)
- Hinzufügen des Produkts LLMaaS
- Hinzufügen der Liste der verfügbaren Modelle
- Hinzufügen der Liste der API-Keys mit der Möglichkeit, neue zu erstellen
- Hinzufügen des Verbrauchs nach Modellen und nach Keys
- Hinzufügen der Details eines Modells
- Möglichkeit, ein Modell zu testen

## v4.22.1 — 2025-09-10

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Änderung der Warnungen bezüglich der gewählten Festplattenformat-Konfiguration bei einem VMotion mit Storage

## v4.22.0 — 2025-09-02

### [Bestellungen](/console/orders)
- Hinzufügen der Bestellung einer Löschung der Netzwerkpropagation von der Seite aller Bestellungen, alle verfügbaren Bestellungen sind nun von dieser Seite aus zugänglich

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Aktualisierung der Bedingungen für die Änderung des Festplattenformats beim Verschieben einer virtuellen Maschine und Hinzufügen von Informationen zum aktuellen Festplattenformat bei einer Festplattenkonfiguration

## v4.21.0 — 2025-08-22

### [Console](/console)
- Aktualisierung der Anzeige, wenn keine Daten erstellt/provisioniert wurden oder wenn ein Fehler bei der Abrufung von Informationen auftritt.

### [Support](/console)
- Öffnen der Support-Dialoge mit dem zugehörigen Service vorselektiert
- Hinzufügen eines Badges im Menü und in der Navbar, wenn ein Support-Ticket eine Antwort benötigt

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Hinzufügen der Möglichkeit, die Liste der VMware-Replikate als CSV zu exportieren
- Verbesserung des RAM-Auswahl-Sliders bei bestimmten Bestellungen
- Hinzufügen der Verwaltung der Optionen Static differed and immediate für vMotion

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Blockierung der Löschung eines nicht leeren Clusters oder mit Hosts/Datastores, die nicht im Wartungsmodus sind

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Hinzufügen der Möglichkeit, die Liste der OpenIaaS-Replikate und der zugehörigen Richtlinien als CSV zu exportieren
- Hinzufügen von Details zu den von den virtuellen Maschinen verwendeten Tools (pvDrivers, managementAgent und tools)
- Hinzufügen von Überprüfungen für die Hochverfügbarkeit (HA)

### [Netzwerk](/network/network_overview)
- Änderung der Auswahl einer IPv4-Adresse mit einer verfügbaren Liste

## v4.20.0 — 2025-07-29

### [Bestellungen](/console/orders)
- Hinzufügen von Informationen zu begrenzten Beständen und Lieferengpässen bezüglich der Rechenressourcen bei der Bestellung einer neuen Verfügbarkeitszone

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Hinzufügen einer VMware-Tools-Option zur Synchronisierung der Uhrzeit mit dem Host
- Aktualisierung der Bedingungen für die Verschlüsselung einer virtuellen Maschine

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Entfernung der Informationen zur letzten Ausführung der Replikationsrichtlinien, die zu Verzögerungen führten
- Verwaltung des TX-Checksumming für Netzwerkadapter
- Hinzufügen einer Warnung zur OpenIaaS-Replikation, wenn die Anzahl der AZs kleiner als 2 ist
- Hinzufügen der Hochverfügbarkeit (HA) für Pools und virtuelle Maschinen

## v4.19.0 — 2025-07-24

### [Bestellungen](/console/orders)
- Aktualisierung der Bestellung öffentlicher IPs mit der Möglichkeit, ein IPv6-Präfix zu bestellen
- Aktualisierung der Anzeige der verfügbaren Bestellungen, wenn keine Umgebung provisioniert ist

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Hinzufügen eines Replikationsfilters in der Liste der virtuellen Maschinen
- Aktualisierung des Dialogs zur Erstellung einer virtuellen Maschine

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Hinzufügen eines Replikationsfilters in der Liste der virtuellen Maschinen

### [Netzwerk](/network/network_overview)
- Aktualisierung der Seite Internet mit der Hinzufügung der IPv6-Verwaltung

## v4.18.0 — 2025-07-15

### [Console](/console)
- Aktualisierung der Anzeige, wenn keine Daten erstellt/provisioniert wurden oder wenn ein Fehler bei der Abrufung von Informationen auftritt.

### [Bestellungen](/console/orders)
- Aktualisierung der Internet-Schritte bei der Bestellung einer neuen Verfügbarkeitszone oder eines neuen Pools

### [Support](/console)
- Hinzufügung eines Sicherheitsdienstes für jedes Produkt bei der Erstellung eines Support-Tickets

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Hinzufügung eines Links von einem auf einem Controller gemounteten ISO zum entsprechenden Element im Katalog

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Hinzufügung einer OpenIaaS-Replikationsseite mit der Liste der Replikate und der Replikationsrichtlinien
- Möglichkeit, eine Replikationskonfiguration zu einer OpenIaaS-Virtuellen Maschine hinzuzufügen und zu entfernen
- Möglichkeit, eine Replikationsrichtlinie zu erstellen und zu löschen
- Möglichkeit, ein Replikat wiederherzustellen
- Möglichkeit, virtuelle Maschinen im CSV-Format zu exportieren.

## v4.17.0 — 2025-06-20

### [Bestellungen](/console/orders)
- Möglichkeit, einen OpenIaaS-Pool zu bestellen
- Möglichkeit, die Zuordnung eines vorhandenen Volumes zu einem vorhandenen Bare Metal von der Bare-Metal-Seite, von der Volume-Seite und von der Bestellseite zu bestellen

### [Support](/console)
- Möglichkeit, eine Datei auf einem Support-Ticket zu löschen
- Die Beschreibung zur Zufriedenheit bei der Schließung eines Tickets ist jetzt optional

## v4.16.0 — 2025-06-04

### [Console](/console)
- Hinzufügung der englischen Übersetzungen auf der Seite der Verbrauchsberichte im Bestellmenü

### [Bestellungen](/console/orders)
- Möglichkeit, die Größenvergrößerung eines Bare-Metal-Volumes zu bestellen
- Möglichkeit, die Größenvergrößerung eines OpenIaaS-Block Storages zu bestellen

### [Support](/console)
- Neugestaltung der Erstellung eines Support-Tickets
- Darstellung von Markdown auf einem Support-Ticket und Aktualisierung der Anzeigeordnung der Kommentare
- Hinzufügung eines Feedbacks bei der Schließung eines Support-Tickets
- Aktualisierung der Anzeige der Piktogramme je nach Auswirkung eines globalen Vorfalls

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Hinzufügung einer Option, die Konfiguration einer virtuellen Maschine bei einer Wiederherstellung in Produktion auf dem ursprünglichen Cluster beizubehalten

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Hinzufügung einer Warnmeldung bei unzureichendem Plattenplatz auf einem Block Storage (90 % belegt) und Warnung bei Bestellungen

### [Object Storage](/storage/oss)
- Hinzufügung der Beschreibung der S3-Rollen bei der Zuweisung auf einem Bucket

## v4.15.1 — 2025-05-27

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Anzeige eines Fehlers, wenn ein Netzwerk auf einem Netzwerkadapter einer virtuellen Maschine falsch konfiguriert ist, was auch den Start der virtuellen Maschine verhindert

## v4.15.0 — 2025-05-13

### [Console](/console)
- Anpassung der angezeigten Einheiten auf den Infrastrukturressourcen: GiB (Gibibyte) statt GB (Gigabyte)

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Möglichkeit, eine OpenIaaS-Festplatte zu verschieben
- Möglichkeit, eine OpenIaaS-Festplatte zu verbinden und zu trennen
- Anzeige des Status verbunden/getrennt einer Festplatte
- Möglichkeit, die UUID einer Festplatte, eines virtuellen Netzwerks oder eines Snapshots zu kopieren
- Möglichkeit, den Namen einer virtuellen Maschine bei einem XVA-Datei-Deployment auszuwählen
- Hinzufügung der Möglichkeit, eine Sicherungsrichtlinie beim Start einer virtuellen Maschine zuzuweisen, wenn sie keine hat.

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Hinzufügung von verfügbaren Aktionen auf einer Festplatte von einem Block Storage

### [Bare Metal](/iaas_bare-metal)
- Hinzufügung der MAC-Adressen in der Tabelle der Schnittstellen eines Bare Metals
- Hinzufügung einer Seite mit den Details eines Bare-Metal-Volumes

## v4.14.0 — 2025-04-28

### [Console](/console)
- Möglichkeit, Seiten im Menü anzupinnen
- Aktualisierung der Darstellung der API-Dokumentationen

### [Bestellungen](/console/orders)
- Möglichkeit, die Löschung eines OpenIaaS-Block Storages zu bestellen
- Möglichkeit, die Hinzufügung eines Block Storages zu einem OpenIaaS-Pool zu bestellen
- Möglichkeit, die Löschung eines OpenIaaS-Hosts zu bestellen
- Hinzufügung der Information zum betroffenen Produkt in der Bestellliste
- Möglichkeit, die Hinzufügung eines Hosts zu einem OpenIaaS-Pool zu bestellen

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Möglichkeit, einen Host in den Wartungsmodus zu versetzen
- Möglichkeit, die Beschreibung eines Modells zu bearbeiten
- Möglichkeit, einen Host beim Start einer virtuellen Maschine auszuwählen
- Hinzufügung einer Eindeutigkeitsregel für den Namen der OpenIaaS-Virtuellen Maschinen

## v4.13.0 — 2025-04-08

### [Console](/console)
- Hinzufügung von Statistiken und Kontaktinformationen auf der Support-Seite

### [Bestellungen](/console/orders)
- Neugestaltung der Anzeige der Details einer Bestellung
- Neugestaltung der Anzeige der Bestelloptionen
- Aktualisierung der Anzeige für die Bestellung des ersten Bare Metals, wenn keines vorhanden ist
- Aktualisierung der Bestellung eines Bare Metals mit der Auswahl der Netzwerkverbreitung auf den Schnittstellen des Bare Metals
- Möglichkeit, ein VLAN auf einem Bare Metal zu verbreiten
- Möglichkeit, ein Volume zu einem Bare Metal hinzuzufügen
- Möglichkeit, ein Volume von einem Bare Metal zu deprovisionieren
- Möglichkeit, ein Bare Metal zu deprovisionieren

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Hinzufügung eines UUID-kopieren-Buttons auf den VMware-Netzwerken und -Katalogen

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Hinzufügung eines UUID-kopieren-Buttons auf den OpenIaaS-Netzwerken und -Katalogen
- Hinzufügung eines UUID-kopieren-Buttons auf einem Bare Metal

### [Bare Metal](/iaas_bare-metal)
- Hinzufügung der Anzeige der Netzwerkschnittstellen und der darauf verbreiteten Netzwerke auf einem Bare Metal
- Hinzufügen der Aktionen Einschalten, Neustart und Ausschalten eines Bare Metals

### [Netzwerk](/network/network_overview)
- Möglichkeit, die Verbreitungen eines Netzwerks auf einem Bare Metal anzuzeigen

## v4.12.0 — 2025-03-25

### [Console](/console)
- Möglichkeit, eine IP-Whitelist von der Zugriffsseite zu löschen

### Tags
- Hinzufügung von Tags auf den OpenIaaS-Virtuellen Maschinen

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Aktualisierung der Abrufung der API-Empfehlungen zu den Affinitäts-/Anti-Affinitätsregeln eines HostClusters

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Anzeige des Imports eines OpenIaaS-XVA in der Download-Liste
- Möglichkeit, eine vorhandene Festplatte an eine virtuelle Maschine anzuhängen
- Möglichkeit, eine vorhandene Festplatte von einer virtuellen Maschine zu trennen

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Aktualisierung der Anzeige der Festplatten eines OpenIaaS-Block Storages

## v4.11.3 — 2025-03-21

### [Object Storage](/storage/oss)
- Aktualisierung der Fehlermeldung beim Zugriff auf die Dateien eines Object-Storage-Buckets

## v4.11.1 — 2025-03-12

### [Bestellungen](/console/orders)
- Aktualisierung der Namen der Verfügbarkeitszonen bei einer Bestellung
- Änderung des Mindestwerts für Datastores bei der Bestellung eines datastoreClusters

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Wenn das Label-Feld der hostCluster und datastoreCluster auf leer geändert wird, wird der technische Name standardmäßig angewendet

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Wenn das Label-Feld der Pools auf leer geändert wird, wird der technische Name standardmäßig angewendet
- Hinzufügung eines informativen Tooltips auf der Katalogseite und beim ISO-Import, um anzuzeigen, dass XVA bei der Erstellung einer virtuellen Maschine unterstützt wird

## v4.11.0 — 2025-03-10

### [Bestellungen](/console/orders)
- Aktualisierung der erlaubten Netzwerktypen bei der Erstellung einer AZ
- Aktualisierung der minimal zu provisionierenden Ressourcen bei der Bestellung einer neuen Verfügbarkeitszone

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Anzeige des Namens der virtuellen Maschine im Tab der Konsole für VMware

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Hinzufügung der Label-Verwaltung auf den VMware-Datastore-Clustern und Host-Clustern

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Ermöglicht das Deployment einer virtuellen Maschine über XVA-Import für OpenIaaS
- Hinzufügung der Label-Verwaltung auf den OpenIaaS-Pools
- Anzeige des Namens der virtuellen Maschine im Tab der Konsole für OpenIaaS

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Aktualisierung der CPU-Informationen der OpenIaaS-Hosts und -Pools

### [Bare Metal](/iaas_bare-metal)
- Hinzufügung der IOPS/TO auf den Bare-Metal-Volumes

## v4.10.0 — 2025-03-04

### [Console](/console)
- Aktualisierung der Links zur neuen öffentlichen Dokumentation

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Hinzufügung einer Warnung, um Benutzer bei doppelten MAC-Adressen in der Liste der virtuellen Maschinen und bei der Erstellung oder Änderung von Netzwerkadaptern zu informieren
- Hinzufügung einer Option, um den Stopp oder Neustart einer virtuellen Maschine zu erzwingen
- Der Speicher wird standardmäßig nicht mehr bei einem Snapshot enthalten sein, wenn die virtuelle Maschine nicht eingeschaltet ist
- Möglichkeit, eine Festplatte umzubenennen und zu vergrößern/verkleinern
- Hinzufügung der Löschung von ISOs und Modellen von der Katalogseite
- Hinzufügung der Möglichkeit, die Konfigurationsscheibe 'Cloud Init' beim Deployment einer virtuellen Maschine zu löschen

## v4.9.1 — 2025-02-27

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Möglichkeit, einen Netzwerkadapter auf einer eingeschalteten virtuellen Maschine zu bearbeiten

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Hinzufügung von Einschränkungen für die erlaubten Zeichen in den Namen der OpenIaaS-Virtuellen Maschinen

## v4.9.0 — 2025-02-21

### [Console](/console)
- Namen in Tabellen klickbar machen, wenn eine verknüpfte Seite existiert
- Verbesserung des Öffnens der Konsolen, um das Öffnen mehrerer Tabs zu vermeiden, wenn mehrere Fenster auf derselben Seite geöffnet sind
- Anzeige eines Fehlers beim Öffnen einer Konsole, wenn der Browser keine Weiterleitungen auf die Anwendung zulässt

### [Metriken](/console/metrics/concepts)
- Anzeige der RAM-Einheit auf der Gesundheitsseite der virtuellen Maschinen

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Blockieren der Erstellung einer virtuellen Maschine, wenn der Platz auf den ausgewählten Block Storages nicht ausreicht
- Leeren der standardmäßigen MAC-Adressen bei der Erstellung einer OpenIaaS-Virtuellen Maschine

### [Speicher](/storage/oss)
- Möglichkeit, einen S3-Endpunkt in die Zwischenablage zu kopieren

## v4.8.0 — 2025-02-14

### [Bestellungen](/console/orders)
- Hinzufügung der Bestellung der Netzwerkverbreitung auf OpenIaaS-Pools
- Hinzufügung der Netzwerkverbreitungsbestellungen auf der Seite aller Bestellungen

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Anzeige der Anzahl der zugewiesenen und verfügbaren Festplatten pro Controller auf einer virtuellen Maschine
- Aktualisierung der Bedingungen für die Anzahl der möglichen Festplatten, die auf SCSI-Para-Virtual-Controllern hinzugefügt werden können, je nach Hardware-Version der virtuellen Maschine

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Möglichkeit, Cloud-Init-Optionen bei der Erstellung einer OpenIaaS-Virtuellen Maschine hinzuzufügen
- Anzeige der Festplatten auf der Seite eines Block Storages
- Möglichkeit, die Boot-Firmware-Konfiguration einer OpenIaaS-Virtuellen Maschine zu aktualisieren
- Möglichkeit, eine OpenIaaS-Virtuelle Maschine zu klonen

### [Netzwerk](/network/network_overview)
- Aktualisierung der Visualisierung der Propagierungen eines Netzwerks und Hinzufügung von OpenIaaS-Propagierungen
- Aktualisierung der Erstellung eines Netzwerks und Möglichkeit, das Netzwerk auf der OpenIaaS-Infrastruktur bereits bei der Erstellung zu propagieren

## v4.7.0 — 2025-02-03

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Der OVF-Export wird blockiert, wenn die virtuelle Maschine verschlüsselt ist

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Anzeige der Beziehungen Datastore-Cluster und Host-Cluster auf den Seiten Berechnung und Speicherung

### [IaaS VMware — Backup](/iaas_vmware)
- Änderung der Option für den Start nach der Wiederherstellung für eine SecNumCloud-Umgebung bei der Wiederherstellung im Clone- oder Produktionsmodus auf einem alternativen Host oder Cluster

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Hinzufügung der Schaltflächen zum Einhängen und Aushängen eines OpenIaaS-ISO-Images in der Aktionsleiste einer virtuellen Maschine

### [Netzwerk](/network/network_overview)
- Verbesserung der Anzeige der Netzwerk-Propagierungen, wenn Löschungen von Propagierungen in Bearbeitung sind

## v4.6.0 — 2025-01-30

### [Console](/console)
- Entfernung der Zeichen, die bei der Autovervollständigung beim Hinzufügen von Beobachtern zur Erstellung eines Support-Tickets angezeigt werden
- Aktualisierung der Anzeige des Menüs und der verfügbaren Seiten für die VMware- und OpenIaaS-Angebote in einer neuen Umgebung ohne provisionierte Verfügbarkeitszonen

### [Console — Benachrichtigungen](/console)
- Aktualisierung der Anzeige der Benachrichtigungsabonnements von der Profilseite

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Hinzufügung der Möglichkeit, eine virtuelle Maschine zu verschlüsseln

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Hinzufügung des Exports einer virtuellen Maschine als Vorlage

## v4.5.0 — 2025-01-17

### [Console](/console)
- Hinzufügung der Beschreibung bei der Erstellung und Anzeige der Whitelists
- Möglichkeit, die Beschreibung einer Whitelist zu ändern

### [Bestellungen](/console/orders)
- Hinzufügung einer Bestellung für eine neue OpenIaaS-Verfügbarkeitszone
- Hinzufügung einer Bestellung für Bare Metal
- Verknüpfung eines Hypervisor-Clusters mit einem Speicher-Cluster

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Anzeige der verbleibenden Größe in Klammern in den Speicher-Auswahlbäumen

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Hinzufügung des Worst-Case-Werts der Speicherallokation auf einem VMware-HostCluster

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Hinzufügung des ISO-Uploads auf den OpenIaaS-Katalogen
- Hinzufügung des Verschiebens von OpenIaaS-virtuellen Maschinen
- Möglichkeit, bei der Erstellung einer OpenIaaS-virtuellen Maschine die Festplatten und Netzwerke auszuwählen

### [Bare Metal](/iaas_bare-metal)
- Hinzufügung einer Seite mit der Liste der Bare-Metal-Server
- Hinzufügung einer Seite mit der Liste der Bare-Metal-Volumes
- Hinzufügung einer Seite mit den Details eines Bare-Metal-Servers
- Hinzufügung der Möglichkeit, eine Bare-Metal-Konsole zu öffnen

## v4.4.0 — 2025-01-13

### [Console](/console)
- Technische Änderungen im Authentifizierungsprozess

## v4.3.0 — 2024-12-19

### [Console — Aktivitäten](/console)
- Hinzufügung der Links „Zur Ressource wechseln" auf den Aktivitäten, die mit XOA und Object-Storage zusammenhängen

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Hinzufügung der Tags und der IP-Adresse der virtuellen Maschine zum CSV-Export der virtuellen Maschinen

### [IaaS VMware — Backup](/iaas_vmware)
- Vorschlag, nur die gefilterten Elemente beim CSV-Export der Sicherungsberichte im Unter-Tab Virtuelle Maschinen zu exportieren

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Hinzufügung der XOA-VM-Vorlagen von der Katalogseite

### [Object Storage](/storage/oss)
- Möglichkeit, den globalen Zugriffsschlüssel von den Konten der Speicherung zu erstellen und zurückzusetzen

## v4.2.0 — 2024-12-10

### [Console](/console)
- Hinzufügung von Weiterleitungen zur Statusseite

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Die bereits in „Mein Katalog" vorhandenen Elemente werden nun weiterhin in „Öffentlicher Katalog" angezeigt
- Hinzufügung von Weiterleitungen auf die in einem VMware-Katalogeintrag genannten Komponenten
- Aktualisierung der Anzeige des RAM auf einem Hypervisor-Cluster
- Entfernung der Option, neue Festplatten automatisch zu replizieren, was zu Fehlern führte
- Hinzufügung von Validierungen bei der Replikation einer virtuellen Maschine
- Hinzufügung neuer zusätzlicher PCIPassthru-Konfigurationseinstellungen aus der erweiterten Konfiguration einer virtuellen Maschine für die GPU-Verwaltung
- Möglichkeit, einen PCI-Controller auf virtuellen Maschinen hinzuzufügen

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Anzeige der DRS-Empfehlungen und -Störungen von einem Hypervisor-Cluster
- Neuer Status auf Hypervisoren und Datastores, wenn eine Wartungsanforderung in Bearbeitung ist
- Hinzufügung der Informationen zur GPU eines Hypervisors

### [IaaS VMware — Backup](/iaas_vmware)
- Entfernung mehrerer nicht funktionierender Backup-Optionen auf virtuellen Maschinen im Testmodus

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Hinzufügung einer Sicherungsseite für den OpenIaas-Sicherungsbereich, die Fehler, Richtlinien, Sicherungsberichte auflistet und die Wiederherstellung gelöschter virtueller Maschinen ermöglicht

### [IaaS OpenSource — Infrastruktur](/iaas_opensource)
- Hinzufügung einer Seite zur Auflistung der OpenIaas-Verfügbarkeitszonen
- Hinzufügung einer Speicherseite für den OpenIaas-Bereich
- Hinzufügung einer Berechnungsseite für den OpenIaas-Bereich

### [Housing (Colocation)](/housing)
- Änderung der von der Geräteseite angezeigten Informationen

## v4.1.1 — 2024-11-18

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Verbesserung der Bearbeitung des Speichers, die Umrechnung erfolgt auf die Einheit mit dem letzten ganzzahligen Wert
- Bei einem Snapshot wird der Button zum Sichern des RAM deaktiviert, wenn die virtuelle Maschine ausgeschaltet ist
- Wenn mehrere virtuelle Maschinen aufgefaltet sind, wird die Festplattenliste nicht sofort angezeigt

### [IaaS VMware — Backup](/iaas_vmware)
- Hinzufügung des CSV-Export-Buttons im Tab Virtuelle Maschinen der Seite mit den Sicherungsberichten

## v4.1.0 — 2024-11-13

### [Console](/console)
- Möglichkeit, bei einem Feedback eine Datei zu senden

### [Identität & Zugriff (IAM)](/console/iam)
- Deaktivierung der Möglichkeit, einen Besitzer zu löschen

### [Bestellungen](/console/orders)
- Hinzufügung der Verwaltung zum Hinzufügen, Entfernen und Bearbeiten eines Datastores von der Bestellseite
- Hinzufügung der Möglichkeit, einen Host zu löschen

### [IaaS VMware — Virtuelle Maschinen](/iaas_vmware)
- Hinzufügung der Snapshot-Aktivitäten im Snapshot-Tab einer VM
- Anzeige der tatsächlichen Größe der virtuellen Maschinen im CSV-Export

### [IaaS VMware — Infrastruktur](/iaas_vmware)
- Auf den Seiten Berechnung und Speicherung wird der Filter für Verfügbarkeitszonen auch auf die Cluster-Tabs angewendet
- Anzeige der Nutzungsprozentsätze auf den Verbrauchsleisten (CPU / RAM / Speicher)

### [IaaS OpenSource — Virtuelle Maschinen](/iaas_opensource)
- Hinzufügung einer Validierung zur Anwesenheit von Sicherungsrichtlinien bei der Option für den automatischen Start
- Hinzufügung einer Option zum Erzwingen des Stopps/Neustarts virtueller Maschinen ohne installierte Guest-Tools
- Verbesserung der Meldung bei der Ausführung einer OpenIaas-Richtlinie auf einer bestimmten virtuellen Maschine

### [Bastion](/bastion)
- Hinzufügung einer Validierung auf dem Host-Feld eines Geräts

## v4.0.3 — 2024-11-04

### [Console](/console)
- Verbesserungen und Fehlerbehebungen im Zusammenhang mit dem neuen Design

## v4.0.2 — 2024-10-30

### [Console](/console)
- Verbesserungen und Fehlerbehebungen im Zusammenhang mit dem neuen Design

## v4.0.1 — 2024-10-25

### [Console](/console)
- Verbesserungen und Fehlerbehebungen im Zusammenhang mit dem neuen Design

## v4.0.0 — 2024-10-18

### [Console](/console)
- Neues Design der Konsole
- Überarbeitung der Seiten Infrastruktur und Sicherung

---

:::info[Frühere Historie]

Die vollständige Historie der Versionen vor v4.0 (v1.0 bis v3.38.1, von Februar 2019 bis Oktober 2024) ist in der [Git-Historie](https://github.com/Cloud-Temple/docs) des Projekts verfügbar.

:::
