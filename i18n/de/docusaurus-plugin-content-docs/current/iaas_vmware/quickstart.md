---
title: Einstiegsguide
---
import shivaVmHome from '@site/docs/iaas_vmware/images/shiva_vm_home.png'
import shivaVmHomeDesc from '@site/docs/iaas_vmware/images/shiva_vm_home_desc.png'
import shivaVmHomeAlarme from '@site/docs/iaas_vmware/images/shiva_vm_home_alarme.png'
import shivaVmActions from '@site/docs/iaas_vmware/images/shiva_vm_actions.png'
import shivaVmInformations from '@site/docs/iaas_vmware/images/shiva_vm_informations.png'
import shivaVmBandeauRapide from '@site/docs/iaas_vmware/images/shiva_vm_bandeau_rapide.png'
import shivaVmVueRapide from '@site/docs/iaas_vmware/images/shiva_vm_vue_rapide.png'
import shivaVmInfosGenerales from '@site/docs/iaas_vmware/images/shiva_vm_infos_generales.png'
import shivaVmInfosAvancees from '@site/docs/iaas_vmware/images/shiva_vm_infos_avancees.png'
import shivaEditCpuRam from '@site/docs/iaas_vmware/images/shiva_edit_cpu_ram.png'
import shivaVmDiskctrl_001 from '@site/docs/iaas_vmware/images/shiva_vm_diskctrl_001.png'
import shivaCpool_010 from '@site/docs/iaas_vmware/images/shiva_cpool_010.png'
import shivaCpool_011 from '@site/docs/iaas_vmware/images/shiva_cpool_011.png'
import shivaCpool_012 from '@site/docs/iaas_vmware/images/shiva_cpool_012.png'
import shivaCatalogs from '@site/docs/iaas_vmware/images/shiva_catalogs.png'
import shivaCatalogs_002 from '@site/docs/iaas_vmware/images/shiva_catalogs_002.png'
import shivaVmTemplate_002 from '@site/docs/iaas_vmware/images/shiva_vm_template_002.png'
import shivaVmTemplate_001 from '@site/docs/iaas_vmware/images/shiva_vm_template_001.png'
import shivaVmAdv_001 from '@site/docs/iaas_vmware/images/shiva_vm_adv_001.png'
import shivaVmAdv_002 from '@site/docs/iaas_vmware/images/shiva_vm_adv_002.png'
import shivaVmAdv_003 from '@site/docs/iaas_vmware/images/shiva_vm_adv_003.png'
import shivaVmAdv_004 from '@site/docs/iaas_vmware/images/shiva_vm_adv_004.png'
import shivaCpool_001 from '@site/docs/iaas_vmware/images/shiva_cpool_001.png'
import shivaEsx_001 from '@site/docs/iaas_vmware/images/shiva_esx_001.png'
import shivaEsx_002 from '@site/docs/iaas_vmware/images/shiva_esx_002.png'
import shivaCpool_003 from '@site/docs/iaas_vmware/images/shiva_cpool_003.png'
import shivaCpool_004 from '@site/docs/iaas_vmware/images/shiva_cpool_004.png'
import shivaCpool_005 from '@site/docs/iaas_vmware/images/shiva_cpool_005.png'
import shivaCpool_009 from '@site/docs/iaas_vmware/images/shiva_cpool_009.png'
import shivaCpool_007 from '@site/docs/iaas_vmware/images/shiva_cpool_007.png'
import shivaCpool_008Build from '@site/docs/iaas_vmware/images/shiva_cpool_008_build.png'
import shivaCpool_008Firm from '@site/docs/iaas_vmware/images/shiva_cpool_008_firm.png'
import shivaCpool_006 from '@site/docs/iaas_vmware/images/shiva_cpool_006.png'
import shivaSupport from '@site/docs/console/images/console_support_acces.jpg'
import shivaVmPolitiquesBackupAssignMandatory from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_assign_mandatory.png'
import shivaVmPolitiquesBackup from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup.png'
import shivaVmDisquesVirtuelsPolitiques from '@site/docs/iaas_vmware/images/shiva_vm_disques_virtuels_politiques.png'
import shivaVmPolitiquesBackupExecute from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_execute.png'
import shivaVmPolitiquesBackupExecute2 from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_execute2.png'
import shivaVmPolitiquesBackupRetirer from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_retirer.png'
import shivaVmPolitiquesBackupRetirerImpossible from '@site/docs/iaas_vmware/images/shiva_vm_politiques_backup_retirer_impossible.png'
import shivaBackupHeld_001 from '@site/docs/iaas_vmware/images/shiva_backup_held_001.png'
import shivaBackupHeld_002 from '@site/docs/iaas_vmware/images/shiva_backup_held_002.png'
import shivaVmBackupRestaurer from '@site/docs/iaas_vmware/images/shiva_vm_backup_restaurer.png'
import shivaVmBackupTest from '@site/docs/iaas_vmware/images/shiva_vm_backup_test.png'
import shivaVmBackup_2prod from '@site/docs/iaas_vmware/images/shiva_vm_backup_2prod.png'
import iaasVmwareClusterProvisionedMemory from '@site/docs/iaas_vmware/images/iaas_vmware_cluster_provisioned_memory.png'
import iaasVmwareClusterUsedMemory from '@site/docs/iaas_vmware/images/iaas_vmware_cluster_used_memory.png'
import iaasVmwareClusterWorstCaseAllocationMemory from '@site/docs/iaas_vmware/images/iaas_vmware_cluster_worst_case_allocation_memory.png'
import iaasVmwareEsxMemory from '@site/docs/iaas_vmware/images/iaas_vmware_esx_memory.png'

