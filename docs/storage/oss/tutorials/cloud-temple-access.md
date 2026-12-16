---
title: Autoriser l'accès de la Console et de VM Instances à un bucket
---

Un bucket **Private** ou **Custom** n'accepte que les requêtes venant de ses adresses IP autorisées. Certains services Cloud Temple accèdent à vos buckets depuis leurs propres adresses : ils sont donc refusés tant que vous ne les avez pas autorisés. Cette autorisation est un **consentement** que vous donnez bucket par bucket et service par service, et que vous pouvez retirer à tout moment.

Cette page décrit ce que chaque consentement ouvre, comment le donner ou le retirer depuis la Console ou par l'API, et comment le reconnaître dans la liste des adresses autorisées d'un bucket.

## Les services concernés

| Service | Pourquoi il accède au bucket | Ce que le consentement ouvre |
|---|---|---|
| **Console Cloud Temple** | Depuis la Console, parcourir les fichiers et les dossiers du bucket, afficher leurs versions et les envois inachevés | Les adresses de sortie de la Console sont ajoutées aux adresses autorisées du bucket |
| **VM Instances** | [Importer un disque](../../../public_cloud/vm_instances/tutorials/import_disks.md) depuis un fichier du bucket | Les adresses de sortie de VM Instances sont ajoutées aux adresses autorisées, et VM Instances peut **lire** les objets du bucket, en lecture seule, avec un compte de service dédié |

VM Instances ne lit vos objets que depuis ses propres adresses de sortie, quel que soit le type d'accès du bucket. Son compte de service n'apparaît pas parmi vos comptes de stockage, et il ne peut que lire les objets des buckets qui l'ont autorisé.

:::caution[Envoi et téléchargement de fichiers depuis la Console]
Le consentement Console ne suffit pas pour envoyer ou télécharger des fichiers : votre navigateur transfère alors les données directement avec le bucket, depuis l'**adresse IP publique de sortie** de votre poste. Sur un bucket Private ou Custom, cette adresse doit aussi être autorisée. Voir [Gérer les accès à mon bucket](./bucket-access.md) et [Configurer le CORS d'un bucket S3](./cors.md).
:::

## Règles du consentement

- **Par bucket et par service** : autoriser la Console sur un bucket n'autorise ni VM Instances, ni la Console sur un autre bucket.
- **Le type d'accès ne change pas** : donner ou retirer un consentement ne modifie jamais le type du bucket (Public, Private ou Custom).
- **Les adresses sont gérées par Cloud Temple** : quand Cloud Temple change les adresses de sortie d'un service, il met à jour les buckets qui l'ont autorisé, sans action de votre part. Ces adresses ne sont jamais enregistrées comme vos propres entrées.
- **Révocable à tout moment** : le retrait enlève les adresses du service et, pour VM Instances, son droit de lecture. Vos propres adresses ne bougent pas.
- **Tracé** : chaque modification qui accorde ou retire un consentement est enregistrée dans l'activité de la modification.

Selon le type d'accès du bucket :

| Type d'accès | Console Cloud Temple | VM Instances |
|---|---|---|
| **Private** | Consentement possible | Consentement possible |
| **Custom** | Consentement possible | Consentement possible |
| **Public** | Sans objet : le bucket n'est pas filtré par adresse | Consentement possible (voir ci-dessous) |

:::info[Pourquoi un consentement VM Instances sur un bucket Public]
Le type Public retire le filtrage par adresse IP, mais n'accorde à lui seul aucun droit de lecture sur les objets. Sur un bucket Public, la Console n'a besoin d'aucune autorisation : elle n'était bloquée que par le filtrage par adresse. VM Instances, en revanche, lit vos objets avec son propre compte de service, qui n'a aucun droit tant que vous ne l'avez pas autorisé : quel que soit le type d'accès, c'est le consentement qui lui donne ce droit de lecture.
:::

Changer le type d'accès d'un bucket a les effets suivants sur les consentements :

- **Private ↔ Custom** : les consentements sont conservés.
- **Vers Public** : le consentement Console est retiré ; le consentement VM Instances est conservé, et ses adresses reviennent si le bucket repasse en Private ou Custom.
- **Vers Private** : vos propres entrées (adresses et descriptions) sont remplacées par les adresses IP publiques de votre tenant ; les consentements sont conservés.

## Depuis la Console Cloud Temple

Quand une fonction de la Console a besoin d'un accès que le bucket refuse, la Console affiche un message qui propose d'autoriser le service concerné : la Console Cloud Temple pour parcourir les fichiers, VM Instances pour importer un disque. Après acceptation, l'accès est effectif en quelques instants.

Pour voir ou retirer un consentement, ouvrez l'onglet **Paramètre bucket** du bucket, section **Accès Cloud Temple**. Dans la liste des adresses autorisées d'un bucket Custom, les adresses gérées par Cloud Temple sont regroupées à part : supprimer celles d'un service retire le consentement donné à ce service.

