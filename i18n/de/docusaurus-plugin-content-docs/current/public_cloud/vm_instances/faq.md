---
title: Häufig gestellte Fragen zu VM Instances
sidebar_position: 4
---

# Häufig gestellte Fragen zu VM Instances

## Was sind die Quotas für VM Instances?

Die **Quotas** definieren die maximale Menge an Ressourcen, die Ihr Tenant
für seine VM Instances nutzen kann. Drei Obergrenzen sind definiert:

| Quota | Abgerechnete Ressource |
|---|---|
| **vCPU** | Gesamtzahl der virtuellen Prozessoren, die den Instanzen des Tenants zugewiesen sind. |
| **RAM** | Gesamtmenge des den Instanzen des Tenants zugewiesenen Speichers. |
| **Speicher** | Gesamtkapazität, die für Systemdisks und zusätzliche Disks provisioniert wurde. |

Diese Obergrenzen werden zwischen den Instanzen des Tenants geteilt. Sie
betreffen die konfigurierten Ressourcen: Eine VM mit **4 vCPU** zählt als
4 vCPU in der Abrechnung, auch wenn ihre Anwendungen nur wenig Prozessor
nutzen. Der Speicher wird anhand der provisionierten Kapazität der Disks
abgerechnet, unabhängig vom tatsächlich von den Dateien belegten Platz.

Jedes Quota ist unabhängig: Die Verfügbarkeit von vCPU ermöglicht es nicht,
die Obergrenze für RAM oder Speicher zu überschreiten.

Zum Beispiel: Bei einem Quota von **20 vCPU**, wenn Ihre Instanzen bereits
**16** aufweisen, können Sie **4 zusätzliche vCPU** anfordern, vorbehaltlich
der Quotas für Speicher und Storage sowie der verfügbaren Kapazität.

Wenn eine Operation die Überschreitung eines Quotas zur Folge hätte, wird sie
abgelehnt. Dies ist insbesondere der Fall bei der Erstellung einer VM, der
Erhöhung ihrer Ressourcen oder der Hinzufügung von Speicher.

Sie können Ihre Obergrenzen und deren Auslastung in der **Cloud Temple
Konsole** einsehen. Ein Quota erlaubt eine maximale Nutzung; es stellt keine
Reservierung physischer Kapazität dar. Für eine nicht reservierte Instanz
unterliegt die Erstellung oder der Neustart der verfügbaren Kapazität.

## Wie kann man seine Quotas erhöhen?

Um Ihre Quotas für VM Instances zu erhöhen, öffnen Sie eine **Support-Anfrage
an Cloud Temple** und geben Sie den betroffenen Tenant, die gewünschten neuen
Obergrenzen in vCPU, RAM und Speicher sowie Ihren Bedarf an.

## Was ist der Zusammenhang zwischen Quotas und Abrechnung?

Die Quotas definieren Ihre **erlaubten Obergrenzen**. Die Abrechnung hängt von
den genutzten Ressourcen und den abonnierten Diensten ab: Die Quota-Obergrenze
entspricht nicht der Menge der abgerechneten Ressourcen.

Für eine VM nach Nutzung werden die **konfigurierten vCPU und RAM abgerechnet,
während die VM eingeschaltet ist**, unabhängig von der tatsächlichen Last ihrer
Anwendungen. Die Abrechnung der Compute-Ressourcen erfolgt stundenweise, **jede
begonnene Stunde ist geschuldet**.

| Ressource | VM eingeschaltet | VM ausgeschaltet |
|---|---|---|
| **Konfigurierte vCPU und RAM** | Stundenweise abgerechnet. | Abrechnung ausgesetzt. | | **Systemdisk und zusätzliche Disks** | Pro zugeordnetem GB abgerechnet. | Solange sie aufbewahrt werden, weiterhin abgerechnet. |
| **Backup-Speicher** | Nach genutztem Speicher abgerechnet. | Solange die Backups aufbewahrt werden, weiterhin abgerechnet. |
| **Netzwerk, Tenant und Support** | Nach den abonnierten Diensten und Abonnements. | Nach den abonnierten Diensten und Abonnements. |

