---
title: Concetti
sidebar_position: 2
---

<a id="concepts-du-stockage-objet-oss"></a>

## Presentazione

Lo **Storage Oggetti** è un servizio di storage distribuito, scalabile ed economico, per dati non strutturati. Compatibile con il protocollo S3, replica automaticamente i dati su tre zone di disponibilità e non addebita i trasferimenti in uscita. È adatto all'archiviazione, al backup e allo storage di dati applicativi in un ambiente sovrano.

### Target e casi d'uso

- **Sviluppatori di applicazioni** : storage per applicazioni cloud-native e microservizi.
- **Team DevOps** : backup e archiviazione di dati critici.
- **Grandi volumi di dati** : gestione economica di grandi volumi.
- **Contenuti ricchi** : immagini, video e documenti.
- **Settore pubblico** : archiviazione a lungo termine conforme ai requisiti di sovranità.

## Vantaggi

| Vantaggio                  | Descrizione                                                                          |
|---------------------------|--------------------------------------------------------------------------------------|
| Scalabilità               | L'architettura orizzontale si adatta alla crescita dei vostri dati.                  |
| Durabilità e ridondanza   | I dati sono distribuiti automaticamente su tre zone di disponibilità.                |
| Nessun costo di uscita    | Il trasferimento in uscita dei vostri dati è gratuito.                              |
| Compatibilità S3          | Gli strumenti e i SDK S3 esistenti si utilizzano senza adattamento.                  |

## Funzionalità

| Funzionalità           | Descrizione                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| API compatibile S3       | Accesso tramite API S3, compatibile al 97 % con AWS S3.                     |
| Tipo di bucket           | Un solo tipo: « Performance ».                                              |
| Replica su 3 zone        | Ridondanza automatica su tre zone di disponibilità.                         |
| Erasure Coding           | Protezione EC 12+4.                                                         |
| Cifratura a riposo       | Cifratura lato server, abilitata a livello di *namespace*.                  |
| Richieste pre-firmate    | URL temporanei sicuri.                                                      |
| Modalità di accesso di rete | Controllo dell'esposizione di rete dei bucket (pubblico, privato, personalizzato). |
| Clienti universali       | AWS-CLI, S3CMD, minio-CLI, MC CLI.                                          |

### Componenti principali

