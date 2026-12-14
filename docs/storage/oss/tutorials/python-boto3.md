---
title: Utiliser le SDK Python (Boto3)
---

Boto3 est le kit de développement logiciel (SDK) AWS pour Python. Il vous permet de créer, configurer et gérer les services compatibles S3, comme le stockage objet Cloud Temple, directement depuis vos applications Python.

## Installation

L'installation de la bibliothèque se fait simplement via pip, le gestionnaire de paquets Python :

```bash
pip install boto3
```

## Configuration du client Boto3

Pour interagir avec le service, vous devez initialiser un client Boto3 en lui fournissant vos informations d'identification et le point de terminaison (endpoint) spécifique à Cloud Temple.

```python
import boto3

# Vos informations d'identification
access_key = 'VOTRE_CLE_ACCES'
secret_key = 'VOTRE_CLE_SECRETE'
endpoint_url = 'https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com'
region = 'fr1'

# Nom du bucket pour les exemples
bucket_name = 'mon-bucket-test'
```

:::info[Région]
La région Cloud Temple (`fr1`) est celle qui figure dans l'URL de l'endpoint. Le paramètre `region_name` des outils AWS, lui, n'a pas d'effet sur le service : toute valeur est acceptée, y compris `us-east-1`, valeur par défaut de nombreux outils.
:::

### Créer le client

```python
s3 = boto3.client(
    "s3",
    aws_access_key_id=access_key,
    aws_secret_access_key=secret_key,
    endpoint_url=endpoint_url,
    region_name=region,
)
```

La configuration par défaut de Boto3, qui signe les requêtes en **SigV4**, convient à toutes les opérations décrites sur cette page. Les exemples suivants supposent que ce client `s3` et les variables ci-dessus sont définis.

:::caution[Signature SigV2]
La signature SigV2 (`signature_version='s3'`) est obsolète et déconseillée. Avec elle, de nombreuses requêtes adressées au bucket échouent avec l'erreur `SignatureDoesNotMatch` (listage, suppression groupée, lecture de la configuration du bucket), en *path-style* comme, pour certaines, en *virtual-hosted*. Utilisez la signature SigV4, configuration par défaut de Boto3.
:::

## 1. Lister les fichiers d'un bucket S3

Pour lister tous les objets d'un bucket, vous pouvez utiliser un `paginator`. C'est la méthode la plus robuste pour parcourir un grand nombre d'objets sans risquer de dépasser les limites de réponse de l'API.

```python
paginator = s3.get_paginator("list_objects_v2")

for page in paginator.paginate(Bucket=bucket_name):
    for obj in page.get("Contents", []):
        print(f"{obj['Key']} - {obj['Size']} octets")
```

## 2. Téléverser un objet (Upload)

La méthode `put_object` permet de téléverser des données vers un bucket. Elle est particulièrement utile lorsque les données sont générées ou manipulées en mémoire.

```python
import json

json_file = {
    "id": 12345,
    "nom": "Dupont",
    "prenom": "Claire",
    "email": "claire.dupont@example.com",
    "actif": True,
    "date_creation": "2024-10-15T08:30:00Z",
}

key = "users/dupont_claire.json"

# Conversion en chaîne JSON puis en bytes
body_bytes = json.dumps(json_file, indent=2).encode("utf-8")

result = s3.put_object(
    Bucket=bucket_name,
    Key=key,
    Body=body_bytes,
    ContentType="application/json",
)
print(f"Upload réussi : {result['ResponseMetadata']['HTTPStatusCode']}")
```

Pour un fichier présent sur disque, la méthode `upload_file` découpe automatiquement les fichiers volumineux en plusieurs parties (*multipart upload*) :

```python
s3.upload_file("archive.tar.gz", bucket_name, "sauvegardes/archive.tar.gz")
```

### Définir les permissions (ACL) lors du téléversement

Vous pouvez spécifier les permissions d'accès (ACL) directement lors de l'appel à `put_object` :

```python
result = s3.put_object(
    Bucket=bucket_name,
    Key=key,
    Body=body_bytes,
    ContentType="application/json",
    ACL="public-read",  # Rendre l'objet lisible publiquement
)
```

## 3. Lire un objet (Download)

Pour récupérer le contenu d'un objet, utilisez la méthode `get_object`. Elle retourne un objet de type `StreamingBody` que vous pouvez lire pour obtenir les données brutes.

```python
response = s3.get_object(Bucket=bucket_name, Key="users/dupont_claire.json")
content = response["Body"].read().decode("utf-8")
print(content)
```

## 4. Supprimer un objet

La méthode `delete_object` permet de supprimer définitivement un objet d'un bucket.

```python
key = "users/dupont_claire.json"
result = s3.delete_object(Bucket=bucket_name, Key=key)
print(f"Suppression : {result['ResponseMetadata']['HTTPStatusCode']}")
```

## 5. Rendre un objet public (Read All)

Si un objet existe déjà, vous pouvez modifier ses permissions pour le rendre publiquement lisible en utilisant la méthode `put_object_acl`.

:::danger[Attention]
Rendre un objet public signifie que n'importe qui disposant de l'URL peut y accéder. Utilisez cette option avec prudence et conformément à votre politique de sécurité.
:::

```python
key = "users/dupont_claire.json"
s3.put_object_acl(Bucket=bucket_name, Key=key, ACL="public-read")

public_url = f"{endpoint_url.rstrip('/')}/{bucket_name}/{key}"
print("URL publique :", public_url)
```

## Dépannage

Les messages d'erreur les plus fréquents sont recensés dans [Résoudre les erreurs courantes](./common-errors.md).

### Erreur `InvalidRequest` sur l'algorithme de checksum

Si un envoi ou une suppression groupée échoue avec `The algorithm type you specified in x-amz-checksum- header is invalid` ou `Checksum algorithm provided is unsupported`, la version de Boto3 utilisée calcule par défaut un checksum que le service ne prend pas en charge. Voir [Configurer le checksum des outils AWS](./checksum-aws.md).

### Erreur `SignatureDoesNotMatch`

Si vous obtenez cette erreur, vérifiez :

1. Que votre clé secrète (`aws_secret_access_key`) est correcte ; une clé d'accès inconnue produit l'erreur `InvalidAccessKeyId`
2. Que le client n'est pas configuré en signature SigV2 (`signature_version='s3'`)

### Erreur `NoSuchKey` sur une opération de bucket

Vérifiez que `endpoint_url` est l'URL de votre *namespace* (`https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com`), sans le nom du bucket. Voir [Points de terminaison et styles d'adressage](../concepts.md#points-de-terminaison-et-styles-dadressage).