Die **reservierten Instanzen** unterliegen den Bedingungen ihrer Reservierung.

## Was wird weiterhin abgerechnet, wenn die VM ausgeschaltet ist?

Das Ausschalten der VM **setzt die Abrechnung der vCPU und des RAM aus**. Es
löscht weder die VM noch ihre persistenten Volumes: Das Betriebssystem, die
Software und die auf diesen Volumes gespeicherten Daten werden beibehalten.

Die anderen beibehaltenen Ressourcen und Abonnements werden weiterhin nach
ihren jeweiligen Regeln abgerechnet: insbesondere die Systemdisk, die
zusätzlichen Volumes, der aufbewahrte Backup-Speicher, die abonnierten
Netzwerkdienste, der Tenant und der Support. Die Aussetzung der
Compute-Abrechnung beschreibt nicht den technischen Mechanismus der
Freigabe oder Reservierung physischer Ressourcen.

## Ist die Kapazität beim Neustart oder bei der Erstellung garantiert?

Für eine **nicht reservierte** Instanz unterliegen der Neustart nach einem
Ausschalten und die Erstellung einer neuen VM der verfügbaren Kapazität. Es
gibt keine Zusicherung, eine bestimmte Größe wiederzuerlangen, selbst wenn
diese Größe bei einer früheren Kampagne genutzt wurde. Das Löschen und
Erneut-Erstellen der VM stellt keine Kapazitätsreservierung dar.

Um eine Kapazitätszusicherung zu erhalten, muss eine **reservierte Instanz**
abonniert werden, im Rahmen und nach den Bedingungen der Reservierung.
Die stündliche Abrechnung und der dedizierte Charakter der vCPU Performance
stellen für sich allein keine Reservierung dar.

## Muss man eine Aktivierung einer Verfügbarkeitszone für VMI abonnieren?

Nein. Das Abonnement einer abgerechneten AZ-Aktivierung betrifft das Angebot
**IaaS**; es ist nicht erforderlich, um **VM Instances** zu nutzen. Sie wählen
jedoch die AZ für die Hosting-Platzierung bei der Bereitstellung der VM aus.

Der Tenant ist ein wiederkehrendes Abonnement. Die AZ-Aktivierung des IaaS-
Angebots ist ebenfalls wiederkehrend; die Auswahl einer AZ für eine VMI
löst dieses IaaS-Abonnement nicht aus.

## Welcher Support ist für einen Direktkunden oder einen durch einen Partner begleiteten Kunden erforderlich?

Ein **Direktkunde** muss mindestens den **Standard-Support** abonnieren,
selbst wenn er das Betriebssystem und die Anwendungen selbst verwaltet.

Der **Basic-Support** ist für Kunden bestimmt, die von einem **geschulten
Partner** begleitet werden. Er stellt keine Alternative zum Standard-Support
für einen Direktkunden dar. Der Umfang des Partners und die Bedingungen des
Supports sind im Abonnement festzulegen.

## Kann man eine Instanz per SSH ohne Bastion verwalten?

Ja. Eine Instanz, die auf einer **öffentlichen IP** exponiert ist, kann per
SSH erreicht werden, wenn der SSH-Dienst im Betriebssystem konfiguriert ist
und die Netzwerkregeln den Datenfluss erlauben. Der Kunde ist für das
Filtering verantwortlich, insbesondere für die Einschränkung auf erlaubte
Quell-IPs, sowie für die Konfiguration des SSH-Zugriffs.

