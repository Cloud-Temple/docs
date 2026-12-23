---
title: Questions fréquentes
description: Résolvez les problèmes courants de création, de connexion, de droits SQL et de restauration de PostgreSQL Solo et Duo.
---

# Questions fréquentes sur DBaaS PostgreSQL

## Je ne peux pas créer d’instance. Que vérifier ?

Vérifiez le tenant sélectionné dans la Console. Si la rubrique est absente ou si vous pouvez uniquement consulter les instances, demandez à votre administrateur de vérifier l’activation de DBaaS et vos [permissions](../console/iam/concepts.md). La consultation nécessite `dbaas_read` et la création nécessite `dbaas_write`. Si une offre apparaît en grisé, vérifiez sa disponibilité pour votre organisation. Un droit d’écriture ne donne pas accès à une offre en pilote.

## Que se passe-t-il si je choisis « Automatique » pour la zone de disponibilité ?

**Automatique** sélectionne une zone pour Solo et deux zones distinctes pour Duo. La bascule entre les serveurs Duo est un réglage indépendant. Elle reste manuelle pendant le pilote.

## Pourquoi un gabarit est-il indisponible ?

La disponibilité dépend de votre organisation et de la capacité disponible. Consultez les choix proposés dans le formulaire. Si la création est refusée faute de capacité, aucune instance n’est créée. Essayez un gabarit ou un volume plus petit. Si le refus persiste, contactez le [support](../console/console_quickstart.md#accès-au-support-technique).

Si le résultat est **en cours de vérification**, consultez d’abord la liste des instances et l’activité. Une nouvelle demande pourrait créer une seconde instance.

## L’activité reste en cours. Dois-je relancer la demande ? {/* #suivi */}

Actualisez la liste des instances et ouvrez la fiche de la ressource concernée. Après une création ou une restauration, recherchez le nom demandé. Si l’instance est en fonctionnement, [testez la connexion](./tutorials/postgresql/quickstart.md#connexion) et vérifiez les données attendues. Pour une base ou un compte, consultez la liste correspondante sur l’instance.

Tant que le résultat est incertain, évitez de répéter la demande. Si l’écart persiste, communiquez au support le tenant, le nom de l’instance, l’action, l’heure avec son fuseau et l’identifiant de l’activité si vous y avez accès. Ne joignez aucun mot de passe ni jeton.

## Pourquoi le formulaire refuse-t-il 32 Gio ?

Le catalogue ne propose pas la taille de 32 Gio, quel que soit le gabarit. Si vous avez besoin d’au moins 32 Gio, choisissez 33 Gio.

## Puis-je augmenter le stockage ou changer de gabarit après la création ? {/* #capacite */}

Le gabarit et le stockage d’une instance existante ne sont pas modifiables. Dès la création, prévoyez de la place pour les données, les index et leur croissance. Si le volume approche de sa limite, ajouter une base sur la même instance ne libère aucun espace.

Pour changer de configuration, [créez une instance](./tutorials/postgresql/quickstart.md) avec les ressources nécessaires. Planifiez le transfert de chaque base, la création des comptes SQL et la reprise des écritures. La restauration à un instant précis reprend le gabarit et le volume de la source. Pour choisir une autre taille, utilisez plutôt un [export et un import](./tutorials/postgresql/restauration.md#une-base).

## Comment connecter une application hébergée sur un réseau privé ?

La connexion à PostgreSQL passe par Internet en TLS. L’instance ne dispose pas de point d’accès privé. Si votre application utilise une passerelle NAT, ajoutez l’IPv4 publique de sortie de cette passerelle aux **Sources autorisées**.

## Pourquoi la connexion expire-t-elle alors que l’instance est prête ?

L’état de l’instance ne garantit pas que votre réseau permet la connexion. Vérifiez l’adresse publique de sortie depuis la machine qui ouvre la session SQL, les **Sources autorisées** et les règles de sortie de votre pare-feu. Utilisez le port affiché sur la fiche de l’instance, qui peut différer du port PostgreSQL habituel.

## Pourquoi mon client refuse-t-il le certificat ?

**Solo** — Conservez le nom DNS indiqué dans **Connexion**. Une adresse IP ou un alias peut ne pas correspondre au nom du certificat. Vérifiez ensuite que le client utilise la [bonne autorité de certification](./tutorials/postgresql/quickstart.md#connexion). Si le client interprète `system` comme un nom de fichier, contrôlez sa version et configurez le magasin de confiance pris en charge par votre pilote. Gardez `verify-full` activé.

Sur une Duo du pilote, utilisez les paramètres de connexion fournis pour cette instance. Le mode `verify-ca` vérifie la chaîne de certification sans contrôler le nom d’hôte. Si votre application exige `verify-full`, vérifiez la compatibilité avec le support avant le déploiement.

## Puis-je réafficher un mot de passe ?

Le mot de passe s’affiche une seule fois. Si vous avez fermé la fenêtre sans l’enregistrer, renouvelez celui du compte concerné, puis mettez à jour les applications qui l’utilisent.

## Pourquoi mon compte en lecture/écriture ne peut-il pas créer une table ?

Le profil **Lecture/écriture** porte sur les données. Utilisez `app_owner` pour créer les tables et les schémas dans la base voulue. Vérifiez aussi que vous avez sélectionné la bonne base dans votre client SQL.

## Que se passe-t-il en cas de panne ou de maintenance ?

En cas de perte du serveur Solo, Cloud Temple rétablit le service à partir des sauvegardes. Toutes les bases de l’instance restent indisponibles pendant cette intervention. Une maintenance du moteur peut également interrompre les connexions. Prévoyez la reconnexion de vos applications.

En cas de perte du serveur, les écritures postérieures au dernier instant récupérable peuvent être perdues. Avant de reprendre les écritures, vérifiez les paramètres de connexion dans la Console et contrôlez les dernières transactions de l’application.

**Duo** — Si le serveur principal est indisponible, contactez le support pendant le pilote. Avant la bascule manuelle, vérifiez avec lui si le second serveur est à jour. Une bascule vers une copie en retard peut entraîner la perte des dernières écritures.

## Comment reprendre les écritures après une bascule Duo ? {/* #duo */}

Une bascule change le serveur principal et peut interrompre les sessions SQL. Après confirmation de la bascule, vérifiez les paramètres de connexion de l’instance, ouvrez de nouvelles sessions et contrôlez les dernières transactions validées avant de rejouer une écriture dont le résultat est incertain.

## Que crée la restauration d’une instance Duo ?

Si la restauration est disponible pour votre Duo, elle crée une nouvelle Duo avec le même gabarit et le même volume. Le service choisit automatiquement deux zones distinctes. La source reste intacte. Pour continuer sur la copie, utilisez ses propres paramètres de connexion.

## Puis-je lancer une sauvegarde à la demande ou prolonger la rétention ?

Non. Les sauvegardes sont automatiques et leur rétention est configurée à sept jours. Pour conserver une copie d’une base plus longtemps ou avant une modification, [exportez-la avec `pg_dump`](./tutorials/postgresql/restauration.md#une-base). Cet export ne prolonge pas la période de restauration dans la Console.

## Une sauvegarde a réussi. Pourquoi la restauration est-elle indisponible ?

Après la création d’une instance, la sauvegarde initiale peut déjà être vérifiée alors que l’inventaire des sauvegardes n’est pas encore disponible. Attendez que la période de restauration apparaisse avant de choisir un instant.

La dernière sauvegarde indique qu’une copie a été réalisée. Pour proposer un instant de restauration, le service doit aussi disposer du journal de transactions nécessaire. Vérifiez la **Période de restauration** et les alertes d’archivage WAL. Si la période reste indisponible, contactez le [support](../console/console_quickstart.md#accès-au-support-technique).

Une instance créée par restauration ne propose pas de période de restauration, même si ses sauvegardes réussissent. Pour revenir à un instant antérieur à sa création, utilisez l’instance d’origine si elle existe toujours et si sa période couvre cet instant. Consultez [Reconnecter une application à la copie](./tutorials/postgresql/restauration.md#reconnexion).

## Puis-je revenir exactement une semaine en arrière ?

Seulement si l’instant recherché figure dans la période affichée. Une instance créée depuis moins de sept jours propose un historique plus court. La période peut aussi être absente si l’archivage du journal de transactions est en échec ou si l’instance a été créée par restauration.

## Comment restaurer une base sans toucher aux autres ?

La restauration crée une copie de toute l’instance. Vous pouvez ensuite [extraire la seule base nécessaire](./tutorials/postgresql/restauration.md#une-base) et l’importer séparément. Les applications restent connectées à la source tant que vous ne modifiez pas leur configuration.

## Pourquoi la suppression d’une base ou d’un compte est-elle refusée ?

Fermez les sessions concernées et vérifiez que l’opération précédente est terminée. Pour une base, retirez les droits attribués aux comptes secondaires. Pour un compte, vérifiez les objets qui lui appartiennent et ses dépendances. La Console protège la base initiale et le compte principal contre la suppression individuelle.
