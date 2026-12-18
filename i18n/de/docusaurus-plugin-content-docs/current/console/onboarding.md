---
title: Startguide (Onboarding)
description: "Erstellen Sie Ihre Organisation, sichern Sie Ihre Zugänge, eröffnen Sie Ihre Umgebungen, laden Sie Ihre Teams ein und aktivieren Sie Ihre Produkte. Die Einrichtung auf der Cloud Temple-Plattform, von der Registrierung bis zur ersten Bereitstellung."
tags: [onboarding]
---
import shivaLogin from '@site/docs/console/images/shiva_login.png'
import dashboardPersonnaliser from '@site/docs/console/images/dashboard_personnaliser.jpg'
import imgSelector from '@site/docs/console/images/shiva_org_selector.png'
import tenantNew from '@site/docs/console/images/shiva_org_tenant_new.png'
import orgAccess from '@site/docs/console/images/shiva_org_access.png'
import shivaOnboard_004 from '@site/docs/console/iam/images/shiva_onboard_004.png'
import shivaOnboard_005 from '@site/docs/console/iam/images/shiva_onboard_005.png'
import supportSelectProduct from '@site/docs/console/images/console_support_new_ticket_select_product.png'
import tenantProductsEdit from '@site/docs/console/images/shiva_org_tenant_products_edit.png'
import shivaOnboard_008 from '@site/docs/console/images/shiva_onboard_008.png'

# Startguide (Onboarding)

Sie erstellen Ihre Organisation über ein Online-Formular, in wenigen Minuten. Ihre Umgebungen werden anschließend mit einem Klick aus der Konsole erstellt. Sie können Produkte vollständig autonom aktivieren und deaktivieren, abgerechnet nach Nutzung. Alles auf einer souveränen Infrastruktur, betrieben in Frankreich. Die Konsole signalisiert, Tenant für Tenant und Produkt für Produkt, was in den Geltungsbereich der **SecNumCloud**-Zertifizierung fällt.


## Was Sie bei der Registrierung erhalten

- **Ohne Verzögerung**: Ein Formular genügt. Ihre Organisation wird automatisch erstellt, in wenigen Minuten, ohne Eingreifen unserer Teams.
- **Ohne Volumenverpflichtung**: Die Self-Service-Produkte werden nach Nutzung abgerechnet.
- **Ohne Nachtrag**: Eröffnen Sie neue Umgebungen unter Ihrem bestehenden Vertrag, unter den darin vorgesehenen Bedingungen.
- **Souverän by Design**: Infrastruktur, betrieben in Frankreich, und ein in der Konsole identifizierter Geltungsbereich der **SecNumCloud**-Zertifizierung.

<a id="les-trois-parcours"></a>

## Die Schritte Ihrer Einrichtung

Diese Seite beschreibt Ihre Einrichtung von Anfang bis Ende, in der Reihenfolge, in der Sie sie erleben. Jeder Schritt ist kurz und verweist auf die Referenzdokumentation für Details.

