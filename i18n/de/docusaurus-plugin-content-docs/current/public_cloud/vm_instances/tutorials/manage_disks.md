---
title: Festplatten einer VM verwalten
---

Dieses Tutorial erklärt, wie Sie eine zusätzliche Speicherfestplatte an eine bereits bereitgestellte VM hinzufügen und sie aus dem Betriebssystem heraus einrichten.

Um den Inhalt einer bestehenden VHD- oder VMDK-Datei zu übernehmen, siehe stattdessen das Tutorial [Festplatte aus dem Objektspeicher importieren](import_disks.md). Die folgenden Schritte zur Partitionierung und Formatierung betreffen ausschließlich eine **neue leere Festplatte**.

## Voraussetzungen

- Eine aktive VM Instance in Ihrem Tenant

## Schritt 1 — Auf die Festplatten der VM zugreifen

Öffnen Sie in der Liste der VM Instances die Zeile Ihrer VM, um das Detailpanel zu öffnen.

![Détail VM - Disques](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_disques.png)

Navigieren Sie zum Tab **Festplatten** (Festplattensymbol im linken Seitenpanel des Details). Sie sehen die Liste der aktuell an die VM angehängten Festplatten, mit Name, Größe und Speichertyp für jede Festplatte.

## Schritt 2 — Das Hinzufügen-Formular öffnen

Klicken Sie auf die Schaltfläche **+ Festplatte hinzufügen** oben rechts in der Festplattentabelle.

Falls der Assistent einen Schritt **Typ** anzeigt, wählen Sie **Festplatte erstellen** und klicken Sie auf **Weiter**. Die andere Option, **Aus dem Objektspeicher importieren**, dient zum Übernehmen einer bestehenden Image-Datei.

![Modal ajout de disque](@site/docs/public_cloud/vm_instances/images/vm_instances_ajout_disque_modal.png)

Das Formular **Festplatte hinzufügen** öffnet sich mit folgenden Feldern:

| Feld | Beschreibung |
|-------|-------------|
| **Name** | Bezeichner der Festplatte in der Konsole |
| **Speichertyp** | Standard (~1.500 IOPS/TB) oder Enterprise (~7.500 IOPS/TB) |

## Schritt 3 — Festplatte konfigurieren und hinzufügen

Tragen Sie die Parameter ein:

1. **Name**: Geben Sie einen beschreibenden Namen ein, z. B. `data-postgresql`
2. **Speichertyp**:
   - Wählen Sie **Standard** für allgemeine Daten (Logs, Dateien, Backups)
   - Wählen Sie **Enterprise** für Datenbanken oder I/O-intensive Workloads

Falls der Assistent mehrere Schritte umfasst, klicken Sie auf **Weiter**, um die **Zusammenfassung** zu überprüfen, und dann auf **Hinzufügen**. Im einfachen Formular klicken Sie direkt auf **Hinzufügen**. Die Festplatte wird der VM in Echtzeit angehängt, ohne dass ein Neustart erforderlich ist.

## Schritt 4 — Festplatte partitionieren und einbinden (in der VM)

Nach dem Hinzufügen über die Konsole verbinden Sie sich mit Ihrer VM und initialisieren die Festplatte:

```bash
# Lister les disques disponibles
lsblk

# Créer une partition (remplacez /dev/vdb par le bon device)
sudo fdisk /dev/vdb
# Dans fdisk, tapez : n → p → 1 → Entrée → Entrée → w

# Formater la partition
sudo mkfs.ext4 /dev/vdb1

# Créer le point de montage
sudo mkdir -p /data

# Monter le disque
sudo mount /dev/vdb1 /data

# Vérifier le montage
df -h /data

# Rendre le montage persistant au redémarrage
echo '/dev/vdb1 /data ext4 defaults 0 2' | sudo tee -a /etc/fstab
```

:::caution
Passen Sie den Gerätenamen (`/dev/vdb`, `/dev/vdc` usw.) an das Ergebnis des Befehls `lsblk` an. Die erste zusätzliche Festplatte ist in der Regel `/dev/vdb`.
:::

## Weitere Informationen

- Für eine Hochleistungs-Festplatte verwenden Sie den Typ **Enterprise** (~7.500 IOPS/TB) — ideal für PostgreSQL, MySQL oder jeden I/O-intensiven Workload.
- Sie können bis zu **16 Volumes** pro VM anhängen, mit einer maximalen Größe von **2 TB** pro Volume.
- Die Abrechnung erfolgt nach **zugewiesenem GB**, unabhängig von der tatsächlichen Nutzung.
