---
title: Creare e gestire gli snapshot
---

Gli snapshot consentono di catturare lo stato di una VM in un istante T. Sono utili prima di un aggiornamento maggiore, una migrazione o qualsiasi operazione rischiosa.

## Prerequisiti

- Un'istanza VM nel vostro tenant
- Per consultare gli snapshot: il permesso `public_cloud_vm_instances_read`
- Per creare, eliminare o ripristinare uno snapshot: il permesso `public_cloud_vm_instances_snapshot` **o** il permesso `public_cloud_vm_instances_management`

:::info[Delegare solo gli snapshot]
Il permesso `public_cloud_vm_instances_snapshot` consente l'accesso agli snapshot senza diritto di modifica né di eliminazione sulla VM stessa. Permette di creare un utente o un token di accesso personale (PAT) dedicato, ad esempio per uno script che effettua uno snapshot prima di un intervento. Vedere [PAT limité aux snapshots](../../../console/api.md#pat-limitato-agli-snapshot).
:::

## Fase 1 — Accedere agli snapshot

Dall'elenco delle istanze VM, fate clic sulla riga della vostra VM per aprire il pannello di dettaglio, quindi navigate alla scheda **Snapshot**.

![Détail VM - Snapshots](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_snapshots.png)

Vedete l'elenco degli snapshot esistenti con, per ogni voce: il nome, lo stato e la data di creazione.

## Fase 2 — Creare uno snapshot

Fate clic su **+ Creare un snapshot**.

Inserite un nome esplicito per identificare questo snapshot, ad esempio:
- `avant-mise-a-jour-nginx`
- `prod-2026-04-17-avant-migration`

Fate clic su **Creare**. Lo snapshot passa allo stato **Disponibile** una volta completata la cattura.

:::tip[Best practice di denominazione]
- Includete la **data** nel nome per facilitare l'identificazione
- Specificate il **motivo** dello snapshot (es: avant-upgrade, avant-migration)
- Esempi: `web01-2026-04-17-avant-nginx-upgrade`, `db-prod-avant-migration-v2`
:::

## Fase 3 — Ripristinare da uno snapshot

Per ripristinare la vostra VM allo stato catturato da uno snapshot, fate clic sul menu **Azioni** (icona ⋮) a destra dello snapshot interessato, quindi selezionate **Ripristinare**.

:::caution
Il ripristino da uno snapshot **sovrascrive lo stato attuale** della VM. Tutte le modifiche effettuate dopo la creazione dello snapshot andranno perse. Assicuratevi che tutti i dati importanti siano stati salvati prima di procedere.
:::

## Fase 4 — Eliminare uno snapshot obsoleto

Gli snapshot consumano spazio di archiviazione e sono fatturati di conseguenza. Eliminate gli snapshot diventati inutili per ottimizzare i costi.

Fate clic sul menu **Azioni** (icona ⋮) a destra dello snapshot, quindi selezionate **Eliminare**.

## Best practice generali

| Best practice | Motivo |
|----------------|--------|
| Effettuare uno snapshot **prima di qualsiasi operazione critica** | Consente un rollback rapido in caso di problema |
| **Denominare esplicitamente** gli snapshot | Facilita l'identificazione in caso di emergenza |
| **Eliminare regolarmente gli snapshot obsoleti** | Riduce i costi di archiviazione |
| Non utilizzare gli snapshot come **backup a lungo termine** | Gli snapshot sono legati al ciclo di vita della VM; utilizzate la politica di backup dedicata per la ritenzione a lungo termine |

## Differenza tra snapshot e backup

| | Snapshot | Backup |
|--|----------|------------|
| **Uso** | Punto di rollback rapido (operazioni brevi) | Protezione a lungo termine dei dati |
| **Ritenzione** | Manuale | Configurabile (politica di ritenzione) |
| **Costo** | A Go occupato | Opzione a pagamento aggiuntiva |
| **Configurazione** | Scheda Snapshot della VM | Scheda Informazioni → Politica di backup |
