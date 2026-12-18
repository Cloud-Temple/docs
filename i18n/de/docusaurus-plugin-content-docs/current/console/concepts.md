---
title: Konzepte der Konsole
---

## Überblick

Die **Cloud Temple Konsole** ist der Einstiegspunkt zu den integrierten Cloud Temple Produkten: Compute, Storage, Netzwerk, Sicherheit, KI und weitere. Einige verwaltete Dienste (verwaltetes Kubernetes, verwaltete Datenbanken, AIOps) werden bei den Cloud Temple Teams abonniert und nicht über die Konsole gesteuert. Dort bestellen und verwalten Sie Ihre Ressourcen im Self-Service, verwalten Identitäten und Zugriffe, verfolgen Ihre Operationen und eröffnen Support-Anfragen.

Sie ist *API-first* konzipiert: Die Web-Oberfläche basiert auf der öffentlichen API, die Sie direkt verwenden können, mit dem Terraform-Provider oder mit dem MCP-Server.

Sie richtet sich an IT-Teams, die ihre Plattform administrieren, an DevOps-Teams, die sie automatisieren, an Sicherheits- und Compliance-Teams, die Zugriffe und Nachverfolgbarkeit kontrollieren, und an Produktionsteams, die die Operationen verfolgen.

Das Modell, auf dem die Konsole basiert (Organisation, Tenant, Benutzer und Berechtigungen), wird im Abschnitt Architektur beschrieben; ihre Referenzdokumentation ist das Modul [IAM](./iam/concepts.md).

## Vorteile

| Vorteil | Beschreibung |
|---|---|
| Einziger Einstiegspunkt | Die Ressourcen der in die Konsole integrierten Produkte in einem gemeinsamen Portal, mit nur einem Satz von Zugangsdaten. |
| Self-Service | Sie erstellen, konfigurieren und löschen Ihre Ressourcen jederzeit, ohne Eingriff von Cloud Temple. |
| Automatisierung | Die Plattform wird per API oder mit Terraform gesteuert, mit versionierbaren Konfigurationen, die in Ihre CI/CD-Pipelines integrierbar sind. |
| Sicherheit und Nachverfolgbarkeit | Zugriffe nach IP-Adresse gefiltert, Zwei-Faktor-Authentifizierung, Berechtigungen pro Tenant und Protokollierung der Aktionen. |

## Funktionen

