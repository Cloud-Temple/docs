---
title: Configurer le CORS d'un bucket S3
---

Le **CORS** (*Cross-Origin Resource Sharing*) est le mécanisme par lequel un navigateur demande au stockage objet l'autorisation d'appeler un bucket depuis une page web hébergée sur un autre domaine. Il ne concerne que les requêtes qui portent un en-tête `Origin` : celles émises par un navigateur, ou par un proxy qui transmet cet en-tête. Les accès par SDK, CLI, outil de sauvegarde ou script, sans en-tête `Origin`, ne sont jamais soumis au CORS.

Cette page décrit la configuration CORS que Cloud Temple applique à vos buckets, ce qui se passe quand une requête est refusée, et comment gérer cette configuration vous-même.

## Pourquoi le CORS est nécessaire

Lorsque vous envoyez ou téléchargez un fichier depuis la Console Cloud Temple, votre navigateur appelle **directement** le bucket, avec une URL pré-signée générée par la Console. Le stockage objet voit donc une requête venant de l'origine `https://VOTRE_TENANT.shiva.cloud-temple.com`, et le navigateur exige que le bucket l'autorise explicitement : c'est le rôle de la configuration CORS.

Il en va de même pour toute application web qui appelle un bucket depuis le navigateur de ses utilisateurs : l'origine de cette application doit être acceptée par la configuration CORS du bucket.

:::caution[Buckets Private et Custom]
Sur un bucket **Private** ou **Custom**, la configuration CORS ne suffit pas : la requête part du navigateur de l'utilisateur, donc de l'**adresse IP publique de sortie** de son poste (NAT, proxy ou VPN compris). Cette adresse doit aussi figurer dans les adresses autorisées du bucket. Voir [Gérer les accès à mon bucket](./bucket-access.md).
:::

## Configuration appliquée par Cloud Temple

À la création d'un bucket, Cloud Temple y applique une configuration CORS composée de deux règles, dans cet ordre :

| Règle | Origines autorisées | Méthodes | En-têtes autorisés | En-têtes exposés | Durée de cache du preflight |
|---|---|---|---|---|---|
| Console Cloud Temple | `https://*.shiva.cloud-temple.com` | `GET`, `HEAD`, `PUT` | `*` | `ETag` | 3000 s |
| Toutes origines | `*` | `GET`, `HEAD`, `PUT`, `POST`, `DELETE` | `*` | `ETag` | 3000 s |

