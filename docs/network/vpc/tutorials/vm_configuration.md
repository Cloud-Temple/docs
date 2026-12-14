---
title: Configuration Réseau de la VM
---
import vpcCreateNetworkAdaptersVmModale from '@site/docs/network/vpc/images/vpc_create_network_adapters_vm_modale.png'
import vpcCreateNetworkAdaptersVmSelectNetworks from '@site/docs/network/vpc/images/vpc_create_network_adapters_vm_select_networks.png'
import vpcCreateNetworkAdaptersVm from '@site/docs/network/vpc/images/vpc_create_network_adapters_vm.png'
import vpcDetailIpsPub from '@site/docs/network/vpc/images/vpc_detail_ips_pub.png'
import vpcIpPubAssociate from '@site/docs/network/vpc/images/vpc_ip_pub_associate.png'
import vpcIpPubEditPtr from '@site/docs/network/vpc/images/vpc_ip_pub_edit_ptr.png'
import vpcMacAddressAssociateModale from '@site/docs/network/vpc/images/vpc_mac_address_associate_modale.png'

# Configuration Réseau de la VM

Ce tutoriel vous guide pour connecter une machine virtuelle à un réseau VPC et lui attribuer une IP statique (privée), ainsi qu'une IP publique et son enregistrement PTR si nécessaire.

## Prérequis

* Avoir un VPC et un réseau privé créés.
* Avoir une VM déployée (IaaS Open Source ou VMware).

## 1. Attribution d'une IP Privée Statique

Vous pouvez fixer l'IP privée de votre VM de deux manières.

### Méthode A : Depuis la Machine Virtuelle (Recommandé)

Cette méthode vous permet de configurer le réseau et l'IP en une seule étape lors de la création de l'interface.

1. Accédez à la vue de détail de votre machine virtuelle.
2. Allez dans l'onglet **Adaptateurs réseaux**.
3. Cliquez sur le bouton **Nouvel adaptateur réseau** pour ajouter une interface.
<img src={vpcCreateNetworkAdaptersVm} />

4. Dans la modale, sélectionnez votre réseau VPC.
<img src={vpcCreateNetworkAdaptersVmModale} />

5. Une fois le réseau sélectionné, choisissez une des IPs statiques disponibles.
<img src={vpcCreateNetworkAdaptersVmSelectNetworks} />

6. Validez la création.

> **Note** : Vous pouvez éditer l'adaptateur réseau ultérieurement pour changer de réseau si nécessaire.

### Méthode B : Depuis la vue Réseaux Privés

Cette méthode est utile pour réserver une IP avant la création de la VM ou pour modifier une association existante.

1. Accédez à la vue détaillée de votre VPC, onglet **Réseaux Privés**.
2. Dépliez le pool d'adresses IPs du réseau concerné.
3. Cliquez sur l'action "Associer à une adresse MAC" pour une IP disponible.
4. Dans la modale, associez l'une des IPs statiques à une adresse MAC d'une VM.
<img src={vpcMacAddressAssociateModale} />

> **Note** : Les IPs attribuables commencent à l'adresse réseau + 10 (par exemple `192.168.1.10` pour `192.168.1.0/24`). Les adresses précédentes sont réservées au VPC.

## 2. Association d'une IP Publique (Optionnel)

Si vous souhaitez rendre votre VM accessible depuis Internet. La passerelle du VPC doit être activée (voir le [guide de démarrage](../quickstart.md)). Une IP publique s'associe à une seule IP statique à la fois.

:::warning[Limiter les services exposés avant l'association]
Tant que le pare-feu du VPC est désactivé, toutes les nouvelles connexions venues d'Internet vers l'IP publique atteignent la machine, quels que soient le port et le protocole. Une fois le pare-feu activé, seules passent celles qu'une politique depuis **Internet** autorise. Avant l'association, vérifiez donc que le [pare-feu du VPC](../firewall.md) ou celui de la machine n'autorise que les services que vous souhaitez publier.
:::

1. Depuis la vue détaillée de votre VPC, accédez à l'onglet **IPs publiques**.
<img src={vpcDetailIpsPub} />

2. Cliquez sur le bouton **Associer une IP publique**.

3. Dans la modale, sélectionnez le réseau privé et l'IP statique cible, puis validez l'association.
<img src={vpcIpPubAssociate} />

4. Une fois l'association effectuée, vous pouvez utiliser cette adresse IP publique pour joindre votre VM.

## 3. Enregistrement PTR d'une IP publique (Optionnel)

L'enregistrement PTR associe un nom à l'IP publique, pour la résolution DNS inverse.

1. Depuis la vue détaillée de votre VPC, onglet **IPs publiques**, ouvrez le menu d'actions de l'IP, puis cliquez sur **Modifier**. Cet onglet n'affiche que les IPs publiques associées à une IP statique du VPC : pour une IP publique non associée, passez par la liste **IPs publiques** à la racine du menu VPC, qui propose la même action.

2. Dans le champ **Enregistrement PTR**, saisissez le nom souhaité, par exemple `mail.example.com`, puis cliquez sur **Sauvegarder**.
<img src={vpcIpPubEditPtr} alt="Saisie de l'enregistrement PTR d'une IP publique dans la Console" />

3. Une fois la modification effectuée, le nom s'affiche dans la colonne **Enregistrement PTR** de l'onglet **IPs publiques**, ainsi que dans la liste des IPs statiques du réseau privé, à côté de l'IP publique associée. La publication sur le DNS public peut prendre jusqu'à une heure : avant de vous appuyer sur ce nom, vérifiez qu'il est publié en interrogeant le DNS inverse, par exemple avec `dig -x <IP publique>`.

Le nom se compose de lettres, de chiffres, de tirets et de points, sans point final : 63 caractères au plus entre deux points, 255 au total. Pour retirer l'enregistrement, videz le champ, puis sauvegardez. Lorsque vous libérez l'IP publique, son enregistrement PTR est supprimé.

> **Note** : Cloud Temple ne vérifie pas que le nom désigne bien l'adresse. Créez aussi l'enregistrement A correspondant dans votre zone DNS.

## Configuration de l'OS Invité

**Important** : Pour que l'IP statique (privée) soit correctement attribuée, assurez-vous que l'interface réseau de votre système d'exploitation invité (OS) est configurée en mode **DHCP**. Le service DHCP du VPC se chargera d'assigner l'adresse réservée.
