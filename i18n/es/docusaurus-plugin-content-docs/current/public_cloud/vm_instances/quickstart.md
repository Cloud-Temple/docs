---
title: Guía de inicio
---

import dashboardQuotas from '@site/docs/console/images/dashboard_quotas_options.jpg'
import consoleNavigation from '@site/docs/console/images/console_navigation.jpg'

## Prerrequisitos

Antes de comenzar, asegúrese de contar con lo siguiente:

- Un **Tenant Cloud Temple** activo
- Una suscripción al **Support Standard** como mínimo para un cliente directo; el **Support Basic** está destinado a clientes acompañados por un partner formado (voir la [FAQ](./faq))
- Los permisos necesarios en su organización Cloud Temple

## Acceder al servicio VM Instances

Inicie sesión en la **Console Cloud Temple** y navegue hasta **VM Instances** desde el menú principal.

El [tableau de bord du tenant](../../console/dashboard.md) puede personalizarse para seguir VM Instances. Agregue una tarjeta **Quotas** y marque **VM Instances** en sus parámetros para mostrar el uso de las cuotas. Una tarjeta **Mes ressources** permite mostrar el contador de máquinas virtuales. La información disponible depende de sus permisos.

<img src={dashboardQuotas} alt="Paramètres de la carte Quotas, avec le produit VM Instances sélectionné" style={{maxWidth: 380}} />

Seleccione **VM Instances** en la barra lateral izquierda.

<img src={consoleNavigation} alt="Menu de la Console contenant l'entrée VM Instances" style={{maxWidth: 270}} />

Llegará a la lista de sus VM Instances:

![Liste des VM Instances](@site/docs/public_cloud/vm_instances/images/vm_instances_liste.png)

La tabla muestra para cada VM: su nombre, su estado (Allumée / Éteinte), la zona de disponibilidad, la familia de instancia, el modelo, así como los recursos asignados (CPU, RAM, Taille disque).

## Desplegar una máquina virtual

Haga clic en el botón **+ Nouvelle machine virtuelle** en la parte superior derecha para abrir el asistente de creación. Este asistente se desarrolla en **9 étapes**.

### Étape 1 — Famille d'instance

