---
title: Configurer le checksum des outils AWS
---

Depuis la version **2.23.0**, AWS CLI calcule par défaut, à chaque envoi, un checksum `CRC64NVME`. Le Stockage Objet prend en charge les algorithmes `CRC32`, `CRC32C`, `SHA1` et `SHA256`, mais pas `CRC64NVME` : la requête est alors refusée.

Les outils suivants calculent par défaut un checksum accepté par le service et ne demandent aucun réglage :

| Outil | Versions constatées |
|---|---|
| SDK Python Boto3 | 1.37, 1.44 |
| Rclone | 1.60, 1.76 |
| Terraform, fournisseur AWS (`hashicorp/aws`) | 6.75 |

D'autres outils fondés sur un SDK AWS peuvent, selon leur version, se comporter comme AWS CLI.

Cette page décrit les deux réglages qui évitent cette erreur, leurs différences, et leur syntaxe selon l'outil.

## Symptômes

L'envoi d'un objet, la synchronisation d'un dossier, une suppression groupée ou l'écriture d'une règle de cycle de vie échoue avec l'une de ces erreurs :

```
An error occurred (InvalidRequest) when calling the PutObject operation: The algorithm type you specified in x-amz-checksum- header is invalid.
An error occurred (InvalidRequest) when calling the CreateMultipartUpload operation: Checksum algorithm provided is unsupported. Please try again with any of the valid types: [CRC32, CRC32C, SHA1, SHA256]
```

Les lectures, copies et suppressions d'objets individuels ne sont pas concernées.

## Les deux réglages

| Réglage | Portée | Effet |
|---|---|---|
| **Choisir l'algorithme** : `--checksum-algorithm CRC32` (ou `CRC32C`, `SHA1`, `SHA256`) | La commande ou l'appel où il figure | Un checksum pris en charge est calculé et vérifié par le service : l'intégrité de l'envoi reste contrôlée. Le réglage est à ajouter à chaque commande d'envoi. |
| **Ne calculer que si nécessaire** : `AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED` | Toutes les commandes du shell ou du profil | Aucun checksum n'est calculé quand l'opération ne l'exige pas. Les commandes restent inchangées, ce qui convient aux outils dont vous ne maîtrisez pas les options, mais l'envoi ne bénéficie plus de ce contrôle d'intégrité. |

Il est recommandé de choisir l'algorithme quand vous pouvez modifier les commandes ou le code. Les deux réglages peuvent être combinés.

:::caution[Opérations qui exigent un checksum]
`WHEN_REQUIRED` ne s'applique pas aux opérations pour lesquelles un checksum est obligatoire, comme la suppression groupée (`aws s3api delete-objects`) ou l'écriture d'une règle de cycle de vie (`aws s3api put-bucket-lifecycle-configuration`) : l'outil calcule alors son algorithme par défaut, et la requête est refusée. Pour ces opérations, choisissez l'algorithme explicitement.
:::

## Syntaxe par outil

### AWS CLI

Choisir l'algorithme, commande par commande :

```bash
aws s3 cp fichier.dat s3://VOTRE_BUCKET/ --checksum-algorithm CRC32 \
  --endpoint-url https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com

aws s3 sync ./dossier s3://VOTRE_BUCKET/dossier/ --checksum-algorithm CRC32 \
  --endpoint-url https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com

aws s3api delete-objects --bucket VOTRE_BUCKET --delete file://objets.json \
  --checksum-algorithm CRC32 \
  --endpoint-url https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
```

Ne calculer que si nécessaire, pour le shell courant :

```bash
export AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED
```

ou de façon permanente, dans le profil de `~/.aws/config` :

```ini
[default]
request_checksum_calculation = when_required
```

### SDK Python (Boto3)

Avec sa configuration par défaut, Boto3 n'est pas concerné. Si vous souhaitez fixer l'algorithme, appel par appel :

```python
s3.put_object(Bucket="VOTRE_BUCKET", Key="fichier.dat", Body=data, ChecksumAlgorithm="CRC32")
s3.upload_file("fichier.dat", "VOTRE_BUCKET", "fichier.dat", ExtraArgs={"ChecksumAlgorithm": "CRC32"})
s3.delete_objects(Bucket="VOTRE_BUCKET", Delete={"Objects": [{"Key": "fichier.dat"}]}, ChecksumAlgorithm="CRC32")
```

Ou ne calculer de checksum que si l'opération l'exige, pour tout le client :

```python
from botocore.config import Config

s3 = boto3.client(
    "s3",
    endpoint_url="https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com",
    config=Config(request_checksum_calculation="when_required"),
)
```

### Autres outils fondés sur un SDK AWS

Si un outil produit les erreurs décrites plus haut sans permettre de choisir l'algorithme, définissez la variable d'environnement avant de le lancer :

```bash
export AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED
```

Cette variable est reconnue par les SDK AWS qui calculent un checksum par défaut ; elle reste sans effet sur les opérations à checksum obligatoire.
