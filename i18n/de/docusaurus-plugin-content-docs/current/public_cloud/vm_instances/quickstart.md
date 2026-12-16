---
title: Einstiegsguide
---

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie über Folgendes verfügen:

- Ein aktives **Cloud Temple Tenant**
- Mindestens eine **Standard-Support**-Abonnement für Direktkunden; **Basic-Support** ist für Kunden bestimmt, die von einem geschulten Partner begleitet werden (siehe [FAQ](./faq))
- Die erforderlichen Berechtigungen in Ihrer Cloud Temple-Organisation

## Zugriff auf den Dienst VM Instances

Melden Sie sich bei der **Cloud Temple Konsole** an und navigieren Sie über das Hauptmenü zu **VM Instances**.

![Dashboard Console Cloud Temple](@site/docs/public_cloud/vm_instances/images/vm_instances_dashboard_overview.png)

Das Dashboard zeigt Ihnen einen Überblick über die verbrauchten VM-Instance-Ressourcen (Speicher, CPU, RAM) sowie die Anzahl der aktiven virtuellen Maschinen.

Wählen Sie **VM Instances** in der linken Seitenleiste aus.

![Navigation vers VM Instances](@site/docs/public_cloud/vm_instances/images/vm_instances_navigation_cloud_public.png)

Sie gelangen zur Liste Ihrer VM Instances:

![Liste der VM Instances](@site/docs/public_cloud/vm_instances/images/vm_instances_liste.png)

Die Tabelle zeigt für jede VM: ihren Namen, ihren Status (Eingeschaltet / Ausgeschaltet), die Verfügbarkeitszone, die Instanzfamilie, das Modell sowie die zugewiesenen Ressourcen (CPU, RAM, Festplattengröße).

## Eine virtuelle Maschine bereitstellen

Klicken Sie oben rechts auf die Schaltfläche **+ Neue virtuelle Maschine**, um den Assistenten zur Erstellung zu öffnen. Dieser Assistent verläuft in **9 Schritten**.

### Schritt 1 — Instanzfamilie

![Schritt 1: Instanzfamilie](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape1_famille.png)

Wählen Sie die **Instanzfamilie**, die zu Ihrer Arbeitslast passt:

| Familie | Beschreibung | CPU |
|---------|-------------|-----|
| **Development** | Kostenoptimiert, für Test- und Abnahmeanwendungen | Geteilt |
| **General Purpose** | Optimales vCPU/RAM-Verhältnis für Standardlasten | Geteilt |

:::info
Die Familie **Performance** (dedizierte vCPUs) ist über das benutzerdefinierte Template verfügbar.
:::

### Schritt 2 — Verfügbarkeitszone

![Schritt 2: Verfügbarkeitszone](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape2_az.png)

Wählen Sie die **Verfügbarkeitszone (AZ)**, in der Ihre VM gehostet werden soll (z. B. `fr1-az01`).

Diese Wahl erfordert nicht das Abo der kostenpflichtigen AZ-Aktivierung des IaaS-Angebots: Dieses Abo ist keine Voraussetzung für VM Instances.

### Schritt 3 — Image auswählen

![Schritt 3: Image auswählen](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape3_template.png)

Durchsuchen Sie das Katalog der verfügbaren Images über die Registerkarten **OS** und **Appliances**:

- **Debian 13** (Trixie)
- **Rocky Linux**
- Und weitere im Cloud Temple Marketplace verfügbare Systeme

Wählen Sie das gewünschte Betriebssystem aus und wählen Sie die Version im zugehörigen Dropdown-Menü.

### Schritt 4 — Template

![Schritt 4: Template](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape4_gabarit.png)

Wählen Sie ein **vordefiniertes Template** oder erstellen Sie ein **benutzerdefiniertes Template**:

- `dev-1`: 1 vCPU
- `dev-2`: 2 vCPU / 8 GB RAM (standardmäßig ausgewählt)
- **Custom**: Geben Sie frei die Anzahl der vCPUs und die RAM-Menge ein

### Schritt 5 — Name und Backup-Richtlinie

![Schritt 5: Name und Backup-Richtlinie](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape5_nom_sauvegarde.png)

Geben Sie ein:

| Parameter | Beschreibung |
|-----------|-------------|
| **Name** | Eindeutiger Name Ihrer VM im Tenant |
| **Backup-Richtlinie** | Standardmäßig `No Backup`, oder eine Aufbewahrungsrichtlinie, wenn die Backup-Option abonniert ist |

Dieser Schritt zeigt auch eine Zusammenfassung des ausgewählten Betriebssystems und der Systemfestplattengröße an.

### Schritt 6 — Cloud Init

![Schritt 6: Cloud Init](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape6_cloudinit.png)

Dieser Schritt ist **optional**. Er ermöglicht die Vorkonfiguration Ihrer VM beim ersten Start über zwei Editoren:

- **Cloud Config**: Einspeisung von SSH-Schlüsseln, Hostname-Konfiguration, Paketinstallation usw.
- **Network Config**: Statische Netzwerkkonfiguration (Netplan-Format)

Beispiel für eine minimale Cloud Config:

```yaml
#cloud-config
hostname: mon-serveur-01
ssh_authorized_keys:
  - ssh-rsa AAAA...votre_cle_publique
packages:
  - htop
```

Ein Kontrollkästchen ermöglicht es, die **Cloud-Init-Konfigurationsscheibe nach dem ersten Start zu löschen** (aus Sicherheitsgründen empfohlen).

