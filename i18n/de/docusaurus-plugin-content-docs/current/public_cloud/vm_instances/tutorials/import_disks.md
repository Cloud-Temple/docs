---
title: Eine Festplatte aus dem Objektspeicher importieren
---

import importChoixType from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_02_choix_type.jpg'
import importChoixFichier from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_05_choix_fichier.jpg'
import importConfiguration from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_06_configuration.jpg'
import importSommaire from '@site/docs/public_cloud/vm_instances/images/vm_instances_import_07_sommaire.jpg'

Dieses Tutorial erklärt, wie Sie ein **VHD- oder VMDK-Image** aus dem Dienst **Cloud Temple Objektspeicher** importieren und es als **neue Datenfestplatte** an eine bestehende VM-Instanz anbinden, über die Cloud Temple Konsole.

Der Import bewahrt den Inhalt des Images. Er ersetzt nicht die Systemfestplatte und erstellt keine neue virtuelle Maschine.

## Voraussetzungen

- Eine bestehende VM-Instanz im ausgewählten Tenant, die für eine Operation an ihren Festplatten verfügbar ist. Der Import über diesen Assistenten wird für die Familie **Enterprise** nicht angeboten.
- Die Berechtigung zur Verwaltung von VM-Instanzen (`public_cloud_vm_instances_management`).
- Der Objektspeicher-Dienst ist aktiviert und die Leseberechtigung `object-storage_read` ist vorhanden.
- Ein kompatibles Image wurde bereits in einen Bucket des Tenants hochgeladen. Zum Übertragen siehe [Objektspeicher-Einstiegsguide](/storage/oss/quickstart.md).
- Ein für die VM verfügbarer Speichertyp und ein ausreichendes Kontingent für die **virtuelle Kapazität** des Images, die größer sein kann als die Größe der im Bucket gespeicherten Datei.