- **Oggetti** : i dati fondamentali memorizzati nel servizio. Un oggetto è composto da dati (il file stesso) e metadati (informazioni descrittive sull'oggetto).
- **Bucket (contenitori)** : gli oggetti sono organizzati in bucket. Un bucket è un contenitore per gli oggetti e il suo nome deve essere univoco all'interno del servizio.
- **Chiavi** : ogni oggetto di un bucket è identificato in modo univoco da una chiave (un nome file).
- **Endpoint** : gli URL regionali che utilizzate per accedere all'API del servizio.

### Endpoint e stili di indirizzamento

L'endpoint (punto di terminazione) di un account è l'URL del suo *namespace*: `https://VOSTRO_NAMESPACE.s3.fr1.cloud-temple.com`. La regione `fr1` è l'unica disponibile. Un bucket può essere indirizzato in due modi:

| Stile | Formato dell'URL |
|---|---|
| *Path-style* | `https://VOSTRO_NAMESPACE.s3.fr1.cloud-temple.com/VOSTRO_BUCKET/oggetto` |
| *Virtual-hosted* (*host-style*) | `https://VOSTRO_BUCKET.VOSTRO_NAMESPACE.s3.fr1.cloud-temple.com/oggetto` |

- La regione è quella dell'URL. Il parametro di regione degli strumenti AWS (`region`, `region_name`) non ha alcun effetto sul servizio: qualsiasi valore è accettato, compreso `us-east-1`, valore predefinito di numerosi strumenti.
  Il servizio accetta tutti i valori allo stesso modo; cambia soltanto il comportamento di alcuni strumenti:
  - con `us-east-1`, Boto3 genera gli URL pre-firmati con firma SigV2 (SigV4 con gli altri valori); quelli delle operazioni su un bucket, come l'elenco, vengono allora rifiutati (`SignatureDoesNotMatch`). Per generare URL pre-firmati, imponete SigV4 con `Config(signature_version="s3v4")`;
  - alla creazione di un bucket, AWS CLI trasmette la regione (`LocationConstraint`) tranne che con `us-east-1`; il bucket viene creato in ogni caso.
- Negli strumenti (AWS CLI, SDK, Rclone, Restic…), indicate sempre l'URL del *namespace*, senza il nome del bucket: con un endpoint che contiene il bucket, le richieste falliscono (`NoSuchKey`).
- Con questo endpoint, AWS CLI e Boto3 usano il *path-style* per impostazione predefinita. Per passare al *virtual-hosted*, aggiungete `addressing_style = virtual` sotto `s3 =` nel profilo di `~/.aws/config`, oppure `Config(s3={"addressing_style": "virtual"})` in Boto3.
- Il *virtual-hosted* presuppone un nome di bucket compatibile con il DNS; altrimenti è possibile solo il *path-style*. La Console indica se il certificato TLS del vostro *namespace* per il *virtual-hosted* è disponibile.

<a id="architecture-technique"></a>

## Architettura

Il servizio è costruito su un'architettura distribuita che garantisce un'elevata durabilità e un'elevata disponibilità dei dati. Gli oggetti sono memorizzati in modo ridondante su più nodi di storage, distribuiti su tre zone di disponibilità.

- **Erasure Coding EC 12+4** : i dati sono suddivisi in 12 segmenti e completati da 4 segmenti di parità.
- **Distribuzione** : i segmenti sono distribuiti su diversi nodi e rack.
- **Rete** : rete ad alte prestazioni, fino a 100 Gb/s.

L'accesso al servizio avviene tramite un'API RESTful standard, compatibile con il protocollo S3, che consente di utilizzare un'ampia gamma di strumenti e SDK esistenti. Il servizio si integra con la Console Cloud Temple e si gestisce anche in Infrastructure as Code con Terraform.

## Regioni e zone di disponibilità

Lo Storage Oggetti è disponibile nella regione FR1. I dati sono distribuiti su tre zone di disponibilità.

## Caratteristiche tecniche

| Parametro             | Valore                                |
|-----------------------|---------------------------------------|
| Compatibilità         | 97 % AWS S3                           |
| Durabilità di un oggetto | 99,9999999 % (nove 9) all'anno, su una regione |
| Erasure Coding        | EC 12+4                               |
| Prestazioni di rete   | 1 Gbps garantito, fino a 100 Gb/s     |
| Cifratura             | TLS 1.2 / 1.3 in transito, AES-256 a riposo |

La durabilità si riferisce alla conservazione di ciascun oggetto memorizzato, per un utilizzo del servizio conforme alle best practice e agli standard vigenti. Non copre le modifiche o le eliminazioni che effettuate, intenzionali o accidentali, né un utilizzo del servizio in modalità blocco, ad esempio tramite FUSE, che non è consentito.

### Limiti

- 999 bucket per tenant.
- 10 bucket accessibili per account di storage.
- 5 To per oggetto.

<a id="sécurité-et-chiffrement"></a>

## Sicurezza e conformità

Lo Storage Oggetti è certificato HDS e ISO 27001, conforme C5 e qualificato SecNumCloud.

La sicurezza dei vostri dati è una priorità. Il servizio integra meccanismi di cifratura per proteggere i vostri dati, sia che siano memorizzati (a riposo) sia che transitino sulla rete.

### Cifratura dei dati a riposo (Data at Rest Encryption - D@RE)

Per proteggere i vostri dati memorizzati, il servizio utilizza la cifratura lato server.

- **Attivazione** : la cifratura D@RE è abilitata a livello di *namespace* (spazio di nomi).
- **Algoritmo** : cifratura **AES 256 bit** certificata **FIPS 140-3**, tramite la libreria software **RSA BSAFE Crypto-J** in versione **7.x**.
- **Funzionamento** : quando scrivete un oggetto in un bucket in cui D@RE è abilitato, il servizio cifra automaticamente i vostri dati prima di scriverli sui dischi. In lettura, l'oggetto viene decifrato in modo trasparente. La gestione delle chiavi di cifratura è interamente a carico del servizio.

### Cifratura dei dati in transito

Tutte le comunicazioni con l'API del servizio, che si tratti di caricare, scaricare o gestire i vostri dati, devono essere sicure.

- **Protocollo** : l'utilizzo del protocollo **TLS (Transport Layer Security)**, versioni **1.2 e 1.3**, è obbligatorio.
- **Funzionamento** : utilizzando HTTPS per tutte le vostre richieste API, i dati scambiati tra il vostro client e i server sono cifrati e protetti dall'intercettazione o dall'alterazione durante il transito.

## Disponibilità del servizio

L'obiettivo di disponibilità del servizio è del 99,99 %, misurato su un mese, finestre di manutenzione incluse.

## Responsabilità

La ripartizione delle responsabilità tra il cliente e Cloud Temple è dettagliata nella [matrice delle responsabilità (RACI) dello storage oggetti](../../contractual/iaas/raci_s3.md).

## Reversibilità

Recuperate i vostri dati in qualsiasi momento, in modo autonomo, con gli strumenti S3 standard.

| Operazione                   | Descrizione                                                                                  | Costo       |
|-----------------------------|----------------------------------------------------------------------------------------------|------------|
| Recupero dei dati           | Download dell'insieme dei vostri oggetti tramite l'API S3.                                   | Senza costi |
| Trasferimento in uscita     | Nessun costo di uscita durante il trasferimento dei vostri dati verso un altro fornitore.    | Senza costi |
| Assistenza alla migrazione  | Supporto tecnico su richiesta per le operazioni di migrazione complesse.                     | Su preventivo |

## Prossime evoluzioni

Seguite l'evoluzione del prodotto sulla [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3A%22Object+Storage%22).

## Tariffazione

Il servizio è fatturato in base alla capacità effettivamente utilizzata, senza costi di uscita. Le tariffe sono pubblicate sulla pagina prodotto del sito Cloud Temple :
[Storage Oggetti — tariffe](https://www.cloud-temple.com/produits/stockage-objet/).
