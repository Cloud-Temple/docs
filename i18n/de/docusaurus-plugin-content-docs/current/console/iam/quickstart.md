---
title: Häufig gestellte Fragen zum IAM
---
import shivaOnboard_001 from '@site/docs/console/iam/images/shiva_onboard_001.png'

# Häufig gestellte Fragen zum IAM

Häufige Fragen zu Konten, Berechtigungen und dem Zugriff auf die Konsole. Die Schritt-für-Schritt-Anleitungen finden Sie in [Onboarding](../onboarding.md); die vollständige Referenz befindet sich in den [IAM-Konzepten](concepts.md).

<a id="tenant"></a>
<a id="création-dun-tenant"></a>
<a id="selection-dun-tenant"></a>

## Wie erstelle oder wähle ich einen Tenant?

Die Erstellung eines Tenants erfolgt __selbstbedienend__ über die Konsole, ohne vorherige Serviceanfrage: __'Administration > Tenants'__, Button __'Neuer Tenant'__. Der Arbeits-Tenant wird über den __Tenant-Auswahlbereich__ in der Leiste ausgewählt.

Siehe [Umgebung auswählen oder erstellen](../onboarding.md#schritt-3-eine-umgebung-auswählen-oder-erstellen).

*__Hinweis:__ Die Ressourcen eines Tenants sind ihm ausschließlich zugeordnet und werden nicht mit anderen Tenants geteilt.*

Die Löschung eines Tenants entfernt automatisch die auf diesen Tenant vergebenen Berechtigungen und löscht die damit verbundenen persönlichen Zugriffstokens (PAT). Benutzerkonten und deren Berechtigungen auf anderen Tenants bleiben erhalten.

<a id="comptes-daccès-à-la-console"></a>
<a id="création-dun-compte-utilisateur-dans-votre-organisation"></a>

## Wie füge ich einen Benutzer hinzu?

Per Einladung über __'Administration > Benutzer'__, Button __'Neuer Benutzer'__. Die Anmeldeinformationen sind für Ihre [Organisation](concepts.md#organisationen) global, unabhängig vom Authentifizierungsverzeichnis.

*__Hinweis__:* Um einen Benutzer hinzuzufügen, müssen Sie die Berechtigung __'iam_write'__ besitzen.*

Siehe [Mitarbeiter einladen](../onboarding.md#schritt-4-ihre-mitarbeiter-einladen) und die [Referenz](concepts.md#erstellen-eines-benutzerkontos-in-ihrer-organisation).

<a id="affectation-des-permissions-à-un-utilisateur"></a>

## Wie füge ich eine Berechtigung hinzu?

Standardmäßig verfügt ein Benutzer über keine Berechtigungen. Öffnen Sie auf der Benutzereite das Menü __'Aktionen'__ des Benutzers und wählen Sie __'Bearbeiten'__. Berechtigungen werden __Tenant für Tenant__ vergeben: Es gibt keine globale Zuweisung auf Organisationsebene.

Siehe die [Berechtigungsvergabe in einem Tenant](concepts.md#zuweisung-von-berechtigungen-in-einem-tenant).

Benutzern zugewiesene Berechtigungen haben kein konfigurierbares Ablaufdatum. [PATs](../api.md#einen-api-schlüssel-erstellen) haben ein obligatorisches Ablaufdatum und eine maximale Gültigkeitsdauer von 12 Monaten.

## Warum kann ich keine Berechtigung hinzufügen?

Um eine Berechtigung hinzuzufügen, müssen Sie die Berechtigung __'iam_write'__ sowie die __Berechtigung, die Sie hinzufügen möchten__, besitzen.

<a id="permissions"></a>

## Welche Berechtigungen stehen für Benutzerkonten der Konsole zur Verfügung?

Siehe die Liste der [verfügbaren Berechtigungen](concepts.md#verfügbare-berechtigungen-für-benutzer-ihrer-organisation) und deren Definition.

## Wie auditier ich die Zugriffe/Berechtigungen der Benutzer?

Gehen Sie auf die Seite __'Benutzer'__ und klicken Sie auf den Button __'CSV exportieren'__: Sie erhalten die Liste der Benutzer und ihrer Zugriffe.

## Wie lösche ich einen Benutzer?

Im Menü __'Administration'__ in der grünen Leiste links auf dem Bildschirm, im Untermenü __'Benutzer'__, klicken Sie auf das Symbol __'Aktionen'__ des Zielbenutzers und wählen Sie __'Löschen'__.

Die Löschung des Kontos entfernt automatisch dessen Berechtigungen in allen Tenants der Organisation und löscht die damit verbundenen persönlichen Zugriffstokens (PAT).

*__Hinweis__:*

- *Sie können sich nicht selbst löschen, noch einen Benutzer mit dem Status __'Eigentümer'__ löschen.*
- *Handelt es sich um einen federierten Benutzer, __stellen Sie sicher, dass der Benutzer auch aus dem Identitätsverzeichnis gelöscht wurde__.*

## Warum sind einige Benutzer ausgegraut?

Ausgegraute Benutzer sind diejenigen, die ihr Konto noch nicht bestätigt haben. Bei der Kontenerstellung hat der Benutzer eine Bestätigungs-E-Mail erhalten.

<img src={shivaOnboard_001} />

Das Konto bleibt ausgegraut, bis die Bestätigung abgeschlossen ist. Wenn der Link abgelaufen ist, verwenden Sie die Aktion __'Neu registrieren'__: siehe [Neue Registrierung eines Benutzers](concepts.md#neuanmeldung-eines-benutzers).

## Wie setze ich mein Passwort zurück?

Das Passwort kann auf der Anmeldeseite der Konsole zurückgesetzt werden, indem Sie auf __'Passwort vergessen?'__ klicken.

## Was ist MFA und ist es obligatorisch?

MFA (Multi-Faktor-Authentifizierung) ist ein Konzept zur Identitätsprüfung eines Benutzers in zwei Schritten, auch als __Zwei-Faktor-Authentifizierung__ bezeichnet.

Der Benutzer muss zwei verschiedene Identitätsnachweise erbringen. Im Fall der Konsole ist die Zwei-Faktor-Authentifizierung obligatorisch und erfordert die Eingabe eines Einmal-Codes, nachdem der Benutzer das Passwort seines Kontos eingegeben hat.

## Was ist ein Personal Access Token (PAT)?

Die Generierung eines API-Schlüssels, auch als __Personal Access Token (PAT)__ bezeichnet, ist eine sichere Methode, sich ohne grafische Oberfläche mit den API der Konsole zu verbinden. Siehe die [API-Dokumentation](../api.md).

<a id="gestion-des-accès-et-authentification"></a>
<a id="autorisation-daccès-à-la-console--ip-autorisées"></a>

## Wie erlaube ich einer neuen IP-Adresse den Zugriff auf die Konsole?

Da die Konsole auf einer SecNumCloud-zertifizierten Infrastruktur gehostet wird, ist der Zugriff auf autorisierte öffentliche IP-Adressen beschränkt. Die Liste gehört zur __Organisation__: Sie kann unter __'Administration > Zugriff'__ eingesehen und ergänzt werden, mit den Berechtigungen `console_public_access_read` und `console_public_access_write`. Die Löschung einer Adresse erfolgt über eine Supportanfrage in der Konsole.

Siehe [IP-Adresse hinzufügen](../onboarding.md#eine-ip-adresse-hinzufügen).

## Wie federiere ich die Authentifizierung mit unserem Verzeichnis?

Die Identitätsföderation wird auf Organisationsebene konfiguriert: siehe die [Authentifizierungsmechanismen](concepts.md#authentifizierungsmechanismen) und die [Tutorials zur Identitätsföderierung](/console/iam/tutorials).

<a id="changer-la-langue-dun-utilisateur"></a>

## Wie ändere ich die Sprache eines Benutzers?

In seinem __'Profil'__ oben rechts auf dem Bildschirm, in den __'Benutzereinstellungen'__. Siehe [Sprache eines Benutzers ändern](concepts.md#sprache-eines-benutzers-ändern).

<a id="abonnement-aux-notifications-thématiques"></a>

## Wie erhalte ich Benachrichtigungen per E-Mail?

Im Benutzerprofil, Registerkarte __'Meine Abonnements'__, aktivieren Sie die gewünschten Themen. Siehe das [Abonnement für thematische Benachrichtigungen](concepts.md#abonnement-für-themenspezifische-benachrichtigungen).
