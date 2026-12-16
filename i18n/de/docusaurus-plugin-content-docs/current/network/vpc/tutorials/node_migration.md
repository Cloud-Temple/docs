---
title: Einen Knoten des VPC migrieren
---
import vpcNodeMigrationMenu from '@site/docs/network/vpc/images/vpc_node_migration_menu.png'
import vpcNodeMigrationNode from '@site/docs/network/vpc/images/vpc_node_migration_node.png'
import vpcNodeMigrationSummary from '@site/docs/network/vpc/images/vpc_node_migration_summary.png'
import vpcNodeMigrationOpeniaasAlert from '@site/docs/network/vpc/images/vpc_node_migration_openiaas_alert.png'
import vpcNodeMigrationOrder from '@site/docs/network/vpc/images/vpc_node_migration_order.png'

Beim Typ **Dedicated** werden die Instanzen des VPC (Router, Gateway), die in der Konsole Knoten genannt werden, auf Ihren IaaS OpenSource-Pools bereitgestellt. Dieses Tutorial verschiebt einen Knoten auf einen anderen Ihrer Pools: Vorbereitung, Bestellung, Nachverfolgung und anschließend Kontrollen nach der Migration.

:::info[Nur VPC vom Typ Dedicated]
Die Migration gilt nur für VPC vom Typ **Dedicated**. Die Knoten eines VPC vom Typ **Mutualized** werden auf der gemeinsam genutzten Infrastruktur von Cloud Temple gehostet: Sie lassen sich nicht migrieren, und die Konsole bietet die Aktion **Migrate a VPC node** nicht an.
:::

## Wann Sie einen Knoten migrieren

Bestimmte Vorgänge an einem Pool schlagen fehl, solange er einen Knoten des VPC hostet. Die Konsole weist auf sie hin und bietet an, den Knoten zu migrieren:

* der Neustart oder die Aktualisierung des Master-Hosts des Pools: Der Vorgang wird blockiert;
* das Versetzen des letzten verfügbaren Block Storage des Pools in den Wartungsmodus: Der Vorgang wird blockiert;
* das Löschen eines Pools oder einer Verfügbarkeitszone: Die vorherige Prüfung verlangt, dass sich kein Knoten eines VPC vom Typ Dedicated in der betreffenden Verfügbarkeitszone befindet. Verschieben Sie jeden betroffenen Knoten auf einen Pool einer anderen Verfügbarkeitszone.

Wenn keiner Ihrer anderen Pools den Knoten aufnehmen kann, zeigt die Konsole dies an: Der Vorgang ist dann erst nach dem Löschen des VPC möglich.

## Voraussetzungen

* Ein VPC vom Typ **Dedicated**.
* Ein anderer IaaS OpenSource-Pool, in der Verfügbarkeitszone Ihrer Wahl.
* Die Rechte `vpc_read`, `vpc_write` und `order_write`, um die Migration zu bestellen, und `compute_iaas_opensource_read`, um Ihre Pools aufzulisten.
* Keine laufende Bestellung für den VPC, den Knoten, seinen aktuellen Pool oder den Ziel-Pool: Die Migration würde sonst abgelehnt.

## Migration vorbereiten

1. Ermitteln Sie den Standort der Knoten: Die Spalte **Pools** der VPC-Liste zeigt die Pools an, die die Knoten jedes VPC vom Typ Dedicated hosten.
2. Wählen Sie einen Ziel-Pool, der nicht bereits einen anderen Knoten desselben VPC hostet: Zwei Knoten auf demselben Pool verringern die Redundanz des VPC. Die Konsole schlägt nur Pools vor, auf denen sich keine anderen Knoten des VPC befinden; ist keiner mehr übrig, schlägt sie die übrigen Pools mit einer Warnung vor.
3. Es wird jeweils nur ein Knoten eines VPC migriert: Um mehrere zu verschieben, geben Sie eine Bestellung pro Knoten auf, jeweils nach Abschluss der vorherigen.
4. Planen Sie die Migration außerhalb der Zeiten hoher Auslastung Ihrer Dienste.

## Auswirkungen der Migration

