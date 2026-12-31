---
title: Questions fréquentes
---

## Quelle est la différence entre les types Dédié et Mutualisé ?

Le type désigne l'infrastructure qui héberge les instances du VPC (routeurs, passerelle). Avec le type **Dédié**, elles sont déployées sur votre infrastructure IaaS OpenSource : ce type nécessite une souscription à l'offre IaaS OpenSource et au moins une zone de disponibilité OpenIaaS. Avec le type **Mutualisé**, elles sont hébergées sur l'infrastructure mutualisée de Cloud Temple. Dans les deux cas, un VPC appartient à un seul tenant. Voir [Modes de déploiement](./concepts.md#modes-de-déploiement).

## Combien de VPC et de réseaux privés puis-je créer ?

8 VPC par tenant et 16 réseaux privés par VPC. Voir [Limites](./concepts.md#limites).

## Quelles plages d'adresses puis-je utiliser pour un réseau privé ?

Une plage IPv4 privée, dans les plages RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), de taille `/24` ou plus grande. Les réseaux privés d'un même VPC ne doivent pas se chevaucher.

## Pourquoi les adresses de mes machines commencent-elles à .10 ?

Dans chaque réseau privé, les adresses attribuables aux machines commencent à l'adresse réseau + 10 (`192.168.1.10` pour `192.168.1.0/24`). Les adresses précédentes sont réservées au VPC : la passerelle utilise la première (`192.168.1.1`).

## Quelles machines puis-je connecter à un réseau privé du VPC ?

Les machines virtuelles IaaS OpenSource, IaaS VMware et VM Instances. Pour une machine virtuelle IaaS OpenSource ou IaaS VMware, voir le tutoriel [Configuration réseau de la VM](./tutorials/vm_configuration.md).

## Ma machine n'obtient pas l'adresse IP réservée : que vérifier ?

Deux points :

- l'interface réseau du système d'exploitation de la machine doit être configurée en **DHCP** : c'est le service DHCP du VPC qui lui attribue l'adresse réservée ;
- l'adresse IP réservée doit être associée à l'adresse MAC de cette interface réseau.

## Les machines de deux réseaux privés d'un même VPC peuvent-elles communiquer ?

Oui. Le VPC route le trafic entre ses réseaux privés, sans configuration. Lorsque le pare-feu du VPC est activé, seuls les flux autorisés par ses politiques passent.

## Comment mes machines accèdent-elles à Internet ?

Par la passerelle du VPC, une fois activée : son activation est décrite dans le [guide de démarrage](./quickstart.md). L'adresse vue par le service distant dépend de la machine :

- sans IP flottante, c'est l'adresse IP publique du VPC ;
- avec une IP flottante associée à son adresse IP privée, c'est cette IP flottante.

C'est cette adresse qu'un partenaire qui filtre les connexions entrantes doit autoriser.

## Comment exposer une machine sur Internet ?

Activez la passerelle du VPC, puis associez une IP publique (IP flottante) à l'adresse IP privée de la machine : la traduction d'adresse est automatique. Une IP publique s'associe à une seule adresse IP privée à la fois. Tant que le pare-feu du VPC est désactivé, toutes les connexions entrantes vers l'IP publique atteignent la machine, quel que soit le port : avant l'association, limitez-les aux services à publier, avec le [pare-feu du VPC](./firewall.md) ou celui de la machine. Voir le tutoriel [Configuration réseau de la VM](./tutorials/vm_configuration.md).

## Comment définir le DNS inverse (PTR) d'une IP publique ?

Dans l'onglet **IPs publiques** du VPC, choisissez **Modifier** dans le menu d'actions de l'IP, puis renseignez le champ **Enregistrement PTR**. Une IP publique non associée se trouve dans la liste **IPs publiques** à la racine du menu VPC. Cloud Temple ne vérifie pas que ce nom désigne l'adresse : créez aussi l'enregistrement A correspondant dans votre zone DNS. La publication du PTR peut prendre jusqu'à une heure : vérifiez-la avec `dig -x <IP publique>`. Voir [Enregistrement PTR d'une IP publique](./tutorials/vm_configuration.md#3-enregistrement-ptr-dune-ip-publique-optionnel).

## Comment libérer un pool qui héberge un nœud du VPC ?

Avec le type **Dédié**, les nœuds du VPC (ses routeurs et sa passerelle) sont déployés sur vos pools IaaS OpenSource. Certaines opérations sur un pool, comme le redémarrage de son hôte master ou la mise en maintenance de son dernier Block Storage disponible, échouent tant qu'il en héberge un : migrez d'abord le nœud vers un autre pool. Voir [Migrer un nœud du VPC](./tutorials/node_migration.md).

## Comment configurer le pare-feu du VPC ?

Dans l'onglet **Pare-feu** du VPC, dans la Console, ou par l'API : vous y définissez des groupes d'adresses IP, des services et les politiques qui autorisent les flux entre ces groupes. Voir [Pare-feu](./firewall.md) et le tutoriel [Filtrer les flux avec le pare-feu](./tutorials/firewall_configuration.md).

## Mes machines n'accèdent plus à Internet depuis l'activation du pare-feu : pourquoi ?

Une fois activé, le pare-feu refuse aussi les flux sortants. Créez une politique dont la destination est le groupe **Internet**, pour les services nécessaires : par exemple **Tout le VPC** vers **Internet** pour `https`. Voir [Flux avec Internet](./firewall.md#flux-avec-internet).

## Le pare-feu filtre-t-il les flux à l'intérieur d'un réseau privé ?

Pas entre adresses privées : ces échanges ne passent pas par le pare-feu. En revanche, une connexion vers l'IP publique d'une machine du même réseau privé passe par la passerelle du VPC : une fois activé, le pare-feu la bloque par défaut. Au sein d'un réseau privé, utilisez donc l'adresse privée. Une segmentation plus fine relève du client (pare-feu des machines ou équipement de sécurité dédié). Voir la [matrice de responsabilités (RACI) VPC](../../contractual/network/raci_vpc.md).

## Le VPC propose-t-il le peering entre VPC, un VPN, l'IPv6 ou des routes statiques ?

Pas aujourd'hui. Suivez l'évolution du produit sur la [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3AVPC).
