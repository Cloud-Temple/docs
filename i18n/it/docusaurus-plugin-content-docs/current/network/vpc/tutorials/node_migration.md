---
title: Migrare un nodo del VPC
---
import vpcNodeMigrationMenu from '@site/docs/network/vpc/images/vpc_node_migration_menu.png'
import vpcNodeMigrationNode from '@site/docs/network/vpc/images/vpc_node_migration_node.png'
import vpcNodeMigrationSummary from '@site/docs/network/vpc/images/vpc_node_migration_summary.png'
import vpcNodeMigrationOpeniaasAlert from '@site/docs/network/vpc/images/vpc_node_migration_openiaas_alert.png'
import vpcNodeMigrationOrder from '@site/docs/network/vpc/images/vpc_node_migration_order.png'

Con il tipo **Dedicated**, le istanze del VPC (router, gateway), chiamate nodi nella Console, sono distribuite sui vostri pool IaaS OpenSource. Questo tutorial sposta un nodo verso un altro dei vostri pool: preparazione, ordine, monitoraggio, poi controlli dopo la migrazione.

:::info[Solo VPC di tipo Dedicated]
La migrazione si applica solo ai VPC di tipo **Dedicated**. I nodi di un VPC di tipo **Mutualized** sono ospitati sull'infrastruttura condivisa di Cloud Temple: non possono essere migrati e la Console non propone l'azione **Migrate a VPC node**.
:::

## Quando migrare un nodo

Alcune operazioni su un pool falliscono finché questo ospita un nodo del VPC. La Console le segnala e propone di migrare il nodo:

* il riavvio o l'aggiornamento dell'host master del pool: l'operazione è bloccata;
* la messa in manutenzione dell'ultimo Block Storage disponibile del pool: l'operazione è bloccata;
* l'eliminazione di un pool o di una zona di disponibilità: la verifica preliminare richiede che nessun nodo di VPC dedicato si trovi nella zona di disponibilità interessata. Spostate ogni nodo interessato verso un pool di un'altra zona di disponibilità.

Se nessun altro dei vostri pool può accogliere il nodo, la Console lo indica: l'operazione è allora possibile solo dopo l'eliminazione del VPC.

## Prerequisiti

* Un VPC di tipo **Dedicated**.
* Un altro pool IaaS OpenSource, nella zona di disponibilità di vostra scelta.
* I diritti `vpc_read`, `vpc_write` e `order_write` per ordinare la migrazione, e `compute_iaas_opensource_read` per elencare i vostri pool.
* Nessun ordine in corso sul VPC, sul nodo, sul suo pool attuale o sul pool di destinazione: la migrazione verrebbe rifiutata.

## Preparare la migrazione

1. Individuate la posizione dei nodi: la colonna **Pools** dell'elenco dei VPC mostra i pool che ospitano i nodi di ogni VPC dedicato.
2. Scegliete un pool di destinazione che non ospiti già un altro nodo dello stesso VPC: due nodi sullo stesso pool riducono la ridondanza del VPC. La Console propone solo pool liberi dagli altri nodi del VPC; se non ne rimane nessuno, propone gli altri pool, con un avviso.
3. Si migra un solo nodo di un VPC alla volta: per spostarne più di uno, effettuate un ordine per nodo, ciascuno al termine del precedente.
4. Pianificate la migrazione al di fuori dei periodi di forte attività dei vostri servizi.

## Effetti della migrazione

* Il nodo viene ricreato sul pool di destinazione, con un nuovo identificativo.
* Gli indirizzi del VPC non cambiano: gateway delle reti private, IP pubblico del VPC, IP pubblici associati alle vostre macchine. Le vostre macchine non richiedono alcuna riconfigurazione.
* Finché l'ordine è in corso, la Console rifiuta un'altra migrazione di un nodo dello stesso VPC. Sul pool di partenza come sul pool di destinazione, blocca anche il riavvio e l'aggiornamento dell'host master, nonché la messa in manutenzione dell'ultimo Block Storage disponibile.

## Ordinare la migrazione

### Dall'elenco dei VPC

1. Nel menu di navigazione, selezionate **Network** quindi **VPC**. Nella scheda **VPCs**, aprite il menu delle azioni del VPC, quindi fate clic su **Migrate a VPC node**. L'azione è proposta solo per un VPC di tipo **Dedicated**.  
<img src={vpcNodeMigrationMenu} alt="Azione Migrate a VPC node nel menu delle azioni di un VPC dedicato" />

2. Alla fase **VPC node**, scegliete il nodo da spostare: l'elenco indica la **Current location** di ciascuno, con la sua zona di disponibilità e il suo pool. Se il VPC ha un solo nodo da spostare, è già selezionato. Fate clic su **Next**.  
<img src={vpcNodeMigrationNode} alt="Scelta del nodo da migrare e della sua posizione attuale" />

3. Alla fase **Target pool**, scegliete il pool di destinazione, quindi fate clic su **Next**.

4. Verificate il **Summary** (nodo, posizione attuale, pool di destinazione), quindi fate clic su **Migrate**.  
<img src={vpcNodeMigrationSummary} alt="Riepilogo della migrazione prima dell'ordine" />

### Da IaaS OpenSource

Quando un nodo blocca un'operazione su un pool, l'avviso della Console propone il pulsante **Migrate a VPC node**. Questo apre la stessa finestra, con il nodo del pool già selezionato.  
<img src={vpcNodeMigrationOpeniaasAlert} alt="Aggiornamento di un host bloccato da un nodo VPC, con il pulsante Migrate a VPC node" />

Senza i diritti necessari, l'avviso lo segnala al posto del pulsante: un utente che li possiede deve migrare il nodo prima dell'operazione.

## Monitorare la migrazione

La migrazione è un ordine, elaborato automaticamente. Si segue nel menu **Marketplace** > **Orders**, con il nome **Migrate a VPC node**, che il filtro **Order type** permette di ritrovare: vedete [Distribuire le risorse](../../../console/orders.md).

Il dettaglio dell'ordine indica il suo stato e le sue date. In **Order details**, riporta il VPC, la **Current location** e la **Target location** del nodo. Una volta terminata la migrazione, l'ordine passa allo stato **Delivered**.  
<img src={vpcNodeMigrationOrder} alt="Dettaglio di un ordine di migrazione di nodo consegnato" />

## Verificare dopo la migrazione

1. Nell'elenco dei VPC, verificate che la colonna **Pools** mostri il pool di destinazione.
2. Da una macchina di ogni rete privata, verificate che conservi il suo indirizzo IP e che i suoi flussi abituali passino: verso le altre reti private e, se il gateway del VPC è attivato, verso Internet.
3. Da Internet, verificate che i servizi esposti tramite un IP pubblico rispondano.
4. Rilanciate l'operazione che il nodo bloccava.