## Berechnung

### Steuerung virtueller Maschinen

Die Verwaltungsoberfläche für Ihre virtuellen Maschinen ist in der Konsole im Menü __'IaaS'__ im grünen Balken links auf dem Bildschirm verfügbar.

### Liste der virtuellen Maschinen

Im Abschnitt __'Virtuelle Maschinen'__ haben Sie Zugriff auf die Liste Ihrer virtuellen Maschinen, die in Ihrem vertrauenswürdigen Cloud gehostet werden.

<img src={shivaVmHome} />

Für jede virtuelle Maschine haben Sie Zugriff auf folgende Informationen:

- ihr Name,
- die zugewiesenen Tags,
- ihr Status (ausgeschaltet, eingeschaltet, in Bearbeitung, Host getrennt oder ungültig),
- ihr Manager (in einer VMware-Umgebung der zugehörige Vcenter),
- ihr Betriebssystem,
- die Anzahl virtueller CPUs (vCPU),
- die Menge virtueller Arbeitsspeicher (vRAM).

### Aktionen an virtuellen Maschinen

Folgende Aktionen sind über diese Oberfläche möglich:

- Die Liste der virtuellen Maschinen aktualisieren;
- Die Liste im CSV-Format exportieren;
- Die Liste filtern;
- Eine virtuelle Maschine nach ihrem Namen suchen;
- Eine neue virtuelle Maschine erstellen.

<img src={shivaVmHomeDesc} />

__Ein Warnbanner kann oben in der Liste angezeigt werden__: Es zeigt an, dass kritische Alarme auf einer oder mehreren Ihrer virtuellen Maschinen ausgelöst wurden.
Der Button __'Anzeigen'__ ermöglicht es, die virtuellen Maschinen anzuzeigen, die von dieser Benachrichtigung betroffen sind.

<img src={shivaVmHomeAlarme} />

Wenn Sie auf den grünen Aufklapp-Pfeil rechts in der Liste für eine virtuelle Maschine klicken:

<img src={shivaVmActions} />

Haben Sie Zugriff auf alle Informationen zu dieser Maschine:

<img src={shivaVmInformations} />

Ein Schnellbalken ermöglicht die folgenden Aktionen:

<img src={shivaVmBandeauRapide} />

- Die virtuelle Maschine einschalten;
- Sie ausschalten;
- Sie neu starten;
- Die Stromversorgungsoptionen des Gast-Betriebssystems ändern;
- Die Konsole öffnen;
- Ein ISO einhängen;
- Ein ISO aushängen;
- Die virtuelle Maschine klonen;
- Sie verschieben (vMotion);
- Sie umbenennen;
- Sie löschen.

Eine Schnellansicht bietet eine Visualisierung des __Speichers__, der __CPU__ und des __RAM__ der virtuellen Maschine.

<img src={shivaVmVueRapide} />

Im Tab __'Allgemeine Informationen'__ finden Sie detaillierte Informationen zu Ihrer virtuellen Maschine, wie z. B. ihr Betriebssystem, ihren physischen Standort (Datacenter, Datastore usw.), den RAM, die CPU, die IP-Adressen, die Logs und weitere.

<img src={shivaVmInfosGenerales} />

Von dieser Ansicht aus können Sie folgende Aktionen ausführen:

- Das Betriebssystem ändern (die virtuelle Maschine muss ausgeschaltet sein),
- Die Hardware-Version aktualisieren (die virtuelle Maschine muss ausgeschaltet sein),
- Den RAM oder die CPU ändern.

Ein Tab __'Erweitert'__ ermöglicht es, spezifischere Informationen wie die „VMware Tools"-Infos, die Hardware-Version, den Manager usw. einzusehen.

<img src={shivaVmInfosAvancees} />

### Snapshots einer virtuellen Maschine

Ein Snapshot erfasst den Zustand einer virtuellen Maschine zu einem bestimmten Zeitpunkt. Er dient als Rückfallpunkt vor einer Intervention, wie z. B. einem Update oder einer Migration.

Folgende Operationen sind an Snapshots einer virtuellen Maschine möglich:

- einen Snapshot erstellen;
- seinen Namen und seine Beschreibung ändern;
- ihn löschen;
- die virtuelle Maschine auf den Zustand des Snapshots wiederherstellen.

Die erforderlichen Berechtigungen sind folgende:

