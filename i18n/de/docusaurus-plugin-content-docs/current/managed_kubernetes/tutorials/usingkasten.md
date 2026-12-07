---
title: Ihre Anwendungen mit Veeam Kasten sichern
---


import k10dashboard from '@site/docs/managed_kubernetes/tutorials/images/k10dashboard.png'
import k10s3location from '@site/docs/managed_kubernetes/tutorials/images/k10s3location.png'
import k10infrabackups from '@site/docs/managed_kubernetes/tutorials/images/k10infrabackups.png'
import k10policies from '@site/docs/managed_kubernetes/tutorials/images/k10policies.png'

## Einführung

Veeam Kasten K10 ist eine Backup- und Restore-Lösung, die speziell für Kubernetes-Umgebungen entwickelt wurde. Im Managed-Kubernetes-Produkt von Cloud Temple ist Kasten integriert, damit Sie Ihre Anwendungen schützen, Daten bei Bedarf wiederherstellen und die Geschäftskontinuität sicherstellen können.

Dieses Tutorial führt Sie durch die grundlegenden Schritte zum Sichern und Wiederherstellen einer Anwendung mit Kasten.

## Voraussetzungen

Stellen Sie vor Beginn sicher, dass Sie über Folgendes verfügen:

- Ein aktives Managed-Kubernetes-Cluster.
- Die Kennung Ihres Clusters (z. B. `ctodev`).
- Eine in Ihrem Cluster bereitgestellte Anwendung, die Sie sichern möchten.

## 1. Zugriff auf das Kasten-Dashboard

Das Kasten-Dashboard ist über eine gesicherte URL erreichbar, die auf Basis der Kennung Ihres Clusters aufgebaut wird.

1. **URL-Zugriff erstellen**:
   Die URL basiert auf dem folgenden Muster: `https://k10.external-secured.<identifiant>.mk.ms-cloud-temple.com/k10/`
   Ersetzen Sie `<identifiant>` durch die Kennung Ihres Clusters. Wenn Ihre Kennung beispielsweise `ctodev` lautet, lautet die URL: `https://k10.external-secured.ctodev.mk.ms-cloud-temple.com/k10/`.
2. **Greifen Sie auf die URL** in Ihrem Browser zu.

   :::info[Sicherheitshinweis]

   Der Zugriff auf diese URL ist auf die von Ihnen deklarierten öffentlichen IP-Adressen beschränkt. Wenn Sie sich nicht verbinden können, stellen Sie sicher, dass Ihre IP-Adresse autorisiert ist, indem Sie den Cloud-Temple-Support kontaktieren.

   :::

<img src={k10dashboard} alt="Kasten-Dashboard"/>

:::info[Integrierte Schnellstartanleitung]

Die Kasten-Konsole enthält auf ihrer Startseite einen interaktiven Schnellstart-Assistenten. Zögern Sie nicht, diesem zu folgen, um sich direkt über die Oberfläche vertraut zu machen.

:::

## 2. Backup-Speicherung verstehen

Standardmäßig ist Kasten so vorkonfiguriert, dass er den Objektspeicher-Dienst (S3) von Cloud Temple verwendet, um Ihre Backups sicher und dauerhaft zu speichern.

Sie müssen keine Konfiguration vornehmen. Der Speicherort ist bereits im Kasten-Dashboard unter **Settings > Locations** definiert. Diese Konfiguration stellt sicher, dass Ihre Daten auf einer souveränen Infrastruktur gespeichert werden.

<img src={k10s3location} alt="Kasten S3 configuration"/>

:::info[Kostenmodell]