- La **première règle** autorise l'envoi et le téléchargement de fichiers depuis la Console Cloud Temple.
- La **seconde règle** fait qu'une requête portant un en-tête `Origin` obtient le même résultat qu'une requête sans cet en-tête. Sans elle, le service refuserait toute requête dont l'origine n'est pas celle de la Console (voir [Comprendre les refus](#comprendre-les-refus)).

Les buckets créés avant la mise en place de cette configuration ont été mis à niveau par Cloud Temple, sans action de votre part :

- un bucket sans configuration CORS a reçu les deux règles ci-dessus ;
- un bucket portant déjà une configuration CORS définie par vos soins a conservé vos règles telles quelles ; la règle *Console Cloud Temple* a été ajoutée après elles, sans la règle *Toutes origines*, puisque vous aviez choisi vos origines ;
- un bucket dont la configuration contenait déjà la règle *Console Cloud Temple* n'a pas été modifié.

:::info[Une configuration posée une seule fois]
Cloud Temple écrit cette configuration à la création du bucket, et ne la réécrit pas ensuite. Si vous la modifiez ou la supprimez avec vos propres outils, votre configuration fait foi : le service ne la rétablit pas.
:::

## Comprendre les refus

Le comportement du stockage objet dépend de la présence d'une configuration CORS sur le bucket :

- **Bucket sans configuration CORS** : l'en-tête `Origin` est ignoré. Les requêtes signées ou pré-signées ne sont pas refusées pour une raison CORS, quelle que soit leur origine, mais aucun en-tête CORS n'est renvoyé et toute requête de **preflight** (`OPTIONS`) est refusée. Un navigateur ne peut donc ni envoyer ni lire un fichier.
- **Bucket avec une configuration CORS** : chaque requête qui porte un en-tête `Origin` doit correspondre à une règle, par son origine et sa méthode. Sinon, elle est refusée, **même si elle est correctement signée ou pré-signée**. Une requête sans en-tête `Origin` n'est jamais refusée pour une raison CORS ; la signature, les adresses IP autorisées et les droits du compte s'appliquent toujours.

Les symptômes les plus courants :

| Symptôme | Cause | Action |
|---|---|---|
| `403 InvalidCorsRequest` sur la requête `OPTIONS` (preflight) | Aucune configuration CORS, ou aucune règle ne couvre l'origine, la méthode et les en-têtes demandés | Ajouter une règle couvrant l'origine de l'application (voir ci-dessous) |
| `403 InvalidCorsRequest` sur une requête `GET`, `PUT`… portant un en-tête `Origin`, alors que la même requête sans `Origin` répond `200` | Une configuration CORS existe, mais aucune règle ne couvre cette origine ou cette méthode | Ajouter l'origine à une règle, ou rétablir la règle *Toutes origines* |
| `403` avec le code `AccessDenied` | Ce n'est pas un refus CORS : adresse IP non autorisée ou droits insuffisants | Voir [Gérer les accès à mon bucket](./bucket-access.md) et la [FAQ](../faq.md) |
| Dans la Console Cloud Temple, l'envoi d'un fichier échoue avec une erreur réseau (*Network Error*) | La configuration CORS du bucket n'accepte plus la Console, ou l'adresse IP du poste n'est pas autorisée sur un bucket Private ou Custom | Rétablir la règle *Console Cloud Temple*, ou autoriser l'adresse IP du poste |

:::tip[Diagnostiquer avec curl]
Rejouez la requête du navigateur avec et sans en-tête `Origin`. Si seule la requête avec `Origin` est refusée, le problème est bien lié au CORS.

```bash
# Preflight tel que l'émet un navigateur avant un envoi (PUT)
curl -s -o /dev/null -w '%{http_code}\n' -X OPTIONS \
  'https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com/VOTRE_BUCKET/fichier.txt' \
  -H 'Origin: https://app.exemple.com' \
  -H 'Access-Control-Request-Method: PUT' \
  -H 'Access-Control-Request-Headers: content-type'

# Même URL pré-signée, avec puis sans Origin
curl -s -o /dev/null -w '%{http_code}\n' -H 'Origin: https://app.exemple.com' 'URL_PRESIGNEE'
curl -s -o /dev/null -w '%{http_code}\n' 'URL_PRESIGNEE'
```
:::

## Gérer la configuration CORS vous-même

La configuration CORS d'un bucket se lit, s'écrit et se supprime avec les commandes S3 standard, depuis un compte de stockage disposant du rôle **maintainer** sur le bucket.

:::danger[Attention]
L'écriture d'une configuration CORS **remplace l'intégralité** de la configuration existante : elle n'ajoute pas de règle. Lisez toujours la configuration en place avant de l'écrire, et reprenez les règles que vous voulez conserver. Si la règle *Console Cloud Temple* disparaît, l'envoi et le téléchargement de fichiers depuis la Console cessent de fonctionner sur ce bucket.
:::

### Lire la configuration

```bash
aws s3api get-bucket-cors --bucket VOTRE_BUCKET \
  --endpoint-url https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
```

Un bucket sans configuration répond par l'erreur `NoSuchCORSConfiguration`.

### Écrire une configuration

Créez un fichier `cors.json`. L'exemple ci-dessous reproduit la configuration appliquée par Cloud Temple :

```json
{
  "CORSRules": [
    {
      "AllowedOrigins": ["https://*.shiva.cloud-temple.com"],
      "AllowedMethods": ["GET", "HEAD", "PUT"],
      "AllowedHeaders": ["*"],
      "ExposeHeaders": ["ETag"],
      "MaxAgeSeconds": 3000
    },
    {
      "AllowedOrigins": ["*"],
      "AllowedMethods": ["GET", "HEAD", "PUT", "POST", "DELETE"],
      "AllowedHeaders": ["*"],
      "ExposeHeaders": ["ETag"],
      "MaxAgeSeconds": 3000
    }
  ]
}
```

Puis appliquez-le :

```bash
aws s3api put-bucket-cors --bucket VOTRE_BUCKET --cors-configuration file://cors.json \
  --endpoint-url https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
```

Pour **restreindre les origines** autorisées à vos seuls domaines, remplacez `*` dans la seconde règle par la liste de vos origines, par exemple `"AllowedOrigins": ["https://app.exemple.com"]`. Gardez à l'esprit que toute requête portant un autre `Origin` sera alors refusée, y compris les téléchargements de polices ou d'images déclenchés par un navigateur depuis un site tiers.

:::info[En-tête renvoyé]
Pour une règle dont l'origine est `*`, le service renvoie dans `Access-Control-Allow-Origin` l'origine de l'appelant, et non `*`.
:::

### Supprimer la configuration

```bash
aws s3api delete-bucket-cors --bucket VOTRE_BUCKET \
  --endpoint-url https://VOTRE_NAMESPACE.s3.fr1.cloud-temple.com
```

Le bucket revient à l'état *sans configuration CORS* décrit plus haut : les requêtes avec `Origin` sont de nouveau acceptées, mais tout preflight est refusé, et l'envoi de fichiers depuis la Console Cloud Temple ne fonctionne plus.
