---
title: Snapshots erstellen und verwalten
---

Snapshots ermöglichen es, den Zustand einer VM zu einem bestimmten Zeitpunkt T festzuhalten. Sie sind nützlich vor einem großen Update, einer Migration oder jeder riskanten Operation.

## Voraussetzungen

- Eine VM-Instanz in Ihrem Tenant
- Zum Anzeigen der Snapshots: die Berechtigung `public_cloud_vm_instances_read`
- Zum Erstellen, Löschen oder Wiederherstellen eines Snapshots: die Berechtigung `public_cloud_vm_instances_snapshot` **oder** die Berechtigung `public_cloud_vm_instances_management`

:::info[Nur Snapshots delegieren]
Die Berechtigung `public_cloud_vm_instances_snapshot` gewährt Zugriff auf Snapshots ohne Änderungs- oder Löschrechte auf der VM selbst. Sie ermöglicht die Erstellung eines dedizierten Benutzers oder eines persönlichen Zugriffstokens (PAT), beispielsweise für ein Skript, das vor einer Intervention einen Snapshot erstellt. Siehe [Auf Snapshots beschränktes PAT](../../../console/api.md#auf-snapshots-beschränkter-pat).
:::

## Schritt 1 — Auf die Snapshots zugreifen

Öffnen Sie in der Liste der VM-Instanzen die Zeile Ihrer VM, um das Detailpanel zu öffnen, und navigieren Sie dann zum Tab **Snapshots**.

![Détail VM - Snapshots](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_snapshots.png)

Sie sehen die Liste der vorhandenen Snapshots mit folgenden Angaben pro Eintrag: Name, Status und Erstellungsdatum.

## Schritt 2 — Einen Snapshot erstellen

Klicken Sie auf **+ Snapshot erstellen**.

Geben Sie einen eindeutigen Namen ein, um diesen Snapshot zu identifizieren, beispielsweise:
- `avant-mise-a-jour-nginx`
- `prod-2026-04-17-avant-migration`

Klicken Sie auf **Erstellen**. Der Snapshot wechselt in den Status **Verfügbar**, sobald die Aufnahme abgeschlossen ist.

:::tip[Namenskonventionen]
- Fügen Sie das **Datum** in den Namen ein, um die Identifizierung zu erleichtern
- Geben Sie den **Grund** des Snapshots an (z. B. vor-upgrade, vor-migration)
- Beispiele: `web01-2026-04-17-avant-nginx-upgrade`, `db-prod-avant-migration-v2`
:::

## Schritt 3 — Aus einem Snapshot wiederherstellen

Um Ihre VM auf den Zustand zurückzusetzen, der durch einen Snapshot festgehalten wurde, klicken Sie auf das Menü **Aktionen** (Symbol ⋮) rechts neben dem betreffenden Snapshot und wählen Sie **Wiederherstellen**.

:::caution
Die Wiederherstellung aus einem Snapshot **überschreibt den aktuellen Zustand** der VM. Alle nach der Snapshot-Erfassung vorgenommenen Änderungen gehen verloren. Stellen Sie sicher, dass alle wichtigen Daten gesichert sind, bevor Sie fortfahren.
:::

## Schritt 4 — Einen veralteten Snapshot löschen

Snapshots verbrauchen Speicherplatz und werden entsprechend abgerechnet. Löschen Sie Snapshots, die nicht mehr benötigt werden, um Ihre Kosten zu optimieren.

Klicken Sie auf das Menü **Aktionen** (Symbol ⋮) rechts neben dem Snapshot und wählen Sie **Löschen**.

## Allgemeine bewährte Verfahren

| Bewährtes Verfahren | Grund |
|----------------|--------|
| Einen Snapshot **vor jeder kritischen Operation** erstellen | Ermöglicht ein schnelles Zurücksetzen bei Problemen |
| Snapshots **eindeutig benennen** | Erleichtert die Identifizierung im Notfall |
| **Veraltete Snapshots** regelmäßig löschen | Reduziert die Speicherkosten |
| Snapshots nicht als **Langzeit-Backup** verwenden | Snapshots sind an den Lebenszyklus der VM gebunden; verwenden Sie die dedizierte Backup-Richtlinie für die Langzeitarchivierung |

## Unterschied zwischen Snapshot und Backup

| | Snapshot | Backup |
|--|----------|------------|
| **Verwendung** | Schneller Wiederherstellungspunkt (kurze Operationen) | Langzeitschutz der Daten |
| **Aufbewahrung** | Manuell | Konfigurierbar (Aufbewahrungsrichtlinie) |
| **Kosten** | Nach belegtem GB | Zusätzliche kostenpflichtige Option |
| **Konfiguration** | Tab Snapshots der VM | Tab Informationen → Backup-Richtlinie |