Der Veeam-Kasten-Dienst ist im Managed-Kubernetes-Produkt enthalten. Die Speicherung der Backups auf unserem souveränen S3 wird nach Nutzung abgerechnet. Weitere Informationen finden Sie in den [öffentlichen Preisen auf der Cloud-Temple-Website](https://www.cloud-temple.com/nos-tarifs-publics/).

:::

## 3. Eine Backup-Richtlinie erstellen

Eine Backup-Richtlinie (`Policy`) ist ein Satz von Regeln, die festlegen, wann und wie Ihre Anwendungen gesichert werden.

:::warning[Bestehende Backup-Richtlinie]

Eine Backup-Richtlinie mit dem Namen `infra-backups` ist bereits in Ihrer Kasten-Instanz konfiguriert. Diese Richtlinie stellt die Sicherung der mit dem Cluster ausgelieferten wesentlichen Komponenten sicher.

etcd, der den Clusterzustand enthält, wird nicht von Kasten gesichert: Cloud Temple erstellt täglich ein Snapshot außerhalb von Kasten, das zur Rekonstruktion der Control Plane dient. Die Ziele für die Plattformbasis sind ein RPO von maximal 24 Stunden und ein RTO von maximal 4 Stunden.

:::

<img src={k10infrabackups} alt="Kasten infra backups"/>

**Ändern oder löschen Sie diese Richtlinie nicht.**

Sie müssen eigene Richtlinien erstellen, um die von Ihnen bereitgestellten Anwendungen zu sichern.

1. Gehen Sie im Kasten-Dashboard zur Sektion **Policies** und klicken Sie auf **Create New Policy**.
2. **Benennen Sie Ihre Richtlinie**: Vergeben Sie einen beschreibenden Namen, z. B. `backup-my-app-daily`.
3. **Definieren Sie die Häufigkeit (Action)**:

   - **Action**: `Snapshot` (Schnappschuss).
   - **Frequency**: Wählen Sie die für Sie geeignete Häufigkeit (z. B. `Daily` um `02:00`).
4. **Wählen Sie die zu sichernden Ressourcen**:

   - **Select resources by**: Sie können Anwendungen nach Name (`Application Name`), nach Namespace (`Namespace`) oder nach Labels auswählen.
   - Um alle Anwendungen eines Namespaces zu sichern, wählen Sie `Namespace` und wählen Sie den gewünschten Namespace aus.
5. **Klicken Sie auf `Create Policy`**, um zu speichern.

Die Richtlinie wird automatisch mit der definierten Häufigkeit ausgeführt. Sie können auch eine manuelle Ausführung starten, indem Sie auf die Schaltfläche „Play" (▶️) neben der Richtlinie klicken.


### Schnelle Backup-Richtlinien

Um die Einarbeitung in Kasten zu erleichtern, hat Cloud Temple *24 Backup-Richtlinien* ausgeliefert, die ein Backup zu einer festen Uhrzeit durchführen, mit einer Aufbewahrungsdauer von 7 Tagen in S3.

<img src={k10policies} alt="Kasten policies"/>

Diese Richtlinien gelten für **Namespaces, die über ein Label verfügen, das angibt, welche Richtlinie(n) anzuwenden ist/sind.**

Beispielsweise wird ein Namespace mit dem Label **kasten-daily05-r7d = true** täglich um 05:00 UTC nach S3 gesichert, mit einer Aufbewahrungsdauer von 7 Tagen.


## 4. Eine Anwendung wiederherstellen

Kasten erleichtert die Wiederherstellung einer Anwendung in ihren vorherigen Zustand aus einem Wiederherstellungspunkt.

1. Gehen Sie im Dashboard zur Sektion **Applications**. Dort sehen Sie die Liste Ihrer Anwendungen und deren Konformitätsstatus im Hinblick auf die Backup-Richtlinien.
2. **Wählen Sie die Anwendung** aus, die Sie wiederherstellen möchten.
3. **Wählen Sie einen Wiederherstellungspunkt**:
   Die Anwendungsdetailseite zeigt eine Liste der verfügbaren Wiederherstellungspunkte. Wählen Sie den aus, den Sie verwenden möchten, und klicken Sie auf **Restore**.
4. **Konfigurieren Sie die Wiederherstellung**:

   - Sie können wählen, ob Sie in einen neuen Namespace wiederherstellen oder die bestehende Anwendung ersetzen möchten. Für dieses Tutorial ersetzen wir die bestehende Anwendung.
   - Klicken Sie auf **Restore**, um den Prozess zu starten.

Kasten stellt nun die Anwendung in den im Snapshot erfassten Zustand wieder her. Sie können den Fortschritt im Dashboard verfolgen.

## 5. Sicherheit der Backups

Der Schutz Ihrer Backup-Daten hat höchste Priorität. Die Integration von Kasten in das Managed-Kubernetes-Produkt erfüllt die höchsten Sicherheitsstandards.

- **Verschlüsselung**: Gemäß den SecNumCloud-Anforderungen werden alle Ihre Backups verschlüsselt. Die Daten werden beim Transport zum S3-Speicher mit dem Protokoll **TLS 1.3** und im Ruhezustand in den Storage-Buckets mit dem Algorithmus **AES-256** verschlüsselt.
- **Berechtigungsverwaltung**: Der Zugriff auf die Kasten-Oberfläche und ihre Funktionen wird durch ein auf dem Kubernetes-RBAC basierendes Berechtigungssystem gesteuert. Nur autorisierte Benutzer können Backup- und Restore-Richtlinien erstellen, ändern oder ausführen, was eine strenge Governance Ihrer Backup-Operationen gewährleistet.

## Fazit

Sie haben gelernt, wie Sie Veeam Kasten für grundlegende Backup- und Restore-Operationen in Ihrem Managed-Kubernetes-Cluster verwenden. Kasten bietet zahlreiche erweiterte Funktionen, wie z. B. die Migration von Anwendungen zwischen Clustern und granulare Aufbewahrungsrichtlinien, die Sie erkunden können, um Ihre Datenstrategie zu stärken.

Weitere Informationen finden Sie in der [offiziellen Kasten-K10-Dokumentation](https://docs.kasten.io/latest/).
