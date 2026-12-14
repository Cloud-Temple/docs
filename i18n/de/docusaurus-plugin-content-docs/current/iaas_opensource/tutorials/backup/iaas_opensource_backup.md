---
title: Eine virtuelle Maschine sichern und wiederherstellen
tags:
  - iaas_opensource
  - tutorials
  - iaas_opensource_backup
---

import backupPolicyOpenIaas_001 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_001.png'
import backupPolicyOpenIaas_002 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_002.png'
import backupPolicyOpenIaas_003 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_003.png'
import backupPolicyOpenIaas_004 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_004.png'
import backupPolicyOpenIaas_005 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_005.png'
import backupPolicyOpenIaas_006 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_policy_iaas_opensource_006.png'
import backupRestorationOpenIaas_001 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_restoration_iaas_opensource_001.png'
import backupRestorationOpenIaas_002 from '@site/docs/iaas_opensource/tutorials/backup/images/backup_restoration_iaas_opensource_002.png'

Dieses Tutorial beschreibt die Verwaltung der Sicherungen einer virtuellen OpenIaaS-Maschine in der Cloud Temple Console: eine Sicherungsrichtlinie zuweisen, sie entfernen, die Ausführung der Sicherungen überwachen und eine Maschine wiederherstellen. Die Funktionsweise der Sicherung ist unter [Sicherung virtueller Maschinen](../../concepts.md#sicherung-virtueller-maschinen) beschrieben.

## Eine Sicherungsrichtlinie hinzufügen

1. Öffnen Sie im Menü **OpenIaaS** die Seite **Virtuelle Maschinen**.
2. Wählen Sie die virtuelle Maschine und anschließend den Tab **Sicherungsrichtlinien** aus.

   <img src={backupPolicyOpenIaas_001} alt="Tab Sicherungsrichtlinien einer virtuellen Maschine" />

3. Klicken Sie auf **Richtlinie hinzufügen**, wählen Sie die Richtlinie in der Liste aus und klicken Sie dann auf **Hinzufügen**.

   <img src={backupPolicyOpenIaas_002} alt="Fenster Richtlinie hinzufügen" />

## Eine Sicherungsrichtlinie entfernen

:::warning[Mindestens eine Richtlinie pro Maschine]
SecNumCloud schreibt vor, dass jeder virtuellen Maschine mindestens eine Sicherungsrichtlinie zugewiesen ist.
:::

1. Öffnen Sie den Tab **Sicherungsrichtlinien** der virtuellen Maschine.
2. Wählen Sie im Aktionsmenü der Richtlinie **Entfernen** und bestätigen Sie.

   <img src={backupPolicyOpenIaas_003} alt="Aktion Entfernen im Menü einer Sicherungsrichtlinie" />

## Die Ausführung der Sicherungen prüfen

1. Öffnen Sie im Menü **Sicherung** die Seite **Berichte** und wählen Sie eine Richtlinie aus.

   <img src={backupPolicyOpenIaas_004} alt="Auswahl einer Richtlinie auf der Seite Berichte" />

2. Die Sicherungen der Richtlinie werden nach **Startdatum** sortiert angezeigt.

   <img src={backupPolicyOpenIaas_005} alt="Liste der Sicherungen einer Richtlinie" />

3. Um die Details einer Sicherung anzuzeigen, verwenden Sie die Aktion **Anzeigen**.

   <img src={backupPolicyOpenIaas_006} alt="Details einer Sicherung" />

## Eine virtuelle Maschine wiederherstellen

Die Wiederherstellung ersetzt die ursprüngliche virtuelle Maschine nicht: Sie erstellt eine neue, datierte virtuelle Maschine auf dem ausgewählten Speicher.

1. Wählen Sie auf der Seite **Virtuelle Maschinen** die virtuelle Maschine und anschließend den Tab **Sicherungen** aus.
2. Wählen Sie im Aktionsmenü der wiederherzustellenden Sicherung **Wiederherstellen**.

   <img src={backupRestorationOpenIaas_001} alt="Aktion Wiederherstellen im Menü einer Sicherung" />

3. Wählen Sie den Ziel-Blockspeicher aus und klicken Sie dann auf **Wiederherstellen**. Aktivieren Sie **Neue MAC-Adresse generieren**, wenn die ursprüngliche Maschine im selben Netzwerk in Betrieb bleibt: Zwei Schnittstellen mit derselben MAC-Adresse im selben Netzwerk stehen in Konflikt.

   <img src={backupRestorationOpenIaas_002} alt="Wiederherstellungsfenster mit der Auswahl des Zielspeichers" />
