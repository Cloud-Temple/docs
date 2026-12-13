---
title: Guide de démarrage
---
Bienvenue sur le guide de démarrage de **Managed Kubernetes** Cloud Temple.

L'objectif de cette section est de vous orienter vers les ressources nécessaires pour prendre en main votre cluster.

---

## Avant de commencer

Pour interagir avec votre cluster, plusieurs éléments sont indispensables :

1. **Le fichier `kubeconfig`** : Ce fichier, qui vous est fourni par les équipes Cloud Temple à la livraison du service, contient toutes les informations pour vous connecter de manière sécurisée.
2. **L'outil `kubectl`** : Il s'agit de l'interface en ligne de commande standard pour piloter un cluster Kubernetes.
3. **L'outil `kubelogin`** (si OIDC est utilisé) : Si votre cluster est configuré pour s'authentifier via un fournisseur d'identité OIDC (comme Entra ID/Azure AD), vous devez installer l'outil `kubelogin` pour gérer le flux d'authentification. Suivez le [guide d&#39;installation de kubelogin](https://github.com/int128/kubelogin).

:::tip[Outils graphiques recommandés]

Pour une expérience plus visuelle et une gestion simplifiée de vos ressources, nous vous recommandons **Lens**. Cet outil permet d'explorer votre cluster, de gérer vos applications et de visualiser leur état de manière graphique. Certains tutoriels l'utilisent pour illustrer les manipulations. Vous pouvez le télécharger sur [https://k8slens.dev/](https://k8slens.dev/).

:::

---

## Accéder à votre cluster

Votre cluster est identifié par un code court. Ce code sert à construire les URL des différentes interfaces. Dans les tutoriels, nous utilisons **"ctodev"**.

L'API Kubernetes, utilisée dans le fichier `kubeconfig`, est accessible à l'adresse suivante :

- **Managed Kubernetes** : `<identifiant>.mk.ms-cloud-temple.com:6443`, donc dans notre exemple `https://ctodev.mk.ms-cloud-temple.com:6443` ;
- **Managed Core Kubernetes** : `<identifiant>.mck.ms-cloud-temple.com:6443`.

En Managed Kubernetes, les interfaces des services managés sont publiées aux URL suivantes :

- k10.external-secured.**identifiant**.mk.ms-cloud-temple.com
- grafana.external-secured.**identifiant**.mk.ms-cloud-temple.com
- harbor.external-secured.**identifiant**.mk.ms-cloud-temple.com
- opencost.external-secured.**identifiant**.mk.ms-cloud-temple.com
- opencost-mcp.external-secured.**identifiant**.mk.ms-cloud-temple.com

:::info[URL sécurisées]

Les URL ci-dessus ne sont accessibles que depuis des IP publiques connues, configurées dans le pare-feu de la solution. Pour ajouter une IP publique, faites une demande de support.

:::

:::info[URL internes]

Les URL suivantes ne sont pas exposées sur Internet. Elles ne sont accessibles que depuis le réseau interne du cluster :

- ceph.internal.**identifiant**.mk.ms-cloud-temple.com
- argocd.internal.**identifiant**.mk.ms-cloud-temple.com
- hubble.internal.**identifiant**.mk.ms-cloud-temple.com

:::

---

## Vos permissions

### Managed Kubernetes

Vous disposez d'un **accès administrateur** au cluster. Toutes vos actions sont **auditées**, pour assurer la traçabilité et la conformité.

Les composants gérés par Cloud Temple restent protégés par un contrôle d'admission natif (`ValidatingAdmissionPolicy`), évalué directement par le serveur d'API Kubernetes :

- les namespaces de la plateforme et du système, y compris `kube-system`, ne peuvent pas être modifiés par vos identités ;
- les classes de priorité `system-cluster-critical` et `system-node-critical` sont réservées aux composants de la plateforme ;
- vous restez libre de gérer les webhooks d'admission de vos propres opérateurs, sauf ceux qui appellent un service d'un namespace de la plateforme ou du système.

Si une action légitime est bloquée, Cloud Temple peut accorder, à votre demande, une exception nommée pour une ressource précise d'un namespace protégé.

Le compte de service qui vous a été confié est aussi **propriétaire d'un premier *tenant* Capsule**. Les namespaces que vous créez y sont rattachés, et Capsule y applique les quotas de ressources. Vous pouvez utiliser Capsule pour restreindre les droits de vos équipes ou de prestataires, par exemple avec les rôles `view` ou `edit` sur certains namespaces. Les comptes externes (OIDC) sont membres de ce tenant. Voir le tutoriel [Gérer les permissions avec Capsule](./tutorials/usingcapsule.md).

Vous pouvez installer les CRD de vos propres opérateurs et applications, par exemple avec le chart Helm d'un opérateur. Selon votre contrat d'infogérance, Cloud Temple peut aussi les prendre en charge.

Les outils managés par Cloud Temple restent soumis aux limites d'usage suivantes :

| Outil ou namespace | Ce que vous pouvez faire |
| --- | --- |
| Capsule | Gérer les droits et l'isolation de vos équipes, créer des groupes et de nouveaux tenants. |
| ArgoCD | L'utiliser pour vos déploiements applicatifs, une fois installé. |
| cert-manager | Ajouter des `ClusterIssuer` et gérer vos certificats, sans modifier l'outil lui-même. |
| Harbor | Stocker vos images ou l'utiliser comme cache. |
| Kasten | Ajouter des labels à vos objets pour gérer vos sauvegardes applicatives, sans modifier la configuration de Kasten. |
| Kyverno | Aucun ajout direct de politique : toute demande s'adresse à Cloud Temple. |
| Supervision | Consulter en lecture seule la supervision et l'ensemble des journaux du cluster. |
| OpenCost | Consulter les coûts, sans droit de modification. |
| Rook-Ceph | Aucun accès au backend de stockage. |
| Namespaces système (`owner=cloud-temple`) | Lecture seule ; toute modification (par exemple de CoreDNS) passe par une demande à Cloud Temple. |

### Managed Core Kubernetes

Vous disposez d'un accès administrateur complet (`cluster-admin`) sur tous vos environnements. Aucune politique n'est imposée par Cloud Temple : vous êtes entièrement libre, mais responsable des erreurs de configuration qui compromettraient la stabilité du cluster, par exemple un webhook défectueux qui bloque l'API.

---

<div class="row">
  <div class="col col--4">
    <div className="card">
      <div className="card__header">
        <h3>Tutoriel : Déployer votre première application</h3>
      </div>
      <div className="card__body">
        <p>Suivez un guide détaillé pour vous connecter, déployer une application "Hello World", et l'exposer sur Internet.</p>
      </div>
      <div className="card__footer">
        <a href="./tutorials/firstdeploy" className="button button--primary button--block">Commencer le tutoriel →</a>
      </div>
    </div>
  </div>
  <div class="col col--4">
    <div className="card">
      <div className="card__header">
        <h3>Tutoriel : Comprendre le réseau</h3>
      </div>
      <div className="card__body">
        <p>Découvrez le plan d'adressage, les Ingress Controllers et comment exposer vos services de manière sécurisée.</p>
      </div>
      <div className="card__footer">
        <a href="./tutorials/networking" className="button button--primary button--block">Voir le tutoriel réseau →</a>
      </div>
    </div>
  </div>
  <div class="col col--4">
    <div className="card">
      <div className="card__header">
        <h3>Tutoriel : Gérer les permissions avec Capsule</h3>
      </div>
      <div className="card__body">
        <p>Apprenez à utiliser Capsule pour créer des tenants et déléguer des permissions à vos équipes.</p>
      </div>
      <div className="card__footer">
        <a href="./tutorials/usingcapsule" className="button button--primary button--block">Découvrir Capsule →</a>
      </div>
    </div>
  </div>
</div>
