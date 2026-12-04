---
title: Häufig gestellte Fragen zu VM-Instanzen
sidebar_position: 4
---

# Häufig gestellte Fragen zu VM-Instanzen

## Was sind VM-Instanz-Quotas?

**Quotas** definieren die maximale Menge an Ressourcen, die Ihr Tenant
für seine VM-Instanzen nutzen kann. Drei Obergrenzen sind festgelegt:

| Quota | Abgerechnete Ressource |
|---|---|
| **vCPU** | Gesamtzahl der den Instanzen des Tenants zugewiesenen virtuellen Prozessoren. |
| **RAM** | Gesamtmenge des den Instanzen des Tenants zugewiesenen Speichers. |
| **Speicher** | Gesamtkapazität, die für Systemdatenträger und zusätzliche Datenträger provisioniert wurde. |

Diese Obergrenzen werden zwischen den Instanzen des Tenants geteilt. Sie
betreffen die konfigurierten Ressourcen: Eine VM mit **4 vCPU** zählt als
4 vCPU in der Abrechnung, auch wenn ihre Anwendungen nur wenig Prozessor
nutzen. Der Speicher wird anhand der provisionierten Kapazität der
Datenträger abgerechnet, unabhängig vom tatsächlich von den Dateien
belegten Platz.

Jedes Quota ist unabhängig: Die Verfügbarkeit von vCPU ermöglicht es
nicht, die Obergrenze für RAM oder Speicher zu überschreiten.

Beispielsweise: Bei einem Quota von **20 vCPU**, wenn Ihre Instanzen
bereits **16** aufweisen, können Sie **4 zusätzliche vCPU** anfordern,
vorausgesetzt, die Quotas für Speicher und Storage sowie die verfügbare
Kapazität erlauben dies.

Wenn eine Operation die Überschreitung eines Quotas zur Folge hätte, wird
sie abgelehnt. Dies gilt insbesondere bei der Erstellung einer VM, der
Erhöhung ihrer Ressourcen oder der Hinzufügung von Speicher.

Sie können Ihre Obergrenzen und deren Auslastung in der **Cloud Temple
Konsole** einsehen. Ein Quota erlaubt einen maximalen Verbrauch; es
stellt keine Reservierung physischer Kapazität dar. Für eine nicht
reservierte Instanz unterliegt die Erstellung oder der Neustart der
verfügbaren Kapazität.

## Wie kann man seine Quotas erhöhen?

Um Ihre VM-Instanz-Quotas zu erhöhen, öffnen Sie eine **Support-Anfrage
an Cloud Temple** und geben Sie den betroffenen Tenant, die gewünschten
neuen Obergrenzen in vCPU, RAM und Speicher sowie Ihren Bedarf an.

## Was ist der Zusammenhang zwischen Quotas und Abrechnung?

Quotas definieren Ihre **erlaubten Obergrenzen**. Die Abrechnung hängt von
den genutzten Ressourcen und den abonnierten Diensten ab: Die Quota-
Obergrenze entspricht nicht der Menge der abgerechneten Ressourcen.

Für eine VM nach Nutzung werden die **konfigurierten vCPU und RAM
abgerechnet, wenn die VM eingeschaltet ist**, unabhängig von der
tatsächlichen Auslastung ihrer Anwendungen. Die Compute-Abrechnung
erfolgt stundenweise, **jede angefangene Stunde ist geschuldet**.

| Ressource | VM eingeschaltet | VM ausgeschaltet |
|---|---|---|
| **Konfigurierte vCPU und RAM** | Stundenweise abgerechnet. | Abrechnung ausgesetzt. |
| **Systemdatenträger und zusätzliche Datenträger** | Pro zugewiesenem GB abgerechnet. | Solange sie aufbewahrt werden, weiterhin abgerechnet. |
| **Backup-Speicher** | Nach verbrauchtem Speicher abgerechnet. | Solange die Backups aufbewahrt werden, weiterhin abgerechnet. |
| **Netzwerk, Tenant und Support** | Nach den abonnierten Diensten und Abonnements. | Nach den abonnierten Diensten und Abonnements. |

**Reservierte Instanzen** unterliegen den Bedingungen ihrer Reservierung.

## Was wird weiterhin abgerechnet, wenn die VM ausgeschaltet ist?

Das Stoppen der VM **setzt die Abrechnung der vCPU und des RAM aus**. Es
löscht weder die VM noch ihre persistenten Volumes: Das OS, die
Software und die auf diesen Volumes gespeicherten Daten werden
beibehalten.

Die anderen beibehaltenen Ressourcen und Abonnements werden weiterhin
nach ihren jeweiligen Regeln abgerechnet: insbesondere der
Systemdatenträger, die zusätzlichen Volumes, der aufbewahrte
Backup-Speicher, die abonnierten Netzwerkdienste, der Tenant und der
Support. Das Aussetzen der Compute-Abrechnung beschreibt nicht den
technischen Mechanismus der Freigabe oder Reservierung physischer
Ressourcen.

