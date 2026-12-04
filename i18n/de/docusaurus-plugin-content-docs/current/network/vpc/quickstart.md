---
title: Erste Schritte mit VPC
---
import newTabNetwork from '@site/docs/network/vpc/images/new_tab_network.png'
import vpcCreateButton from '@site/docs/network/vpc/images/vpc_create_button.png'
import vpcCreateModal from '@site/docs/network/vpc/images/vpc_create_modale.png'
import vpcOverview from '@site/docs/network/vpc/images/vpc.png'
import vpcDetailsView from '@site/docs/network/vpc/images/vpc_details_view.png'
import vpcNewPrivateNetwork from '@site/docs/network/vpc/images/vpc_new_private_network.png'
import vpcActivateGatewayButton from '@site/docs/network/vpc/images/vpc_activate_gateway_button.png'
import vpcActivateGatewayModal from '@site/docs/network/vpc/images/vpc_activate_gatewat_modale.png'
import vpcOrders from '@site/docs/network/vpc/images/vpc_orders.png'
import vpcStaticIps from '@site/docs/network/vpc/images/vpc_static_ips.png'
import vpcNewStaticIps from '@site/docs/network/vpc/images/vpc_new_static_ips.png'
import vpcNewStaticIpsModale from '@site/docs/network/vpc/images/vpc_new_static_ips_modale.png'
import vpcStaticIpsAssociate from '@site/docs/network/vpc/images/vpc_static_ips_associate_png.png'

# Erste Schritte mit VPC

Dieser Guide begleitet Sie bei der Erstellung Ihres ersten Virtual Private Cloud (VPC) und dem Deployment Ihrer ersten privaten Netzwerke.

## Voraussetzungen

Ein VPC vom Typ **Dedicated** erfordert ein Abonnement des Angebots **IaaS Open Source** und mindestens eine OpenIaaS-Verfügbarkeitszone. Der Typ **Mutualized** erfordert keine vorherige Infrastruktur (siehe die Bereitstellungsmodi in den [Konzepten](./concepts.md)).

## Schritt 1: Zugriff auf die Konsole

1. Melden Sie sich in der Cloud Temple Konsole an.
2. Wählen Sie im Navigationsmenü **Network** und dann **VPC**.

<img src={newTabNetwork} />

## Schritt 2: VPC bestellen

1. Klicken Sie auf die Schaltfläche **New VPC**.
<img src={vpcCreateButton} />

2. Füllen Sie das geführte Formular aus:
    * **Name** : Wählen Sie einen eindeutigen Namen zur Identifizierung Ihrer Umgebung.
    * **Type** : **Mutualized** oder **Dedicated**, je nach der Infrastruktur, die den VPC hosten wird. Der Typ Dedicated wird nur mit dem Angebot IaaS Open Source und mindestens einer OpenIaaS-Verfügbarkeitszone angeboten.
<img src={vpcCreateModal} />

3. Bestätigen Sie die Erstellung.

> **Hinweis** : Die Bereitstellung des VPC ist vollständig automatisiert.

### Alternative: Über das Menü Bestellungen

Sie können die Bestellung von VPC-Ressourcen auch direkt über das Menü **Marketplace** > **Orders** initiieren.

<img src={vpcOrders} />

<img src={vpcOverview} />

## Schritt 3: Private Netzwerke erstellen (Private Networks)

Sobald Ihr VPC aktiv ist:

1. Greifen Sie auf die Details Ihres VPC zu, indem Sie auf dessen Namen klicken.
<img src={vpcDetailsView} />

2. Gehen Sie zum Tab **Private networks**.
3. Klicken Sie auf **Add network**.
4. Konfigurieren Sie Ihr Netzwerk:
    * **Name** : Name des Netzsegments (z. B. `backend`, `frontend`).
    * **IP range** : privater Adressbereich in CIDR-Notation (z. B. `192.168.1.0/24`). Er muss in den Bereichen gemäß RFC 1918 liegen, eine Größe von `/24` oder größer haben und darf sich nicht mit den anderen Netzwerken des VPC überschneiden. Die den Maschinen zuweisbaren Adressen beginnen bei der Netzwerkadresse + 10 (`192.168.1.10` in diesem Beispiel).

Ein VPC umfasst höchstens 16 private Netzwerke.

<img src={vpcNewPrivateNetwork} />

## Schritt 4: Gateway aktivieren und öffentliche IPs bestellen

Um den Internetzugang und die Veröffentlichung von Diensten zu ermöglichen:

1. Prüfen Sie, ob das Gateway aktiviert ist. Falls nicht, klicken Sie auf die Aktivierungsschaltfläche.
<img src={vpcActivateGatewayButton} />

<img src={vpcActivateGatewayModal} />

1. Sobald das Gateway aktiv ist, gehen Sie zum Tab **Public IPs**.
<img src={vpcStaticIps} />

> **Hinweis** : Die Liste **Public IPs** an der Wurzel des VPC-Menüs zeigt alle öffentlichen IPs an (mit oder ohne Zuordnung). Der Tab **Public IPs** in den Details eines VPC dient zur Verwaltung der diesem VPC zugeordneten IPs (erfordert ein aktives Gateway).

1. Klicken Sie auf die Schaltfläche, um neue IPs zu bestellen, oder klicken Sie auf die Aktion "Associate", um eine der Adressen aus der Liste zuzuordnen, die noch nicht zugeordnet ist.
<img src={vpcNewStaticIps} />

<img src={vpcStaticIpsAssociate} />
<img src={vpcNewStaticIpsModale} />

1. Wählen Sie die Anzahl der IPs aus, die Sie bestellen möchten, und bestätigen Sie Ihre Bestellung.

## Schritt 5: Ihre Ressourcen verbinden

Ihre privaten Netzwerke sind nun in allen Verfügbarkeitszonen (AZ) der Region verfügbar. Sie können dort Ihre virtuellen Maschinen aus IaaS Open Source, IaaS VMware oder VM Instances direkt über deren jeweilige Konfigurationsoberflächen verbinden.

Um zu lernen, wie Sie ein VPC-Netzwerk auf einer virtuellen Maschine konfigurieren, lesen Sie unser Tutorial: [Statische IP und VM konfigurieren](./tutorials/vm_configuration.md).