1. [Ihre Organisation erstellen](#schritt-1-ihre-organisation-erstellen): das Registrierungsformular und was dahinter ausgelöst wird.
2. [Sich anmelden und Zugänge sichern](#schritt-2-sich-anmelden-und-zugänge-sichern): die Anmeldung, der Zwei-Faktor-Schutz und die autorisierten IP-Adressen.
3. [Eine Umgebung auswählen oder erstellen](#schritt-3-eine-umgebung-auswählen-oder-erstellen): ein Tenant pro Verwendungszweck, in wenigen Minuten und autonom erstellt.
4. [Ihre Mitarbeiter einladen](#schritt-4-ihre-mitarbeiter-einladen): ihre Konten und ihre Berechtigungen, Tenant für Tenant.
5. [Ihre Produkte aktivieren](#schritt-5-ihre-produkte-aktivieren): ein Produkt eröffnen, stoppen oder anfordern.
6. [Automatisieren](#schritt-6-automatisieren): die API der Konsole und der Terraform-Provider.

Sobald alles eingerichtet ist, stellt Ihnen der [Rundgang durch die Konsole](./console_quickstart) den Rest der Oberfläche vor: Dashboard, Kosten, Protokollierung, Support.

## Die Vokabeln, in zwei Worten

Die gesamte Plattform basiert auf zwei Ebenen.

**Ihre Organisation**, das sind Sie: Ihr Unternehmen. Sie trägt Ihren Vertrag und Ihre Abrechnung.

**Ein Tenant**, das ist eine Arbeitsumgebung innerhalb Ihrer Organisation. Sie können mehrere haben, die voneinander getrennt sind.

```
Votre organisation
├── Tenant « production »
├── Tenant « recette »
└── Tenant « lab »
```

Konkret: Sie schließen **einen** Vertrag und eröffnen Ihre Umgebungen unter den darin vorgesehenen Bedingungen, ohne Ihre Daten jemals zwischen ihnen zu vermischen. Eine Testumgebung abzugrenzen, eine Tochtergesellschaft zu isolieren oder ein Lab aufzubauen erfordert keinen Nachtrag.

Zwei Rollen erhalten Zugänge:

- der **Eigentümer der Organisation** hat vollen Zugriff und lädt andere Benutzer ein
- der **Eigentümer eines Tenants** hat Zugriff auf diese Umgebung

Das kann dieselbe Person sein.

---

<a id="parcours-1-créer-votre-organisation"></a>

## Schritt 1. Ihre Organisation erstellen

Das ist Ihr Einstiegspunkt auf der Plattform. Es passiert nur einmal und erfolgt online.

### Das Registrierungsformular

Ihre Einrichtung beginnt mit einem **Online-Registrierungsformular**, dessen Zugang Ihnen Ihr Ansprechpartner bei Cloud Temple mitteilt.

Es ist kurz und wird auf einmal ausgefüllt. Es fragt Sie nach vier Dingen.

**Wer Sie sind.** Der Name Ihrer Organisation, ihre Rechtsform, ihr Sitzland und ihre SIREN-Nummer.

**Wer die Plattform steuern wird.** Der Name, der Vorname und die berufliche E-Mail-Adresse der Person, die **Eigentümer der Organisation** sein wird. Diese Person erhält die Zugänge und lädt anschließend ihre Mitarbeiter ein.

**Was Sie dort unterbringen werden.** Ihr Tätigkeitsbereich und die Art der Daten, die Ihr Projekt verarbeitet: Gesundheitsdaten, personenbezogene Daten, Finanzdaten, sensible Daten.

**Von wo Sie sich verbinden werden.** Die öffentlichen IP-Adressen, die zum Zugriff auf Ihre Konsole autorisiert sind.

:::caution[IP-Adressen sind nicht optional]
Nur die von Ihnen deklarierten Adressen können auf die Konsole zugreifen.

Denken Sie daran, **alle** Ihre Standorte und VPN-Ausgänge einzubeziehen. Ein Versehen ist nicht endgültig: Die Liste wird anschließend aus der Konsole heraus autonom ergänzt (siehe [IP-Adresse hinzufügen](#ip-adresse-hinzufügen)).
:::

Sie beenden, indem Sie bestätigen, dass Sie befugt sind, Ihre Organisation zu verpflichten, und die **[Allgemeinen Geschäftsbedingungen](https://www.cloud-temple.com/contracts)** akzeptieren.

### Was danach passiert

Alles ist automatisch. Ihre Organisation wird aus den von Ihnen eingegebenen Informationen erstellt, und Ihr Bereich wird in den folgenden Minuten aufgebaut: Ihr Identitätsverzeichnis, Ihre erste Umgebung, Ihre Zugänge.

Sie müssen in dieser Zeit nichts unternehmen.

:::tip[Diese erste Umgebung kommt leer]
Die durch Ihre Registrierung erstellte Umgebung hat **kein aktiviertes Produkt**: Sie wird von unserem Automaten aufgebaut, ohne Formular, daher ohne Auswahlmöglichkeit. Das ist beabsichtigt: Es wird nichts abgerechnet, solange Sie kein Produkt selbst aktiviert haben.

Die vier Self-Service-Produkte sind **verfügbar** in Ihrer Konsole ab der Eröffnung. Verfügbar bedeutet nicht aktiviert: Sie aktivieren sie, wenn Sie es entscheiden, siehe [Die Produkte](#les-produits).
:::

### Was Sie erhalten

Eine E-Mail zur **Kontoerstellung**, adressiert an den benannten Eigentümer. Sie definieren dort Ihr Passwort und aktivieren Ihren zweiten Authentifizierungsfaktor.

Details: [Die E-Mails, die Sie erhalten](#les-courriels-que-vous-recevez).

:::tip[Und der vertragliche Teil?]
Er blockiert Sie nicht. Die administrativen und abrechnungsrelevanten Informationen: Rechnungsadresse, Zahlungsart, Bestellreferenz werden parallel mit Ihrem Ansprechpartner bei Cloud Temple ergänzt. Sie warten nicht darauf, dass sie finalisiert sind, um die Plattform in die Hand zu nehmen.
:::

---

<a id="connexion-à-votre-tenant-cloud-temple"></a>

## Schritt 2. Sich anmelden und Zugänge sichern

<a id="vous-êtes-connecté"></a>

### Sich anmelden

Die Konsole ist unter der Adresse [shiva.cloud-temple.com](https://shiva.cloud-temple.com) oder über die direkte Adresse erreichbar, die Ihnen per E-Mail mitgeteilt wurde.

1. Geben Sie auf der ersten Seite die [Organisation](./iam/concepts.md#organisationen) an, in der Ihr Konto erstellt wurde, und klicken Sie auf **Anmelden**.
2. Authentifizieren Sie sich mit Ihrem Passwort und anschließend mit dem Einmalcode Ihres zweiten Faktors.

<img src={shivaLogin} />

Sie gelangen auf die Startseite der Konsole. Nach dem [Auswählen Ihres Arbeits-Tenants](#ihren-arbeits-tenant-auswählen) fasst das **Dashboard** die Informationen zusammen, auf die Sie Zugriff haben. Der Button **Anpassen** ermöglicht es, die Karten, deren Einstellungen und deren Anordnung in Tabs auszuwählen: siehe [Dashboard-Guide](./dashboard.md).

<img src={dashboardPersonnaliser} alt="Accès à la personnalisation du tableau de bord du tenant" />

### Der Zwei-Faktor-Schutz ist obligatorisch

Die Zwei-Faktor-Authentifizierung (MFA) ist **obligatorisch** für alle Konten der Konsole: Nach dem Passwort verlangt die Konsole einen Einmalcode. Sie aktivieren ihn aus der E-Mail zur Kontoerstellung. Wenn Ihre Organisation mit Ihrem eigenen Verzeichnis federiert ist, siehe die [Authentifizierungsmechanismen](./iam/concepts.md#authentifizierungsmechanismen).

### IP-Adresse hinzufügen

Da die Konsole auf einer SecNumCloud-zertifizierten Infrastruktur gehostet wird, ist der Zugriff auf die von Ihnen autorisierten öffentlichen IP-Adressen beschränkt.

Das **Hinzufügen** erfolgt aus der Konsole, unter **Administration > Zugänge**. Die Seite listet die autorisierten öffentlichen Adressen auf; der Button **« IP hinzufügen »** deklariert eine neue, in CIDR-Notation, mit einer Beschreibung.

Sie benötigen das Recht `console_public_access_read`, um die Liste einzusehen, und `console_public_access_write`, um sie zu ergänzen.

Rechnen Sie mit **etwa zehn Minuten**, bis die neue Adresse wirksam ist.

:::caution[Diese Liste gehört zu Ihrer Organisation]
Es gibt nur eine Liste für die gesamte Organisation. Die Seite ist von einem Tenant aus erreichbar, aber **eine dort hinzugefügte Adresse autorisiert den Zugriff auf die Konsole für die gesamte Organisation**, nicht nur für diesen Tenant.
:::

Die **Löschung** einer Adresse erfolgt über eine **Support-Anfrage** aus der Konsole. Das ist beabsichtigt: Den Zugriff zu entfernen ist eine irreversible Operation für diejenigen, die sich dahinter anmelden.

<img src={orgAccess} />

Für weitere Informationen: die [Sicherheitsempfehlungen](./security/security_recommendations.md) für den Zugriff auf die Konsole.

---

<a id="parcours-2-ajouter-un-environnement"></a>

## Schritt 3. Eine Umgebung auswählen oder erstellen

### Ihren Arbeits-Tenant auswählen

Die technischen Ressourcen (Rechenleistung, Speicher, Netzwerk…) sind **jeweils dem Tenant zugeordnet** und werden zwischen Tenants nicht geteilt. Bevor Sie handeln, wählen Sie den Tenant, in dem Sie arbeiten:

- Öffnen Sie im Banner oben in der Konsole den **Tenant-Auswahlbereich** (er zeigt Ihre Organisation und, wenn Sie in einem Tenant arbeiten, diesen Tenant) und klicken Sie auf den gewünschten Tenant im Bereich **Tenants**;
- oder unter **Administration > Tenants**, nutzen Sie die Aktion **« Zum Tenant verbinden »** einer Zeile.

Der Auswahlbereich signalisiert zertifizierte Tenants mit einem **SecNumCloud**-Badge.

<img src={imgSelector} />

### Eine neue Umgebung erstellen

Sie haben bereits eine Organisation und möchten eine neue Umgebung, für eine Testumgebung, ein neues Projekt oder eine Tochtergesellschaft.

**Sie erledigen alles aus der Konsole, unter den Bedingungen Ihres Vertrags. Keine Anfrage an uns ist erforderlich.**

### Die Schritte

1. Unter **Administration > Tenants** klicken Sie auf **« Neuer Tenant »**.
2. Geben Sie ihm einen aussagekräftigen **Namen**: *production*, *recette*, der Name eines Projekts. Der Name wird live geprüft; eine Beschreibung ist möglich.
3. Der Ersteller des Tenants wird standardmäßig dessen Eigentümer. Er kann anschließend weitere Verantwortliche hinzufügen, über den Tab **Benutzer**, nachdem er sich mit dem Tenant verbunden hat.
4. Wählen Sie die **Produkte** aus, die dort aktiviert werden sollen, und bestätigen Sie mit **« Erstellen »**.

<img src={tenantNew} />

### Was danach passiert

Ihre Umgebung wird automatisch aufgebaut, in wenigen Minuten. Sie müssen nichts tun.

Wenn der Eigentümer des Tenants noch kein Konto hat, erhält er seine E-Mail zur Kontoerstellung. Wenn er bereits eines hat, erhält er Zugriff auf die neue Umgebung ohne neue Einladung.

:::tip[Nichts wird standardmäßig aktiviert]
Sie wählen die Produkte des Tenants **bereits im Erstellungsformular** aus (Schritt 4 oben), und Sie können diesen Umfang jederzeit anpassen. Kein Produkt wird geöffnet, ohne dass Sie es angekreuzt haben: Sie zahlen nur, was Sie verbrauchen.
:::

---

## Schritt 4. Ihre Mitarbeiter einladen

Die Konten sind **organisationseweit**; die Berechtigungen werden hingegen **Tenant für Tenant** vergeben.

1. **Laden Sie den Mitarbeiter ein.** Unter **Administration > Benutzer** verlangt der Button **« Neuer Benutzer »** seine E-Mail-Adresse. Er erhält eine Bestätigungs-E-Mail; sein Konto erscheint ausgegraut, solange er sie nicht validiert hat.
2. **Vergeben Sie ihm seine Berechtigungen.** Ein neu erstelltes Konto hat **keine Berechtigung**. Im Menü **Aktionen** des Benutzers wählen Sie **« Bearbeiten »** aus und kreuzen Sie die erforderlichen Berechtigungen an, in jedem Tenant, in dem er tätig sein soll.

<img src={shivaOnboard_004} />

<img src={shivaOnboard_005} />

Um einen Benutzer einzuladen oder ihm eine Berechtigung zu geben, benötigen Sie das Recht `iam_write`, und Sie können nur eine Berechtigung vergeben, die Sie selbst besitzen.

Die Details der Verfahren (Neuanmeldung, Löschung, Tenant-Eigentümer) und die Liste der Berechtigungen finden Sie in der [IAM-Referenz](./iam/concepts.md). Wenn Ihre Organisation ihr eigenes Identitätsverzeichnis verwendet, siehe die [Föderations-Tutorials](/console/iam/tutorials).

### Einen Verantwortlichen wechseln

Der Eigentümer der Organisation verwaltet die Benutzer und ihre Berechtigungen direkt aus der Konsole: siehe [Identitäten und Zugänge](/console/iam).

Er kann seine Rechte auch **delegieren** an einen externen Partner oder einen Cloud Temple-Projektleiter: nützlich, wenn Sie den Betrieb an einen Dritten übertragen.

---

<a id="parcours-3-faire-évoluer-un-environnement"></a>

## Schritt 5. Ihre Produkte aktivieren

Ihre Bedürfnisse ändern sich. So passen Sie den Umfang einer bestehenden Umgebung an.

### Ein Produkt aktivieren

Wenn das Produkt Teil Ihres Katalogs ist und sich in die Konsole integriert, erscheint es dort: **aktivieren Sie es vollständig autonom** auf dem betreffenden Tenant. Rechnen Sie mit wenigen Minuten, bis es nutzbar ist.

Aus der Liste Ihrer Tenants öffnet die Aktion **« Produkte bearbeiten »** den Katalog. Kreuzen Sie diejenigen an, die Sie eröffnen möchten, entfernen Sie die Auswahl bei denen, die Sie stoppen möchten, und klicken Sie auf **Speichern**.

Wenn es nicht erscheint, ist es noch nicht in Ihrem Katalog oder es handelt sich um einen Managed Service außerhalb der Konsole: siehe [Ein zusätzliches Produkt anfordern](#demander-un-produit-supplémentaire).

<img src={tenantProductsEdit} />

### Ein Produkt stoppen

Sie können ein Produkt deaktivieren, das Sie nicht mehr verwenden, und die Abrechnung stoppt mit ihm.

Davor findet eine Prüfung statt: Wenn noch Ressourcen verbraucht werden, wird die Deaktivierung abgelehnt und die Konsole zeigt Ihnen, was blockiert. Löschen Sie diese Ressourcen und wiederholen Sie den Vorgang.

Das ist ein Schutz: Er verhindert, dass ein noch genutzter Service gekappt wird und dessen Daten verloren gehen.

### Die Produkte {/* #les-produits */}

#### Was Sie selbst aktivieren

Kein Produkt wird standardmäßig aktiviert, weder bei der Erstellung Ihrer Organisation noch bei der eines Tenants. Vier Produkte sind hingegen **verfügbar** in Ihrer Konsole ab der Eröffnung: Sie aktivieren sie selbst, auf dem Tenant Ihrer Wahl. Sie werden **nach Nutzung abgerechnet**, ohne Volumenverpflichtung oder zu verhandelnde Stufen: Sie zahlen nur, was Sie verbrauchen.

| Produkt | Wofür es dient | Mehr erfahren |
| --- | --- | --- |
| **VM Instances** | Virtuelle Maschinen auf Abruf | [Dokumentation](/public_cloud/vm_instances) |
| **VPC** | Ein virtuelles privates Netzwerk | [Dokumentation](/network/vpc) |
| **LLMaaS** | Souveräne KI-Modelle | [Dokumentation](/llmaas) |
| **Object Storage** | S3-kompatibler Speicher | [Dokumentation](/storage/oss) |

#### Der restliche Katalog

Diese Produkte werden im Rahmen Ihres Vertrags mit Ihrem Ansprechpartner geöffnet:

- [IaaS VMware](/iaas_vmware) und [IaaS OpenSource](/iaas_opensource)
- [Bare Metal](/iaas_bare-metal)
- [PaaS OpenShift](/paas_openshift) und [Gemanagtes Kubernetes](/managed_kubernetes)
- Gemanagte Datenbanken: [PostgreSQL](/managed_postgresql), [MariaDB](/managed_mariadb)
- [Bastion](/bastion)
- [Colocation](/housing)
- [Private Backbone](/network/private_backbone) und [Internet](/network/internet)
- [Marketplace](/marketplace)

Übersicht: [unsere Produkte auf cloud-temple.com](https://www.cloud-temple.com/produits/).

### Ein zusätzliches Produkt anfordern {/* #demander-un-produit-supplémentaire */}

Das gewünschte Produkt erscheint nicht in Ihrer Konsole? Zwei Fälle:

- **Verwalteter Service außerhalb der Konsole** (Gemanagtes Kubernetes, gemanagte Datenbanken, AIOps): Er erscheint nicht in der Konsole. Fordern Sie ihn bei Ihrem Ansprechpartner an; die Teams von Cloud Temple nehmen ihn in Betrieb.
- **Anderes Produkt**: Es befindet sich noch nicht in Ihrem Katalog. Führen Sie diese Schritte aus:

1. Erstellen Sie in der Konsole eine **Supportanfrage**
2. Geben Sie das betreffende **Produkt** an sowie das geplante Volumen, falls bekannt
3. Wir melden uns bei Ihnen mit den Bedingungen
4. Nach Freigabe erscheint das Produkt in Ihrer Konsole
5. Sie können es auf einem oder mehreren Tenants aktivieren

<img src={supportSelectProduct} />

#### Supportstufe ändern

Drei Stufen existieren, vorgestellt auf [unserer Website](https://www.cloud-temple.com/produits/niveaux-de-support).

Sie können die Stufe erhöhen oder senken: Stellen Sie die Anfrage über den Support aus der Konsole oder bei Ihrem Ansprechpartner.

---

## Schritt 6. Automatisieren

Alles, was Sie in der Konsole tun, ist auch programmgesteuert möglich.

- **Die API der Konsole** bietet Zugriff auf sämtliche Funktionen. Sie authentifizieren sich mit einem API-Schlüssel oder *Personal Access Token* (PAT), der an einen Tenant und den Benutzer, der ihn erstellt hat, gebunden ist. Die Details der Aufrufe sind über das Benutzermenü (Ihr Avatar, oben rechts), Eintrag **APIs**, einsehbar. Siehe [API-Dokumentation](./api.md).
- **Der Terraform-Provider** steuert Ihre Plattform *as code*. Siehe [Terraform Provider](/terraform).

<img src={shivaOnboard_008} />

---

## Die E-Mails, die Sie erhalten {/* #les-courriels-que-vous-recevez */}

Nur eine E-Mail erfordert eine Aktion Ihrerseits.

### Die E-Mail zur Kontenerstellung

| | |
| --- | --- |
| **Absender** | `shiva.support@cloud-temple.com` |
| **Empfänger** | Der Eigentümer der Organisation, dann jeder Tenant-Eigentümer, der noch kein Konto hat |
| **Inhalt** | Ein Link zum Festlegen des Passworts und zur Aktivierung des zweiten Faktors (OTP) |
| **Wann** | Wenige Minuten nach der Erstellung |
| **Gültigkeit** | **96 Stunden** |

:::warning[Link abgelaufen?]
Nach 96 Stunden funktioniert der Link nicht mehr. Dies ist eine Sicherheitsmaßnahme, kein Fehler.

Schreiben Sie an **`shiva.support@cloud-temple.com`**: Wir senden Ihnen einen neuen zu.

Dies ist der einzige zu diesem Zeitpunkt nutzbare Kanal: Ohne Zugriff auf die Konsole können Sie noch keine Anfrage dort stellen.
:::

:::note[Nichts erhalten?]
Prüfen Sie Ihren Spam-Ordner: Die Nachricht wird manchmal gefiltert. Sie wird von **`shiva.support@cloud-temple.com`** versendet: Erlauben Sie diese Adresse in Ihrem E-Mail-Programm. Falls Sie innerhalb einer Stunde nichts erhalten haben, kontaktieren Sie uns unter derselben Adresse.
:::

---

## Häufige Fragen

**Wie lange dauert die Erstellung einer Umgebung?**
Wenige Minuten. Die Erstellung ist automatisch, sowohl für Ihre erste Ankunft als auch für eine neue Umgebung.

**Wie viele Tenants kann ich erstellen?**
So viele wie nötig, innerhalb der Bedingungen Ihres Vertrags.

**Mein Projekt enthält Gesundheitsdaten oder sensible Daten. Kann ich mich online anmelden?**
Ja. Geben Sie dies im Formular an: Ihre Organisation wird normal erstellt, und unsere Teams begleiten Sie bei der Aktivierung der betreffenden Dienste.

**Kann ich die Verwaltung an einen Dienstleister delegieren?**
Ja. Der Eigentümer der Organisation kann seine Rechte an einen externen Partner oder einen Cloud-Temple-Projektleiter delegieren.

**Ich habe eine IP-Adresse vergessen und kann mich nicht mehr anmelden.**
Falls ein Kollege Ihrer Organisation noch Zugriff auf die Konsole hat, fügt er die Adresse über **Administration > Zugriff** hinzu. Falls niemand mehr Zugriff hat, schreiben Sie an **`shiva.support@cloud-temple.com`**: Dies ist der Notkanal, wenn die Konsole nicht erreichbar ist.

**Ich habe gerade ein Produkt aktiviert, es erscheint noch nicht.**
Warten Sie wenige Minuten. Falls es weiterhin nicht erscheint, kontaktieren Sie den Support.

Weitere Fragen zu Konten und Rechten: Siehe [IAM-Häufige Fragen](./iam/quickstart.md).

---

## Weitere Informationen

<div class="card-grid">
  <div class="card">
    <h3>Konsole erkunden</h3>
    <p>Der Rest der Oberfläche: Dashboard, Kosten, Protokollierung, Support.</p>
    <a href="./console_quickstart" class="card-link">Besichtigung starten &rarr;</a>
  </div>
  <div class="card">
    <h3>Identitäten und Zugriffe</h3>
    <p>Die Referenz für Konten, Eigentümer und Berechtigungen, Tenant für Tenant.</p>
    <a href="./iam" class="card-link">IAM erkunden &rarr;</a>
  </div>
  <div class="card">
    <h3>Ressourcen bestellen</h3>
    <p>Deployen Sie Ihre ersten Ressourcen und verfolgen Sie deren Bereitstellung.</p>
    <a href="./orders" class="card-link">Bestellungen ansehen &rarr;</a>
  </div>
  <div class="card">
    <h3>Abrechnung</h3>
    <p>Verfolgen Sie Ihren Verbrauch nach Tenant und Produkt, im Laufe des Monats.</p>
    <a href="./billing/concepts" class="card-link">Zum Modul &rarr;</a>
  </div>
  <div class="card">
    <h3>Gemeinsame Verantwortung</h3>
    <p>Was Cloud Temple betreibt und was in Ihrer Verantwortung liegt.</p>
    <a href="../shared-responsibility" class="card-link">Modell lesen &rarr;</a>
  </div>
  <div class="card">
    <h3>Verpflichtungen und SLA</h3>
    <p>Service-Level, Verfügbarkeit und vertragliche Bedingungen.</p>
    <a href="https://www.cloud-temple.com/contracts" class="card-link">Verpflichtungen einsehen &rarr;</a>
  </div>
</div>
