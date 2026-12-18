---
title: Personnaliser le tableau de bord
---

import vueEnsemble from '@site/docs/console/images/dashboard_vue_ensemble.png'
import personnaliser from '@site/docs/console/images/dashboard_personnaliser.jpg'
import catalogue from '@site/docs/console/images/dashboard_catalogue.jpg'
import reglages from '@site/docs/console/images/dashboard_reglages_carte.jpg'
import onglets from '@site/docs/console/images/dashboard_onglets.jpg'
import alertesSelection from '@site/docs/console/images/dashboard_alertes_selection.jpg'
import consommation from '@site/docs/console/images/dashboard_consommation_options.jpg'
import commandes from '@site/docs/console/images/dashboard_commandes_options.jpg'
import compteurs from '@site/docs/console/images/dashboard_compteurs.jpg'
import activite from '@site/docs/console/images/dashboard_activite_options.jpg'

Le tableau de bord de la Console Cloud Temple rassemble les informations de votre tenant sous forme de **cartes** : alertes, consommation, quotas, activité, support et ressources. Vous pouvez choisir les cartes affichées, régler leur contenu et les répartir dans des onglets.

<img src={vueEnsemble} alt="Vue d'ensemble d'un tableau de bord personnalisé en mode clair : onglet Exploitation avec les cartes Quotas, Occupation de l'infrastructure, Support et Incidents ; valeurs masquées" />

*Exemple de disposition personnalisée dans l'onglet Exploitation. Les valeurs des compteurs et des jauges sont masquées pour cette illustration.*

Cette page décrit le tableau de bord d'un **tenant**. La [vue organisation](./console_quickstart.md#vue-organisation) possède son propre tableau de bord.

## Accéder au tableau de bord

