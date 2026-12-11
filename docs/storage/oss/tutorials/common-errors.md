---
title: Résoudre les erreurs courantes
---

Cette page recense les messages d'erreur les plus fréquents avec le Stockage Objet, leur cause et l'action à mener. Le détail de chaque sujet se trouve dans la page indiquée en dernière colonne.

## Erreurs de checksum

| Message | Cause | Action | Détail |
|---|---|---|---|
| `InvalidRequest` : `The algorithm type you specified in x-amz-checksum- header is invalid` | À partir de la version 2.23.0, AWS CLI calcule par défaut un checksum `CRC64NVME`, que le service ne prend pas en charge | Ajouter `--checksum-algorithm CRC32` à la commande | [Configurer le checksum des outils AWS](./checksum-aws.md) |
| `InvalidRequest` : `Checksum algorithm provided is unsupported. Please try again with any of the valid types: [CRC32, CRC32C, SHA1, SHA256]` | Même cause, sur un envoi en plusieurs parties (*multipart upload*) | Ajouter `--checksum-algorithm CRC32` à la commande | [Configurer le checksum des outils AWS](./checksum-aws.md) |
| `XAmzContentSHA256Mismatch` | L'outil envoie les données en flux, avec un checksum transmis en fin de requête, et le service refuse ce mode d'envoi | Définir `AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED` : l'outil envoie alors l'empreinte du contenu à la place | [Configurer le checksum des outils AWS](./checksum-aws.md) |

## Erreurs d'authentification et d'accès

| Message | Cause | Action | Détail |
|---|---|---|---|
| `InvalidAccessKeyId` | Clé d'accès inconnue | Vérifier la clé d'accès du compte de stockage | [Guide de démarrage](../quickstart.md) |
| `SignatureDoesNotMatch` | Clé secrète incorrecte | Vérifier la clé secrète du compte de stockage | [Guide de démarrage](../quickstart.md) |
| `SignatureDoesNotMatch` sur un listage, une suppression groupée ou la lecture de la configuration d'un bucket | Client configuré en signature SigV2 | Utiliser la signature SigV4, configuration par défaut des outils AWS | [Utiliser le SDK Python (Boto3)](./python-boto3.md) |
| `SignatureDoesNotMatch` sur une URL pré-signée d'opération de bucket (listage, par exemple) | URL générée par Boto3 avec la région `us-east-1`, qui la signe alors en SigV2 | Imposer SigV4 : `Config(signature_version="s3v4")` | [Points de terminaison et styles d'adressage](../concepts.md#points-de-terminaison-et-styles-dadressage) |
| `SignatureDoesNotMatch` sur une URL pré-signée d'objet chiffré avec votre propre clé | Les en-têtes SSE-C n'ont pas été envoyés | Envoyer les trois en-têtes `x-amz-server-side-encryption-customer-*` | [Chiffrer vos objets avec votre propre clé (SSE-C)](./sse-c.md) |
| `AccessDenied` | Adresse IP non autorisée sur le bucket, ou droits insuffisants du compte de stockage | Autoriser l'adresse IP ou ajuster les droits | [Gérer les accès à mon bucket](./bucket-access.md), [FAQ](../faq.md) |
| `InvalidCorsRequest` | Requête de navigateur dont l'origine n'est pas autorisée par la configuration CORS du bucket | Ajouter l'origine à la configuration CORS | [Configurer le CORS d'un bucket S3](./cors.md) |

## Erreurs de configuration du client

| Message | Cause | Action | Détail |
|---|---|---|---|
| `NoSuchKey` sur une opération de bucket (listage, par exemple) | L'endpoint configuré contient le nom du bucket | Configurer l'URL du *namespace*, sans le bucket | [Points de terminaison et styles d'adressage](../concepts.md#points-de-terminaison-et-styles-dadressage) |
| `Could not connect to the endpoint URL: "https://….amazonaws.com/…"` | L'outil n'a pas reçu l'endpoint du service et s'adresse à AWS | Préciser `--endpoint-url`, ou `endpoint_url` au niveau du profil de `~/.aws/config` | [Guide de démarrage](../quickstart.md) |

## Erreurs liées au chiffrement par clé client (SSE-C)

| Message | Cause | Action | Détail |
|---|---|---|---|
| `aws s3 cp` : `An error occurred (400) when calling the HeadObject operation: Bad Request` | Clé absente ou différente de celle utilisée à l'écriture | Fournir la bonne clé | [Chiffrer vos objets avec votre propre clé (SSE-C)](./sse-c.md) |
| `Invalid or no customer provided encryption key` | Clé absente ou différente de celle utilisée à l'écriture | Fournir la bonne clé | [Chiffrer vos objets avec votre propre clé (SSE-C)](./sse-c.md) |

## Erreurs de copie

| Message | Cause | Action | Détail |
|---|---|---|---|
| `copy failed: … 'TagSet'` | `aws s3 cp` tente de copier les étiquettes d'un objet de plus de 8 Mo | Ajouter `--copy-props metadata-directive` | [Chiffrer vos objets avec votre propre clé (SSE-C)](./sse-c.md) |
