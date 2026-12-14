---
title: Chiffrer vos objets avec votre propre clé (SSE-C)
---

Le **SSE-C** (*Server-Side Encryption with Customer-provided keys*) permet de chiffrer un objet avec une clé que vous fournissez à chaque requête. Le stockage objet chiffre l'objet à l'écriture et le déchiffre à la lecture, mais ne vous rend jamais la clé : sans elle, l'objet ne peut plus être lu.

Cette page décrit comment générer une clé, puis écrire, lire, copier, partager et supprimer des objets chiffrés en SSE-C avec AWS CLI.

## Principe

- **Aucune activation n'est nécessaire** : le SSE-C se choisit objet par objet, en ajoutant la clé aux requêtes.
- La clé est une valeur de **256 bits** (algorithme `AES256`), transmise dans les en-têtes de chaque requête, toujours en HTTPS.
- La clé est exigée pour **lire** l'objet, lire ses métadonnées (`HEAD`) et le **copier**. Elle n'est pas exigée pour le **supprimer** ni pour le lister.
- Le SSE-C s'ajoute aux autres protections du bucket : adresses IP autorisées, droits du compte de stockage et chiffrement au repos du *namespace*.

:::danger[Clé perdue, données perdues]
La gestion de la clé est entièrement à votre charge. Une clé perdue ne peut être ni récupérée ni régénérée par le support : les objets chiffrés avec elle sont définitivement illisibles. Ils restent supprimables, ce qui libère l'espace occupé.
:::

## Prérequis

- AWS CLI v2 configuré avec les clés d'un compte de stockage disposant des droits nécessaires sur le bucket.

Les exemples ci-dessous utilisent l'endpoint `https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com` :

```bash
ENDPOINT=https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
```

## Générer et conserver une clé

```bash
# Clé aléatoire de 256 bits, lisible par vous seul
openssl rand -out ma-cle.bin 32
chmod 600 ma-cle.bin
```

Il est recommandé de conserver la clé dans un coffre-fort de secrets ou un gestionnaire de clés, et de noter quels objets elle protège. Le stockage objet ne fournit aucun moyen de retrouver la clé utilisée pour un objet.

## Envoyer un objet

```bash
aws s3 cp fichier.dat s3://VOTRE_BUCKET/fichier.dat \
  --sse-c AES256 --sse-c-key fileb://ma-cle.bin \
  --checksum-algorithm CRC32 \
  --endpoint-url $ENDPOINT
```

La même commande fonctionne pour les fichiers volumineux, envoyés automatiquement en plusieurs parties (*multipart upload*).

Pour vérifier que l'objet est chiffré avec votre clé :

```bash
aws s3api head-object --bucket VOTRE_BUCKET --key fichier.dat \
  --sse-customer-algorithm AES256 --sse-customer-key fileb://ma-cle.bin \
  --endpoint-url $ENDPOINT
```

La réponse contient `"SSECustomerAlgorithm": "AES256"`.

Avec AWS CLI 2.23.0 ou plus récent, l'option `--checksum-algorithm CRC32` est nécessaire : sans elle, le service refuse l'envoi. Les autres réglages possibles sont décrits dans [Configurer le checksum des outils AWS](./checksum-aws.md).

## Lire un objet

```bash
aws s3 cp s3://VOTRE_BUCKET/fichier.dat ./fichier.dat \
  --sse-c AES256 --sse-c-key fileb://ma-cle.bin \
  --endpoint-url $ENDPOINT
```

La lecture d'une partie de l'objet (*range*) fonctionne de la même façon, par exemple pour le premier mégaoctet :

```bash
aws s3api get-object --bucket VOTRE_BUCKET --key fichier.dat \
  --range bytes=0-1048575 \
  --sse-customer-algorithm AES256 --sse-customer-key fileb://ma-cle.bin \
  --endpoint-url $ENDPOINT extrait.dat
```

Sans la clé, ou avec une autre clé, la lecture est refusée et aucun fichier n'est écrit.

## Copier un objet ou changer de clé

Une copie exige la clé de l'objet source (`--sse-c-copy-source-key`) et, si la copie doit rester chiffrée en SSE-C, la clé de destination (`--sse-c-key`). Les deux clés peuvent être différentes, ce qui permet de **changer la clé** d'un objet en le copiant sur lui-même :

```bash
aws s3 cp s3://VOTRE_BUCKET/fichier.dat s3://VOTRE_BUCKET/fichier.dat \
  --sse-c-copy-source AES256 --sse-c-copy-source-key fileb://ancienne-cle.bin \
  --sse-c AES256 --sse-c-key fileb://nouvelle-cle.bin \
  --copy-props metadata-directive \
  --endpoint-url $ENDPOINT
```

