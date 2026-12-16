---
title: Der Konsole und VM Instances den Zugriff auf einen Bucket erlauben
---

Ein **Private**- oder **Custom**-Bucket akzeptiert nur Anfragen von seinen zugelassenen IP-Adressen. Einige Cloud-Temple-Dienste greifen von ihren eigenen Adressen auf Ihre Buckets zu: Sie werden daher abgelehnt, solange Sie sie nicht zugelassen haben. Diese Erlaubnis ist eine **Einwilligung**, die Sie Bucket für Bucket und Dienst für Dienst erteilen und jederzeit widerrufen können.

Diese Seite beschreibt, was jede Einwilligung öffnet, wie Sie sie über die Konsole oder die API erteilen oder widerrufen und wie Sie sie in der Liste der zugelassenen Adressen eines Buckets erkennen.

## Betroffene Dienste

| Dienst | Warum er auf den Bucket zugreift | Was die Einwilligung öffnet |
|---|---|---|
| **Cloud-Temple-Konsole** | In der Konsole die Dateien und Ordner des Buckets durchsuchen, ihre Versionen und die unvollständigen Uploads anzeigen | Die Ausgangsadressen der Konsole werden den zugelassenen Adressen des Buckets hinzugefügt |
| **VM Instances** | [Einen Datenträger](../../../public_cloud/vm_instances/tutorials/import_disks.md) aus einer Datei des Buckets importieren | Die Ausgangsadressen von VM Instances werden den zugelassenen Adressen hinzugefügt, und VM Instances kann die Objekte des Buckets **lesen**, nur lesend, mit einem eigenen Dienstkonto |

VM Instances liest Ihre Objekte nur von seinen eigenen Ausgangsadressen, unabhängig vom Zugriffstyp des Buckets. Sein Dienstkonto erscheint nicht unter Ihren Speicherkonten und kann nur die Objekte der Buckets lesen, die es zugelassen haben.

:::caution[Hoch- und Herunterladen von Dateien in der Konsole]
Die Einwilligung für die Konsole reicht nicht aus, um Dateien hoch- oder herunterzuladen: Ihr Browser überträgt die Daten dann direkt mit dem Bucket, von der **öffentlichen Ausgangs-IP-Adresse** Ihres Arbeitsplatzes. Bei einem Private- oder Custom-Bucket muss auch diese Adresse zugelassen sein. Siehe [Zugriff auf meinen Bucket verwalten](./bucket-access.md) und [CORS für einen S3-Bucket konfigurieren](./cors.md).
:::

## Regeln der Einwilligung

- **Pro Bucket und pro Dienst**: Die Zulassung der Konsole für einen Bucket lässt weder VM Instances noch die Konsole für einen anderen Bucket zu.
- **Der Zugriffstyp ändert sich nicht**: Das Erteilen oder Widerrufen einer Einwilligung ändert nie den Typ des Buckets (Public, Private oder Custom).
- **Die Adressen werden von Cloud Temple verwaltet**: Wenn Cloud Temple die Ausgangsadressen eines Dienstes ändert, aktualisiert es die Buckets, die ihn zugelassen haben, ohne Zutun Ihrerseits. Diese Adressen werden nie als Ihre eigenen Einträge gespeichert.
- **Jederzeit widerrufbar**: Der Widerruf entfernt die Adressen des Dienstes und, bei VM Instances, sein Leserecht. Ihre eigenen Adressen bleiben unverändert.
- **Nachverfolgt**: Jede Änderung, die eine Einwilligung erteilt oder widerruft, wird in der Aktivität der Änderung erfasst.

Je nach Zugriffstyp des Buckets:

| Zugriffstyp | Cloud-Temple-Konsole | VM Instances |
|---|---|---|
| **Private** | Einwilligung möglich | Einwilligung möglich |
| **Custom** | Einwilligung möglich | Einwilligung möglich |
| **Public** | Entfällt: Der Bucket wird nicht nach Adresse gefiltert | Einwilligung möglich (siehe unten) |