1. Connectez-vous à la Console et [choisissez votre tenant de travail](./onboarding.md#choisir-votre-tenant-de-travail).
2. Ouvrez **Tableau de bord** dans la navigation.

La disposition initiale présente **Mes alertes**, **Consommation**, **Mes commandes** et **Activité des dernières 24 h**, selon les services et les droits disponibles. Utilisez le bouton **Rafraîchir** en haut de la page pour recharger les données.

:::info[Un contenu adapté à vos accès]
Le catalogue des cartes et les informations proposées dépendent des produits activés sur le tenant, des ressources disponibles et de vos permissions. Personnaliser le tableau de bord ne donne aucun droit supplémentaire sur les services.
:::

## Ajouter et régler une carte

<img src={personnaliser} alt="Bouton Personnaliser et bouton de rafraîchissement du tableau de bord" />

1. Cliquez sur **Personnaliser** en haut de la page.
2. Cliquez sur **Ajouter une carte** dans la grille.
3. Dans le **Catalogue des cartes**, cliquez sur **Ajouter** à côté du type souhaité.
4. Réglez la carte dans le volet qui s'ouvre à droite de la page.
5. Cliquez sur **Terminer** pour quitter la personnalisation.

<img src={catalogue} alt="Extrait du catalogue proposant les cartes Alertes, Consommation, Quotas, Occupation, Support, Incidents et Interventions" style={{maxWidth: 380}} />

Un même type de carte peut être ajouté plusieurs fois avec des réglages différents. Vous pouvez, par exemple, créer une carte d'alertes critiques et une seconde pour l'ensemble des alertes, ou séparer les commandes ouvertes des commandes fermées.

En mode personnalisation, le bouton de paramètres au-dessus de chaque carte permet de rouvrir ses réglages. Les changements s'appliquent au fur et à mesure. Fermer le volet revient à la grille sans annuler les modifications.

### Nom, largeur et densité

- **Nom de la carte** : saisissez un titre de 60 caractères maximum dans son en-tête ou dans le volet de paramètres. Effacez le titre personnalisé pour retrouver celui du type de carte.
- **Largeur** : choisissez le nombre de colonnes occupées ou étirez le bord droit de la carte. La grille comporte jusqu'à quatre colonnes, selon la largeur de l'écran.
- **Densité** : choisissez **Compacte** ou **Confortable** pour adapter la présentation des chiffres, des jauges et des listes.

La hauteur suit le contenu. Les cartes **Mes commandes** et **Activité des dernières 24 h** permettent aussi de choisir une hauteur de **4, 6 ou 10 lignes**.

<img src={reglages} alt="Réglages d'une carte : nom, largeur de une à quatre colonnes et densité compacte ou confortable" style={{maxWidth: 380}} />

### Déplacer ou retirer une carte

Sur un écran permettant le déplacement, faites glisser la carte par sa poignée ou son en-tête vers l'emplacement souhaité. Sur un écran étroit, les cartes s'empilent et les possibilités de largeur et de déplacement s'adaptent à l'espace disponible.

Pour retirer une carte, cliquez sur sa corbeille puis confirmez. Le bouton **Annuler** du message affiché permet de revenir sur ce retrait pendant quelques secondes. Il concerne la dernière action annulable, et ne constitue pas un historique de toutes vos modifications. Vous pouvez également ajouter de nouveau ce type de carte depuis le catalogue.

Retirer une carte modifie uniquement votre tableau de bord : les ressources qu'elle présente restent disponibles dans les pages des services.

## Répartir les cartes en onglets

Les onglets permettent de regrouper les cartes par usage, par exemple pour le suivi des alertes, de la consommation ou des opérations. Le tableau de bord peut contenir jusqu'à **huit onglets**.

1. Activez **Personnaliser**.
2. Cliquez sur **Répartir en onglets** pour créer un deuxième onglet. Le bouton **+** de la barre permet ensuite d'en ajouter d'autres.
3. Sélectionnez un onglet puis utilisez son crayon pour le renommer.
4. Pour déplacer une carte vers un autre onglet, choisissez l'**Onglet** de destination dans ses paramètres. Vous pouvez aussi déposer la carte sur l'onglet de destination par glisser-déposer.
5. Cliquez sur **Terminer**.

<img src={onglets} alt="Onglets Principal et Infrastructure, avec les commandes de renommage, suppression, ajout d'onglet et ajout de carte" />

La corbeille de l'onglet sélectionné permet de le supprimer après confirmation, avec les cartes qu'il contient. Le dernier onglet ne peut pas être supprimé. Lorsque la disposition ne comporte plus qu'un onglet, la barre d'onglets disparaît après la personnalisation.

## Choisir les informations à afficher

| Carte | Informations affichées | Réglages spécifiques |
| --- | --- | --- |
| **Mes alertes** | Alertes des ressources et services accessibles. | Alertes surveillées, regroupées par produit ; niveau minimum **Attention** ou **Critique** ; affichage **Liste** ou **Par domaine**. |
| **Consommation** | Consommation du mois en cours ou évolution mensuelle, avec accès au gestionnaire des coûts. | Période, prévision de fin de mois, comparaison au mois précédent ; historique de 3, 6 ou 12 mois, ou durée automatique selon la largeur ; répartition par produit ou total. |
| **Quotas** | Utilisation des quotas pour les produits qui exposent cette information. | Produits à afficher. |
| **Occupation de l'infrastructure** | Taux d'occupation CPU, RAM et stockage des infrastructures VMware et OpenIaaS, lorsque les métriques sont accessibles. | Produits à afficher. |
| **Support** | Tickets ouverts, réponses et validations attendues, incidents de support. | Compteurs à afficher. |
| **Incidents** | Incidents ouverts sur le tenant et incidents mutualisés. | Compteurs à afficher. |
| **Interventions** | Interventions en cours et planifiées. | Compteurs à afficher. |
| **Mes commandes** | Dernières commandes ouvertes ou fermées et leur état. | Statut, produits et nombre de lignes. |
| **Activité des dernières 24 h** | Activités créées au cours des dernières 24 heures, avec leur état et les informations de progression ou d'échec disponibles. | Toutes les activités ou les échecs uniquement ; nombre de lignes. |
| **Mes ressources** | Compteurs de ressources des produits accessibles. | Compteurs à afficher, regroupés par produit. |

### Lire les alertes

Dans les paramètres de **Mes alertes**, cochez les alertes à surveiller. Chaque produit peut être déplié pour sélectionner les alertes une par une ; sa case permet de sélectionner ou désélectionner tout le groupe. Vous pouvez ainsi surveiller les machines virtuelles en erreur sans afficher toutes les alertes du produit.

<img src={alertesSelection} alt="Sélection des alertes surveillées, avec le groupe VM Instances déplié" style={{maxWidth: 380}} />

Le niveau **Attention** inclut les avertissements et les alertes critiques ; le niveau **Critique** ne conserve que les alertes critiques. Avec ce dernier niveau, les paramètres ne proposent que les alertes susceptibles d'être critiques.

L'affichage **Par domaine** regroupe les alertes. Selon le domaine, un clic ouvre directement la page concernée ou filtre la liste dans la carte. **Tout afficher** retire ce filtre. Les alertes qui disposent d'un lien permettent d'accéder à la page correspondante.

Un message **Aucune alerte en cours** concerne uniquement les alertes surveillées et les données accessibles. Si un chargement échoue, la carte signale les domaines concernés : cette erreur ne doit pas être interprétée comme une absence d'alerte.

### Interpréter la consommation, les quotas et l'occupation

- **Consommation** : choisissez **Mois en cours** pour une synthèse, ou **Plusieurs mois** pour suivre l'évolution. Activez les informations de prévision de fin de mois et de comparaison au mois précédent selon votre besoin. Pour l'historique, choisissez une durée automatique selon la largeur de la carte, ou fixez 3, 6 ou 12 mois, puis un affichage **Par produit** ou **Total**. La prévision est une estimation. Pour consulter le détail, ouvrez le [Gestionnaire des coûts](./billing/concepts.md).
- **Quotas** : les jauges représentent l'utilisation des limites du produit. Pour VM Instances, le quota maximum reste soumis au stock disponible.
- **Occupation de l'infrastructure** : les chiffres correspondent à la dernière valeur disponible, moyennée sur les hôtes et les espaces de stockage. Ils décrivent l'occupation de l'infrastructure, et non le taux d'utilisation d'un quota. Une mesure absente ou en erreur apparaît comme indisponible, pas comme une occupation nulle.

<img src={consommation} alt="Options de consommation : période, informations complémentaires et durée de l'historique" style={{maxWidth: 380}} />

Pour les cartes **Quotas** et **Occupation de l'infrastructure**, cochez les produits souhaités dans les paramètres. Deux cartes séparées peuvent servir à comparer les produits, avec un titre propre à chacune.

### Sélectionner les compteurs

Les cartes **Support**, **Incidents**, **Interventions** et **Mes ressources** proposent une liste de compteurs à cocher. Pour les ressources, dépliez le produit pour choisir chaque compteur, ou utilisez la case du produit pour sélectionner le groupe. Par exemple, une carte peut afficher les machines virtuelles VMware et une autre les zones de disponibilité.

<img src={compteurs} alt="Choix des compteurs de ressources, avec les machines virtuelles et les zones de disponibilité VMware" style={{maxWidth: 380}} />

### Filtrer les commandes

Dans **Mes commandes**, choisissez le statut **Ouvert** ou **Fermé**, les produits à suivre et le nombre de lignes à afficher. Ajoutez deux cartes si vous souhaitez conserver les deux vues côte à côte. Le lien **Tout voir** donne accès à la page complète des commandes.

<img src={commandes} alt="Paramètres des commandes : hauteur de 4, 6 ou 10 lignes, densité et statut ouvert ou fermé" style={{maxWidth: 380}} />

### Consulter les activités

Choisissez **Toutes** ou **Échecs uniquement** dans les paramètres, puis 4, 6 ou 10 lignes selon la place souhaitée.

<img src={activite} alt="Paramètres de la carte Activité des dernières 24 h : hauteur, densité et filtre des échecs" style={{maxWidth: 380}} />

Lorsque la carte est réglée sur **Toutes**, les filtres **Toutes**, **Échecs** et **En cours** permettent de choisir les activités listées. Cliquez sur une activité pour en consulter le détail.

Le périmètre est celui de vos droits sur le journal d'activités. Lorsqu'il est limité à vos opérations, la carte affiche **Vos activités uniquement**. Pour un historique plus large, utilisez la page [Logs](./console_quickstart.md#journalisation---suivi-des-activités).

### Exemples d'organisation

- **Exploitation** : un onglet avec les alertes critiques en pleine largeur, les activités en échec et les interventions planifiées.
- **Capacité** : un onglet regroupant les quotas, l'occupation de l'infrastructure et les compteurs de ressources, avec une carte par produit si nécessaire.
- **Suivi des coûts et des demandes** : un onglet avec l'historique de consommation sur 12 mois, les commandes ouvertes et les tickets en attente de réponse.

Ces exemples se composent avec les cartes disponibles pour votre utilisateur. Ils ne sont pas des modèles à importer : ajoutez les cartes et leurs filtres depuis le catalogue.

## Enregistrer et retrouver votre disposition

La disposition, les onglets et les réglages des cartes sont propres à **votre utilisateur et au tenant sélectionné**. Ils sont enregistrés automatiquement pendant la personnalisation. Après avoir effectué vos modifications, cliquez sur **Terminer** et vérifiez le message confirmant l'enregistrement.

Une disposition enregistrée peut être retrouvée avec le même compte sur le même tenant depuis un autre navigateur ou appareil. Les autres utilisateurs conservent leur propre disposition. Chaque tenant possède ses réglages.

:::warning[Si l'enregistrement échoue]
Un message indique que les modifications n'ont pas pu être enregistrées et ne sont, pour l'instant, conservées que dans ce navigateur. Elles ne sont alors pas garanties sur un autre appareil. Si le tableau de bord est signalé comme trop volumineux, retirez quelques cartes ou compteurs.
:::

À la prochaine ouverture, la Console tente de reprendre les changements conservés localement. Si une autre disposition a entre-temps été enregistrée sur un autre appareil, elle remplace les changements locaux non enregistrés ; un message vous en informe.

## Revenir à la disposition initiale

En mode **Personnaliser**, cliquez sur **Réinitialiser**. Cette action rétablit la disposition initiale et ses cartes, selon vos accès, en remplaçant vos onglets et réglages personnalisés. Le bouton **Annuler** du message de confirmation permet de revenir à la disposition précédente tant que ce message est affiché.

## Comprendre un état vide ou une erreur

| Message ou situation | Action possible |
| --- | --- |
| Une carte n'apparaît pas dans le catalogue. | Vérifiez les produits activés sur le tenant et vos permissions auprès de son administrateur. |
| **Rien à afficher** dans une carte. | Ouvrez ses paramètres et sélectionnez les informations à présenter. |
| Aucune activité, commande ou alerte. | Vérifiez la période, le statut et les filtres choisis. Un résultat vide est distinct d'une erreur de chargement. |
| Des données n'ont pas pu être chargées. | Utilisez le bouton de nouvelle tentative de la carte, lorsqu'il est proposé, ou **Rafraîchir** en haut de la page. |
| **Votre tableau de bord est vide**. | Cliquez sur **Personnaliser** pour ajouter des cartes ou réinitialiser la disposition. |

Si une erreur persiste, [contactez le support](./console_quickstart.md#accès-au-support-technique) en précisant la carte concernée et le message affiché.
