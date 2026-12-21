---
title: Vue d’ensemble de DBaaS
description: Découvrez DBaaS, les offres PostgreSQL Solo et Duo et les ressources partagées par les bases d’une instance.
---

import Link from '@docusaurus/Link';

# DBaaS

**DBaaS** (*Database as a Service*) permet de créer et d’administrer des instances de bases de données depuis la Console Cloud Temple. Cloud Temple exploite les serveurs, maintient le moteur et assure les sauvegardes. Vous gérez vos bases, vos données et les accès de vos applications.

**PostgreSQL** est actuellement le seul moteur proposé. L’offre **Solo** est disponible à la commande. L’offre **Duo** est réservée aux organisations participant au pilote. [Comparer Solo et Duo](./concepts.md#offres).

Les tutoriels portent sur l’offre **PostgreSQL Solo** disponible dans **Bases de données → Instances**. Si vous exploitez PostgreSQL sur Kubernetes, consultez la documentation de <Link to="/managed_postgresql">PostgreSQL Managé</Link>.

## Choisir le périmètre d’une instance

Une instance PostgreSQL peut héberger plusieurs bases. Elles partagent les ressources de calcul, le stockage et les sources réseau autorisées. Vous pouvez accorder des droits SQL différents sur chaque base.

**La restauration porte sur toutes les bases de l’instance.** Si deux applications ont des contraintes de reprise ou d’accès réseau différentes, prévoyez des instances distinctes.

## Par où commencer ?

| Votre objectif | Guide |
| --- | --- |
| Comparer les gabarits Solo et Duo | [Concepts](./concepts.md#gabarits) |
| Déployer une Solo et établir la première connexion chiffrée | [Guide de démarrage](./tutorials/postgresql/quickstart.md) |
| Ajouter une base, donner des droits, modifier les accès ou restaurer les données | [Tutoriels](./tutorials/postgresql/administration.md) |
| Diagnostiquer un refus de connexion ou récupérer une seule base | [Questions fréquentes](./faq.md) |
| Préparer une bascule ou une restauration Duo | [FAQ](./faq.md#duo) |

## Suivre la consommation

Le formulaire de création présente une estimation selon la configuration choisie. Une restauration crée une seconde instance facturée séparément. Consultez le [catalogue des tarifs publics](https://www.cloud-temple.com/nos-tarifs-publics/) pour connaître les conditions applicables.
