---
title: Domande frequenti
---

## Qual è la differenza tra i tipi Dedicated e Mutualized?

Il tipo designa l'infrastruttura che ospita le istanze del VPC (router, gateway). Con il tipo **Dedicated**, sono distribuite sulla vostra infrastruttura IaaS OpenSource: questo tipo richiede una sottoscrizione all'offerta IaaS OpenSource e almeno una zona di disponibilità OpenIaaS. Con il tipo **Mutualized**, sono ospitate sull'infrastruttura condivisa di Cloud Temple. In entrambi i casi, un VPC appartiene a un solo tenant. Vedete [Modalità di distribuzione](./concepts.md#modalità-di-distribuzione).

## Quanti VPC e reti private posso creare?

8 VPC per tenant e 16 reti private per VPC. Vedete [Limiti](./concepts.md#limiti).

## Quali intervalli di indirizzi posso usare per una rete privata?

Un intervallo IPv4 privato, negli intervalli RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), di dimensione `/24` o più grande. Le reti private di uno stesso VPC non devono sovrapporsi.

## Perché gli indirizzi delle mie macchine iniziano da .10?

In ogni rete privata, gli indirizzi assegnabili alle macchine iniziano dall'indirizzo di rete + 10 (`192.168.1.10` per `192.168.1.0/24`). Gli indirizzi precedenti sono riservati al VPC: il gateway utilizza il primo (`192.168.1.1`).

## Quali macchine posso collegare a una rete privata del VPC?

Le macchine virtuali IaaS OpenSource, IaaS VMware e VM Instances. Per una macchina virtuale IaaS OpenSource o IaaS VMware, vedete il tutorial [Configurazione della rete della VM](./tutorials/vm_configuration.md).

## La mia macchina non ottiene l'indirizzo IP riservato: cosa verificare?

Due punti:

- l'interfaccia di rete del sistema operativo della macchina deve essere configurata in **DHCP**: è il servizio DHCP del VPC ad assegnarle l'indirizzo riservato;
- l'indirizzo IP riservato deve essere associato all'indirizzo MAC di questa interfaccia di rete.

## Le macchine di due reti private di uno stesso VPC possono comunicare?

Sì. Il VPC instrada il traffico tra le sue reti private, senza configurazione. Con il firewall del VPC attivato, passano solo i flussi autorizzati dalle sue policy.

## Come accedono a Internet le mie macchine?

Tramite il gateway del VPC, una volta attivato: l'attivazione è descritta nella [guida introduttiva](./quickstart.md). L'indirizzo visto dal servizio remoto dipende dalla macchina:

- senza IP flottante, è l'indirizzo IP pubblico del VPC;
- con un IP flottante associato al suo indirizzo IP privato, è quell'IP flottante.

È questo l'indirizzo che un partner che filtra le connessioni in ingresso deve autorizzare.

## Come esporre una macchina su Internet?

Attivate il gateway del VPC, quindi associate un IP pubblico (IP flottante) all'indirizzo IP privato della macchina: la traduzione dell'indirizzo è automatica. Un IP pubblico si associa a un solo indirizzo IP privato alla volta. Finché il firewall del VPC è disattivato, tutte le connessioni in entrata verso l'IP pubblico raggiungono la macchina, indipendentemente dalla porta: prima dell'associazione, limitatele ai servizi da pubblicare, con il [firewall del VPC](./firewall.md) o quello della macchina. Vedete il tutorial [Configurazione della rete della VM](./tutorials/vm_configuration.md).

## Come definire il DNS inverso (PTR) di un indirizzo IP pubblico?

Nella scheda **Public IPs** del VPC, scegliete **Edit** nel menu delle azioni dell'IP, quindi compilate il campo **PTR record**. Un IP pubblico non associato si trova nell'elenco **Public IPs** alla radice del menu VPC. Cloud Temple non verifica che questo nome punti all'indirizzo: create anche il record A corrispondente nella vostra zona DNS. La pubblicazione del PTR può richiedere fino a un'ora: verificatela con `dig -x <IP pubblico>`. Vedete [Record PTR di un indirizzo IP pubblico](./tutorials/vm_configuration.md#3-record-ptr-di-un-indirizzo-ip-pubblico-opzionale).

## Come liberare un pool che ospita un nodo del VPC?

Con il tipo **Dedicated**, i nodi del VPC (i suoi router e il suo gateway) sono distribuiti sui vostri pool IaaS OpenSource. Alcune operazioni su un pool, come il riavvio del suo host master o la messa in manutenzione del suo ultimo Block Storage disponibile, falliscono finché ne ospita uno: migrate prima il nodo verso un altro pool. Vedete [Migrare un nodo del VPC](./tutorials/node_migration.md).

## Come si configura il firewall del VPC?

Nella scheda **Firewall** del VPC, nella Console, oppure tramite l'API: vi si definiscono gruppi di indirizzi IP, servizi e le policy che autorizzano i flussi tra questi gruppi. Vedete [Firewall](./firewall.md) e il tutorial [Filtrare i flussi con il firewall](./tutorials/firewall_configuration.md).

## Le mie macchine non accedono più a Internet dopo l'attivazione del firewall: perché?

Una volta attivato, il firewall rifiuta anche i flussi in uscita. Create una policy la cui destinazione è il gruppo **Internet**, per i servizi necessari: per esempio **Entire VPC** verso **Internet** per `https`. Vedete [Flussi con Internet](./firewall.md#flussi-con-internet).

## Il firewall filtra i flussi all'interno di una rete privata?

Non tra indirizzi privati: questi flussi non passano dal firewall. Una connessione verso l'IP pubblico di una macchina della stessa rete privata passa invece dal gateway del VPC: una volta attivato, il firewall la blocca per impostazione predefinita. All'interno di una rete privata, utilizzate quindi l'indirizzo privato. Una segmentazione più fine è di responsabilità del cliente (firewall delle macchine o apparecchiatura di sicurezza dedicata). Vedete la [matrice delle responsabilità (RACI) VPC](../../contractual/network/raci_vpc.md).

## Il VPC offre il peering tra VPC, una VPN, l'IPv6 o rotte statiche?

Al momento no. Seguite l'evoluzione del prodotto sulla [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3AVPC).
