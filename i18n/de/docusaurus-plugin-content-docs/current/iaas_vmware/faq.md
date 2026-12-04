---
title: Häufig gestellte Fragen
---

## Kann die VMDK-Platte einer Amazon-EC2-Instanz direkt importiert werden?

Eine von Amazon EC2 exportierte VMDK-Datei reicht nicht aus, um die vollständige virtuelle Maschine direkt zu deployen. Um eine VM aus einem Modell [OVF](./tutorials/deploy_vm_template.md) zu deployen, veröffentlichen Sie das Modell im Katalog. Validieren Sie die Kompatibilität des Exports und die Migrationsmethode, bevor Sie entscheiden, ob die VM neu aufgebaut werden muss.

## Wo werden die IaaS-VMware-Sicherungen gespeichert?

Die IaaS-VMware-Sicherungen werden in einer anderen Verfügbarkeitszone und an einem anderen physischen Standort als die virtuelle Maschine gespeichert. Die Funktionsweise des Dienstes wird im Abschnitt **Sicherung und Kontinuität** der Dokumentation [IaaS VMware](./concepts.md) beschrieben.
