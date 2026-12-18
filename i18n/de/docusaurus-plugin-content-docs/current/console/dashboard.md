---
title: Dashboard anpassen
---

import personnaliser from '@site/docs/console/images/dashboard_personnaliser.jpg'
import catalogue from '@site/docs/console/images/dashboard_catalogue.jpg'
import reglages from '@site/docs/console/images/dashboard_reglages_carte.jpg'
import onglets from '@site/docs/console/images/dashboard_onglets.jpg'
import alertesSelection from '@site/docs/console/images/dashboard_alertes_selection.jpg'
import consommation from '@site/docs/console/images/dashboard_consommation_options.jpg'
import commandes from '@site/docs/console/images/dashboard_commandes_options.jpg'
import compteurs from '@site/docs/console/images/dashboard_compteurs.jpg'
import activite from '@site/docs/console/images/dashboard_activite_options.jpg'

Das Dashboard der Cloud Temple Console bündelt die Informationen Ihres Tenants in Form von **Karten**: Alerts, Verbrauch, Quotas, Aktivität, Support und Ressourcen. Sie können die angezeigten Karten auswählen, deren Inhalt einstellen und sie in Tabs verteilen.

Diese Seite beschreibt das Dashboard eines **Tenants**. Die [vue organisation](./console_quickstart.md#organisationsansicht) verfügt über ein eigenes Dashboard.

## Auf das Dashboard zugreifen

1. Melden Sie sich in der Console an und [choisissez votre tenant de travail](./onboarding.md#ihren-arbeits-tenant-auswählen).
2. Öffnen Sie **Dashboard** in der Navigation.

Die anfängliche Anordnung zeigt **Meine Alerts**, **Verbrauch**, **Meine Bestellungen** und **Aktivität der letzten 24 h**, je nach verfügbaren Diensten und Berechtigungen. Verwenden Sie die Schaltfläche **Aktualisieren** oben auf der Seite, um die Daten neu zu laden.

:::info[Ein Inhalt, der auf Ihre Zugriffsrechte zugeschnitten ist]
Das Kartenkatalog und die angebotenen Informationen hängen von den auf dem Tenant aktivierten Produkten, den verfügbaren Ressourcen und Ihren Berechtigungen ab. Das Anpassen des Dashboards gewährt keine zusätzlichen Rechte auf die Dienste.
:::

## Eine Karte hinzufügen und einstellen

<img src={personnaliser} alt="Bouton Personnaliser et bouton de rafraîchissement du tableau de bord" />

1. Klicken Sie oben auf der Seite auf **Anpassen**.
2. Klicken Sie in dem Raster auf **Karte hinzufügen**.
3. Klicken Sie im **Kartenkatalog** neben dem gewünschten Typ auf **Hinzufügen**.
4. Stellen Sie die Karte im Bereich ein, der sich rechts auf der Seite öffnet.
5. Klicken Sie auf **Fertig**, um die Anpassung zu beenden.

<img src={catalogue} alt="Extrait du catalogue proposant les cartes Alertes, Consommation, Quotas, Occupation, Support, Incidents et Interventions" style={{maxWidth: 380}} />

Ein gleicher Kartentyp kann mehrfach mit unterschiedlichen Einstellungen hinzugefügt werden. Sie können beispielsweise eine Karte für kritische Alerts und eine zweite für alle Alerts erstellen, oder offene Bestellungen von geschlossenen Bestellungen trennen.

Im Anpassungsmodus ermöglicht die Einstellungsschaltfläche über jeder Karte, deren Einstellungen erneut zu öffnen. Die Änderungen werden schrittweise angewendet. Das Schließen des Bereichs kehrt zum Raster zurück, ohne die Änderungen zu stornieren.

### Name, Breite und Dichte

- **Kartenname**: Geben Sie einen Titel von maximal 60 Zeichen in dessen Kopfzeile oder im Einstellungsbereich ein. Löschen Sie den benutzerdefinierten Titel, um den des Kartentyps wiederherzustellen.
- **Breite**: Wählen Sie die Anzahl der belegten Spalten oder ziehen Sie die rechte Kante der Karte. Das Raster umfasst bis zu vier Spalten, je nach Bildschirmbreite.
- **Dichte**: Wählen Sie **Kompakt** oder **Bequem**, um die Darstellung von Zahlen, Messwerten und Listen anzupassen.

Die Höhe folgt dem Inhalt. Die Karten **Meine Bestellungen** und **Aktivität der letzten 24 h** ermöglichen auch die Auswahl einer Höhe von **4, 6 oder 10 Zeilen**.

<img src={reglages} alt="Réglages d'une carte : nom, largeur de une à quatre colonnes et densité compacte ou confortable" style={{maxWidth: 380}} />

### Eine Karte verschieben oder entfernen

Auf einem Bildschirm, der das Verschieben ermöglicht, ziehen Sie die Karte über ihren Griff oder ihre Kopfzeile an den gewünschten Standort. Auf einem schmalen Bildschirm stapeln sich die Karten, und die Möglichkeiten für Breite und Verschiebung passen sich dem verfügbaren Raum an.

Um eine Karte zu entfernen, klicken Sie auf deren Papierkorb und bestätigen Sie. Die Schaltfläche **Abbrechen** der angezeigten Meldung ermöglicht es, dieses Entfernen für einige Sekunden rückgängig zu machen. Sie betrifft die letzte rückgängig machbare Aktion und stellt keine Historie aller Ihrer Änderungen dar. Sie können diesen Kartentyp auch erneut aus dem Katalog hinzufügen.

Das Entfernen einer Karte ändert nur Ihr Dashboard: Die Ressourcen, die sie darstellt, bleiben in den Seiten der Dienste verfügbar.

## Karten in Tabs verteilen

Tabs ermöglichen es, Karten nach Verwendungszweck zu gruppieren, beispielsweise für das Tracking von Alerts, dem Verbrauch oder den Operationen. Das Dashboard kann bis zu **acht Tabs** enthalten.

1. Aktivieren Sie **Anpassen**.
2. Klicken Sie auf **In Tabs verteilen**, um einen zweiten Tab zu erstellen. Die Schaltfläche **+** der Leiste ermöglicht es anschließend, weitere hinzuzufügen.
3. Wählen Sie einen Tab aus und verwenden Sie dessen Stift, um ihn umzubenennen.
4. Um eine Karte in einen anderen Tab zu verschieben, wählen Sie den **Tab** des Ziels in deren Einstellungen aus. Sie können die Karte auch per Drag-and-Drop auf den Zieltab ablegen.
5. Klicken Sie auf **Fertig**.

<img src={onglets} alt="Onglets Principal et Infrastructure, avec les commandes de renommage, suppression, ajout d'onglet et ajout de carte" />

Der Papierkorb des ausgewählten Tabs ermöglicht es, diesen nach Bestätigung zusammen mit den darin enthaltenen Karten zu löschen. Der letzte Tab kann nicht gelöscht werden. Wenn die Anordnung nur noch einen Tab enthält, verschwindet die Tab-Leiste nach der Anpassung.

## Anzuzeigende Informationen auswählen

| Karte | Angezeigte Informationen | Spezifische Einstellungen |
| --- | --- | --- |
| **Meine Alerts** | Alerts der zugänglichen Ressourcen und Dienste. | Überwachte Alerts, gruppiert nach Produkt; Mindeststufe **Warnung** oder **Kritisch**; Anzeige **Liste** oder **Nach Bereich**. |
| **Verbrauch** | Verbrauch des laufenden Monats oder monatliche Entwicklung, mit Zugriff auf den Kostenmanager. | Zeitraum, Monatsendprognose, Vergleich zum Vormonat; Historie von 3, 6 oder 12 Monaten, oder automatische Dauer je nach Breite; Aufteilung nach Produkt oder Gesamt. |
| **Quotas** | Quota-Nutzung für Produkte, die diese Information bereitstellen. | Anzuzeigende Produkte. |
| **Infrastruktur-Auslastung** | CPU-, RAM- und Speicher-Auslastung der VMware- und OpenIaaS-Infrastrukturen, wenn die Metriken zugänglich sind. | Anzuzeigende Produkte. |
| **Support** | Offene Tickets, erwartete Antworten und Bestätigungen, Support-Vorfälle. | Anzuzeigende Zähler. |
| **Vorfälle** | Offene Vorfälle auf dem Tenant und gemeinsame Vorfälle. | Anzuzeigende Zähler. |
| **Eingriffe** | Laufende und geplante Eingriffe. | Anzuzeigende Zähler. |
| **Meine Bestellungen** | Letzte offene oder geschlossene Bestellungen und deren Status. | Status, Produkte und Anzahl der Zeilen. |
| **Aktivität der letzten 24 h** | Im Laufe der letzten 24 Stunden erstellte Aktivitäten, mit deren Status und verfügbaren Fortschritts- oder Fehlerinformationen. | Alle Aktivitäten oder nur Fehler; Anzahl der Zeilen. |
| **Meine Ressourcen** | Ressourcen-Zähler der zugänglichen Produkte. | Anzuzeigende Zähler, gruppiert nach Produkt. |

### Alerts lesen

In den Einstellungen von **Meine Alerts** markieren Sie die zu überwachenden Alerts. Jedes Produkt kann aufgeklappt werden, um die Alerts einzeln auszuwählen; sein Kontrollkästchen ermöglicht es, die gesamte Gruppe auszuwählen oder abzuwählen. Sie können beispielsweise die fehlerhaften virtuellen Maschinen überwachen, ohne alle Alerts des Produkts anzuzeigen.

<img src={alertesSelection} alt="Sélection des alertes surveillées, avec le groupe VM Instances déplié" style={{maxWidth: 380}} />

Die Stufe **Warnung** umfasst Warnungen und kritische Alerts; die Stufe **Kritisch** behält nur die kritischen Alerts bei. Mit dieser letzten Stufe bieten die Einstellungen nur die Alerts an, die kritisch sein können.

Die Anzeige **Nach Bereich** gruppiert die Alerts. Je nach Bereich öffnet ein Klick direkt die betreffende Seite oder filtert die Liste in der Karte. **Alle anzeigen** entfernt diesen Filter. Alerts, die über einen Link verfügen, ermöglichen den Zugriff auf die entsprechende Seite.

Eine Meldung **Keine laufenden Alerts** betrifft nur die überwachten Alerts und die zugänglichen Daten. Wenn ein Laden fehlschlägt, meldet die Karte die betroffenen Bereiche: Dieser Fehler darf nicht als Abwesenheit von Alerts interpretiert werden.

### Verbrauch, Quotas und Auslastung interpretieren

- **Verbrauch**: Wählen Sie **Laufender Monat** für eine Zusammenfassung oder **Mehrere Monate**, um die Entwicklung zu verfolgen. Aktivieren Sie die Informationen zur Monatsendprognose und zum Vergleich mit dem Vormonat je nach Bedarf. Für die Historie wählen Sie eine automatische Dauer je nach Kartenbreite, oder legen Sie 3, 6 oder 12 Monate fest, dann eine Anzeige **Nach Produkt** oder **Gesamt**. Die Prognose ist eine Schätzung. Für die Detailansicht öffnen Sie den [Gestionnaire des coûts](./billing/concepts.md).
- **Quotas**: Die Messwerte stellen die Nutzung der Produktgrenzen dar. Für VM Instances bleibt das maximale Quota dem verfügbaren Bestand unterworfen.
- **Infrastruktur-Auslastung**: Die Zahlen entsprechen dem letzten verfügbaren Wert, gemittelt über die Hosts und Speicherbereiche. Sie beschreiben die Auslastung der Infrastruktur und nicht die Nutzungsrate eines Quotas. Eine fehlende oder fehlerhafte Messung erscheint als nicht verfügbar, nicht als null Auslastung.

<img src={consommation} alt="Options de consommation : période, informations complémentaires et durée de l'historique" style={{maxWidth: 380}} />

Für die Karten **Quotas** und **Infrastruktur-Auslastung** markieren Sie die gewünschten Produkte in den Einstellungen. Zwei separate Karten können zum Vergleich der Produkte dienen, mit einem eigenen Titel für jede.

### Zähler auswählen

Die Karten **Support**, **Vorfälle**, **Eingriffe** und **Meine Ressourcen** bieten eine Liste von Zählern zum Ankreuzen. Für Ressourcen klappen Sie das Produkt auf, um jeden Zähler auszuwählen, oder verwenden Sie das Kontrollkästchen des Produkts, um die Gruppe auszuwählen. Beispielsweise kann eine Karte die VMware-Virtuellen Maschinen und eine andere die Verfügbarkeitszonen anzeigen.

<img src={compteurs} alt="Choix des compteurs de ressources, avec les machines virtuelles et les zones de disponibilité VMware" style={{maxWidth: 380}} />

### Bestellungen filtern

In **Meine Bestellungen** wählen Sie den Status **Offen** oder **Geschlossen**, die zu verfolgenden Produkte und die Anzahl der anzuzeigenden Zeilen. Fügen Sie zwei Karten hinzu, wenn Sie beide Ansichten nebeneinander beibehalten möchten. Der Link **Alle anzeigen** gibt Zugriff auf die vollständige Bestellseite.

<img src={commandes} alt="Paramètres des commandes : hauteur de 4, 6 ou 10 lignes, densité et statut ouvert ou fermé" style={{maxWidth: 380}} />

### Aktivitäten einsehen

Wählen Sie in den Einstellungen **Alle** oder **Nur Fehler**, dann 4, 6 oder 10 Zeilen je nach gewünschtem Platz.

<img src={activite} alt="Paramètres de la carte Activité des dernières 24 h : hauteur, densité et filtre des échecs" style={{maxWidth: 380}} />

Wenn die Karte auf **Alle** eingestellt ist, ermöglichen die Filter **Alle**, **Fehler** und **Laufend** die Auswahl der aufgelisteten Aktivitäten. Klicken Sie auf eine Aktivität, um deren Detail einzusehen.

Der Umfang entspricht Ihren Rechten auf das Aktivitätsprotokoll. Wenn er auf Ihre Operationen beschränkt ist, zeigt die Karte **Nur Ihre Aktivitäten** an. Für eine breitere Historie verwenden Sie die Seite [Logs](./console_quickstart.md#protokollierung--aktivitätsüberwachung).

### Organisationsbeispiele

- **Betrieb**: Ein Tab mit kritischen Alerts in voller Breite, fehlerhaften Aktivitäten und geplanten Eingriffen.
- **Kapazität**: Ein Tab, der Quotas, Infrastruktur-Auslastung und Ressourcen-Zähler zusammenfasst, mit einer Karte pro Produkt bei Bedarf.
- **Kosten- und Anforderungs-Tracking**: Ein Tab mit der Verbrauchshistorie über 12 Monate, offenen Bestellungen und Tickets, die auf eine Antwort warten.

Diese Beispiele werden mit den für Ihren Benutzer verfügbaren Karten kombiniert. Sie sind keine zu importierenden Vorlagen: Fügen Sie die Karten und deren Filter aus dem Katalog hinzu.

## Ihre Anordnung speichern und wiederfinden

Die Anordnung, die Tabs und die Karteneinstellungen sind **Ihrem Benutzer und dem ausgewählten Tenant** zugeordnet. Sie werden während der Anpassung automatisch gespeichert. Nach Ihren Änderungen klicken Sie auf **Fertig** und prüfen Sie die Meldung, die die Speicherung bestätigt.

Eine gespeicherte Anordnung kann mit demselben Konto auf demselben Tenant von einem anderen Browser oder Gerät aus wiedergefunden werden. Andere Benutzer behalten ihre eigene Anordnung. Jeder Tenant verfügt über eigene Einstellungen.

:::warning[Wenn die Speicherung fehlschlägt]
Eine Meldung gibt an, dass die Änderungen nicht gespeichert werden konnten und vorerst nur in diesem Browser aufbewahrt werden. Sie sind dann auf einem anderen Gerät nicht garantiert. Wenn das Dashboard als zu groß gemeldet wird, entfernen Sie einige Karten oder Zähler.
:::

Beim nächsten Öffnen versucht die Console, die lokal aufbewahrten Änderungen wiederherzustellen. Wenn zwischenzeitlich eine andere Anordnung auf einem anderen Gerät gespeichert wurde, ersetzt sie die lokalen nicht gespeicherten Änderungen; eine Meldung informiert Sie darüber.

## Zur ursprünglichen Anordnung zurückkehren

Im Modus **Anpassen** klicken Sie auf **Zurücksetzen**. Diese Aktion stellt die ursprüngliche Anordnung und deren Karten wieder her, je nach Ihren Zugriffen, und ersetzt Ihre benutzerdefinierten Tabs und Einstellungen. Die Schaltfläche **Abbrechen** der Bestätigungsmeldung ermöglicht es, zur vorherigen Anordnung zurückzukehren, solange diese Meldung angezeigt wird.

## Einen leeren Zustand oder einen Fehler verstehen

| Meldung oder Situation | Mögliche Aktion |
| --- | --- |
| Eine Karte erscheint nicht im Katalog. | Prüfen Sie die auf dem Tenant aktivierten Produkte und Ihre Berechtigungen bei dessen Administrator. |
| **Nichts anzuzeigen** in einer Karte. | Öffnen Sie deren Einstellungen und wählen Sie die darzustellenden Informationen aus. |
| Keine Aktivität, Bestellung oder Alert. | Prüfen Sie den Zeitraum, den Status und die gewählten Filter. Ein leeres Ergebnis ist von einem Ladefehler zu unterscheiden. |
| Daten konnten nicht geladen werden. | Verwenden Sie die Schaltfläche für einen neuen Versuch der Karte, wenn sie angeboten wird, oder **Aktualisieren** oben auf der Seite. |
| **Ihr Dashboard ist leer**. | Klicken Sie auf **Anpassen**, um Karten hinzuzufügen oder die Anordnung zurückzusetzen. |

Wenn ein Fehler persistiert, [contactez le support](./console_quickstart.md#zugang-zum-technischen-support) und geben Sie die betreffende Karte und die angezeigte Meldung an.
