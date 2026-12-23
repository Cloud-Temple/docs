---
title: Vue d’ensemble de DBaaS
description: Créez et administrez des instances PostgreSQL Solo et Duo depuis la Console Cloud Temple.
---

import Link from '@docusaurus/Link';

# DBaaS

**DBaaS** (*Database as a Service*) permet de créer et d’administrer des instances de bases de données depuis la Console Cloud Temple. Cloud Temple exploite les serveurs, maintient le moteur et assure les sauvegardes. Vous gérez vos bases, vos données et les accès de vos applications.

Le moteur proposé est **PostgreSQL**. Vous créez vos instances dans **Bases de données → Instances**, avec l’une des deux offres :

- **Solo** : un serveur, remis en service à partir des sauvegardes en cas de panne ;
- **Duo** : deux serveurs dans deux zones de disponibilité, avec bascule vers le second en cas de perte du premier.

[Comparer Solo et Duo](./concepts.md#offres).

Si vous exploitez PostgreSQL sur Kubernetes, consultez la documentation de <Link to="/managed_postgresql">PostgreSQL Managé</Link>.

## Choisir le périmètre d’une instance

Une instance PostgreSQL peut héberger plusieurs bases. Elles partagent les ressources de calcul, le stockage et les sources réseau autorisées. Vous pouvez accorder des droits SQL différents sur chaque base.

**La restauration porte sur toutes les bases de l’instance.** Si deux applications ont des contraintes de reprise ou d’accès réseau différentes, prévoyez des instances distinctes.

## Suivre la consommation

Le formulaire de création présente une estimation selon la configuration choisie. Une restauration crée une seconde instance facturée séparément. Les tarifs sont publiés sur la [page produit DBaaS PostgreSQL](https://www.cloud-temple.com/produits/database-as-a-service-postgresql/).

---

<div class="card-grid">
  <div class="card">
    <h3>Concepts</h3>
    <p>Découvrez les bases et principes essentiels pour comprendre et maîtriser notre infrastructure.</p>
    <a href="./dbaas/concepts" class="card-link">Explorer les concepts &rarr;</a>
  </div>
  <div class="card">
    <h3>Guide de démarrage</h3>
    <p>Commencez rapidement avec nos ressources en suivant des instructions claires et simples.</p>
    <a href="./dbaas/quickstart" class="card-link">Ouvrir le guide de démarrage &rarr;</a>
  </div>
  <div class="card">
    <h3>Tutoriels</h3>
    <p>Apprenez étape par étape à configurer et utiliser nos services avec des guides détaillés.</p>
    <a href="./dbaas/tutorials" class="card-link">Découvrir les tutoriels &rarr;</a>
  </div>
  <div class="card">
    <h3>Questions fréquentes</h3>
    <p>Retrouvez les réponses aux questions les plus courantes sur ce produit.</p>
    <a href="./dbaas/faq" class="card-link">Consulter la FAQ &rarr;</a>
  </div>
</div>