:::info[Warum eine Einwilligung für VM Instances bei einem Public-Bucket]
Der Typ Public hebt die Filterung nach IP-Adresse auf, gewährt allein aber kein Leserecht auf die Objekte. Bei einem Public-Bucket benötigt die Konsole keine Erlaubnis: Sie wurde nur durch die Adressfilterung blockiert. VM Instances dagegen liest Ihre Objekte mit seinem eigenen Dienstkonto, das keinerlei Rechte hat, solange Sie es nicht zugelassen haben: Unabhängig vom Zugriffstyp verleiht ihm erst die Einwilligung dieses Leserecht.
:::

Eine Änderung des Zugriffstyps eines Buckets wirkt sich wie folgt auf die Einwilligungen aus:

- **Private ↔ Custom**: Die Einwilligungen bleiben erhalten.
- **Zu Public**: Die Einwilligung für die Konsole wird widerrufen; die Einwilligung für VM Instances bleibt erhalten, und seine Adressen kehren zurück, wenn der Bucket wieder auf Private oder Custom gestellt wird.
- **Zu Private**: Ihre eigenen Einträge (Adressen und Beschreibungen) werden durch die öffentlichen IP-Adressen Ihres Tenants ersetzt; die Einwilligungen bleiben erhalten.

## In der Cloud-Temple-Konsole

Wenn eine Funktion der Konsole einen Zugriff benötigt, den der Bucket ablehnt, zeigt die Konsole eine Meldung an, die anbietet, den betreffenden Dienst zuzulassen: die Cloud-Temple-Konsole zum Durchsuchen der Dateien, VM Instances zum Importieren eines Datenträgers. Nach der Bestätigung ist der Zugriff in wenigen Augenblicken wirksam.

Um eine Einwilligung anzuzeigen oder zu widerrufen, öffnen Sie den Reiter **Bucket settings** des Buckets, Abschnitt **Cloud Temple access**. In der Liste der zugelassenen Adressen eines Custom-Buckets sind die von Cloud Temple verwalteten Adressen gesondert gruppiert: Das Löschen der Adressen eines Dienstes widerruft die diesem Dienst erteilte Einwilligung.

Nur ein Benutzer mit der Berechtigung `object-storage_write` kann eine Einwilligung erteilen oder widerrufen.

## Über die API

Die Beispiele verwenden ein Zugriffstoken, das wie in der [API-Dokumentation der Konsole](../../../console/api.md) beschrieben bezogen wird.

### Felder der Einwilligung

Zwei boolesche Felder tragen die Einwilligung, bei der Erstellung eines Buckets (`POST /v1/buckets`) und bei der Aktualisierung seiner Zugriffe (`PUT /v1/buckets/{bucket}/whitelist`):

| Feld | Dienst | Zulässige Zugriffstypen |
|---|---|---|
| `consoleAccess` | Cloud-Temple-Konsole | `private`, `custom` |
| `vmiAccess` | VM Instances | `private`, `custom`, `public` |

`true` erteilt die Einwilligung, `false` widerruft sie. Das Feld `accessType` ist bei der Aktualisierung Pflicht: Senden Sie den aktuellen Typ des Buckets erneut, um ihn nicht zu ändern.

### Einen Bucket mit einer Einwilligung erstellen

```bash
curl -s -X POST 'https://shiva.cloud-temple.com/api/storage/object/v1/buckets' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"name": "my-bucket", "accessType": "private", "consoleAccess": true, "vmiAccess": true}'
```

Bei einem `custom`-Bucket, der mit einer Einwilligung, aber ohne `ipWhiteList` erstellt wird, sind Ihre eigenen Einträge die öffentlichen IP-Präfixe Ihres Tenants.

### Eine Einwilligung erteilen oder widerrufen

Der Konsole den Zugriff auf einen Custom-Bucket erteilen, ohne Ihre eigenen Adressen zu ändern:

