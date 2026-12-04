---
title: Guida introduttiva a VPC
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

# Guida introduttiva a VPC

Questa guida vi accompagna nella creazione del vostro primo Virtual Private Cloud (VPC) e nel deployment dei vostri primi network privati.

## Prerequisiti

Un VPC di tipo **Dedicated** richiede una sottoscrizione all'offerta **IaaS Open Source** e almeno una zona di disponibilità OpenIaaS. Il tipo **Mutualized** non richiede alcuna infrastruttura preliminare (vedete le modalità di distribuzione nei [concetti](./concepts.md)).

## Passo 1: Accedere alla Console

1. Accedete alla Console Cloud Temple.
2. Nel menu di navigazione, selezionate **Network** quindi **VPC**.

<img src={newTabNetwork} />

## Passo 2: Ordinare un VPC

1. Fate clic sul pulsante **New VPC**.
<img src={vpcCreateButton} />

2. Compilate il modulo guidato:
    * **Name**: Scegliete un nome univoco per identificare il vostro ambiente.
    * **Type**: **Mutualized** o **Dedicated**, a seconda dell'infrastruttura che ospiterà il VPC. Il tipo Dedicated è proposto solo con l'offerta IaaS Open Source e almeno una zona di disponibilità OpenIaaS.
<img src={vpcCreateModal} />

3. Confermate la creazione.

> **Nota**: Il provisioning del VPC è completamente automatizzato.

### Alternativa: Tramite il menu Ordini

È inoltre possibile avviare l'ordine di risorse VPC direttamente dal menu **Marketplace** > **Orders**.

<img src={vpcOrders} />

<img src={vpcOverview} />

## Passo 3: Creare Network Privati (Private Networks)

Una volta che il vostro VPC è attivo:

1. Accedete ai dettagli del vostro VPC facendo clic sul suo nome.
<img src={vpcDetailsView} />

2. Andate nella scheda **Private networks**.
3. Fate clic su **Add network**.
4. Configurate il vostro network:
    * **Name**: Nome del segmento di rete (es: `backend`, `frontend`).
    * **IP range**: intervallo di indirizzi privati in notazione CIDR (es: `192.168.1.0/24`). Deve appartenere agli intervalli RFC 1918, avere una dimensione `/24` o più grande e non sovrapporsi agli altri network del VPC. Gli indirizzi assegnabili alle macchine iniziano dall'indirizzo di rete + 10 (`192.168.1.10` in questo esempio).

Un VPC comprende al massimo 16 network privati.

<img src={vpcNewPrivateNetwork} />

## Passo 4: Attivare la Gateway e Ordinare IP Pubbliche

Per consentire l'accesso a Internet e l'esposizione di servizi:

1. Verificate se la gateway è attivata. In caso contrario, fate clic sul pulsante di attivazione.
<img src={vpcActivateGatewayButton} />

<img src={vpcActivateGatewayModal} />

1. Una volta che la gateway è attiva, andate nella scheda **Public IPs**.
<img src={vpcStaticIps} />

> **Nota**: L'elenco **Public IPs** alla radice del menu VPC mostra tutte le IP pubbliche (associate o meno). La scheda **Public IPs** nei dettagli di un VPC consente di gestire quelle associate a questo VPC (richiede la gateway attiva).

1. Fate clic sul pulsante per ordinare nuove IP, oppure fate clic sull'azione "Associate" per associare uno degli indirizzi IP dell'elenco che non lo è ancora.
<img src={vpcNewStaticIps} />

<img src={vpcStaticIpsAssociate} />
<img src={vpcNewStaticIpsModale} />

1. Selezionate il numero di IP che desiderate ordinare quindi confermate il vostro ordine.

## Passo 5: Collegare le vostre risorse

I vostri network privati sono ora disponibili in tutte le zone di disponibilità (AZ) della regione. Potete collegarvi le vostre macchine virtuali IaaS Open Source, IaaS VMware o VM Instances direttamente dalle rispettive interfacce di configurazione.

Per imparare a configurare un network VPC su una macchina virtuale, consultate il nostro tutorial: [Configurare un IP statico e una VM](./tutorials/vm_configuration.md).
