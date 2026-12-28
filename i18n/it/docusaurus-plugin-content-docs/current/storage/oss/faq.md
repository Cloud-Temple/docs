---
title: Domande frequenti
---

## Is S3 access restricted to the internal network?

No — there is no concept of a "private internal network." Access to the **S3** service is performed **via public IP addresses**. By default, S3 buckets are **private**, and access is controlled through IP address whitelists associated with the bucket.

Allowed IP addresses can be:

- **Dedicated public IPs** assigned to the client within the Cloud Temple infrastructure;
- or **external public IPs** (remote sites, warehouses, factories, partner operators, etc.).

## È possibile avere bucket accessibili dall'esterno?

Sì, ma solo in casi specifici. Il controllo di accesso è gestito **a livello di bucket**, consentendo di definire:

- dei **bucket strettamente privati**, accessibili esclusivamente dalle IP pubbliche autorizzate del cliente;
- dei **bucket parzialmente accessibili**, che consentono l'accesso da IP pubbliche esterne specifiche (siti remoti, partner).

## Cos'è un link di download sicuro S3?

Un **link pre-firmato** (*pre-signed URL*) è un URL temporaneo e firmato che consente l'accesso temporaneo a un oggetto S3 senza esporre credenziali permanenti. Il link contiene un **token** e una **data di scadenza**.

**Caratteristiche:**

- Durata di validità configurabile (es. 5 giorni per impostazione predefinita)
- Generazione tramite API o lato applicazione
- Accesso soggetto alle regole di whitelist IP e alle politiche del bucket

## Can signed URLs be used from outside?

Not if the bucket is restricted by IP list.

Even with a valid signed URL, access will be denied if the request does not originate from an **authorized public IP address** for that bucket.

Example:

> If the bucket is configured to allow only the client's dedicated public IPs, an external user will **not** be able to download the file, even with a temporary link.

## È possibile creare collegamenti temporanei per utilizzi occasionali?

Sì. È possibile generare **collegamenti pre-firmati** su richiesta per condividere file in modo temporaneo. Essi includono un **token di accesso** e scadono dopo il periodo configurato.

Tali collegamenti rimangono sempre soggetti alle **restrizioni IP** del bucket.

## Cosa accade se una richiesta proviene da un'IP non autorizzata?

L'accesso viene **rifiutato** (HTTP 403 – *Access Denied*).

Il servizio verifica:

1. La validità del **token** (se si tratta di un link pre-firmato)
2. L'**indirizzo IP di origine** della richiesta
3. Le **politiche ACL** e le regole configurate sul bucket

Ogni condizione non soddisfatta comporta il rifiuto dell'accesso.

## Perché un account di archiviazione non può accedere a un bucket aggiuntivo?

Un account di archiviazione può accedere al massimo a **10 bucket**. Oltre questo limite, l'assegnazione dell'accesso a un 11° bucket non riesce. Il limite riguarda l'**account di archiviazione**, non il bucket.

Due soluzioni:

- revocare l'accesso dell'account a un bucket di cui non ha più bisogno, dalla scheda '__Policies__' di quel bucket;
- utilizzare un altro account di archiviazione per i bucket aggiuntivi.

Vedere [Gestione delle politiche di accesso](./quickstart.md#gestione-delle-policy-di-accesso).

## Perché una richiesta da un browser viene rifiutata con `InvalidCorsRequest`?

Una richiesta che porta un'intestazione `Origin` (browser, o proxy che la inoltra) deve corrispondere a una regola della **configurazione CORS** del bucket. Altrimenti viene rifiutata (HTTP 403 – *InvalidCorsRequest*), anche con un link pre-firmato valido. La stessa richiesta senza intestazione `Origin` non viene rifiutata per un motivo CORS.

Alla creazione di ogni bucket, Cloud Temple applica una configurazione che accetta la Console e tutte le origini. Se l'avete modificata o eliminata, è la vostra configurazione a fare fede. Vedere [Configurare il CORS di un bucket S3](./tutorials/cors.md).

## Perché la Console non mostra i file del mio bucket?

Su un bucket **Private** o **Custom**, la Console Cloud Temple accede al bucket dai propri indirizzi, che vengono rifiutati finché non l'avete autorizzata. La Console propone allora di autorizzare il suo accesso. Lo stesso vale per VM Instances quando si importa un disco da un bucket. Vedere [Autorizzare l'accesso della Console e di VM Instances a un bucket](./tutorials/cloud-temple-access.md).

Su un bucket Private o Custom, il caricamento e il download di file richiedono inoltre che l'indirizzo IP pubblico della vostra postazione sia autorizzato sul bucket.

## Scenari di utilizzo consigliati

- **Archiviazione interna cliente**: bucket privati accessibili esclusivamente dalle IP pubbliche dedicate del cliente (gestione tramite whitelist).
- **Condivisione temporanea sicura**: generazione di link pre-firmati con scadenza breve e controllo rigoroso delle IP autorizzate.
- **Accesso a sito remoto specifico**: autorizzazione di IP pubbliche esterne precise per siti aziendali (magazzini, fabbriche) dopo validazione di sicurezza.