| Funktion | Beschreibung |
|---|---|
| Web-Konsole | Dashboard, Ressourceninventar, Self-Service-Bestellungen, Zugriff auf die in die Konsole integrierten abonnierten Produkte. |
| Identitäts- und Zugriffsverwaltung | Organisation, Tenant, Benutzer und Berechtigungen: siehe Modul [IAM](./iam/concepts.md). |
| REST API | Im OpenAPI 3.0-Format dokumentierte API, abrufbar aus der Konsole: siehe [API der Konsole](./api.md). |
| Terraform-Provider | Provider `Cloud-Temple/cloudtemple`, veröffentlicht im Terraform Registry: siehe [Terraform-Provider](../terraform/terraform.md). |
| MCP-Server | Verbindung eines MCP-kompatiblen KI-Clients (*Model Context Protocol*) mit Ihrem Tenant, um Ihre Umgebung abzufragen. |
| Operationsverfolgung | [Geplante Operationen und Vorfälle](./status.md), [Aktivitätsprotokoll](#aktivitäten). |
| Support | Erstellung und Verfolgung von Support-Anfragen aus der Konsole. |

## Architektur

### Organisation und Tenant

Die gesamte Plattform basiert auf zwei Ebenen.

**Die Organisation** repräsentiert Ihre Entität: Unternehmen, Abteilung oder Team. Sie trägt Ihren Vertrag und Ihre Abrechnung und fasst alle Benutzerkonten zusammen. Sie definiert auch den gemeinsamen Authentifizierungsmechanismus für diese Konten: lokal in der Konsole oder federiert mit Ihrem eigenen Verzeichnis.

**Der Tenant** ist eine Arbeitsumgebung innerhalb der Organisation. Eine Organisation verfügt über mindestens einen. Die bestellten Ressourcen werden einem bestimmten Tenant zugewiesen und werden nicht mit anderen Tenants geteilt.

```
Votre organisation
├── Tenant « production »
├── Tenant « recette »
└── Tenant « lab »
```

Die Aufteilung in Tenant liegt bei Ihnen: nach Umgebung (Produktion, Test), nach Anwendung oder nach Kritikalität. Sie können jederzeit Tenant hinzufügen, und kein Produkt wird standardmäßig aktiviert: Sie wählen die Produkte für jeden Tenant. Die Details finden sich in [Organisationen](./iam/concepts.md#organisationen) und [Tenant](./iam/concepts.md#tenant).

Die Ressourcen eines Tenant werden in [Regionen und Verfügbarkeitszonen](../additional_content/concepts_regional.md) deployed.

### Benutzer und Berechtigungen

Die **Zugangsdaten** eines Benutzers sind organisationsweit global. Seine **Berechtigungen** werden hingegen Tenant für Tenant definiert: ein Konto kann in einem Tenant zum Bestellen von Ressourcen berechtigt sein, aber nicht in einem anderen.

Zwei Rollen sind zu unterscheiden:

- der **Organisationsbesitzer** verwaltet die Konten, die Tenant und die autorisierten IP-Adressen. Er ist standardmäßig Besitzer aller Tenant der Organisation;
- der **Tenant-Besitzer** erhält den gesamten Satz von Berechtigungen, die mit den auf diesem Tenant aktivierten Produkten verbunden sind.

Eine Person kann beide Rollen innehaben. Die vollständigen Regeln finden sich in [Zuweisung der Berechtigungen in einem Tenant](./iam/concepts.md#zuweisung-von-berechtigungen-in-einem-tenant) und der [Liste der Berechtigungen](./iam/concepts.md#berechtigungen).

### Die Oberfläche und die API

Alles, was Sie in der Konsole tun, ist auch über deren [API](./api.md) möglich. Sie authentifiziert sich über einen **API-Schlüssel** (*Personal Access Token*), der an einen Tenant und den Benutzer, der ihn erstellt hat, gebunden ist. Der [Terraform-Provider](../terraform/terraform.md), der Ihre Plattform *as code* steuert, authentifiziert sich ebenfalls mit API-Zugangsdaten, die aus der Konsole generiert werden.

### Aktivitäten

Jede Operation, die aus der Konsole oder über die API ausgeführt wird, erzeugt eine **Aktivität**: sowohl Schreibvorgänge (Erstellung, Änderung, Löschung) als auch Lesevorgänge. Die Gesamtheit der Aktivitäten bildet das Protokoll der Konsole. Sie können es im Menü **Logs** mit der Berechtigung `activity_read` oder über die [API](./api.md#die-aktivitäten) einsehen.

Das Protokoll erfasst insbesondere die Löschung eines Benutzers und die Änderungen seiner Berechtigungen, einschließlich der Entziehung einer Berechtigung.

Für einen Schreibvorgang dient die Aktivität auch der Verfolgung des Fortschritts der Operation: Die API gibt ihre Kennung zurück, sobald die Anfrage akzeptiert wurde.

#### Letzte und Archivierte

Das Protokoll zeigt zwei Registerkarten:

- **Letzte**: die laufenden und die neuesten Aktivitäten;
- **Archivierte**: der Verlauf. Sobald die Operation abgeschlossen ist, erfolgreich oder fehlgeschlagen, wird die Aktivität zwischen 24 und 30 Stunden nach ihrer Erstellung oder innerhalb von 6 Stunden nach dem Ende einer längeren Operation dorthin verschoben.

Archivierte Aktivitäten werden **558 Tage** (ungefähr 18 Monate) ab ihrem Archivieren aufbewahrt. Diese Zeiträume werden von Cloud Temple festgelegt, sind für alle Tenant identisch und nicht konfigurierbar.

#### Inhalt einer Aktivität

| Information | Beschreibung |
|---|---|
| Kennung | Eindeutige Kennung (UUID) der Aktivität. |
| Tenant | Tenant oder Organisation, auf die sich die Operation bezieht. |
| Initiator | Kennung des Benutzers, der die Operation ausgelöst hat. |
| Operationstyp | Lesevorgang (`read`) oder Schreibvorgang (`write`). |
| Modul | Betroffenes Produkt, beispielsweise `ComputeActivity`, `IAMActivity` oder `BackupActivity`. |
| Beschreibung und Tags | Bezeichnung der Operation und zugehörige Schlüsselwörter. |
| Betroffene Ressourcen | Kennungen und Typen der von der Operation betroffenen Ressourcen. |
| Erstellungsdatum | Datum und Uhrzeit der Anfrage. |
| Status | Ausstehend, in Bearbeitung (mit Fortschritt), abgeschlossen (mit Ergebnis, beispielsweise der Kennung der erstellten Ressource) oder fehlgeschlagen (mit Grund). Die Start- und Enddaten werden angegeben. |

Das vollständige Modell wird in der [API der Konsole](./api.md#die-aktivitäten) beschrieben.

Die Aktivitäten verfolgen die Operationen, die auf der Konsole und ihrer API ausgeführt werden. Sie decken nicht die Ereignisse der zugrunde liegenden Infrastruktur ab.

## Regionen und Verfügbarkeitszonen

Die Konsole und die API sind in Frankreich gehostet. Sie steuern die Ressourcen Ihrer Tenant, die in den Regionen und Verfügbarkeitszonen deployed sind, die jedem Produkt zugeordnet sind.

## Technische Merkmale

### Oberfläche

Die Konsole ist auf Französisch, Englisch, Deutsch, Spanisch und Italienisch verfügbar.

### API und Terraform-Provider

- Die API folgt dem OpenAPI 3.0-Format; ihre interaktive Dokumentation ist aus der Konsole abrufbar. Jede Schreibanfrage erzeugt eine [Aktivität](./api.md), über die ihr Status verfolgt werden kann.
- Der Terraform-Provider ist mit Terraform 1.0 und neueren Versionen sowie mit OpenTofu kompatibel.

### MCP-Server

Der MCP-Server basiert auf der öffentlichen API und übernimmt deren Kontrollen: Authentifizierung über persönlichen Zugriffstoken, Berechtigungen, Filterung nach IP-Adresse und Protokollierung der Aktionen. Ein KI-Client handelt nur im Rahmen der Berechtigungen des verwendeten Tokens.

### Grenzen

- Die Ratenlimits der API werden pro Produkt definiert; darüber hinaus antwortet die API mit einem HTTP-Fehler 429: siehe [API der Konsole](./api.md).

## Sicherheit und Compliance

### Zugriff auf die Konsole

Der Zugriff auf die Konsole ist auf zwei Ebenen geschützt:

- **die autorisierten IP-Adressen**: nur die von Ihrer Organisation deklarierten öffentlichen IP-Adressen können die Konsole erreichen. Die Liste ist für die gesamte Organisation einheitlich, unabhängig davon, aus welchem Tenant sie geändert wird;
- **die Zwei-Faktor-Authentifizierung**: sie ist für alle Konten der Konsole obligatorisch. Wenn Ihre Organisation mit Ihrem eigenen Verzeichnis federiert ist, siehe [Authentifizierungsmechanismen](./iam/concepts.md#authentifizierungsmechanismen).

Das Verfahren wird in [Anmelden und Ihre Zugänge sichern](./onboarding.md#schritt-2-sich-anmelden-und-zugänge-sichern) beschrieben.

### Nachverfolgbarkeit

Jede Operation, ob Lese- oder Schreibvorgang, wird als [Aktivität](#aktivitäten) protokolliert: Identität des Initiators, Datum, Operationstyp und Status. Archivierte Aktivitäten werden 558 Tage (ungefähr 18 Monate) aufbewahrt, über das Minimum von 6 Monaten hinaus, das mit der SecNumCloud-Zertifizierung der Konsole verbunden ist.

### Zertifizierungen

Die Konsole ist HDS- und ISO 27001-zertifiziert und in die SecNumCloud-zertifizierten und C5-konformen Dienste eingeschlossen.

## Reversibilität

Die Konsole und die API speichern keine Ihrer Anwendungsdaten: sie bewahren die Konfigurationsmetadaten und die Protokolle.

- **Terraform-Konfigurationen**: Ihre Konfigurationsdateien und Ihre Zustandsdatei (*state*) gehören Ihnen.
- **Aktivitätsprotokolle**: exportierbar im CSV-Format aus dem Menü **Logs** der Konsole oder abrufbar über die [API](./api.md#die-aktivitäten).

**Vor der Schließung des Dienstes** exportieren Sie selbst Ihre Aktivitätsprotokolle, wenn Sie eine Kopie davon aufbewahren möchten. Im Menü **Logs** klicken Sie auf **CSV exportieren** in jeder Registerkarte, deren Daten Sie aufbewahren möchten (**Letzte**, **Archivierte**). Die Protokolle des betroffenen Umfangs werden bei der Schließung des Dienstes gelöscht und sind danach nicht mehr wiederherstellbar.

## Preisgestaltung

Die Konsole, die API, der MCP-Server und der Terraform-Provider sind ohne Aufpreis in jede Cloud Temple-Abonnements enthalten. Die Ressourcen, die Sie bestellen, werden gemäß dem Tarif jedes Produkts abgerechnet. Siehe die Produktseite der Cloud Temple Website:
[Console – API – Provider Terraform](https://www.cloud-temple.com/produits/console-api-provider-terraform/).