* Der Knoten wird auf dem Ziel-Pool unter einer neuen Kennung neu erstellt.
* Die Adressen des VPC ändern sich nicht: Gateway der privaten Netzwerke, öffentliche IP des VPC, Ihren Maschinen zugeordnete öffentliche IPs. Ihre Maschinen erfordern keine Neukonfiguration.
* Solange die Bestellung läuft, lehnt die Konsole eine weitere Migration eines Knotens desselben VPC ab. Auf dem Ausgangs-Pool wie auf dem Ziel-Pool blockiert sie außerdem den Neustart und die Aktualisierung des Master-Hosts sowie das Versetzen des letzten verfügbaren Block Storage in den Wartungsmodus.

## Migration bestellen

### Von der VPC-Liste aus

1. Wählen Sie im Navigationsmenü **Network** und dann **VPC**. Öffnen Sie im Tab **VPCs** das Aktionsmenü des VPC und klicken Sie dann auf **Migrate a VPC node**. Die Aktion wird nur für einen VPC vom Typ **Dedicated** angeboten.  
<img src={vpcNodeMigrationMenu} alt="Aktion Migrate a VPC node im Aktionsmenü eines VPC vom Typ Dedicated" />

2. Wählen Sie im Schritt **VPC node** den zu verschiebenden Knoten aus: Die Liste zeigt für jeden Knoten die **Current location** mit seiner Verfügbarkeitszone und seinem Pool an. Wenn der VPC nur einen zu verschiebenden Knoten hat, ist dieser bereits ausgewählt. Klicken Sie auf **Next**.  
<img src={vpcNodeMigrationNode} alt="Auswahl des zu migrierenden Knotens und seines aktuellen Standorts" />

3. Wählen Sie im Schritt **Target pool** den Ziel-Pool aus und klicken Sie dann auf **Next**.

4. Prüfen Sie die Angaben im Schritt **Summary** (Knoten, aktueller Standort, Ziel-Pool) und klicken Sie dann auf **Migrate**.  
<img src={vpcNodeMigrationSummary} alt="Zusammenfassung der Migration vor der Bestellung" />

### Von IaaS OpenSource aus

Wenn ein Knoten einen Vorgang an einem Pool blockiert, bietet die Warnung der Konsole die Schaltfläche **Migrate a VPC node** an. Sie öffnet dasselbe Fenster, in dem der Knoten des Pools bereits ausgewählt ist.  
<img src={vpcNodeMigrationOpeniaasAlert} alt="Durch einen VPC-Knoten blockierte Aktualisierung eines Hosts, mit der Schaltfläche Migrate a VPC node" />

Ohne die erforderlichen Rechte weist die Warnung anstelle der Schaltfläche darauf hin: Ein Benutzer, der über diese Rechte verfügt, muss den Knoten vor dem Vorgang migrieren.

## Migration verfolgen

Die Migration ist eine Bestellung, die automatisch bearbeitet wird. Sie lässt sich im Menü **Marketplace** > **Orders** unter dem Namen **Migrate a VPC node** verfolgen, den Sie mit dem Filter **Order type** wiederfinden: siehe [Ressourcen bereitstellen](../../../console/orders.md).

Die Detailansicht der Bestellung zeigt ihren Status und ihre Datumsangaben an. Unter **Order details** nennt sie den VPC sowie die **Current location** und die **Target location** des Knotens. Nach Abschluss der Migration wechselt die Bestellung in den Status **Delivered**.  
<img src={vpcNodeMigrationOrder} alt="Detailansicht einer gelieferten Bestellung zur Migration eines Knotens" />

## Nach der Migration prüfen

1. Prüfen Sie in der VPC-Liste, dass die Spalte **Pools** den Ziel-Pool anzeigt.
2. Prüfen Sie von einer Maschine jedes privaten Netzwerks aus, dass sie ihre IP-Adresse behält und dass ihre üblichen Datenflüsse passieren: zu den anderen privaten Netzwerken und, sofern das Gateway des VPC aktiviert ist, ins Internet.
3. Prüfen Sie aus dem Internet, dass die über eine öffentliche IP erreichbaren Dienste antworten.
4. Starten Sie den Vorgang erneut, den der Knoten blockiert hat.