### Schritt 7 — Festplatten

![Schritt 7: Festplatten](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape7_disques.png)

Konfigurieren Sie die Festplatte(n) Ihrer VM:

- **Systemfestplatte**: Wird automatisch erstellt (`system-disk-1`), Größe wird durch das OS bestimmt
- **Zusätzliche Festplatten**: Fügen Sie zusätzliche Volumes mit dem gewünschten Namen, der Kapazität und dem Speichertyp hinzu

Zwei Speichertypen sind verfügbar:

| Typ | IOPS |
|------|------|
| **Standard** | ~1 500 IOPS/TB |
| **Enterprise** | ~7 500 IOPS/TB |

### Schritt 8 — Netzwerkadapter

![Schritt 8: Netzwerkadapter](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape8_reseau.png)

Verknüpfen Sie Ihre VM mit einem Netzwerk über das Dropdown-Menü. Zwei Netzwerktypen sind verfügbar:

- **Privater Backbone** (z. B. PACKFR): Geteiltes privates Netzwerk mit logischer Isolation
- **VPC**: Vollständig dediziertes privates Netzwerk mit fortgeschrittener Segmentierung

### Schritt 9 — Zusammenfassung

![Schritt 9: Zusammenfassung](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape9_sommaire.png)

Prüfen Sie die vollständige Zusammenfassung, bevor Sie das Provisioning starten:

- Allgemeine Informationen (Familie, AZ, Modell, Name, Backup)
- Template (CPU, RAM)
- Cloud-Init-Konfiguration
- Virtuelle Festplatten
- Netzwerk

Klicken Sie auf **Erstellen**, um die Bereitstellung zu starten. Die VM wird innerhalb weniger Minuten provisioniert.

## Ihre virtuellen Maschinen verwalten

Klicken Sie in der Liste auf eine VM, um ihr Detailpanel zu öffnen.

### Registerkarte Informationen

![VM-Details - Informationen](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_informations.png)

Sehen Sie sich die Parameter Ihrer VM an und ändern Sie sie:
- Name, UUID, Verfügbarkeitszone
- Instanzfamilie, OS-Modell
- CPU, RAM (bei ausgeschalteter VM änderbar)
- Backup-Richtlinie

Aktionssymbole ermöglichen es, die VM zu **starten**, **stoppen**, **neu zu starten** oder die **Konsole zu öffnen**.

### Registerkarte Festplatten

![VM-Details - Festplatten](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_disques.png)

Sehen Sie sich die angehängten Festplatten an und fügen Sie zusätzliche Volumes über die Schaltfläche **+ Festplatte hinzufügen** hinzu.

Über dieselbe Schaltfläche können Sie auch [ein VHD- oder VMDK-Image aus dem Objektspeicher importieren](tutorials/import_disks.md), um es als neues Datenvolume anzuhängen.

### Registerkarte Netzwerkadapter

![VM-Details - Netzwerk](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_reseau.png)

Sehen Sie sich die Netzwerkschnittstellen der VM an (Netzwerkname, MAC-Adresse, IPv4/IPv6-Adresse).

### Registerkarte Snapshots

![VM-Details - Snapshots](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_snapshots.png)

Erstellen und verwalten Sie Snapshots Ihrer VM über die Schaltfläche **+ Snapshot erstellen**. Die erforderlichen Berechtigungen sind im Tutorial [Snapshots erstellen und verwalten](./tutorials/snapshots.md#voraussetzungen) beschrieben.

### Registerkarte Gesundheit

Öffnen Sie im VM-Datensheet die Registerkarte **Gesundheit**, um die Historie der CPU- und Speichernutzung, die Lese- und Schreibdurchsätze pro Festplatte sowie die Lese- und Schreib-IOPS der VM einzusehen.

Die Festplattendiagramme messen die Lese- und Schreibaktivität. Die provisionierte Kapazität wird im VM-Datensheet angezeigt.

Um diese Daten in Grafana oder einem anderen PromQL-kompatiblen Tool zu nutzen, siehe [Referenz der VM-Instance-Metriken in Observability](../../console/metrics/concepts.md#vm-instanz-metriken-in-prometheus).

## Automatisierung und Infrastructure as Code

Der Dienst VM Instances ist vollständig automatisierbar:

### Über die REST API

Die Cloud Temple REST API ermöglicht die vollständige programmatische Steuerung des Lebenszyklus der virtuellen Maschinen.

API-Referenz: [https://shiva.cloud-temple.com/api/](https://shiva.cloud-temple.com/api/)

### Über Terraform

Der Terraform Provider Cloud Temple ermöglicht es, Ihre VM Instances als Infrastructure as Code zu verwalten.

```hcl
# Exemple de ressource VM Instances avec Terraform
# Consultez la documentation du provider pour les attributs disponibles
resource "cloudtemple_compute_vm_instance" "example" {
  # ...
}
```

Siehe [Terraform-Dokumentation](/terraform) für die Installation und Konfiguration des Providers.

## Nützliche Ressourcen

- [Cloud Temple öffentliche Dokumentation](https://docs.cloud-temple.com/home)
- [API-Referenz](https://shiva.cloud-temple.com/api/)
- [Terraform-Dokumentation](/terraform)
- [Konzepte der Verfügbarkeitszonen](../../additional_content/concepts_regional.md#verfügbarkeitszonen)