![Étape 1 : Famille d'instance](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape1_famille.png)

Elija la **famille d'instance** adecuada para su carga de trabajo:

| Familia | Descripción | CPU |
|---------|-------------|-----|
| **Development** | Coste optimizado, para entornos de prueba y aceptación | Compartidos |
| **General Purpose** | Equilibrio óptimo vCPU/RAM para cargas estándar | Compartidos |

:::info
La famille **Performance** (vCPU dédiés) est disponible via le gabarit personnalisé.
:::

### Étape 2 — Zone de disponibilité

![Étape 2 : Zone de disponibilité](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape2_az.png)

Seleccione la **zone de disponibilité (AZ)** en la que su VM será alojada (ex : `fr1-az01`).

Ce choix ne nécessite pas de souscrire l'activation AZ facturée de l'offre
IaaS : cette souscription n'est pas un prérequis de VM Instances.

### Étape 3 — Choisir une image

![Étape 3 : Choisir une image](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape3_template.png)

Explore el catálogo de imágenes disponibles a través de las pestañas **OS** y **Appliances**:

- **Debian 13** (Trixie)
- **Rocky Linux**
- Et d'autres systèmes disponibles dans la Marketplace Cloud Temple

Seleccione el sistema operativo deseado y elija la versión en el menú desplegable asociado.

### Étape 4 — Gabarit

![Étape 4 : Gabarit](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape4_gabarit.png)

Elija un **gabarit prédéfini** o cree un **gabarit Custom**:

- `dev-1` : 1 vCPU
- `dev-2` : 2 vCPU / 8 Go RAM (sélectionné par défaut)
- **Custom** : saisissez librement le nombre de vCPU et la quantité de RAM

### Étape 5 — Nom et politique de sauvegarde

![Étape 5 : Nom et politique de sauvegarde](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape5_nom_sauvegarde.png)

Renseignez :

| Parámetro | Descripción |
|-----------|-------------|
| **Nom** | Nom unique de votre VM dans le tenant |
| **Politique de sauvegarde** | `No Backup` par défaut, ou une politique de rétention si l'option sauvegarde est souscrite |

Cette étape affiche également un récapitulatif du système d'exploitation sélectionné et de la taille du disque système.

### Étape 6 — Cloud Init

![Étape 6 : Cloud Init](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape6_cloudinit.png)

Cette étape est **optionnelle**. Elle permet de pré-configurer votre VM au premier démarrage via deux éditeurs :

- **Cloud Config** : injection de clés SSH, configuration du hostname, installation de paquets, etc.
- **Network Config** : configuration réseau statique (format Netplan)

Exemple de Cloud Config minimal :

```yaml
#cloud-config
hostname: mon-serveur-01
ssh_authorized_keys:
  - ssh-rsa AAAA...votre_cle_publique
packages:
  - htop
```

Une case à cocher permet de **supprimer le disque de configuration Cloud Init** après le premier démarrage (recommandé pour la sécurité).

### Étape 7 — Disques

![Étape 7 : Disques](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape7_disques.png)

Configurez le ou les disques de votre VM :

- **Disque système** : créé automatiquement (`system-disk-1`), taille déterminée par l'OS
- **Disques additionnels** : ajoutez des volumes supplémentaires avec le nom, la capacité et le type de stockage souhaités

Deux types de stockage sont disponibles :

| Tipo | IOPS |
|------|------|
| **Standard** | ~1 500 IOPS/To |
| **Enterprise** | ~7 500 IOPS/To |

### Étape 8 — Adaptateurs Réseaux

![Étape 8 : Adaptateurs Réseaux](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape8_reseau.png)

Associez votre VM à un réseau depuis le menu déroulant. Deux types de réseaux sont disponibles :

- **Backbone privé** (ex : PACKFR) : réseau privé mutualisé avec isolation logique
- **VPC** : réseau privé entièrement dédié avec segmentation avancée

### Étape 9 — Sommaire

![Étape 9 : Sommaire](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape9_sommaire.png)

Vérifiez le récapitulatif complet avant de lancer le provisionnement :

- Informations générales (famille, AZ, modèle, nom, sauvegarde)
- Gabarit (CPU, RAM)
- Configuration Cloud Init
- Disques virtuels
- Réseau

Cliquez sur **Créer** pour lancer le déploiement. La VM est provisionnée en quelques minutes.

## Gérer vos machines virtuelles

Depuis la liste, cliquez sur une VM pour ouvrir son panneau de détail.

### Onglet Informations

![Détail VM - Informations](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_informations.png)

Consultez et modifiez les paramètres de votre VM :
- Nom, UUID, zone de disponibilité
- Famille d'instance, modèle OS
- CPU, RAM (modifiables à VM éteinte)
- Politique de sauvegarde

Des icônes d'actions permettent de **démarrer**, **arrêter**, **redémarrer** ou **ouvrir la console** de la VM.

### Onglet Disques

![Détail VM - Disques](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_disques.png)

Consultez les disques attachés et ajoutez des volumes supplémentaires via le bouton **+ Ajouter un disque**.

Depuis ce même bouton, vous pouvez également [importer une image VHD ou VMDK depuis le stockage objet](tutorials/import_disks.md) pour l'attacher comme nouveau disque de données.

### Onglet Adaptateurs Réseaux

![Détail VM - Réseau](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_reseau.png)

Consultez les interfaces réseau de la VM (nom du réseau, adresse MAC, adresse IPv4/IPv6).

### Onglet Snapshots

![Détail VM - Snapshots](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_snapshots.png)

Créez et gérez des snapshots de votre VM via le bouton **+ Créer un snapshot**. Les permissions requises sont détaillées dans le tutoriel [Prendre et gérer les snapshots](./tutorials/snapshots.md#prerrequisitos).

### Onglet Santé

Dans la fiche de la VM, ouvrez l'onglet **Santé** pour consulter son historique d'utilisation du CPU et de la mémoire, les débits de lecture et d'écriture par disque et les IOPS de lecture et d'écriture de la VM.

Les graphiques disque mesurent l'activité de lecture et d'écriture. La capacité provisionnée est indiquée dans la fiche de la VM.

Pour exploiter ces données dans Grafana ou dans un autre outil compatible PromQL, consultez la [référence des métriques VM Instances dans Observability](../../console/metrics/concepts.md#métricas-vm-instances-en-prometheus).

## Automatisation et Infrastructure as Code

Le service VM Instances est entièrement automatisable :

### Via l'API REST

L'API REST Cloud Temple permet le contrôle programmatique complet du cycle de vie des machines virtuelles.

Référence API : [https://shiva.cloud-temple.com/api/](https://shiva.cloud-temple.com/api/)

### Via Terraform

Le provider Terraform Cloud Temple permet de gérer vos VM Instances en Infrastructure as Code.

```hcl
# Exemple de ressource VM Instances avec Terraform
# Consultez la documentation du provider pour les attributs disponibles
resource "cloudtemple_compute_vm_instance" "example" {
  # ...
}
```

Consultez la [documentation Terraform](/terraform) pour l'installation et la configuration du provider.

## Ressources utiles

- [Documentation publique Cloud Temple](https://docs.cloud-temple.com/home)
- [Référence API](https://shiva.cloud-temple.com/api/)
- [Documentation Terraform](/terraform)
- [Concepts des zones de disponibilité](../../additional_content/concepts_regional.md#zonas-de-disponibilidad)