```bash
curl -s -X PUT 'https://shiva.cloud-temple.com/api/storage/object/v1/buckets/my-bucket/whitelist' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"accessType": "custom", "consoleAccess": true}'
```

Den Zugriff von VM Instances auf einen Private-Bucket widerrufen:

```bash
curl -s -X PUT 'https://shiva.cloud-temple.com/api/storage/object/v1/buckets/my-bucket/whitelist' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"accessType": "private", "vmiAccess": false}'
```

Für beide Anfragen liefert die Antwort `201` im Header `Location` die Kennung der Aktivität, die die Änderung verfolgt.

### Was über eine Einwilligung entscheidet

Bei `PUT /v1/buckets/{bucket}/whitelist` wird die Einwilligung jedes Dienstes in dieser Reihenfolge entschieden:

1. **Das gesendete Feld** (`consoleAccess`, `vmiAccess`): `true` erteilt, `false` widerruft.
2. **Andernfalls die gesendete Liste** (`ipWhiteList`, Custom-Bucket): Die Einwilligung wird erteilt, wenn die Liste eine Adresse des Dienstes enthält, andernfalls widerrufen.
3. **Andernfalls bleibt die bereits gespeicherte Einwilligung** erhalten.

:::caution[Die Liste eines Custom-Buckets ersetzen]
`ipWhiteList` ersetzt die gesamte Liste. Wenn Sie sie ohne `consoleAccess` und `vmiAccess` und ohne die Adressen eines zugelassenen Dienstes senden, wird die Einwilligung dieses Dienstes **widerrufen**. Um Ihre Adressen zu ändern, ohne die Einwilligungen zu berühren, senden Sie die Felder `consoleAccess` und `vmiAccess` mit ihrem aktuellen Wert, oder senden Sie die vollständige Liste erneut, die Sie mit `GET /v1/buckets/{bucket}/whitelist?includeDescriptions=true` gelesen haben.
:::

Enthielt ein Custom-Bucket bereits die Adressen eines Cloud-Temple-Dienstes, bevor es die Einwilligung gab, gilt dieser Zugriff als zugelassen und bleibt erhalten.

### Den Stand der Einwilligungen lesen

`GET /v1/buckets/{bucket}` liefert die Felder `consoleAccess` und `vmiAccess` des Buckets.

`GET /v1/buckets/{bucket}/whitelist?includeDescriptions=true` liefert jede zugelassene Adresse mit ihrer Herkunft im Feld `source`:

| `source` | Herkunft |
|---|---|
| `client` | Bei einem Custom-Bucket eine von Ihnen hinzugefügte Adresse; bei einem Private-Bucket eine öffentliche IP-Adresse Ihres Tenants |
| `client-vpc` | Eine öffentliche IP-Adresse einer Ihrer VPCs (Internet-Gateway oder Floating IP) |
| `cloudtemple-console` | Eine Ausgangsadresse der Cloud-Temple-Konsole, vorhanden mit Ihrer Einwilligung |
| `cloudtemple-vmi` | Eine Ausgangsadresse von VM Instances, vorhanden mit Ihrer Einwilligung |

Ohne den Parameter `includeDescriptions=true` liefert derselbe Endpunkt ein einfaches Array von Adressen ohne Herkunft: Die Adressen von Cloud Temple sind darin ebenfalls enthalten.

## Mit Terraform

Der Terraform-Provider von Cloud Temple verwaltet die Einwilligung nicht. Die obigen Regeln gelten für die Anfragen, die er sendet: Wenn er die Liste `whitelist` eines Custom-Buckets aktualisiert, wird eine Einwilligung widerrufen, wenn die Liste die Adressen des Dienstes nicht enthält. Um sie zu behalten, fügen Sie `whitelist` die `cidr`-Werte hinzu, die die API mit der Quelle `cloudtemple-console` oder `cloudtemple-vmi` liefert.
