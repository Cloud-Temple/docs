---
title: Einstiegsguide
---
import S3ListBucket from '@site/docs/storage/oss/images/S3_list_bucket.png'
import S3Accounts from '@site/docs/storage/oss/images/S3_accounts.png'
import S3CreateAccount from '@site/docs/storage/oss/images/S3_create_account.png'
import S3StorageKeys from '@site/docs/storage/oss/images/S3_storage_keys.png'
import S3Keyregen from '@site/docs/storage/oss/images/S3_keyregen.png'
import S3Create from '@site/docs/storage/oss/images/S3_create.png'
import S3CreatePopup_001 from '@site/docs/storage/oss/images/S3_create_popup_001.png'
import S3AccountAssign from '@site/docs/storage/oss/images/S3_account_assign.png'
import S3AccountAccess from '@site/docs/storage/oss/images/S3_account_access.png'
import S3Files from '@site/docs/storage/oss/images/S3_files.png'
import S3Params from '@site/docs/storage/oss/images/S3_params.png'
import S3Lifecycle from '@site/docs/storage/oss/images/S3_lifecycle.png'
import S3CreatePopup_002 from '@site/docs/storage/oss/images/S3_create_popup_002.png'
import S3Delete from '@site/docs/storage/oss/images/S3_delete.png'
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Cloud Temple Object Storage ist ein hochsicherer, SecNumCloud-zertifizierter Objektspeicherdienst, der auf dem Amazon S3-Protokoll basiert. Er ermöglicht Ihnen, alle Arten von Daten, einschließlich der sensibelsten, in Übereinstimmung mit den höchsten Sicherheitsanforderungen zu speichern. Sie können Ihren Speicher direkt über die Cloud Temple-Konsole verwalten und zahlreiche bestehende Bibliotheken oder CLI-Clients für eine programmgesteuerte Nutzung integrieren.

## Vor dem Start

