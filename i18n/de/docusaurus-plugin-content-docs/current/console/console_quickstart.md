---
title: Konsolenüberblick
---
import shivaProfil_006 from '@site/docs/console/images/shiva_profil_006.png'
import shivaSupport from '@site/docs/console/images/console_support_acces.jpg'
import shivaSupport_01 from '@site/docs/console/images/shiva_support_01.png'
import shivaSupport_02 from '@site/docs/console/images/shiva_support_02.png'
import shivaSupport_03 from '@site/docs/console/images/shiva_support_03.png'
import consoleNavigation from '@site/docs/console/images/console_navigation.jpg'
import shivaLogs from '@site/docs/console/images/shiva_logs.png'
import shivaLogsDetail from '@site/docs/console/images/shiva_logs_detail.png'
import consoleNouveautes from '@site/docs/console/images/console_nouveautes.jpg'
import shivaSupportCriticities from '@site/docs/console/images/shiva_incident_criticities.png'
import imgSelector from '@site/docs/console/images/shiva_org_selector.png'
import imgDashboard from '@site/docs/console/images/shiva_org_dashboard.png'
import imgTenants from '@site/docs/console/images/shiva_org_tenants.png'
import imgUsers from '@site/docs/console/images/shiva_org_users.png'
import imgCostsOverview from '@site/docs/console/images/shiva_org_costs_overview.png'
import imgCostsConsumption from '@site/docs/console/images/shiva_org_costs_consumption.png'

Diese Seite gibt einen Überblick über die Oberfläche der Cloud Temple Console: Wo Sie jede Funktion finden und was sie ermöglicht.

:::tip[Sie sind neu dabei?]
Die Erstellung Ihrer Organisation, die Anmeldung, der Zwei-Faktor-Schutz, die erlaubten IP-Adressen, die Erstellung eines Tenants, die Einladung Ihrer Mitarbeiter, die Aktivierung der Produkte und der API-Zugang werden in dieser Reihenfolge in [Onboarding](./onboarding.md) beschrieben.
:::

## Voraussetzungen

