---
title: Questions fréquentes
---

## L'astreinte 24 h/24 et 7 j/7 couvre-t-elle uniquement l'IaaS ?

L'astreinte couvre les incidents de production relevant de la responsabilité de Cloud Temple sur l'ensemble de ses produits cloud et sur la Console. Les demandes d'assistance courantes sont traitées aux heures ouvrées selon le niveau de support souscrit. Les canaux de contact et les garanties d'intervention sont détaillés dans les [niveaux de support](https://www.cloud-temple.com/produits/niveaux-de-support/).

## Quel délai prévoir pour mettre en service un environnement cloud ?

Le délai de mise à disposition dépend des produits commandés et de la capacité disponible. Pour un projet avec une date de démarrage, vérifiez le stock des ressources nécessaires dans les zones retenues et convenez d'un calendrier avec votre interlocuteur Cloud Temple. Prévoyez également le temps de préparation de la landing zone, notamment pour configurer les accès et le réseau. Consultez le [parcours de démarrage](./onboarding.md) pour identifier les étapes de mise en service.

## Quelles opérations génèrent une activité ?

Toutes les opérations réalisées depuis la Console ou par son API : les écritures (création, modification, suppression) comme les lectures. Chaque activité indique notamment l'initiateur, la date, le type d'opération, les ressources concernées et l'état. Voir [Activités](./concepts.md#activités).

## Quand une activité passe-t-elle de « Récents » à « Archivés » ?

Une fois l'opération terminée, réussie ou en échec, l'activité passe dans **Archivés** entre 24 et 30 heures après sa création. Une opération plus longue reste dans **Récents** tant qu'elle est en cours, puis passe dans **Archivés** dans les 6 heures qui suivent sa fin.

## Combien de temps les activités archivées sont-elles conservées ?

558 jours, soit environ 18 mois, à compter de leur archivage. Cette durée va au-delà du minimum de 6 mois associé à la qualification SecNumCloud de la Console.

## Ces durées sont-elles les mêmes pour tous les tenants ?

Oui. Elles sont fixées par Cloud Temple au niveau de la plateforme, identiques pour tous les tenants, et ne sont pas paramétrables.

## Comment consulter ou récupérer les activités archivées ?

Dans la Console, depuis le menu **Logs**, onglet **Archivés**, avec la permission `activity_read`. Par l'API, avec la route `GET /activity/v1/activities/archive` : voir l'[API de la Console](./api.md#les-activités).

Pour conserver une copie de vos journaux, exportez-les avant la fermeture du service. Voir [Réversibilité](./concepts.md#réversibilité).

## Les activités couvrent-elles les événements d'infrastructure ?

Non. Elles tracent les opérations réalisées sur la Console et son API, pas les événements de l'infrastructure sous-jacente.

## Pourquoi Mon Assistant n'apparaît-il pas dans ma Console ?

Mon Assistant est disponible depuis un tenant, pas depuis la vue organisation. La permission `support_assistant_read` est nécessaire pour l'ouvrir, et `support_assistant_write` pour y écrire. Les permissions s'attribuent par tenant : demandez-les à l'administrateur de votre tenant. Voir [Mon Assistant](./console_quickstart.md#mon-assistant).

## Les autres utilisateurs du tenant voient-ils mes conversations avec Mon Assistant ?

Seuls les utilisateurs du tenant qui disposent de la permission `support_assistant_management` peuvent consulter les conversations de tous les utilisateurs. Vos dossiers vous restent propres. Lorsqu'une conversation donne lieu à un ticket, vos messages sont adressés à l'équipe de support Cloud Temple.
