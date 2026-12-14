---
title: Guida di avvio rapido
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

Lo Storage di Oggetti Cloud Temple è un servizio di storage di oggetti altamente sicuro e qualificato SecNumCloud, basato sul protocollo Amazon S3. Consente di archiviare tutti i tipi di dati, inclusi quelli più sensibili, in conformità con i più elevati requisiti di sicurezza. È possibile gestire lo storage direttamente dalla console Cloud Temple e integrare numerose librerie esistenti o client CLI per un uso programmatico.

## Prima di iniziare

<Tabs>
  <TabItem value="Console Cloud Temple" label="Console Cloud Temple" default>

    Per eseguire le operazioni presentate di seguito, è necessario disporre di:

    *   Un account Cloud Temple connesso alla console
    *   Lo stato 'Owner' o le autorizzazioni IAM che consentono di eseguire operazioni sul tenant dell'organizzazione interessata.

  </TabItem>
  <TabItem value="MC CLI" label="MC CLI">
    ```bash
    ❯ mc alias set cloudtemple-fr1 https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com VOTRE_CLE_ACCES VOTRE_CLE_SECRETE
    Added `cloudtemple-fr1` successfully.
    ```
    - Sostituire `VOTRE_NAMESPACE` con il proprio namespace. Questo parametro è disponibile nella console Cloud Temple, nel dettaglio di un bucket.
    - Sostituire `VOTRE_CLE_ACCES` e `VOTRE_CLE_SECRETE` con quelle del proprio account di storage.

  </TabItem>
  <TabItem value="AWS CLI" label="AWS CLI">

    Il client AWS si configura tramite il comando `aws configure`. Sarà necessario inserire le proprie chiavi di accesso e la regione predefinita.
    ```bash
    ❯ aws configure
    AWS Access Key ID [None]: VOTRE_CLE_ACCES
    AWS Secret Access Key [None]: VOTRE_CLE_SECRETE
    Default region name [None]: fr1
    Default output format [None]: json
    ```
    Il punto di terminazione del proprio servizio è: `https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com` (vedere [Endpoint e stili di indirizzamento](./concepts.md#endpoint-e-stili-di-indirizzamento)). Specificarlo per ogni comando con l'opzione `--endpoint-url`, come negli esempi di questa pagina.

    **Suggerimento:** Per evitare di digitare l'endpoint ogni volta, è possibile definirlo in un profilo dedicato del file di configurazione AWS (`~/.aws/config`):
    ```ini
    [profile cloudtemple]
    region = fr1
    output = json
    endpoint_url = https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
    ```
    Utilizzare quindi questo profilo con l'opzione `--profile cloudtemple`, oppure con la variabile `AWS_PROFILE=cloudtemple`.

  </TabItem>

</Tabs>

## Elenicare tutti i bucket S3 del proprio tenant

<Tabs>
  <TabItem value="Console Cloud Temple" label="Console Cloud Temple" default>
    È possibile accedere a tutti i propri bucket tramite il menu '__Storage di Oggetti__' della console Cloud Temple:
    <img src={S3ListBucket} />
    È possibile visualizzare tutti gli account creati sul proprio tenant e autorizzati ad accedere al servizio S3 tramite la scheda '__Account di storage__'.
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

## Sfoglia un bucket S3

<Tabs>
  <TabItem value="Console Cloud Temple" label="Console Cloud Temple" default>
    Quando si fa clic sul nome di un bucket, si ha accesso in primo luogo alla scheda '__File__' per visualizzarne il contenuto:
    <img src={S3Files} />
    Nella scheda '__Parametri__' è possibile visualizzare il dettaglio delle informazioni del proprio bucket S3:
    <img src={S3Params} />

    La **Protezione dalla cancellazione** configura una durata di ritenzione a livello del bucket. Questa impostazione è distinta dal blocco S3 Object Lock e non programma alcuna cancellazione automatica.

    Il versioning conserva le versioni precedenti degli oggetti. Per farle scadere automaticamente, configurare una regola di ciclo di vita con `NoncurrentVersionExpiration`. Il ritardo di questa regola inizia quando la versione diventa non corrente. Una regola `Expiration` si applica agli oggetti correnti.

    **Esempio di policy di ciclo di vita** (`lifecycle.json`):

    **Prerequisiti**:

    - l'account di storage '__chiave di accesso globale__' deve essere utilizzato poiché deve avere i diritti '__s3:PutLifecycleConfiguration__' e '__s3:GetLifecycleConfiguration__' sul bucket.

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

    Se si utilizza AWS CLI:

    ```bash
    aws s3api put-bucket-lifecycle-configuration \
    --bucket <nom-du-bucket> \
    --lifecycle-configuration file://lifecycle.json \
    --checksum-algorithm CRC32 \
    --endpoint-url https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
    ```

    L'opzione `--checksum-algorithm` è necessaria a partire da AWS CLI 2.23.0: vedere [Configurare il checksum degli strumenti AWS](./tutorials/checksum-aws.md).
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

## Scrivere un file in un bucket (upload)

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

## Scaricare un file da un bucket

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

## Eliminare un file da un bucket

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

## Creazione di un nuovo account di storage

<Tabs>
  <TabItem value="Console Cloud Temple" label="Console Cloud Temple" default>
    La creazione di un account di storage sul proprio tenant si effettua premendo il pulsante '__Nuovo account di storage__' in alto a destra, nella scheda '__Account di storage__':
    <img src={S3CreateAccount} />
    La piattaforma fornisce quindi la chiave di accesso e la chiave segreta del proprio bucket:
    <img src={S3StorageKeys} />
    __ATTENZIONE:__ Le chiavi segreta e di accesso vengono presentate una sola volta. Dopo questa prima apparizione, diventa impossibile consultare nuovamente la chiave segreta. È quindi essenziale annotare immediatamente queste informazioni; in caso contrario, sarà necessario generare una nuova coppia di chiavi.
    La rigenerazione si effettua a livello delle opzioni delle chiavi scegliendo l'opzione "Reimposta chiave di accesso".
    <img src={S3Keyregen} />
  </TabItem>
  <TabItem value="AWS CLI" label="AWS CLI">
    La creazione di account di storage è un'operazione specifica della piattaforma Cloud Temple e deve essere eseguita tramite la console, come descritto nella prima scheda.
  </TabItem>
  <TabItem value="MC CLI" label="MC CLI">
    La creazione di account di storage è un'operazione specifica della piattaforma Cloud Temple e deve essere eseguita tramite la console.
  </TabItem>
</Tabs>

## Creazione di un bucket S3

<Tabs>
  <TabItem value="Console Cloud Temple" label="Console Cloud Temple" default>
    La creazione di un nuovo bucket si effettua facendo clic sul pulsante '__Nuovo bucket__' in alto a destra dello schermo:
    <img src={S3Create} />
    Viene quindi visualizzata una finestra in cui è necessario inserire:
    1. La **regione** di creazione del proprio bucket,
    2. Il **tipo** di bucket, precompilato: « Performance Object Storage S3 API », unico tipo disponibile al momento,
    3. Il **nome** del proprio bucket (deve essere univoco).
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

## Cancellazione di un bucket S3

<Tabs>
  <TabItem value="Console Cloud Temple" label="Console Cloud Temple" default>
    La cancellazione di un bucket si effettua nelle azioni associate al bucket scegliendo l'opzione __'Elimina'__.
    <img src={S3Delete} />
    _**ATTENZIONE: La cancellazione è definitiva e non esiste alcun modo per recuperare i dati.**_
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

## Gestione delle policy di accesso

<Tabs>
  <TabItem value="Console Cloud Temple" label="Console Cloud Temple" default>
    L'associazione degli account ai bucket e la configurazione delle restrizioni di accesso vengono effettuate nella scheda '__Policy__' del bucket.
    <img src={S3AccountAssign} />
    Questa interfaccia consente di concedere l'accesso dell'account di storage al bucket secondo quattro ruoli predefiniti (read_only, read_write, write_only, maintainer).

    Il ruolo `write_only` autorizza la scrittura di oggetti (`s3:PutObject`), la cancellazione di oggetti (`s3:DeleteObject`) e la cancellazione di versioni (`s3:DeleteObjectVersion`), subordinatamente alle protezioni e alle policy applicabili al bucket e all'oggetto.
  </TabItem>
  <TabItem value="AWS CLI" label="AWS CLI">
    La gestione dettagliata delle policy di accesso tramite il client AWS (`put-bucket-policy`) è un'operazione avanzata. Per la maggior parte dei casi d'uso, si consiglia di passare tramite la console Cloud Temple per una configurazione semplificata e sicura.
  </TabItem>
  <TabItem value="MC CLI" label="MC CLI">
    La gestione dettagliata delle policy di accesso tramite il client `mc` (`policy` commands) è un'operazione avanzata. Per la maggior parte dei casi d'uso, si consiglia di passare tramite la console Cloud Temple per una configurazione semplificata e sicura.
  </TabItem>
</Tabs>