Seul un utilisateur disposant de la permission `object-storage_write` peut accorder ou retirer un consentement.

## Par l'API

Les exemples utilisent un jeton d'accès obtenu comme décrit dans la [documentation de l'API de la Console](../../../console/api.md).

### Champs du consentement

Deux champs booléens portent le consentement, sur la création d'un bucket (`POST /v1/buckets`) et sur la mise à jour de ses accès (`PUT /v1/buckets/{bucket}/whitelist`) :

| Champ | Service | Types d'accès acceptés |
|---|---|---|
| `consoleAccess` | Console Cloud Temple | `private`, `custom` |
| `vmiAccess` | VM Instances | `private`, `custom`, `public` |

`true` accorde le consentement, `false` le retire. Le champ `accessType` est obligatoire sur la mise à jour : renvoyez le type actuel du bucket pour ne pas le changer.

### Créer un bucket avec un consentement

```bash
curl -s -X POST 'https://shiva.cloud-temple.com/api/storage/object/v1/buckets' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"name": "mon-bucket", "accessType": "private", "consoleAccess": true, "vmiAccess": true}'
```

Sur un bucket `custom` créé avec un consentement mais sans `ipWhiteList`, vos propres entrées sont les préfixes IP publics de votre tenant.

### Accorder ou retirer un consentement

Accorder l'accès de la Console à un bucket Custom, sans modifier vos propres adresses :

```bash
curl -s -X PUT 'https://shiva.cloud-temple.com/api/storage/object/v1/buckets/mon-bucket/whitelist' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"accessType": "custom", "consoleAccess": true}'
```

Retirer l'accès de VM Instances à un bucket Private :

```bash
curl -s -X PUT 'https://shiva.cloud-temple.com/api/storage/object/v1/buckets/mon-bucket/whitelist' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"accessType": "private", "vmiAccess": false}'
```

Pour ces deux requêtes, la réponse `201` renvoie dans l'en-tête `Location` l'identifiant de l'activité qui suit la modification.

### Ce qui décide d'un consentement

Sur `PUT /v1/buckets/{bucket}/whitelist`, le consentement de chaque service est décidé dans cet ordre :

1. **Le champ envoyé** (`consoleAccess`, `vmiAccess`) : `true` accorde, `false` retire.
2. **Sinon, la liste envoyée** (`ipWhiteList`, bucket Custom) : le consentement est accordé si la liste contient une adresse du service, retiré sinon.
3. **Sinon, le consentement déjà enregistré** est conservé.

:::caution[Remplacer la liste d'un bucket Custom]
`ipWhiteList` remplace la liste entière. Si vous l'envoyez sans `consoleAccess` ni `vmiAccess`, et sans les adresses d'un service autorisé, le consentement de ce service est **retiré**. Pour modifier vos adresses sans toucher aux consentements, envoyez les champs `consoleAccess` et `vmiAccess` avec leur valeur actuelle, ou renvoyez la liste complète lue avec `GET /v1/buckets/{bucket}/whitelist?includeDescriptions=true`.
:::

Si un bucket Custom contenait déjà les adresses d'un service Cloud Temple avant l'existence du consentement, cet accès est considéré comme autorisé et conservé.

### Lire l'état des consentements

`GET /v1/buckets/{bucket}` renvoie les champs `consoleAccess` et `vmiAccess` du bucket.

`GET /v1/buckets/{bucket}/whitelist?includeDescriptions=true` renvoie chaque adresse autorisée avec sa provenance dans le champ `source` :

| `source` | Provenance |
|---|---|
| `client` | Sur un bucket Custom, une adresse que vous avez ajoutée ; sur un bucket Private, une adresse IP publique de votre tenant |
| `client-vpc` | Une adresse IP publique de l'un de vos VPC (passerelle internet ou IP flottante) |
| `cloudtemple-console` | Une adresse de sortie de la Console Cloud Temple, présente avec votre consentement |
| `cloudtemple-vmi` | Une adresse de sortie de VM Instances, présente avec votre consentement |

Sans le paramètre `includeDescriptions=true`, la réponse de ce même endpoint est un simple tableau d'adresses, sans provenance : les adresses de Cloud Temple y figurent aussi.

## Avec Terraform

Le provider Terraform Cloud Temple ne gère pas le consentement. Les règles ci-dessus s'appliquent aux requêtes qu'il envoie : quand il met à jour la liste `whitelist` d'un bucket Custom, un consentement est retiré si la liste ne contient pas les adresses du service. Pour le conserver, ajoutez à `whitelist` les valeurs `cidr` que l'API renvoie avec la source `cloudtemple-console` ou `cloudtemple-vmi`.