## Ist die Kapazität beim Neustart oder bei der Erstellung garantiert?

Für eine **nicht reservierte** Instanz unterliegen der Neustart nach
einem Stopp und die Erstellung einer neuen VM der verfügbaren Kapazität.
Es gibt keine Verpflichtung, eine bestimmte Größe wiederzuerlangen,
selbst wenn diese Größe bei einer früheren Kampagne genutzt wurde.
Das Löschen und erneute Erstellen der VM stellt keine Kapazitäts-
reservierung dar.

Um eine Kapazitätsverpflichtung zu erhalten, muss eine **reservierte
Instanz** bezogen werden, im Rahmen und nach den Bedingungen der
Reservierung. Die Stundenabrechnung und der dedizierte Charakter der
Performance-vCPU stellen für sich allein keine Reservierung dar.

## Muss eine Aktivierung einer Verfügbarkeitszone für VMI bezogen werden?

Nein. Der Bezug einer abgerechneten AZ-Aktivierung betrifft das
**IaaS**-Angebot; sie ist nicht erforderlich, um **VM-Instanzen** zu
nutzen. Sie wählen jedoch die AZ für die Bereitstellung bei der
Deployment der VM.

Der Tenant ist ein laufendes Abonnement. Die AZ-Aktivierung des
IaaS-Angebots ist ebenfalls laufend; die Wahl einer AZ für eine VMI
löst dieses IaaS-Abonnement nicht aus.

## Welcher Support ist für einen Direktkunden oder einen durch einen Partner begleiteten Kunden erforderlich?

Ein **Direktkunde** muss mindestens den **Standard-Support** beziehen,
auch wenn er das OS und die Anwendungen selbst verwaltet.

Der **Basic-Support** ist für Kunden bestimmt, die durch einen
**geschulten Partner** begleitet werden. Er stellt keine Alternative
zum Standard-Support für einen Direktkunden dar. Der Umfang des
Partners und die Supportbedingungen sind im Abonnement festzulegen.

## Kann man eine Instanz per SSH ohne Bastion verwalten?

Ja. Eine Instanz, die auf einer **öffentlichen IP** exponiert ist, kann
per SSH erreicht werden, wenn der SSH-Dienst im OS konfiguriert ist
und die Netzwerkregeln den Datenverkehr erlauben. Der Kunde ist für die
Filterung verantwortlich, insbesondere die Einschränkung auf
erlaubte Quell-IPs, sowie für die Konfiguration des SSH-Zugriffs.