:::caution[Points d'attention]
- Pour une copie de plus de 8 Mo, l'option `--copy-props metadata-directive` est nécessaire : sans elle, la commande échoue avec l'erreur `'TagSet'`. Elle conserve les métadonnées de l'objet, mais pas ses étiquettes (*tags*).
- Sur un bucket versionné, la copie crée une nouvelle version : les versions précédentes restent chiffrées avec l'ancienne clé, jusqu'à leur suppression.
- Une copie sans `--sse-c` n'est plus chiffrée en SSE-C : elle n'est plus protégée que par le chiffrement au repos du *namespace*.
:::

## Partager un objet par URL pré-signée

Une URL pré-signée d'objet SSE-C ne contient pas la clé : la personne qui l'utilise doit envoyer la clé dans trois en-têtes, qui font partie de la signature. Une telle URL n'est donc pas utilisable telle quelle dans un navigateur, et la partager revient à partager la clé.

Générer l'URL avec le SDK Python (Boto3), qui ajoute les en-têtes SSE-C à la signature. La signature SigV4 est imposée : avec la région `us-east-1`, Boto3 signerait sinon l'URL en SigV2, déconseillée.

```python
import boto3
from botocore.config import Config

s3 = boto3.client(
    "s3",
    endpoint_url="https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com",
    config=Config(signature_version="s3v4"),
)
with open("ma-cle.bin", "rb") as f:
    cle = f.read()

url = s3.generate_presigned_url(
    "get_object",
    Params={
        "Bucket": "VOTRE_BUCKET",
        "Key": "fichier.dat",
        "SSECustomerAlgorithm": "AES256",
        "SSECustomerKey": cle,
    },
    ExpiresIn=3600,
)
print(url)
```

Télécharger l'objet avec cette URL, en envoyant la clé encodée en base64 et son empreinte MD5 :

```bash
curl -o fichier.dat \
  -H 'x-amz-server-side-encryption-customer-algorithm: AES256' \
  -H "x-amz-server-side-encryption-customer-key: $(openssl base64 -A -in ma-cle.bin)" \
  -H "x-amz-server-side-encryption-customer-key-MD5: $(openssl dgst -md5 -binary ma-cle.bin | base64)" \
  'URL_PRESIGNEE'
```

Sans ces en-têtes, la requête est refusée (`403 SignatureDoesNotMatch`).

## Supprimer un objet

La suppression ne demande pas la clé, y compris pour un objet dont la clé a été perdue :

```bash
aws s3api delete-object --bucket VOTRE_BUCKET --key fichier.dat \
  --endpoint-url $ENDPOINT
```

Sur un bucket versionné, cette commande ajoute un marqueur de suppression et conserve les versions existantes. Pour supprimer définitivement une version, précisez son identifiant :

```bash
aws s3api list-object-versions --bucket VOTRE_BUCKET --prefix fichier.dat \
  --endpoint-url $ENDPOINT

aws s3api delete-object --bucket VOTRE_BUCKET --key fichier.dat \
  --version-id VERSION_ID --endpoint-url $ENDPOINT
```

## Erreurs courantes

| Symptôme | Cause | Action |
|---|---|---|
| `aws s3 cp` : `An error occurred (400) when calling the HeadObject operation: Bad Request` | Clé absente ou différente de celle utilisée à l'écriture | Fournir la bonne clé avec `--sse-c AES256 --sse-c-key` |
| `aws s3api get-object` : `Invalid or no customer provided encryption key` | Clé absente ou différente de celle utilisée à l'écriture | Fournir la bonne clé avec `--sse-customer-algorithm AES256 --sse-customer-key` |
| Envoi : `InvalidRequest` avec `The algorithm type you specified in x-amz-checksum- header is invalid` ou `Checksum algorithm provided is unsupported` | Algorithme de checksum par défaut (`CRC64NVME`) des versions récentes d'AWS CLI non pris en charge | Ajouter `--checksum-algorithm CRC32` (voir [Configurer le checksum des outils AWS](./checksum-aws.md)) |
| Copie de plus de 8 Mo : `copy failed: ... 'TagSet'` | `aws s3 cp` tente de copier les étiquettes de l'objet | Ajouter `--copy-props metadata-directive` |
| URL pré-signée : `403 SignatureDoesNotMatch` | Les en-têtes SSE-C n'ont pas été envoyés, ou ne correspondent pas à la clé utilisée pour signer | Envoyer les trois en-têtes `x-amz-server-side-encryption-customer-*` |