<Tabs>
  <TabItem value="Console Cloud Temple" label="Cloud Temple-Konsole" default>

    Um die unten beschriebenen Aktionen durchzuführen, müssen Sie über Folgendes verfügen:

    *   Ein Cloud Temple-Konto, das mit der Konsole verbunden ist
    *   Den Status „Owner" oder IAM-Berechtigungen, die Ihnen erlauben, Aktionen auf dem Tenant der betreffenden Organisation durchzuführen.

  </TabItem>
  <TabItem value="MC CLI" label="MC CLI">
    ```bash
    ❯ mc alias set cloudtemple-fr1 https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com VOTRE_CLE_ACCES VOTRE_CLE_SECRETE
    Added `cloudtemple-fr1` successfully.
    ```
    - Ersetzen Sie `VOTRE_NAMESPACE` durch Ihren Namespace. Dieser Parameter ist in der Cloud Temple-Konsole in den Details eines Buckets verfügbar.
    - Ersetzen Sie `VOTRE_CLE_ACCES` und `VOTRE_CLE_SECRETE` durch die Ihres Speicherkontos.

  </TabItem>
  <TabItem value="AWS CLI" label="AWS CLI">

    Der AWS-Client wird über den Befehl `aws configure` konfiguriert. Sie müssen Ihre Zugangskeys und die Standardregion eingeben.
    ```bash
    ❯ aws configure
    AWS Access Key ID [None]: VOTRE_CLE_ACCES
    AWS Secret Access Key [None]: VOTRE_CLE_SECRETE
    Default region name [None]: fr1
    Default output format [None]: json
    ```
    Der Endpunkt Ihres Dienstes lautet: `https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com` (siehe [Endpunkte und Adressierungsstile](./concepts.md#endpunkte-und-adressierungsstile)). Geben Sie ihn bei jedem Befehl mit der Option `--endpoint-url` an, wie in den Beispielen auf dieser Seite.

    **Tipp:** Um den Endpunkt nicht jedes Mal eingeben zu müssen, können Sie ihn in einem dedizierten Profil der AWS-Konfigurationsdatei (`~/.aws/config`) definieren:
    ```ini
    [profile cloudtemple]
    region = fr1
    output = json
    endpoint_url = https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
    ```
    Verwenden Sie dieses Profil anschließend mit der Option `--profile cloudtemple` oder der Variablen `AWS_PROFILE=cloudtemple`.

  </TabItem>

</Tabs>

## Alle S3-Buckets Ihres Tenants auflisten

<Tabs>
  <TabItem value="Console Cloud Temple" label="Cloud Temple-Konsole" default>
    Sie können auf alle Ihre Buckets über das Menü „__Objektspeicher__" in der Cloud Temple-Konsole zugreifen:
    <img src={S3ListBucket} />
    Sie können alle auf Ihrem Tenant erstellten Konten, die für den Zugriff auf den S3-Dienst autorisiert sind, über den Tab „__Speicherkonten__" einsehen.
    <img src={S3Accounts} />
  </TabItem>
  <TabItem value="MC CLI" label="MC CLI">
    ```bash
    ❯ mc ls cloudtemple-fr1
    [2025-05-06 15:12:57 CEST]     13B demo01/
    [2025-06-30 15:29:56 CEST]      0B demo03/
    [2025-01-29 14:40:40 CET]      0B test/
    ```
  </TabItem>
  <TabItem value="AWS CLI" label="AWS CLI">
    ```bash
    ❯ aws s3 ls --endpoint-url https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
    2025-05-06 15:12:57 demo01
    2025-06-30 15:29:56 demo03
    2025-01-29 14:40:40 test
    ```
  </TabItem>

</Tabs>

## Einen S3-Bucket durchsuchen

<Tabs>
  <TabItem value="Console Cloud Temple" label="Cloud Temple-Konsole" default>
    Wenn Sie auf den Namen eines Buckets klicken, haben Sie zunächst Zugriff auf den Tab „__Dateien__", um dessen Inhalt anzuzeigen:
    <img src={S3Files} />
    Im Tab „__Einstellungen__" können Sie die Details der Informationen zu Ihrem S3-Bucket einsehen:
    <img src={S3Params} />

    Die **Löschschutzfunktion** konfiguriert eine Aufbewahrungsdauer auf Bucket-Ebene. Diese Einstellung ist vom S3 Object Lock-Sperren getrennt und plant keine automatische Löschung.

    Die Versionierung bewahrt frühere Versionen von Objekten. Um diese automatisch ablaufen zu lassen, konfigurieren Sie eine Lifecycle-Regel mit `NoncurrentVersionExpiration`. Die Frist dieser Regel beginnt, wenn die Version nicht mehr aktuell ist. Eine `Expiration`-Regel bezieht sich auf aktuelle Objekte.

    **Beispiel für eine Lifecycle-Richtlinie** (`lifecycle.json`):

    **Voraussetzungen**:

    - Das Speicherkonto „__globaler Zugangskey__" muss verwendet werden, da es die Berechtigungen „__s3:PutLifecycleConfiguration__" und „__s3:GetLifecycleConfiguration__" auf dem Bucket haben muss.

    ```json
    {
      "Rules": [
        {
          "ID": "DeleteOldObjects",
          "Prefix": "",
          "Status": "Enabled",
          "Expiration": {
            "Days": 30
          },
          "NoncurrentVersionExpiration": {
            "NoncurrentDays": 7
          }
        }
      ]
    }
    ```

    Wenn Sie AWS CLI verwenden:

    ```bash
    aws s3api put-bucket-lifecycle-configuration \
    --bucket <nom-du-bucket> \
    --lifecycle-configuration file://lifecycle.json \
    --checksum-algorithm CRC32 \
    --endpoint-url https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
    ```

    Die Option `--checksum-algorithm` ist ab AWS CLI 2.23.0 erforderlich: siehe [Prüfsummen der AWS-Tools konfigurieren](./tutorials/checksum-aws.md).
  </TabItem>
  <TabItem value="MC CLI" label="MC CLI">
    ```bash
    ❯ mc ls cloudtemple-fr1/demo-app/
    [2024-05-23 09:41:58 CEST] 8.9KiB README.md
    [2024-05-22 09:56:04 CEST]     0B helloworld.txt
    ```
  </TabItem>

  <TabItem value="AWS CLI" label="AWS CLI">
    ```bash
    ❯ aws s3 ls s3://demo-app/ --endpoint-url https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
    2024-05-23 09:41:58      8923 README.md
    2024-05-22 09:56:04         0 helloworld.txt
    ```
  </TabItem>

</Tabs>

## Eine Datei in einen Bucket schreiben (Upload)

<Tabs>
  <TabItem value="MC CLI" label="MC CLI" default>
    ```bash
    ❯ mc cp ./version.txt cloudtemple-fr1/demo-app/
    `./version.txt` -> `cloudtemple-fr1/demo-app/version.txt`
    ```
  </TabItem>

  <TabItem value="AWS CLI" label="AWS CLI">
    ```bash
    ❯ aws s3 cp ./version.txt s3://demo-app/version.txt --checksum-algorithm CRC32 --endpoint-url https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
    upload: ./version.txt to s3://demo-app/version.txt
    ```
  </TabItem>

</Tabs>

## Eine Datei aus einem Bucket herunterladen

<Tabs>
  <TabItem value="MC CLI" label="MC CLI" default>
    ```bash
    ❯ mc cp cloudtemple-fr1/demo-app/app.tar.gz .
    `cloudtemple-fr1/demo-app/app.tar.gz` -> `./app.tar.gz`
    ```
  </TabItem>

  <TabItem value="AWS CLI" label="AWS CLI">
    ```bash
    ❯ aws s3 cp s3://demo-app/app.tar.gz . --endpoint-url https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
    download: s3://demo-app/app.tar.gz to ./app.tar.gz
    ```
  </TabItem>

</Tabs>

## Eine Datei aus einem Bucket löschen

<Tabs>
  <TabItem value="MC CLI" label="MC CLI" default>
    ```bash
    ❯ mc rm cloudtemple-fr1/demo-app/version.txt
    Removed `cloudtemple-fr1/demo-app/version.txt`.
    ```
  </TabItem>

  <TabItem value="AWS CLI" label="AWS CLI">
    ```bash
    ❯ aws s3 rm s3://demo-app/version.txt --endpoint-url https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
    delete: s3://demo-app/version.txt
    ```
  </TabItem>

</Tabs>

## Erstellen eines neuen Speicherkontos

<Tabs>
  <TabItem value="Console Cloud Temple" label="Cloud Temple-Konsole" default>
    Die Erstellung eines Speicherkontos auf Ihrem Tenant erfolgt durch Klicken auf die Schaltfläche „__Neues Speicherkonto__" oben rechts im Tab „__Speicherkonten__":
    <img src={S3CreateAccount} />
    Die Plattform zeigt Ihnen anschließend den Zugangskey und den geheimen Key Ihres Buckets an:
    <img src={S3StorageKeys} />
    __ACHTUNG:__ Der geheime Key und der Zugangskey werden nur einmal angezeigt. Nach diesem ersten Erscheinen ist es unmöglich, den geheimen Key erneut einzusehen. Es ist daher unerlässlich, diese Informationen sofort aufzuzeichnen; andernfalls müssen Sie ein neues Key-Paar generieren.
    Die Regeneration erfolgt über die Optionen des Keys durch Auswahl der Option „Zugangskey zurücksetzen".
    <img src={S3Keyregen} />
  </TabItem>
  <TabItem value="AWS CLI" label="AWS CLI">
    Die Erstellung von Speicherkonten ist eine plattformspezifische Operation von Cloud Temple und muss über die Konsole durchgeführt werden, wie im ersten Tab beschrieben.
  </TabItem>
  <TabItem value="MC CLI" label="MC CLI">
    Die Erstellung von Speicherkonten ist eine plattformspezifische Operation von Cloud Temple und muss über die Konsole durchgeführt werden.
  </TabItem>
</Tabs>

## Erstellen eines S3-Buckets

<Tabs>
  <TabItem value="Console Cloud Temple" label="Cloud Temple-Konsole" default>
    Die Erstellung eines neuen Buckets erfolgt durch Klicken auf die Schaltfläche „__Neuer Bucket__" oben rechts auf dem Bildschirm:
    <img src={S3Create} />
    Es wird ein Fenster angezeigt, in dem Sie Folgendes eingeben müssen:
    1. Die **Region** für die Erstellung Ihres Buckets,
    2. Der **Typ** des Buckets, vorbefüllt: „Performance Object Storage S3 API", der derzeit einzige verfügbare Typ,
    3. Der **Name** Ihres Buckets (er muss eindeutig sein).
    <img src={S3CreatePopup_001} />
  </TabItem>
  <TabItem value="AWS CLI" label="AWS CLI">
    ```bash
    ❯ aws s3 mb s3://nouveau-bucket --endpoint-url https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
    make_bucket: nouveau-bucket
    ```
  </TabItem>
  <TabItem value="MC CLI" label="MC CLI">
    ```bash
    ❯ mc mb cloudtemple-fr1/nouveau-bucket
    Bucket `cloudtemple-fr1/nouveau-bucket` created successfully.
    ```
  </TabItem>
</Tabs>

## Löschen eines S3-Buckets

<Tabs>
  <TabItem value="Console Cloud Temple" label="Cloud Temple-Konsole" default>
    Das Löschen eines Buckets erfolgt in den mit dem Bucket verknüpften Aktionen durch Auswahl der Option „__Löschen__".
    <img src={S3Delete} />
    _**ACHTUNG: Die Löschung ist endgültig und es gibt keine Möglichkeit, die Daten wiederherzustellen.**_
  </TabItem>
  <TabItem value="AWS CLI" label="AWS CLI">
    ```bash
    ❯ aws s3 rb s3://nouveau-bucket --endpoint-url https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
    remove_bucket: nouveau-bucket
    ```
  </TabItem>
  <TabItem value="MC CLI" label="MC CLI">
    ```bash
    ❯ mc rb cloudtemple-fr1/nouveau-bucket
    Removed `cloudtemple-fr1/nouveau-bucket` successfully.
    ```
  </TabItem>
</Tabs>

## Verwaltung der Zugriffspolitiken

<Tabs>
  <TabItem value="Console Cloud Temple" label="Cloud Temple-Konsole" default>
    Die Zuordnung von Konten zu Buckets und die Konfiguration der Zugriffsbeschränkungen werden im Tab „__Richtlinien__" des Buckets vorgenommen.
    <img src={S3AccountAssign} />
    Diese Oberfläche ermöglicht es Ihnen, dem Speicherkonto den Zugriff auf den Bucket gemäß vier vordefinierten Rollen zu gewähren (read_only, read_write, write_only, maintainer).

    Die Rolle `write_only` erlaubt das Schreiben von Objekten (`s3:PutObject`), das Löschen von Objekten (`s3:DeleteObject`) und das Löschen von Versionen (`s3:DeleteObjectVersion`), vorbehaltlich der auf den Bucket und das Objekt anwendbaren Schutzmaßnahmen und Richtlinien.
  </TabItem>
  <TabItem value="AWS CLI" label="AWS CLI">
    Die detaillierte Verwaltung der Zugriffspolitiken über den AWS-Client (`put-bucket-policy`) ist eine fortgeschrittene Operation. Für die meisten Anwendungsfälle empfehlen wir, die Cloud Temple-Konsole für eine vereinfachte und sichere Konfiguration zu verwenden.
  </TabItem>
  <TabItem value="MC CLI" label="MC CLI">
    Die detaillierte Verwaltung der Zugriffspolitiken über den `mc`-Client (`policy` commands) ist eine fortgeschrittene Operation. Für die meisten Anwendungsfälle empfehlen wir, die Cloud Temple-Konsole für eine vereinfachte und sichere Konfiguration zu verwenden.
  </TabItem>
</Tabs>
