---
title: Questions fréquentes
description: Résolvez les problèmes courants de création, de connexion, de droits SQL et de restauration de DBaaS PostgreSQL.
---

# Questions fréquentes sur DBaaS PostgreSQL

## Je ne peux pas créer d’instance. Que vérifier ?

Vérifiez le tenant sélectionné dans la Console. Si la rubrique est absente ou si vous pouvez uniquement consulter les instances, demandez à votre administrateur de vérifier l’activation de DBaaS et vos [permissions](../console/iam/concepts.md). La consultation nécessite `dbaas_read` et la création nécessite `dbaas_write`. Une offre grisée dans le formulaire n’est pas disponible à la commande.

## Comment choisir entre Solo et Duo ?

Choisissez **Solo** si votre application peut rester arrêtée le temps d’une restauration, par exemple en développement ou en recette. Choisissez **Duo** si elle doit reprendre sans attendre cette restauration. L’offre ne se modifie pas après la création. [Comparer les offres](./concepts.md#offres).

Dans les deux cas, exportez les données que vous devez conserver plus de sept jours. Le second serveur d’une Duo ne remplace pas une sauvegarde : il reproduit aussi les suppressions.

## Que se passe-t-il si je choisis « Automatique » pour la zone de disponibilité ?

Le service sélectionne une zone pour Solo, ou deux zones distinctes pour Duo. Ces zones ne changent pas après la création de l’instance.

Pour une Duo, ce choix est indépendant du [mode de bascule](./concepts.md#bascule), qui peut être automatique ou manuel.

## Pourquoi un gabarit est-il indisponible ?

La disponibilité dépend de votre organisation et de la capacité disponible. Consultez les choix proposés dans le formulaire. Si la création est refusée faute de capacité, aucune instance n’est créée. Essayez un gabarit ou un volume plus petit. Si le refus persiste, contactez le [support](../console/console_quickstart.md#accès-au-support-technique).

Si le résultat est **en cours de vérification**, consultez d’abord la liste des instances et l’activité. Une nouvelle demande pourrait créer une seconde instance.

## L’activité reste en cours. Dois-je relancer la demande ? {/* #suivi */}

Actualisez la liste des instances et ouvrez la fiche de la ressource concernée. Après une création ou une restauration, recherchez le nom demandé. Si l’instance est en fonctionnement, [testez la connexion](./tutorials/postgresql/quickstart.md#connexion) et vérifiez les données attendues. Pour une base ou un compte, consultez la liste correspondante sur l’instance.

Tant que le résultat est incertain, évitez de répéter la demande. Si l’écart persiste, communiquez au support le tenant, le nom de l’instance, l’action, l’heure avec son fuseau et l’identifiant de l’activité si vous y avez accès. Ne joignez aucun mot de passe ni jeton.

## Pourquoi le formulaire refuse-t-il 32 Gio ?

Le catalogue ne propose pas la taille de 32 Gio, quel que soit le gabarit. Si vous avez besoin d’au moins 32 Gio, choisissez 33 Gio.

## Puis-je changer d’offre, de gabarit ou de stockage après la création ? {/* #capacite */}

L’offre, le gabarit et le stockage d’une instance existante ne sont pas modifiables. Vous ne pouvez donc pas transformer une Solo en Duo. Dès la création, prévoyez de la place pour les données, les index et leur croissance. Si le volume approche de sa limite, ajouter une base sur la même instance ne libère aucun espace.

Pour changer de configuration, [créez une instance](./tutorials/postgresql/quickstart.md) avec les ressources nécessaires. Planifiez le transfert de chaque base, la création des comptes SQL et la reprise des écritures. La restauration à un instant précis reprend l’offre, le gabarit et le volume de la source. Pour choisir une autre configuration, [transférez vos bases depuis l’instance active](./tutorials/postgresql/restauration.md#transfert).

## Comment connecter une application hébergée sur un réseau privé ?

La connexion à PostgreSQL passe par Internet en TLS. L’instance ne dispose pas de point d’accès privé. Si votre application utilise une passerelle NAT, ajoutez l’IPv4 publique de sortie de cette passerelle aux **Sources autorisées**.

## Pourquoi la connexion expire-t-elle alors que l’instance est prête ?

L’état de l’instance ne garantit pas que votre réseau permet la connexion. Vérifiez l’adresse publique de sortie depuis la machine qui ouvre la session SQL, les **Sources autorisées** et les règles de sortie de votre pare-feu. Utilisez le port affiché sur la fiche de l’instance, qui peut différer du port PostgreSQL habituel.

## Pourquoi mon client refuse-t-il le certificat ?

Conservez l’hôte exactement tel qu’il est indiqué dans **Connexion**. Un alias ou une autre adresse peut ne pas correspondre au certificat. Vérifiez ensuite que le client utilise la [bonne autorité de certification](./tutorials/postgresql/quickstart.md#connexion). Si le client interprète `system` comme un nom de fichier, contrôlez sa version et configurez le magasin de confiance pris en charge par votre pilote. Conservez le mode de vérification indiqué par la Console pour votre instance.

## Puis-je réafficher un mot de passe ?

Le mot de passe s’affiche une seule fois. Si vous avez fermé la fenêtre sans l’enregistrer, renouvelez celui du compte concerné, puis mettez à jour les applications qui l’utilisent.

## Pourquoi mon compte en lecture/écriture ne peut-il pas créer une table ?

Le profil **Lecture/écriture** porte sur les données. Utilisez `app_owner` pour créer les tables et les schémas dans la base voulue. Vérifiez aussi que vous avez sélectionné la bonne base dans votre client SQL.

## Que se passe-t-il en cas de panne ou de maintenance ?

**Solo** — En cas de perte du serveur, Cloud Temple rétablit le service à partir des sauvegardes. Toutes les bases de l’instance restent indisponibles pendant cette intervention. Une maintenance du moteur peut également interrompre les connexions. Prévoyez la reconnexion de vos applications.

Les écritures postérieures au dernier instant récupérable peuvent être perdues. Avant de reprendre les écritures, vérifiez les paramètres de connexion dans la Console et contrôlez les dernières transactions de l’application.

**Duo** — Si le serveur principal est perdu et que le second est à jour, le second prend le relais, automatiquement ou sur votre ordre selon le mode choisi. Les connexions sont coupées pendant la bascule. Si le second est en retard, ou si son état ne peut pas être confirmé, la décision vous revient. Consultez le [détail des situations](./concepts.md#bascule).

## Comment reprendre les écritures après une bascule Duo ? {/* #duo */}

:::danger[Si vous avez accepté une perte de données]
Ne reprenez pas les écritures tout de suite. Des transactions déjà confirmées à votre application peuvent manquer sur le nouveau serveur principal, par exemple une commande ou un paiement. Le retour de l’ancien serveur ne les réintègre pas.

1. Suspendez les traitements qui écrivent dans vos bases.
2. Comparez les données présentes avec les journaux de votre application et avec vos autres systèmes. Partez du dernier retard connu s’il est affiché : c’est une indication datée, pas une limite garantie.
3. Corrigez les écarts, puis reprenez les traitements.
:::

Vos paramètres de connexion ne changent pas. Ouvrez de nouvelles sessions et renouvelez les connexions des pools si votre application ne le fait pas elle-même.

Si une connexion s’est coupée pendant une validation, l’écriture peut avoir été enregistrée ou non. Vérifiez sa présence avant de la rejouer, pour éviter un doublon.

## Mes écritures attendent sur une instance Duo. Est-ce une panne ?

Si le second serveur devient indisponible, les écritures restent en attente un court moment, sans erreur, avant de reprendre sur le serveur principal seul. Réglez les délais d’attente de votre application pour qu’elle tolère cette pause. Si elle interrompt une écriture en attente, vérifiez le résultat avant de la rejouer.

Si l’attente se prolonge, recherchez un verrou ou une transaction longue, puis contactez le [support](../console/console_quickstart.md#accès-au-support-technique).

## Que crée la restauration d’une instance Duo ?

Elle crée une nouvelle instance Duo avec le même gabarit et le même volume. Le service choisit deux zones distinctes. La source reste intacte. Comme pour une Solo, la nouvelle instance a ses propres paramètres de connexion et ne peut pas être restaurée à son tour. Vérifiez son mode de bascule avant d’y connecter vos applications.

## Puis-je lancer une sauvegarde à la demande ou prolonger la rétention ?

Non. Les sauvegardes sont automatiques et leur rétention est configurée à sept jours. Pour conserver une copie d’une base plus longtemps ou avant une modification, exportez-la directement depuis l’instance active avec `pg_dump`, en adaptant l’[exemple de commande](./tutorials/postgresql/restauration.md#pg-dump). Vérifiez que vous pouvez importer cette archive dans une base de test vide. Cet export ne prolonge pas la période de restauration dans la Console.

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