Die Bastion ist kein systematisches Vorbedürfnis von VM-Instanzen. Sie
bietet einen anderen Verwaltungsweg über die Konsole, ohne direkte
Exposition der VM an das Internet. Siehe die [Netzwerk-Konzepte](./concepts#netzwerk)
und die [Bastion-Konzepte](../../bastion/concepts).

## Wie kann man einen Test durchführen, bevor die Konfiguration gewählt wird?

Sie können eine VM-Instanz-Konfiguration im **Self-Service** testen,
mit Ihrer eigenen Software und Ihren eigenen Datensätzen, bevor Sie
Ihre Dimensionierung wählen.

**Compute wird stundenweise abgerechnet, ohne monatliche Verpflichtung.**
Diese Flexibilität erleichtert kurze Tests: Für einen Test von wenigen
Stunden wird der Compute-Anteil auf diese Stunden berechnet, zum
üblichen Tarif des Dienstes. Jede angefangene Compute-Stunde ist
geschuldet. Bei identischer Konfiguration passen Sie so das
Compute-Budget an die Dauer Ihres Tests an, von wenigen Stunden bis
zu mehreren Tagen.

Die anderen Ressourcen und Abonnements, die für den Test erforderlich
sind, insbesondere Speicher, Netzwerk, Tenant und Support, unterliegen
weiterhin ihren eigenen Preisbedingungen. Die Gesamtkosten des Tests
beschränken sich daher nicht auf den Compute.

Vergleichen Sie die Berechnungszeit und den RAM-Spitzenwert auf Ihrem
Datensatz, und stoppen Sie die VM am Ende des Tests, um die
CPU/RAM-Abrechnung auszusetzen. Die persistenten Volumes ermöglichen es,
Ihre Umgebung für die weitere Nutzung zu bewahren.

## Ist eine monatlich bezogene PERF3-Blade eine VMI?

Nein. Eine dedizierte PERF3-Blade des **IaaS Open Source**-Angebots
unterliegt einem separaten IaaS-Bezug von VM-Instanzen. Die
monatliche Verpflichtung dieser Referenz ist nicht mit dem
Stundenverbrauch von VMI zu verwechseln. Konsultieren Sie die
[IaaS Open Source-Konzepte](../../iaas_opensource/concepts)
und die anwendbare Preisliste, bevor Sie die Angebote vergleichen.

## Was ist ein Custom-Flavor?

Ein **Custom-Flavor** ist eine personalisierte Ressourcen-Vorlage für
eine VM. Er ermöglicht es, die Anzahl der **vCPU** und die Menge an
**RAM** nach den Anforderungen des Workloads zu definieren.

Die tatsächlich verfügbaren Grenzen und Kombinationen sind diejenigen,
die in der Cloud Temple Konsole angezeigt werden.

Für weitere Details konsultieren Sie die Seite [Konzepte](./concepts).

## Was ist der Unterschied zwischen einem Template und einem Flavor?

Das **Template** entspricht dem Image, das zur Bereitstellung des
Betriebssystems oder der Appliance verwendet wird. Der **Flavor**
entspricht den der VM zugewiesenen Ressourcen, insbesondere der Anzahl
der vCPU und der Menge an RAM.

Bei der Bereitstellung werden Template und Flavor separat ausgewählt.

## Kann man die Ressourcen einer bestehenden VM ändern?

Die Dokumentation bestätigt, dass die Parameter **CPU** und **RAM**
geändert werden können, wenn die VM gestoppt ist.

Die exakten Bedingungen, die auf den Wechsel von einem vordefinierten
Flavor zu einem Custom-Flavor sowie auf den Wechsel der Instanzfamilie
anwendbar sind, müssen in der Cloud Temple Konsole vor jeder
Verpflichtung geprüft werden.

Siehe den [Quickstart](./quickstart).

## Kann man eine VM mit einem OS migrieren, das nicht im Marketplace verfügbar ist?

Ja, eine Migration kann durch Wiederherstellung mit **Veeam im
Bare Metal Recovery-Modus** untersucht werden. Dieses Verfahren
ermöglicht insbesondere die Behandlung eines OS, das nicht im
Standardkatalog angeboten wird.

Für eine VM, die aus einer Kundenumgebung wiederhergestellt wurde,
bezieht sich der Support auf die VM-Infrastruktur. Das einwandfreie
Funktionieren des Gast-OS, der Anwendungen und der erforderlichen
Agenten ist nicht garantiert, wenn diese nicht korrekt installiert
oder konfiguriert sind. Der Support für das Gast-OS ist dann
eingeschränkt.

Der Import von **VHD/VMDK**-Datenträgern ist nicht verfügbar. Folgen
Sie der Produktentwicklung auf der [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3A%22VM+Instances%22).

## Ist der Systemdatenträger kostenlos enthalten?

Nein. Ein Systemdatenträger wird automatisch mit jeder VM erstellt,
um das OS zu beherbergen, aber es handelt sich um eine Speicher-
ressource, die pro **GB** gemäß der [offiziellen Cloud Temple
Preisliste](https://www.cloud-temple.com/nos-tarifs-publics/) abgerechnet
wird. Die Ressourcen vCPU, RAM und Speicher werden separat abgerechnet.
Die zusätzlichen Volumes und die aktivierten Backups werden ebenfalls
gemäß der anwendbaren Preisliste abgerechnet.

## Sind Stormshield und FortiVM mit VM-Instanzen kompatibel?

Ja, die virtuellen Appliances Stormshield und FortiVM sind mit der
**Enterprise-Familie** kompatibel, vorausgesetzt, die technischen
Voraussetzungen und der anwendbare Supportumfang werden eingehalten.

## Kann man die Häufigkeit der automatischen Backups erhöhen?

Die Häufigkeit ist fest. Wenn das automatische Backup aktiviert ist,
wird es einmal täglich ausgeführt. Die verfügbaren Richtlinien sind im
Abschnitt **Backup und Kontinuität** der [Konzepte-Seite](./concepts.md)
beschrieben.

## Wie wird die Aufbewahrungsdauer der Backups berechnet?

Auf **Development (DEV)** und **General Purpose (GP)** wird die
Aufbewahrungsdauer in Anzahl von Wiederherstellungspunkten ausgedrückt.
Bei einer Richtlinie mit 30 Punkten, wenn 30 Backups am selben Tag
durchgeführt werden, entsprechen die 30 aufbewahrten Punkte diesem
einzigen Tag. Auf **Enterprise** wird die Aufbewahrungsdauer in Tagen
ausgedrückt.

## Sind die VM-Instanz-Backups unveränderlich?

Die Unveränderlichkeit über S3 Object Lock ist für die VM-Instanz-
Backups nicht verfügbar.

## Kann man eine Datei aus einem Backup wiederherstellen?

Die Datei-weise Wiederherstellung ist für die VM-Instanz-Backups nicht
verfügbar.

## Wo werden die Backups gespeichert?

Die Backups werden in dedizierten Buckets des S3-Dienstes von Cloud
Temple gespeichert. Die Kunden haben keinen direkten Zugriff auf diese
Buckets.

## Ist die automatische Replikation einer VM zwischen Verfügbarkeitszonen enthalten?

Nein. Die VM-Replikation ist standardmäßig nicht in VM-Instanzen
enthalten.

Die Wahl einer Verfügbarkeitszone bei der Bereitstellung stellt daher
keine automatische Replikation der VM dar.
