---
title: Vue d’ensemble de DBaaS PostgreSQL
description: Créez une instance PostgreSQL Solo depuis la Console Cloud Temple, connectez vos applications et restaurez les données à un instant choisi.
---

import Link from '@docusaurus/Link';

# DBaaS PostgreSQL

Avec **DBaaS PostgreSQL**, vous créez une instance depuis la Console Cloud Temple et vous y accédez avec un client PostgreSQL. Cloud Temple exploite le serveur, installe PostgreSQL et assure les sauvegardes. Vous choisissez les accès réseau, créez les bases et les comptes SQL et gérez les données de vos applications.

Ce guide couvre l’offre **Solo** disponible dans **Bases de données → Instances**. Si vous exploitez PostgreSQL sur Kubernetes, consultez la documentation de <Link to="/managed_postgresql">PostgreSQL Managé</Link>.

## Choisir le périmètre d’une instance

Une instance Solo comprend un serveur PostgreSQL dans une zone de disponibilité. Elle peut héberger plusieurs bases. Ces bases partagent les ressources du serveur, le volume de stockage et les sources réseau autorisées. Vous pouvez accorder des droits SQL différents sur chaque base.

**La restauration porte sur toutes les bases de l’instance.** Si deux applications ont des contraintes de reprise ou d’accès réseau différentes, prévoyez des instances distinctes.

## Par où commencer ?

| Votre objectif | Guide |
| --- | --- |
| Choisir un gabarit et comprendre ce qui est partagé | [Concepts](./concepts.md) |
| Déployer une Solo et établir la première connexion chiffrée | [Guide de démarrage](./quickstart.md) |
| Ajouter une base, donner des droits, modifier les accès ou restaurer les données | [Tutoriels](./tutorials.md) |
| Diagnostiquer un refus de connexion ou récupérer une seule base | [Questions fréquentes](./faq.md) |

## Suivre la consommation

Le formulaire de création présente une estimation selon la configuration choisie. Une restauration crée une seconde instance facturée séparément. Consultez le [catalogue des tarifs publics](https://www.cloud-temple.com/nos-tarifs-publics/) pour connaître les conditions applicables.