Für einen privaten oder benutzerdefinierten Bucket muss der Zugriff von VM-Instanzen erlaubt sein. Der Assistent ermöglicht es, diesen Zugriff mit der Berechtigung `object-storage_write` zu erteilen, wie in [Schritt 3](#schritt-3--zugriff-gewähren-und-die-datei-auswählen) beschrieben.

## Das Festplattenimage vorbereiten

### In der Konsole angebotene Formate

| Format | Vorbereitung |
| --- | --- |
| **Dynamisches VHD** (`.vhd`) | Verwenden Sie ein eigenständiges dynamisches VHD. Feste oder differenzielle VHDs müssen zuvor konvertiert werden. |
| **VMDK** (`.vmdk`) | Verwenden Sie die Festplatte eines kompatiblen OVF/OVA-Exports (`streamOptimized`) oder ein eigenständiges VMDK vom Typ `monolithicSparse`. Ein reiner Descriptor, eine von einer Parent-Platte abhängige Festplatte oder eine auf mehrere Dateien verteilte Festplatte genügt nicht. |
| **OVA** | Extrahieren Sie zuerst die VMDK-Datei aus dem Archiv und laden Sie diese Datei in den Bucket hoch. Das OVA-Archiv selbst kann für den Import nicht ausgewählt werden. |
| **Andere Formate** | Konvertieren Sie das Image in ein dynamisches VHD, bevor Sie es hochladen. Der hier beschriebene Assistent ermöglicht die Auswahl der Dateierweiterungen `.vhd` und `.vmdk`. Das Umbenennen der Dateierweiterung konvertiert nicht den Inhalt. |

Um ein OVA-Archiv zu extrahieren, führen Sie den folgenden Befehl in einem Arbeitsverzeichnis aus, das Ihren Export enthält, hier benannt als `export.ova`:

```bash
tar -xf export.ova
```

Falls eine Konvertierung erforderlich ist, arbeiten Sie mit einem abgeschlossenen Export, der nicht mehr von der Quell-VM verändert wird. Beispiel mit QEMU, wobei `source.img` das zu konvertierende Image bezeichnet:

```bash
qemu-img convert -p -O vpc -o subformat=dynamic,force_size=on source.img disk.vhd
```

Die Option `force_size=on` bewahrt die virtuelle Größe der Quelle. Für die Konvertierungsoptionen siehe [qemu-img-Dokumentation](https://www.qemu.org/docs/master/tools/qemu-img.html).

Die Kompatibilität wird beim Import geprüft: Die Dateierweiterung garantiert nicht, dass die Struktur akzeptiert wird. Wenn ein VHD oder VMDK abgelehnt wird, folgen Sie der Fehlermeldung, um ein kompatibles Image vorzubereiten.

### Festplattengröße und Quellobjekt

Die Größe der neuen Festplatte wird durch die **virtuelle Größe des Images, auf das nächste Gio aufgerundet**, bestimmt. Sie wird nicht im Assistenten eingegeben. Zum Beispiel kann eine komprimierte Datei von 8 Gio eine virtuelle Festplatte von 100 Gio darstellen: Diese virtuelle Kapazität muss in das Speicherkontingent passen.

:::caution[Quelle während des Imports beibehalten]
Ändern, ersetzen oder löschen Sie das Quellobjekt nicht während des Imports. Bewahren Sie auch die für den Bucket erforderlichen Zugriffe bis zum Ende der Operation auf.
:::

## Schritt 1 — Den Assistenten zum Hinzufügen einer Festplatte öffnen

1. Öffnen Sie in der Konsole **Cloud Public > VM-Instanzen**.
2. Wählen Sie die Ziel-VM aus, um ihr Detailpanel zu öffnen.
3. Öffnen Sie den Tab **Festplatten**.
4. Klicken Sie auf **+ Festplatte hinzufügen**.

{/* CAPTURE 01 — Onglet Disques et bouton Ajouter un disque. */}

Wählen Sie im Schritt **Typ** die Option **Aus dem Objektspeicher importieren** und klicken Sie auf **Weiter**.

<img src={importChoixType} alt="Étape Type : importer une image depuis le stockage objet." style={{maxWidth: 1200, width: '100%'}} />

Falls nur das Formular zum Erstellen einer leeren Festplatte angezeigt wird, prüfen Sie die VM-Familie, die Aktivierung des Objektspeicher-Dienstes und Ihre Berechtigung `object-storage_read`. Der Import wird für eine VM der Familie **Enterprise** nicht angeboten.

## Schritt 2 — Den Bucket auswählen

Wählen Sie im Schritt **Bucket** den Bucket aus, der Ihr Image enthält. Die Liste ermöglicht die Suche nach einem Bucket anhand seines Namens. Klicken Sie auf **Weiter**.

{/* CAPTURE 03 — Étape Bucket, liste ouverte et bucket de démonstration sélectionné. */}

Ein ausgegrauter Bucket kann für diesen Import nicht verwendet werden. Fahren Sie mit der Maus darüber, um den Grund zu lesen: Der Name muss insbesondere das vom Assistenten akzeptierte Format einhalten.

## Schritt 3 — Zugriff gewähren und die Datei auswählen

### VM-Instanzen den Zugriff auf den Bucket gewähren

Wenn der private oder benutzerdefinierte Bucket VM-Instanzen noch nicht erlaubt, zeigt der Schritt **Bilddatei** eine Berechtigungsanfrage anstelle der Dateien an.

Wenn sowohl der Zugriff der **Konsole** als auch der von **VM-Instanzen** fehlt, klicken Sie auf **Beide akzeptieren**, um sie in einem einzigen Schritt zu gewähren. Wenn nur ein Zugriff fehlt, lautet der Button **Akzeptieren**. Warten Sie dann, bis der Zugriff wirksam ist; die Meldung „Berechtigungsanfrage gesendet. Der Zugriff wird in wenigen Augenblicken wirksam." kann vorübergehend angezeigt werden.

{/* CAPTURE 04 — Demande des accès Console et VM Instances, bouton Accepter les deux. */}

Die Berechtigung wird auf Bucket-Ebene erteilt. Sie kann über den Tab **Bucket-Parameter** widerrufen werden; warten Sie das Ende der Imports ab, die diesen Bucket verwenden, bevor Sie sie entfernen. Zu den Regeln dieser Berechtigung siehe [Der Konsole und VM Instances den Zugriff auf einen Bucket erlauben](../../../storage/oss/tutorials/cloud-temple-access.md).

Wenn Sie nicht über `object-storage_write` verfügen, bitten Sie einen berechtigten Benutzer, diesen Zugriff zu gewähren. Die Akzeptanz-Buttons werden dann nicht angeboten. Wenn der Zugriff bereits gewährt ist, erscheint diese Anfrage nicht.

### Das Image auswählen

Durchsuchen Sie die Verzeichnisstruktur des Buckets, öffnen Sie den Ordner, der das Image enthält, und wählen Sie die zu importierende Datei `.vhd` oder `.vmdk` aus. Der Name der ausgewählten Datei wird über der Verzeichnisstruktur angezeigt. Klicken Sie auf **Weiter**.

<img src={importChoixFichier} alt="Étape Fichier image : sélection d’une image VHD dans le bucket de démonstration." style={{maxWidth: 1200, width: '100%'}} />

Nicht zulässige Dateien sind deaktiviert; ihre Angabe erklärt die Sperrung. Prüfen Sie das Format, den Dateipfad und das verfügbare Kontingent. Wenn die Liste nicht geladen werden kann, siehe Abschnitt [Problem lösen](#problem-lösen).

## Schritt 4 — Die Festplatte konfigurieren

Geben Sie im Schritt **Festplattenkonfiguration** die folgenden Parameter ein:

| Feld | Aktion |
| --- | --- |
| **Name** | Prüfen Sie den aus der Datei vorgeschlagenen Namen oder geben Sie einen expliziten Namen ein, z. B. `donnees-archive`. Der Name ist auf 128 Zeichen begrenzt; das Präfix `ctpub-` ist reserviert. |
| **Speichertyp** | Wählen Sie einen für die VM, ihre Instanzfamilie und ihre Verfügbarkeitszone verfügbaren Typ aus. |

<img src={importConfiguration} alt="Configuration du disque : nom, type de stockage et information sur la capacité." style={{maxWidth: 1200, width: '100%'}} />

Es gibt kein Kapazitätsfeld für einen Import: Die Größe wird aus dem Image berechnet. Klicken Sie auf **Weiter**.

:::info[Speicherschätzung]
Der Assistent zeigt für einen Import keine Schätzung der Speicherkosten an. Ein Hinweisfeld in der Konfiguration und im Überblick gibt an, dass die Kapazität in der Datei definiert ist und vom Assistenten vor dem Import nicht bestimmt werden kann. Die Preisbedingungen sind im [Katalog der öffentlichen Tarife](https://www.cloud-temple.com/nos-tarifs-publics/) verfügbar.
:::

## Schritt 5 — Prüfen und den Import starten

Der Schritt **Übersicht** fasst zusammen:

- die Quelle: Bucket, Dateipfad und Dateigröße;
- das Ziel: virtuelle Maschine, Festplattenname und Speichertyp.

Prüfen Sie insbesondere die Ziel-VM und den vollständigen Dateipfad. Die in dem Abschnitt **Quelle** angezeigte Größe ist die der Datei, nicht unbedingt die Kapazität der zu erstellenden Festplatte.

<img src={importSommaire} alt="Source dans le sommaire : bucket, fichier image et taille du fichier." style={{maxWidth: 1200, width: '100%'}} />

Klicken Sie auf **Importieren**. Der Assistent schließt sich und die Operation wird asynchron gestartet. Das Schließen des Assistenten bedeutet nicht, dass die Festplatte bereit ist: Warten Sie das Ende der Importaktivität ab.

## Schritt 6 — Den Fortschritt verfolgen

Im Tab **Festplatten** zeigt der Banner **Festplattenimport läuft...** den Fortschritt an. Ein Balken ohne Prozentangabe kann angezeigt werden, solange diese nicht verfügbar ist. Sie können auch die entsprechende Aktivität in der Konsole einsehen.

{/* CAPTURE 08 — Onglet Disques pendant l'import, bandeau et pourcentage visibles. */}

Die Verarbeitung kann eine Analyse und Konvertierung des Images vor dem Anbinden umfassen. Der Prozentsatz kann sich daher unregelmäßig entwickeln. Der Transfer läuft weiter, wenn Sie das VM-Panel verlassen.

Warten Sie das Ende des Imports ab, bevor Sie eine andere Operation an den Festplatten dieser VM starten. Die Löschung der VM oder die Wiederherstellung eines Snapshots kann abgelehnt werden, solange der Import aktiv ist.

## Schritt 7 — Die importierte Festplatte überprüfen

Wenn der Import erfolgreich ist, erscheint die neue Festplatte in der Tabelle **Festplatten**. Prüfen Sie ihren Namen, ihre Kapazität und ihren Speichertyp, und kontrollieren Sie ihren Inhalt aus dem Betriebssystem der VM.

{/* CAPTURE 09 — Tableau Disques après succès, nouveau disque et capacité visibles. */}

Wenn die VM eingeschaltet war, aber das Hot-Plugging nicht durchgeführt werden konnte, kann die Abschlussmeldung angeben, dass die Festplatte beim nächsten Neustart sichtbar sein wird. Prüfen Sie diese Meldung, bevor Sie einen Neustart planen.

:::warning[Importierte Festplatte nicht formatieren]
Die importierte Festplatte enthält bereits die Daten des Quellimages. Wenden Sie nicht die Partitionierungs- oder Formatierungsschritte aus dem Tutorial zum Hinzufügen einer leeren Festplatte an. Identifizieren Sie die vorhandenen Partitionen und Dateisysteme, bevor Sie sie einhängen oder online stellen.
:::

Unter Linux identifizieren Sie die neue Festplatte und ihre Dateisysteme mit den Festplattenverwaltungswerkzeugen Ihrer Distribution. Unter Windows sehen Sie in der **Datenträgerverwaltung** nach und prüfen Sie die vorhandenen Volumes; akzeptieren Sie keine Initialisierung oder Formatierung, ohne den erwarteten Inhalt überprüft zu haben.

## Problem lösen

### Der Bucket-Inhalt wird nicht angezeigt

Die Zugriffsberechtigung der **Konsole** ermöglicht das Durchsuchen der Dateien; die von **VM-Instanzen** ermöglicht den Import. Es handelt sich um zwei separate Berechtigungen, die der Assistent in einem einzigen Schritt zu gewähren anbietet, wenn beide fehlen.

Wenn eine Meldung die Konsole auffordert, den Zugriff auf den Bucket zu gewähren, klicken Sie mit einem Konto, das über `object-storage_write` verfügt, auf **Akzeptieren** und versuchen Sie das Laden erneut. Prüfen Sie auch, ob die Datei tatsächlich in den ausgewählten Bucket übertragen wurde.

{/* CAPTURE 10 — Message d'accès Console dans le sélecteur de fichiers, avec Accepter. */}

### Die Berechtigung wird angefordert, ohne Akzeptanz-Button

Ihr Konto verfügt nicht über `object-storage_write`. Bitten Sie einen Benutzer, der über diese Berechtigung verfügt, den in der Meldung angegebenen Zugriff zu gewähren, und öffnen Sie den Assistenten erneut.

{/* CAPTURE 11 — Demande d'accès VM Instances sans bouton, permission requise visible. */}

### Die Datei kann nicht ausgewählt werden oder der Import wird abgelehnt

| Situation | Prüfung oder Aktion |
| --- | --- |
| Datei in der Verzeichnisstruktur deaktiviert | Fahren Sie mit der Maus über die Datei, um den Grund zu lesen. Der Assistent akzeptiert nur die Dateierweiterungen `.vhd` und `.vmdk` und lehnt insbesondere einen Pfad ab, der das Zeichen `<` enthält. |
| Inkompatibles Image | Verwenden Sie einen kompatiblen eigenständigen Export, extrahieren Sie das VMDK aus einer OVA oder konvertieren Sie das Image in ein dynamisches VHD gemäß der erhaltenen Meldung. |
| Unzureichendes Kontingent oder Kapazität außerhalb der Grenzen | Prüfen Sie die virtuelle Größe des Images und die vom Dienst angegebenen Grenzen. Eine kleine komprimierte Datei kann einer Festplatte mit großer Kapazität entsprechen. |
| Kein verfügbarer Speichertyp | Prüfen Sie die für die VM angebotenen Typen und das Kontingent des Tenants. Versuchen Sie es erneut, wenn Speicher verfügbar ist, oder kontaktieren Sie den Support. |
| Eine andere Operation ist正在进行 | Warten Sie deren Ende ab, bevor Sie den Import erneut starten. |

{/* CAPTURE 12 — Fichier désactivé et indication expliquant le refus de sélection. */}

### Die Importaktivität schlägt fehl oder ihr Ergebnis ist ungewiss

Sehen Sie sich die Meldung der Aktivität an und bewahren Sie ihre Kennung für eine mögliche Supportanfrage auf.

- **Quelle geändert, fehlend oder ungültig**: Korrigieren Sie das Quellobjekt und prüfen Sie seine Zugriffe, bevor Sie einen neuen Import starten.
- **Vorübergehender Lese- oder Übertragungsfehler**: Warten Sie das Ende der Aktivität ab und folgen Sie der Meldung, bevor Sie es erneut versuchen.
- **Unbekanntes Ergebnis oder Anbindungs-/Abschlussfehler**: Prüfen Sie die Festplattengröße und kontaktieren Sie den Support, bevor Sie erneut starten. Eine Festplatte kann erstellt worden sein, selbst wenn die Operation nicht bestätigt werden konnte.

{/* CAPTURE 13 — Détail d'une activité d'import échouée, message et identifiant visibles. */}

## Weitere Informationen

- [Eine leere Festplatte an eine VM hinzufügen](/public_cloud/vm_instances/tutorials/manage_disks.md).
- [Die VM-Instanzen-FAQ einsehen](/public_cloud/vm_instances/faq.md).
- [Objektspeicher verwalten](/storage/oss/quickstart.md).