Das Bastion ist kein systematisches Vorbedingung von VM Instances. Es bietet
einen anderen Verwaltungsweg über die Konsole, ohne direkte Exposition der
VM gegenüber dem Internet. Siehe die [Netzwerk-Konzepte](./concepts#netzwerk)
und die [Bastion-Konzepte](../../bastion/concepts).

## Wie kann man einen Test durchführen, bevor die Konfiguration gewählt wird?

Sie können eine VM-Instanzen-Konfiguration im **Self-Service** testen, mit
eigenen Software und Datensätzen, bevor Sie Ihre Dimensionierung wählen.

**Compute wird stundenweise abgerechnet, ohne monatliche Bindung.** Diese
Flexibilität erleichtert kurze Tests: Für einen Test von wenigen Stunden wird
der Compute-Anteil auf diese Stunden berechnet, zum üblichen Tarif des
Dienstes. Jede begonnene Compute-Stunde ist geschuldet. Bei identischer
Konfiguration passen Sie so das Rechenbudget an die Dauer Ihres Tests an,
von wenigen Stunden bis zu mehreren Tagen.

Die anderen Ressourcen und Abonnements, die für den Test erforderlich sind,
insbesondere der Speicher, das Netzwerk, der Tenant und der Support, bleiben
ihren eigenen tariflichen Bedingungen unterworfen. Die Gesamtkosten des
Tests beschränken sich daher nicht auf den Compute.

Vergleichen Sie die Rechenzeit und den RAM-Spitzenwert auf Ihrem Datensatz,
dann schalten Sie die VM am Ende des Tests aus, um die CPU/RAM-Abrechnung
auszusetzen. Die persistenten Volumes ermöglichen es, Ihre Umgebung für die
weitere Nutzung zu bewahren.

## Ist eine monatlich abonnierte PERF3-Blade eine VMI?

Nein. Eine dedizierte PERF3-Blade des Angebots **IaaS Open Source** unterliegt
einem separaten IaaS-Abonnement von VM Instances. Die monatliche Bindung
dieser Referenz ist nicht mit der stündlichen Nutzung von VMI zu verwechseln.
Konsultieren Sie die [IaaS Open Source-Konzepte](../../iaas_opensource/concepts)
und den anwendbaren Tarifkatalog, bevor Sie die Angebote vergleichen.

## Was ist ein Custom Flavor?

Ein **Custom Flavor** ist eine personalisierte Ressourcenvorlage für eine VM.
Er ermöglicht es, die Anzahl der **vCPU** und die Menge an **RAM** nach den
Anforderungen der Arbeitslast zu definieren.

Die tatsächlich verfügbaren Grenzen und Kombinationen sind diejenigen, die in
der Cloud Temple Konsole angezeigt werden.

Für weitere Details konsultieren Sie die Seite [Konzepte](./concepts).

## Was ist der Unterschied zwischen einem Template und einem Flavor?

Das **Template** entspricht dem Image, das zur Bereitstellung des
Betriebssystems oder der Appliance verwendet wird. Der **Flavor** entspricht
den der VM zugewiesenen Ressourcen, insbesondere der Anzahl der vCPU und der
Menge an RAM.

Bei der Bereitstellung werden das Template und der Flavor separat ausgewählt.

## Kann man die Ressourcen einer bestehenden VM ändern?

Die Dokumentation bestätigt, dass die Parameter **CPU** und **RAM** geändert
werden können, wenn die VM ausgeschaltet ist.

Die exakten Bedingungen, die auf den Wechsel von einem vordefinierten Flavor
zu einem Custom Flavor sowie auf den Wechsel der Instanzfamilie anwendbar
sind, müssen in der Cloud Temple Konsole vor jeder Bindung überprüft werden.

Siehe den [Schnellstartguide](./quickstart).

## Kann man eine VM mit einem Betriebssystem migrieren, das in der Marketplace nicht verfügbar ist?

Ja, eine Migration kann durch eine **Veeam-Restaurierung im Bare Metal
Recovery-Modus** untersucht werden. Dieses Verfahren ermöglicht insbesondere
die Behandlung eines Betriebssystems, das im Standardkatalog nicht angeboten
wird.

Für eine VM, die aus einer Kundenumgebung restauriert wurde, bezieht sich der
Support auf die VM-Infrastruktur. Die ordnungsgemäße Funktion des Gast-
Betriebssystems, der Anwendungen und der erforderlichen Agenten ist nicht
garantiert, wenn diese nicht korrekt installiert oder konfiguriert sind. Der
Support für das Gast-Betriebssystem ist dann eingeschränkt.

## Kann man eine VHD- oder VMDK-Disk in VM Instances importieren?

Ja. Sie können eine Datendisk im Format **VHD** oder **VMDK** aus dem
Objektspeicher-Dienst Ihres Tenants importieren und den Fortschritt des
Imports in der Konsole verfolgen. Diese Operation fügt einer VM Instance eine
Datendisk hinzu. Die Migration einer vollständigen VM, einschließlich ihres
Betriebssystems, erfordert ein separates Migrationsverfahren. Ein VMDK-Export
einer Amazon EC2-Instanz genügt daher nicht, um diese Instanz in VM Instances
wiederherzustellen.

## Ist die Systemdisk kostenlos enthalten?

Nein. Eine Systemdisk wird automatisch mit jeder VM erstellt, um das
Betriebssystem zu hosten, aber es handelt sich um eine Speicherressource, die
pro **GB** gemäß dem [offiziellen Tarifkatalog von Cloud Temple](https://www.cloud-temple.com/nos-tarifs-publics/) abgerechnet wird. Die
Ressourcen vCPU, RAM und Speicher werden separat abgerechnet. Die zusätzlichen
Volumes und die aktivierten Backups werden ebenfalls gemäß dem anwendbaren
Katalog abgerechnet.

## Sind Stormshield und FortiVM mit VM Instances kompatibel?

Ja, die virtuellen Appliances Stormshield und FortiVM sind mit der
**Enterprise-Familie** kompatibel, vorbehaltlich der Einhaltung der
technischen Voraussetzungen und des anwendbaren Support-Umfangs.

## Kann man die Frequenz der automatischen Backups erhöhen?

Die Frequenz ist fest. Wenn das automatische Backup aktiviert ist, wird es
einmal pro Tag ausgeführt. Die verfügbaren Richtlinien sind im Abschnitt
**Backup und Kontinuität** der [Konzepte-Seite](./concepts.md) beschrieben.

## Wie wird die Aufbewahrungsdauer der Backups berechnet?

Auf **Development (DEV)** und **General Purpose (GP)** wird die
Aufbewahrungsdauer in Anzahl der Wiederherstellungspunkte ausgedrückt. Bei
einer Richtlinie mit 30 Punkten, wenn 30 Backups am selben Tag durchgeführt
werden, entsprechen die 30 aufbewahrten Punkte diesem einzigen Tag. Auf
**Enterprise** wird die Aufbewahrungsdauer in Tagen ausgedrückt.

## Sind die VM-Instance-Backups unveränderlich?

Die Unveränderlichkeit über S3 Object Lock ist für die VM-Instance-Backups
nicht verfügbar.

## Kann man eine Datei aus einem Backup wiederherstellen?

Die Datei-für-Datei-Wiederherstellung ist für die VM-Instance-Backups nicht
verfügbar.

## Wo werden die Backups gespeichert?

Die Backups werden in dedizierten Buckets des S3-Dienstes von Cloud Temple
gespeichert. Die Kunden haben keinen direkten Zugriff auf diese Buckets.

## Ist die automatische Replikation einer VM zwischen Verfügbarkeitszonen enthalten?

Nein. Die VM-Replikation ist in VM Instances nicht standardmäßig enthalten.

Die Auswahl einer Verfügbarkeitszone bei der Bereitstellung stellt daher keine
automatische Replikation der VM dar.