- Zugriff auf die Console: siehe [Onboarding](./onboarding.md).
- Anmeldung von einer erlaubten öffentlichen IP-Adresse: siehe [IP-Adresse hinzufügen](./onboarding.md#ip-adresse-hinzufügen).

<a id="connexion-à-votre-tenant-cloud-temple"></a>

## Organisationsansicht

:::info
Die **Organisationsansicht** ist ausschließlich **Organisationseigentümern** vorbehalten.
:::

Die **Organisationsansicht** bündelt die Steuerungsfunktionen Ihrer Entität in der Cloud Temple Console: Verwaltung der Tenants, Benutzer und ihrer Berechtigungen, Zugriffskontrolle und Verbrauchsüberwachung. Eine Organisation bündelt einen oder mehrere **Tenants** (abgeschottete Cloud-Umgebungen), und die Benutzerberechtigungen unterliegen einer **Segregation pro Tenant**.

:::info
Dieser Abschnitt beschreibt die **Oberfläche**. Die Verfahrensanweisungen finden Sie in [Onboarding](./onboarding.md); die **Referenzdokumentation** zum Organisations-/Tenant-Modell und zu den Berechtigungen befindet sich im Modul [IAM](iam/concepts.md).
:::

### Kopfzeile und Auswahl des Arbeits-Tenants

Oben in der Console zeigt der **Tenant-Auswahlbereich** Ihre Organisation und, wenn Sie in einem Tenant arbeiten, diesen Tenant. Sein Menü zeigt die Organisation und darunter die Liste Ihrer **Tenants**, aus der Sie Ihren Arbeits-Tenant auswählen: siehe [Arbeits-Tenant auswählen](./onboarding.md#ihren-arbeits-tenant-auswählen).

<img src={imgSelector} />

### Dashboard

Das **Dashboard** ist die Startseite der Organisation. Es zeigt eine übergreifende Übersicht:

- den Status der **Support-Tickets** (offen, Antwort erforderlich, Kundenfreigabe, Incidents);
- die **Anzahl der Tenants** der Organisation;
- eine **Kostenübersicht** (Kosten des laufenden Monats, Aufteilung nach Tenant und nach Dienst).

<img src={imgDashboard} />

### Organisationsverwaltung

Der Bereich **Verwaltung** in der linken Navigation bündelt die Governance-Seiten der Organisation.

| Seite | Rolle | Zum Handeln |
|---|---|---|
| **Tenants** | Tenants erstellen und weiterentwickeln | [Umgebung erstellen](./onboarding.md#eine-neue-umgebung-erstellen), [Produkt aktivieren](./onboarding.md#ein-produkt-aktivieren) |
| **Benutzer** | Konten und deren Berechtigungen verwalten | [Mitarbeiter einladen](./onboarding.md#schritt-4-ihre-mitarbeiter-einladen) |
| **Zugriff** | Liste der erlaubten öffentlichen IP-Adressen | [IP-Adresse hinzufügen](./onboarding.md#ip-adresse-hinzufügen) |
| **Logs** | Aktivitätsprotokoll (Nachverfolgbarkeit) | [Protokollierung](#protokollierung--aktivitätsüberwachung) |
| **Support** | Tickets der Organisation | [Technischer Support](#zugang-zum-technischen-support) |

Der **Kostenmanager** (außerhalb des Bereichs Verwaltung) bietet die Verbrauchsüberwachung.

### Tenants

Die Seite **Tenants** listet alle Tenants der Organisation auf. Eine Suchleiste und die Paginierung erleichtern die Navigation, wenn viele Tenants vorhanden sind. Der Button **„Neuer Tenant"** erstellt eine Umgebung: siehe [Neue Umgebung erstellen](./onboarding.md#eine-neue-umgebung-erstellen).

#### Aktionen auf einem Tenant

Das Aktionsmenü jeder Zeile bietet:

- **Im Tenant anmelden** — definiert diesen Tenant als Arbeits-Tenant;
- **Produkte ändern** — aktiviert oder deaktiviert Produkte auf dem Tenant, um seinen Umfang anzupassen;
- **UUID kopieren** — kopiert die technische Kennung des Tenants (nützlich für die API oder ein Support-Ticket).

Jeder Tenant hat mindestens einen Eigentümer. Die Regeln (empfohlene Anzahl, Ausbreitungsverzögerung, Entfernung auf Support-Anfrage, Berechtigungen eines Eigentümers) werden im Modul [IAM](iam/concepts.md#verwaltung-der-eigentümer-auf-einem-tenant) detailliert beschrieben.

:::info
Die Operationen auf Tenants werden auf der Seite **Logs** protokolliert (z. B. „*Creating tenant…*" oder „*Updating features on tenant…*" ).
:::

<img src={imgTenants} />

### Benutzer und Berechtigungen

Die Seite **Benutzer** listet die Konten der Organisation auf. Die Anmeldeinformationen sind **organisationseweit**; die Berechtigungen werden hingegen **pro Tenant** definiert. Der Button **„Neuer Benutzer"** lädt einen Mitarbeiter ein: siehe [Mitarbeiter einladen](./onboarding.md#schritt-4-ihre-mitarbeiter-einladen).

Für jedes Konto werden der **Name**, die **E-Mail-Adresse**, der **Typ** des Kontos — **Föderiertes Konto** (externe Identitätsdatenbank) oder **Lokales Konto** — und visuelle Kennzeichnungen angezeigt: **Organisationseigentümer**, **Ich**, oder **E-Mail nicht verifiziert** (nicht abgeschlossenes Konto).

#### Werkzeuge der Seite

- **Filter**: nach **Organisationseigentümern**, **Typ**, **Quelle** und **Status**.
- **CSV exportieren**: Export der Benutzerliste und ihrer Zugriffe, nützlich für die Auditierung.

#### Aktionen auf einem Konto

Das Aktionsmenü bietet je nach Kontostatus:

- **Als Organisationseigentümer hinzufügen**;
- **Neu registrieren** — sendet die Einladung an ein nicht abgeschlossenes Konto erneut;
- **UUID kopieren**;
- **Löschen**.

:::note
Sie können sich nicht selbst löschen.
:::

#### Organisationseigentümer und Tenant-Eigentümer

Dies sind zwei unterschiedliche Begriffe:

- der **Organisationseigentümer** wird über die Seite **Benutzer** hinzugefügt (Aktion „Als Organisationseigentümer hinzufügen"); seine **Entfernung erfolgt auf Support-Anfrage**;
- der **Tenant-Eigentümer** fällt in den Bereich eines Tenants; seine Regeln werden im Modul [IAM](iam/concepts.md#verwaltung-der-eigentümer-auf-einem-tenant) beschrieben.

:::info
Als **Organisationseigentümer** sind Sie standardmäßig **Eigentümer aller Tenants** der Organisation. In dieser Eigenschaft verfügen Sie über sämtliche Berechtigungen auf jedem dieser Tenants. Umgekehrt verlieren Sie diese Berechtigungen **nicht**, wenn Ihnen diese Rolle entzogen wird: Sie bleiben auf den betroffenen Tenants erhalten.
:::

<img src={imgUsers} />

<a id="accès--whitelist-ip"></a>

### Verbrauchsbericht — Kostenmanager

Der **Kostenmanager** bietet eine Ansicht des Verbrauchs der Organisation, aufgeteilt nach Tenant. Er bietet zwei Registerkarten.

#### Registerkarte „Übersicht"

Synoptische Ansicht des laufenden Monats:

- Kennzahlen: **Kosten des laufenden Monats**, **Kosten des laufenden Jahres**, **Anzahl aktiver Produkte**;
- **Kosten pro Tenant** — Aufteilung der Kosten zwischen den Tenants;
- **Aktuelle Kosten pro Dienst** und **Aktuelle Kosten pro Produkt** — Hauptverbrauchspositionen.

#### Registerkarte „Verbrauch"

Detaillierter und historisierter Bericht:

- Auswahl des **Zeitraums** (Beginn- und Endmonat) und der Achse **„Anzeigen nach"**;
- Ansichten **Monatlicher Verbrauch**, **Gesamt**, **Prognose** und **Trend**;
- aufklappbare Tabelle nach **Monat / Tenant / Dienst / Produkt / Betrag**, mit dem **Trend** im Vergleich zum Vormonat.

:::info
Der Betrag des laufenden Monats ist **prognostiziert**: Er wird auf Basis der bereits verbrauchten Tage geschätzt.
:::

<img src={imgCostsOverview} />

<img src={imgCostsConsumption} />

### Protokollierung und Support

- **Logs** — die Seite **Aktivitäten** dokumentiert die Lese- und Schreiboperationen der Organisation (Registerkarten **Letzte** / **Archiviert**, Filter, CSV-Export) zu Nachverfolgbarkeitszwecken. Siehe den Abschnitt [Protokollierung — Aktivitätsüberwachung](#protokollierung--aktivitätsüberwachung) unten.
- **Support** — die Seite **Support** bündelt die **Tickets der Organisation** (Kennzahlen, Ticket-Erstellung, Filter, Export). Die Erstellung und Verfolgung von Anfragen werden im Abschnitt [Zugang zum technischen Support](#zugang-zum-technischen-support) unten beschrieben.

## Tenant-Dashboard

Nachdem Sie Ihren Tenant ausgewählt haben, fasst das **Dashboard** die für Ihren Benutzer zugänglichen Informationen in Form von Karten zusammen. Die anfängliche Anordnung zeigt Warnungen, Verbrauch, Bestellungen und letzte Aktivitäten, je nach Ihren Rechten.

Der Button **Anpassen** ermöglicht es, Karten hinzuzufügen und einzustellen, sie zu verschieben, ihre Breite zu ändern und sie in Registerkarten zu verteilen. Die Anordnung wird für Ihren Benutzer und den ausgewählten Tenant gespeichert.

Siehe [Dashboard anpassen](./dashboard.md), um die Karten, deren Einstellungen und die Funktionsweise der Speicherung zu entdecken.

## Zugang zu Benutzerfunktionen über die Web-Oberfläche

Die für Ihren Benutzer zugänglichen Funktionen sind in der linken Navigation des Bildschirms gruppiert. Die angebotenen Einträge hängen von den aktivierten Produkten und Ihren Berechtigungen ab. Sie geben insbesondere Zugang zu:

- dem __Inventar__ Ihrer Ressourcen,
- der __Verfolgung der Operationen__,
- der __Steuerung der IaaS-Ressourcen__ (Compute, Storage, Netzwerk, ...),
- der __Steuerung der OpenIaaS-Ressourcen__ (Compute, Storage, Netzwerk, ...),
- dem Zugang zu __Zusatzdiensten__ (Bastion, Monitoring, ...),
- der __Verwaltung Ihrer Organisation__ (Tenant-Verwaltung, Rechteverwaltung, ...).

<img src={consoleNavigation} alt="Navigation der Console: Dashboard, Kostenmanager, Marketplace und Produkte" style={{maxWidth: 270}} />

- **Dashboard**: bündelt die [anpassbaren Karten](./dashboard.md) des Tenants.
- **Kostenmanager**: ermöglicht die Verbrauchsüberwachung.
- **Marketplace**: bietet Zugang zum Katalog und zur Bestellverfolgung.
- **Produkte**: bündelt die zugänglichen Dienste, insbesondere VM Instances, VMware, OpenIaaS, OpenShift, Bare Metal, Bastion, Storage, Datenbanken, Netzwerk, KI und Colocation.
- **Verwaltung**, weiter unten in der Navigation: bündelt insbesondere Support, Benutzer, Logs und Zugriff.

## Sprachverwaltung

Die Console ist auf __Französisch__ und __Englisch__ verfügbar. Sie können die Arbeitssprache über das __Sprachsymbol__ oben rechts auf dem Bildschirm ändern.

Die Sprachänderung eines Benutzers erfolgt in seinem __'Profil'__, oben rechts auf dem Bildschirm, in den __'Benutzereinstellungen'__.

<img src={shivaProfil_006} />

Die Konfiguration erfolgt für jeden Tenant [tenant](iam/concepts.md#tenant).

## Zugang zum technischen Support

Zu jedem Zeitpunkt können Sie das __Cloud Temple Support-Team__ über das __'Lebensretter'-Symbol__ oben rechts auf dem Bildschirm kontaktieren. Die Seite **Support** ist ebenfalls im Bereich **Verwaltung** der Navigation zugänglich.

<img src={shivaSupport} alt="Lebensretter-Symbol für den Support-Zugang" />

Sie werden während des gesamten Support-Anfrageprozesses geführt.

Der erste Schritt ist die Identifikation des Typs der Support-Anfrage:

- Eine Beratung zur Nutzung eines Produkts anfordern (außerhalb eines Incidents),
- Eine Unterstützung im Zusammenhang mit Ihrem Kundenkonto anfordern,
- Einen Incident melden oder technischen Support anfordern,
- Die Unterstützung eines Dienstleistungsdienstes anfordern (Bereitstellung eines Cloud Temple Ingenieurs für ein Problem).

<img src={shivaSupport_01} />

Anschließend haben Sie die Möglichkeit, Präzisierungen zu geben und Dateien beizufügen (z. B. Bilder oder Protokolle).

Der Auftraggeber kann in der Ticketbeschreibung auch einen Schweregrad (P1 bis P5) angeben, im Falle eines Sicherheitsincidents, wie z. B.:

<img src={shivaSupportCriticities} />

__KRITISCH (P1)__:

- Verdacht auf Leckage sensibler Daten
- Erkennung eines unbefugten Zugriffs auf Ihre Daten
- Kompromittierung Ihrer Administrationsanmeldeinformationen
- Vollständige Nichtverfügbarkeit Ihrer kritischen Dienste
- Anomalien bei sensiblen Daten
- Verletzung personenbezogener Daten

__HOCH (P2)__:

- Funktionsstörung der Benutzerverbindungen
- Anomalie bei der Verschlüsselung Ihrer Daten
- Verlust des Zugriffs auf bestimmte kritische Funktionen
- Inkonsistenz in den Daten
- Schwere Verzögerungen mit Auswirkungen auf die Geschäftstätigkeit

__MITTEL (P3)__:

- Lokalisiertes Leistungsproblem
- Incident bei einer nicht kritischen Funktion
- Konfigurationsfehler mit begrenzter Auswirkung
- Gelegentliches Zugriffsproblem

__NIEDRIG (P4)__:

- Untersuchungsanfrage
- Anomalie ohne direkte Auswirkung
- Konformitätsfrage
- Bedarf an technischer Klärung

__DIENSTLAUFEND (P5)__:

- Dienst lauffähig ohne unmittelbares Risiko

<img src={shivaSupport_02} />

Nachdem Ihre Anfrage gestellt wurde, können Sie Ihre Anfragen über das __'Lebensretter'-Symbol__ oben rechts auf dem Bildschirm wiederfinden:

<img src={shivaSupport_03} />

## Protokollierung — Aktivitätsüberwachung

Die Aktivitäten-Seite dient dazu, eine vollständige Sichtbarkeit aller Lese- und Schreiboperationen innerhalb der Console zu bieten und somit eine erhöhte Nachverfolgbarkeit und Sicherheit zu gewährleisten. Sie hebt die beiden Hauptregisterkarten hervor: Letzte und Archiviert.

<img src={shivaLogs} />

Es ist möglich, das Detail eines Logs zu öffnen, indem man seine Zeile aufklappt.

<img src={shivaLogsDetail} />

### __Seitenstruktur__

#### __Registerkarten__

- __Letzte__

- Letzte Operationen
- Echtzeit-Verfolgung

- __Archiviert__

- Operationen über einen längeren Zeitraum
- Archivierte Operationen für Nachverfolgbarkeit und Konformität

#### __Angezeigte Informationen__

- Datum und Uhrzeit

- Operationstyp
  - Der Status
- Benutzer
- Beschreibung der Operation

#### __Funktionalität__

- Suche/Filterung für spezifische Operationen

### __Verwendung__

- __Zugang:__ Berechtigung `activity_read`
- __Navigation:__
  - Wählen Sie die Registerkarte „Letzte" für Echtzeit-Operationen.
  - Wählen Sie „Archiviert", um den Verlauf einzusehen.
  - Nutzen Sie die Such- und Filterfunktionen, um spezifische Operationen zu lokalisieren.

#### __Konformitätshinweis__

Nach Abschluss der Operation wechselt eine Aktivität zwischen 24 und 30 Stunden nach ihrer Erstellung in die Registerkarte „Archiviert". Archivierte Aktivitäten werden __558 Tage__ (ca. 18 Monate) aufbewahrt, über das Minimum von 6 Monaten hinaus, das mit der SecNumCloud-Qualifikation der Console verbunden ist. Siehe [Aktivitäten](./concepts.md#aktivitäten).

## Abruf der letzten Aktualisierungen

Klicken Sie auf **Neuigkeiten** unten links in der Navigation. Sie erhalten die Details der Änderungen für jede Version der Cloud Temple Console.

<img src={consoleNouveautes} alt="Neuigkeiten-Button unten in der Navigation" />

<a id="accès-aux-fonctionnalités-utilisateur-via-lapi"></a>
<a id="provider-terraform"></a>

## Automatisieren

Die API der Konsole und der Terraform-Provider werden in [Onboarding](./onboarding.md#schritt-6-automatisieren) vorgestellt und in der [documentation de l'API](./api.md) sowie in [Terraform Provider](/terraform) detailliert beschrieben.