| Operation | Berechtigung |
|---|---|
| Snapshots einsehen | `compute_iaas_vmware_read` |
| Snapshot erstellen, ändern, löschen oder wiederherstellen | `compute_iaas_vmware_snapshot` **oder** `compute_iaas_vmware_management` |
| Eine virtuelle Maschine, die einem VPC-Netzwerk zugeordnet ist, wiederherstellen | Zusätzlich zur vorherigen Zeile: `vpc_write` |

Die Konsolidierung der Disks und die anderen Verwaltungsoperationen der virtuellen Maschine (Änderung, Löschung usw.) bleiben der Berechtigung `compute_iaas_vmware_management` vorbehalten. Um nur Snapshots zu delegieren, z. B. an ein Skript, siehe [Auf Snapshots beschränkter PAT](../console/api.md#auf-snapshots-beschränkter-pat).

:::warning[Wiederherstellung eines Snapshots]
Die Wiederherstellung eines Snapshots stellt die virtuelle Maschine auf den Zustand des Snapshots zurück: Die seitdem geschriebenen Daten gehen verloren. Eine Berechtigung `compute_iaas_vmware_snapshot` bleibt daher ein sensibles Recht.
:::

### Bearbeitung des RAM oder der CPU einer virtuellen Maschine

Gehen Sie in den Tab __'Virtuelle Maschinen'__, zeigen Sie die Details einer virtuellen Maschine an,
wählen Sie den Tab __'Allgemeine Informationen'__ und klicken Sie auf den Bearbeitungsbutton der zu ändernden Variable:

<img src={shivaEditCpuRam} />

### Die Disk-Modi

Sie können verschiedene Disk-Modi hinzufügen:

- __Persistierend__: Die Änderungen werden sofort und endgültig auf die virtuelle Festplatte geschrieben. __Dies ist der empfohlene Modus.__
- __Unabhängig nicht-persistierend__: Die Änderungen an der virtuellen Festplatte werden in einem neuen Log festgehalten und beim Herunterfahren gelöscht. Nicht von Snapshots betroffen. __Wird von der Sicherung nicht unterstützt.__
- __Unabhängig persistierend__: Die Änderungen werden sofort und endgültig auf die virtuelle Festplatte geschrieben. Nicht von Snapshots betroffen. __Wird von der Sicherung nicht unterstützt.__

### Verwaltung der Controller einer virtuellen Maschine

Sie können den Typ des Disk-Controllers für Ihre virtuelle Maschine ändern.

<img src={shivaVmDiskctrl_001} />

Virtuelle Maschinen können mit SCSI- und NVME-Controllern ausgestattet werden, mit einer Grenze von 4 Controllern pro Typ. Jeder Controller kann bis zu 15 Disks verwalten.

Ein SCSI-Controller kann mit verschiedenen Untertypen konfiguriert werden: Para Virtual, Bus Logic, LSI Logic oder LSI Logic SAS.

Der Para Virtual-Controller zeichnet sich durch seine erweiterte Kapazität aus. Er kann bis zu 64 Disks unterstützen, wenn die Hardware-Version der virtuellen Maschine mit einem ESXi in Version 6.7 oder höher kompatibel ist.

> __Wichtig__: Wenn Sie den Typ eines Para Virtual-Controllers mit mehr als 15 Disks ändern möchten, müssen Sie zuerst die Disks in den betroffenen Slots trennen.

### Konsole einer virtuellen Maschine

Die Konsole einer virtuellen Maschine ist aus der Liste der virtuellen Maschinen erreichbar, indem Sie auf das Symbol __'Konsole'__ klicken:

<img src={shivaCpool_010} />

Ein neuer Tab Ihres Browsers wird geöffnet und die Konsole Ihrer Maschine wird angezeigt, basierend auf einem __VNC__-Client:

<img src={shivaCpool_011} />

Im Menü __VNC__ ist es möglich:

- das Senden bestimmter Tasten zu verlangen,
- ein Tastatur-Mapping zu erzwingen (falls wir Ihre Tastatur nicht korrekt identifizieren konnten),
- ein Textfeld zu öffnen, das an die Maschine übermittelbar ist. Diese Methode ersetzt den alten nicht funktionierenden Zwischenablage,
- in den Vollbildmodus zu wechseln.

__Hinweis__:
Das Skalieren des Fensters erfolgt automatisch.

#### Unterstützung der Tastaturbelegung

Die Eingabe in der Konsole hängt von der Sprache der Tastatur Ihres Webbrowsers, der Sprache der Tastatur der virtuellen Maschine und der Aktivierung oder Nichtaktivierung der Option 'enforce keyboard' links auf dem Bildschirm ab. Hier ist eine Übersicht der möglichen Situationen:

| Sprache der Tastatur der physischen Maschine (Eingabe) | Sprache der Tastatur der virtuellen Maschine | Option 'enforce keyboard' ausgewählt | Ergebnis (Ausgabe)        |
| ------------------------------------------------- | ----------------------------------------- | -------------------------------------- | ------------------------ |
| Französisch                                          | Französisch                                  | Nein                                    | ✅                       |
| Französisch                                          | Französisch                                  | Ja                                    | Nicht empfohlen            |
| Französisch                                          | Englisch                                   | Nein                                    | Englisch                  |
| Französisch                                          | Englisch                                   | Ja                                    | ✅                       |
| Englisch                                           | Französisch                                  | Nein                                    | Französisch                 |
| Englisch                                           | Französisch                                  | Ja                                    | ✅                       |
| Englisch                                           | Englisch                                   | Nein                                    | ✅                       |
| Englisch                                           | Englisch                                   | Ja                                    | Nicht empfohlen            |

__Hinweis__:

- Falls bestimmte Zeichen bei der manuellen Eingabe nicht durchkommen, können Sie es über die Zwischenablage versuchen.

#### Funktionsweise der Zwischenablage

Diese Funktion ermöglicht es Ihnen, eine gesamte Zeichenkette an Ihre virtuelle Maschine zu senden. Es ist wichtig zu beachten, dass die Taste „enforce keyboard" darauf Einfluss hat, wie diese Zeichenkette
an Ihre virtuelle Maschine übermittelt wird. Wenn Sie bei der Eingabe in der Konsole feststellen, dass die Option „enforce keyboard" erforderlich ist, denken Sie daran, sie vor der Verwendung der Zwischenablage zu aktivieren.
Diese Funktion kann z. B. zum Senden eines Passworts, eines Befehls oder des Inhalts einer Konfigurationsdatei verwendet werden:

<img src={shivaCpool_012} />

Beim Klick auf den Button „Paste" wird der Inhalt Ihres Textfelds an Ihre virtuelle Maschine gesendet.

### Kataloge virtueller Maschinen von Cloud Temple

Cloud Temple stellt Ihnen einen Katalog von `Templates` zur Verfügung, der regelmäßig von unseren Teams erweitert und aktualisiert wird.
Er umfasst derzeit mehrere Dutzend `Templates` und Images, die auf Ihren virtuellen Maschinen bereitgestellt werden können.

<img src={shivaCatalogs} />

Um ein ISO/OVF zu veröffentlichen, müssen Sie in die Ansicht __'Katalog'__ gehen und auf den Button __'Dateien veröffentlichen'__ oben auf der Seite klicken:

<img src={shivaCatalogs_002} />

Es ist möglich, eine VM in ein Template zu verwandeln und es in den Katalog zu exportieren. Wählen Sie dazu eine virtuelle Maschine aus und verwenden Sie den Aktionsbutton __'Klonen'__:

<img src={shivaVmTemplate_002} />

Wählen Sie __'Als vm-template exportieren'__:

<img src={shivaVmTemplate_001} />

Geben Sie anschließend die erforderlichen Informationen ein. Es ist dann möglich, eine neue VM aus dem Template über den Button __'Neue virtuelle Maschine'__ oder von der Seite __'Kataloge'__ aus zu deployen. Es ist auch möglich, die VM im OVF-Format zu exportieren.

__Gut zu wissen__: Es ist möglich, eine OVA-Datei in OVF umzuwandeln und umgekehrt.
Die am häufigsten verwendete Methode ist VMware Converter, aber es gibt auch eine einfache Methode mit ```tar```

Extraktion der OVA-Datei:

```
tar -xvf vmName.ova
```

Erstellen einer OVA-Datei aus einer OVF-Datei:

```
tar -cvf vmName-NEW.ova vmName.ovf vmName-disk1.vmdk vmName.mf
```

### Erweiterte Konfiguration virtueller Maschinen: Extra Config

Die Extra Config bieten eine flexible Möglichkeit, Schlüssel=Wert-Paare in die Konfiguration einer virtuellen Maschine einzubinden. Die Schlüssel und Werte werden vom System interpretiert, wenn die virtuelle Maschine bereitgestellt wird.

Ab jetzt können Sie die Eigenschaften vom Typ __Extra Config__ in den erweiterten Optionen einer virtuellen Maschine selbst ändern:

<img src={shivaVmAdv_001} />

Sie können eine Eigenschaft aus einer Liste von Schlüsseln hinzufügen. Darüber hinaus können Sie den Wert eines Schlüssels ändern, den Sie selbst hinzugefügt haben. Bereits vorhandene Schlüssel=Wert-Paare sind nicht änderbar.

Bitte kontaktieren Sie den Support für jede Anfrage zum Hinzufügen neuer Schlüssel.

<img src={shivaVmAdv_002} />

__Hinweis__ : *Für die GPU-Nutzung durch die virtuelle Maschine ist es obligatorisch, den Schlüssel 'pciPassthru.use64bitMMIO' zu aktivieren und die erforderliche Menge an MMIO-Speicher (Memory-mapped I/O) über 'pciPassthru.64bitMMIOSizeGB' zuzuweisen. Es wird dringend empfohlen, sich an die [offizielle Nvidia-Dokumentation](https://docs.nvidia.com/vgpu/17.0/grid-vgpu-release-notes-vmware-vsphere/index.html#tesla-p40-large-memory-vms) zu wenden.*

### Erweiterte Konfiguration virtueller Maschinen: vAPP

Sie können ebenfalls die Eigenschaften vom Typ __vAPP__ in den erweiterten Optionen einer virtuellen Maschine ändern:

<img src={shivaVmAdv_003} />

Sie können eine Eigenschaft hinzufügen, ändern oder löschen. Vier Eigenschaftstypen werden angeboten: String, Zahl, Boolesch, Passwort:

<img src={shivaVmAdv_004} />

__Hinweis__ : *Die virtuelle Maschine muss gestoppt sein, um ihre vAPP-Eigenschaften zu ändern.*

### Steuerung der __'Hypervisors'__ und __'Cpools'__ (Hypervisor-Cluster)

Die Steuerung Ihrer Hypervisors erfolgt im Untermenü __'Compute'__ des Menüs __'IaaS'__, das sich im grünen Balken links auf Ihrem Bildschirm befindet.

<img src={shivaCpool_001} />

In diesem Untermenü haben Sie einen Überblick über:

- Die Hypervisor-Software-Stacks, deren AZ und deren Ressourcen,
- Den Backup-Software-Stack.

Im Januar 2024 basiert das auf der qualifizierten Cloud Temple-Infrastruktur verfügbare Hypervisor-Angebot auf VMware. Die verwendete Backup-Software ist IBM Spectrum Protect Plus.

### Steuerung der VMware-Cluster

Um auf die Steuerung der VMware-Cluster zuzugreifen, klicken Sie im Untermenü __'Compute'__ des Menüs __'IaaS'__:

Standardmäßig listet der erste Tab alle Hypervisors (alle Cluster zusammengefasst):

<img src={shivaEsx_001} />

Es ist möglich, die Details eines Hypervisors anzuzeigen, indem Sie auf seinen Namen klicken:

<img src={shivaEsx_002} />

Es gibt einen Tab pro Hypervisor-Cluster, um die Details jedes einzelnen anzuzeigen:

<img src={shivaCpool_003} />

Wenn Sie auf einen Cluster klicken, sehen Sie die Zusammenfassung seiner Zusammensetzung:

- Die Gesamtrechenleistung in Ghz ausgedrückt,
- Der Gesamtbetrag des verfügbaren Speichers und das genutzte Verhältnis,
- Der Gesamtbetrag des Speicherplatzes (alle Typen zusammengefasst) sowie der genutzte Anteil,
- Die Automatisierungsmechanismen bei Nichtverfügbarkeit einer Compute-Blade (__'Vsphere DRS'__),
- Die Anzahl der virtuellen Maschinen,
- Die Anzahl der Hypervisors.

#### Interpretation der angezeigten Verbrauchsdaten

<img src={iaasVmwareClusterProvisionedMemory} />

__Zugewiesener Speicher (Cluster) :__ Dieses Diagramm stellt die Gesamtmenge des dem Cluster zugewiesenen Speichers dar.

<img src={iaasVmwareClusterUsedMemory} />

__Verbrauchter Speicher (Cluster) :__ Diese Ansicht zeigt den Speicher, der aktiv ausschließlich von den virtuellen Maschinen des Clusters verbraucht wird. Dies entspricht dem physischen Speicher, der tatsächlich von den VMs für ihre Operationen verwendet wird, was ein wichtiger Indikator für die aktuelle Arbeitslast ist.

<img src={iaasVmwareClusterWorstCaseAllocationMemory} />

__Zuweisung im Worst-Case-Szenario (Cluster) :__ Dieses Diagramm illustriert den Speicher, der erforderlich wäre, wenn alle virtuellen Maschinen des Clusters gleichzeitig den gesamten ihnen zugewiesenen Speicher verbrauchen würden (das Szenario des maximalen Verbrauchs). Das Ergebnis integriert ebenfalls den Speicher, der für den Betrieb des Clusters erforderlich ist, sowie verschiedene VMware-spezifische Parameter (die Berechnung entspricht nicht einfach der Summe des RAMs aller virtuellen Maschinen). Dies ermöglicht es, den Bedarf an kritischen Ressourcen vorherzusehen und das Erschöpfen des Speichers zu verhindern.

<img src={iaasVmwareEsxMemory} />

__Verbrauchter Speicher (ESX) :__ Im Gegensatz zu den Cluster-Diagrammen zeigt dieses Diagramm den gesamten auf einem bestimmten ESX-Host verbrauchten Speicher. Dies umfasst nicht nur den Speicher, der von den auf diesem Host gehosteten virtuellen Maschinen verwendet wird, sondern auch den Speicher, der vom Hypervisor-System selbst verbraucht wird (ESXi-Overhead).

<img src={shivaCpool_004} />

Sie sehen für jeden Hypervisor im Tab __'Hosts'__:

- Die __CPU__- und __Speicher__-Auslastung,
- Die Anzahl der zugewiesenen virtuellen Maschinen,
- Die Verfügbarkeit eines neuen Builds für das Betriebssystem des Hypervisors, sofern zutreffend,
- Den Status des Hypervisors (in Produktion verbunden, in Wartung, ausgeschaltet, ...),
- Ein Aktionsmenü.

<img src={shivaCpool_005} />

Mehrere Aktionen sind über den Tab __'Hosts'__ möglich:

- Bestellen neuer Hypervisors über den Button __'Host hinzufügen'__:

<img src={shivaCpool_009} />

- Möglichkeit, __die Details eines Hypervisors__ anzuzeigen:

<img src={shivaCpool_007} />

- Einen Hypervisor in den __Wartungsstatus__ zu versetzen oder daraus zu entfernen,
- Den Hypervisor __zu aktualisieren__, sofern zutreffend; hierfür __muss er zwingend im Wartungsstatus sein__. Es gibt zwei Arten von Aktualisierungen:

1. Die VMware-Builds (die neuen Versionen des Hypervisors):

<img src={shivaCpool_008Build} />

1. Die Aktualisierung des Firmwares Ihrer Compute-Blade (BIOS und Firmware der Tochterkarten):

<img src={shivaCpool_008Firm} />

*__Anmerkung__* :

- *Cloud Temple stellt die Builds für die Hypervisors in regelmäßigen Abständen zur Verfügung.
Es ist wichtig, Ihre Hypervisors regelmäßig zu aktualisieren, insbesondere um die Anwendung von Sicherheitspatches zu ermöglichen.
Allerdings __aktualisieren wir Ihre Hypervisors nicht von uns aus__. Cloud Temple hat keine Sicht auf die Verfügbarkeitsverpflichtungen Ihrer Workloads.
Wir überlassen es Ihnen daher, Ihr Change-Management umzusetzen und die neuen Builds zum besten Zeitpunkt anzuwenden.*
- *Der Aktualisierungsprozess ist vollständig automatisiert. Sie müssen mindestens zwei Hypervisors in Ihrem Cluster haben, um eine Aktualisierung ohne Dienstunterbrechung zu ermöglichen.*

{/*TODO: Add missing page. */}
{/* -*Il est nécessaire d'avoir les permissions adéquates pour effectuer les différentes actions.**/}

Sie sehen auch die gesamten Affinitäts-/Anti-Affinitätsregeln für Ihren Hypervisor-Cluster im Bereich __'Regeln'__.

### Verwaltung der Affinität Ihrer virtuellen Maschinen

Die __Affinitäts- und Anti-Affinitätsregeln__ ermöglichen es, die Platzierung der virtuellen Maschinen auf Ihren Hypervisors zu steuern.
Sie können verwendet werden, um die Ressourcennutzung Ihres __'Cpools'__ zu verwalten.
Zum Beispiel können sie helfen, die Arbeitslast zwischen den Servern auszugleichen oder ressourcenintensive Workloads zu isolieren.
In einem VMware __'Cpool'__ werden diese Regeln häufig verwendet, um das Verhalten der virtuellen Maschinen mit vMotion zu steuern.
vMotion ermöglicht es, virtuelle Maschinen von einem Host auf einen anderen zu verschieben, ohne Dienstunterbrechung.

Sie können durch die Regelverwaltung konfigurieren:

- __Affinitätsregeln__ : Diese Regeln stellen sicher, dass bestimmte virtuelle Maschinen auf demselben physischen Host ausgeführt werden.
Sie werden verwendet, um die Leistung zu verbessern, indem virtuelle Maschinen, die häufig miteinander kommunizieren,
auf demselben Server gehalten werden, um die Netzwerklatenz zu reduzieren. Affinitätsregeln sind nützlich in Szenarien,
in denen die Leistung kritisch ist, wie im Fall von Datenbanken oder Anwendungen, die eine schnelle Kommunikation zwischen den Servern erfordern.

- __Anti-Affinitätsregeln__ : Im Gegensatz dazu garantieren diese Regeln, dass bestimmte virtuelle Maschinen nicht auf demselben
physischen Host ausgeführt werden. Sie sind wichtig für die Verfügbarkeit und Resilienz, zum Beispiel,
um zu verhindern, dass kritische Maschinen alle bei einem Ausfall eines einzelnen Servers betroffen sind.
Anti-Affinitätsregeln sind entscheidend für Anwendungen, die eine hohe Verfügbarkeit erfordern,
wie in Produktionsumgebungen, in denen die Fehlertoleranz eine Priorität ist.
Zum Beispiel möchten Sie nicht, dass Ihre beiden Active Directory auf demselben Hypervisor laufen.

Bei der Erstellung einer Regel definieren Sie den Regeltyp (Affinität / Anti-Affinität), den Namen der Regel,
deren Aktivierungsstatus (__'Status'__) und die betroffenen Maschinen Ihres Hypervisor-Clusters.

<img src={shivaCpool_006} />

*Anmerkung: Die in der Konsole angebotenen Affinitäts-/Anti-Affinitätsregeln betreffen die virtuellen Maschinen untereinander (keine Regeln zwischen Hypervisors und virtuellen Maschinen).*

## Backup

### Erstellen einer Backup-Richtlinie

Um eine neue Backup-Richtlinie hinzuzufügen, muss eine Anfrage beim Support gestellt werden. Der Support ist über das Lebensretter-Symbol oben rechts im Fenster erreichbar.

Die Erstellung einer neuen Backup-Richtlinie erfolgt durch __eine Service-Anfrage__, die Folgendes angibt:

    Der Name Ihrer Organisation
    Der Name eines Kontakts mit E-Mail und Telefonnummer zur Abschlusskonfiguration
    Der Name des Tenants
    Der Name der Backup-Richtlinie
    Die Merkmale (x Tage, y Wochen, z Monate, ...)

<img src={shivaSupport} alt="Icône de bouée donnant accès au support" />

### Zuweisen einer Backup-Richtlinie an eine virtuelle Maschine

Wenn einer virtuellen Maschine (VM) eine SLA zugewiesen wird, erben alle mit dieser VM verbundenen Datenträger automatisch dieselbe SLA. Anschließend ist es möglich, die Backup-Ausführung manuell über den Tab "Backup-Richtlinien" zu starten. Ohne manuellen Start wird das Backup automatisch gemäß dem durch die SLA konfigurierten Zeitplan ausgeführt.

SecNumCloud macht die Zuweisung einer Backup-Richtlinie an eine virtuelle Maschine vor deren Start obligatorisch. Andernfalls erhalten Sie die folgende Benachrichtigung:

<img src={shivaVmPolitiquesBackupAssignMandatory} />

Klicken Sie auf den Tab __'Backup-Richtlinien'__ im Menü Ihrer virtuellen Maschine. Dort können Sie die der Maschine zugewiesene(n) Backup-Richtlinie(n) anzeigen.

Um eine neue Backup-Richtlinie an die virtuelle Maschine zu weisen, klicken Sie auf den Button __'Richtlinie hinzufügen'__ und wählen Sie die gewünschte Backup-Richtlinie aus.

<img src={shivaVmPolitiquesBackup} />

### Zuweisen einer Backup-Richtlinie an einen virtuellen Datenträger

Es ist ebenfalls möglich, eine SLA direkt an einen bestimmten virtuellen Datenträger einer Maschine zu weisen. In diesem Fall erbt die virtuelle Maschine diese SLA nicht, die individuell auf den Datenträger angewendet wird. Allerdings ist es nicht möglich, die Backup-Ausführung auf Datenträger-Ebene manuell zu starten, da diese Funktion in Spectrum Protect Plus nicht unterstützt wird.

Dagegen ist es möglich, bestimmte Datenträger von einer oder mehreren Backup-Richtlinien (SLA) der VM auszuschließen, was es ermöglicht, eine oder mehrere SLA(s) auf Datenträger-Ebene zu entziehen. Dieser Ansatz bietet die Flexibilität, die Backup-Ausführung einer SLA manuell zu starten, ohne alle Datenträger der virtuellen Maschine zu betreffen, und ermöglicht somit eine feinere Backup-Verwaltung.

Klicken Sie auf die Aktionsleiste des Datenträgers, dem Sie eine Backup-Richtlinie zuweisen möchten. Dann klicken Sie auf __'Richtlinien'__ und wählen Sie die gewünschte Backup-Richtlinie aus.

<img src={shivaVmDisquesVirtuelsPolitiques} />

*Hinweis* : Die hinzuzufügende Richtlinie muss sich in einer anderen Verfügbarkeitszone als die virtuelle Maschine befinden.

### Ausführen einer Backup-Richtlinie

Im Menü __'Backup-Richtlinien'__ Ihrer virtuellen Maschine klicken Sie auf den Button __'Ausführen'__ in der Spalte __'Aktionen'__ der Backup-Richtlinie, die Sie ausführen möchten.

<img src={shivaVmPolitiquesBackupExecute} />

Um eine Backup-Richtlinie auszuführen, können Sie auch von der Sektion __'Backups'__ im Menü Ihrer virtuellen Maschine ausgehen. Klicken Sie auf den Button __'Backup ausführen'__ und wählen Sie dann das auszuführende Backup in der Dropdown-Liste aus.

<img src={shivaVmPolitiquesBackupExecute2} />

### Entfernen einer Backup-Richtlinie

Im Menü __'Backup-Richtlinien'__ Ihrer virtuellen Maschine klicken Sie auf den Button __'Entfernen'__ in der Spalte __'Aktionen'__ der Backup-Richtlinie, die Sie entfernen möchten.

<img src={shivaVmPolitiquesBackupRetirer} />

__Achtung, es ist nicht möglich, die letzte SLA auf einer eingeschalteten virtuellen Maschine zu entfernen:__

<img src={shivaVmPolitiquesBackupRetirerImpossible} />

### Löschung einer Backup-Richtlinie: Fall einer ausgesetzten Backup-Richtlinie ("held")

Wenn die letzte Ressource von einer SLA-Richtlinie getrennt wird, erkennt das System diese Situation automatisch. Infolgedessen wechseln alle mit dieser SLA-Richtlinie verbundenen Jobs automatisch in den Status "Ausgesetzt" ("Held"). Es ist wichtig zu beachten, dass zu diesem Zeitpunkt die direkte Löschung der SLA-Richtlinie aufgrund des Vorhandenseins abhängiger Jobs nicht möglich ist. Um die Richtlinie zu löschen, muss eine Reihe von Schritten befolgt werden.

Es muss überprüft werden, dass die betroffenen Jobs tatsächlich im Status "Ausgesetzt" sind. Sobald diese Überprüfung durchgeführt wurde, können diese Jobs gelöscht werden. Erst nach dem Löschen dieser abhängigen Jobs kann die SLA-Richtlinie endgültig aus dem System entfernt werden.

Ein Sonderfall verdient besondere Aufmerksamkeit: das Hinzufügen einer neuen Ressource zu einer SLA-Richtlinie, deren abhängige Jobs nicht gelöscht wurden. In dieser Situation werden die Job-Identifikatoren beibehalten. Allerdings ist es entscheidend zu beachten, dass Jobs im Status "Ausgesetzt" nicht automatisch wieder aufgenommen werden. Eine manuelle Intervention ist erforderlich, um sie wieder zu aktivieren und ihre Ausführung zu ermöglichen.

Hinweis: Für alle Angaben zu dieser Situation kontaktieren Sie den Cloud Temple Support.

Die Cloud Temple Konsole verhindert die Zuweisung einer virtuellen Maschine zu einer ausgesetzten Richtlinie:

<img src={shivaBackupHeld_001} />

Ebenso ist es nicht möglich, eine virtuelle Maschine zu starten, die mit einer ausgesetzten Backup-Richtlinie verknüpft ist:

<img src={shivaBackupHeld_002} />

### Ein Backup wiederherstellen

Der Tab __'Backups'__ im Menü Ihrer virtuellen Maschinen ermöglicht es Ihnen, auf die Liste der Backups zuzugreifen.
Um ein Backup wiederherzustellen, klicken Sie auf die Schaltfläche __'Wiederherstellen'__ in der Zeile, die dem Backup entspricht, das Sie wiederherstellen möchten.

<img src={shivaVmBackupRestaurer} />

1. __Produktionsmodus__ : Der Produktionsmodus ermöglicht die Wiederherstellung nach einem Vorfall auf der lokalen Site aus dem primären Speicher oder einer entfernten Disaster-Recovery-Site, indem die ursprünglichen Maschinenbilder durch Wiederherstellungsbilder ersetzt werden. Alle Konfigurationen werden im Rahmen der Wiederherstellung übertragen, insbesondere Namen und Bezeichner, und alle mit der virtuellen Maschine verbundenen Datenkopierarbeiten werden fortgesetzt. Im Rahmen einer Wiederherstellung im Produktionsmodus können Sie wählen, den Speicher in der virtuellen Maschine durch eine virtuelle Festplatte aus einem früheren Backup der virtuellen Maschine zu ersetzen.

2. __Testmodus__ : Der Testmodus erstellt temporäre virtuelle Maschinen für Entwicklung, Test, Snapshot-Verifizierung und Disaster-Recovery-Verifizierung gemäß einem wiederholbaren Zeitplan, ohne Auswirkungen auf die Produktionsumgebungen. Die Testmaschinen werden so lange ausgeführt, wie für den Test und die Verifizierung erforderlich ist, und werden anschließend bereinigt. Über die isolierte Netzwerkverbindung können Sie eine sichere Umgebung einrichten, um Ihre Arbeiten zu testen, ohne die für die Produktion verwendeten virtuellen Maschinen zu beeinträchtigen. Die im Testmodus erstellten virtuellen Maschinen verfügen über eindeutige Namen und Bezeichner, um Konflikte in Ihrer Produktionsumgebung zu vermeiden.

3. __Klonmodus__ : Der Klonmodus erstellt Kopien der virtuellen Maschinen für Anwendungsfälle, die dauerhafte oder langlaufende Kopien für die Datenexploration oder die Duplizierung einer Testumgebung auf einem isolierten Netzwerk erfordern. Die im Klonmodus erstellten virtuellen Maschinen verfügen über eindeutige Namen und Bezeichner, um Konflikte in Ihrer Produktionsumgebung zu vermeiden. Im Klonmodus müssen Sie auf den Ressourcenverbrauch achten, da der Klonmodus dauerhafte oder langfristige Maschinen erstellt.

__Die Wiederherstellung erfolgt standardmäßig im Modus "TEST", um die Produktion zu schützen__ und Sie können den Namen der wiederhergestellten VM wählen :

<img src={shivaVmBackupTest} />

Beachten Sie, dass es möglich ist, eine virtuelle Maschine vom Testmodus in den Produktionsmodus zu wechseln, wenn die Tests zufriedenstellend sind :

<img src={shivaVmBackup_2prod} />
