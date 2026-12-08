---
title: Salvare le vostre applicazioni con Veeam Kasten
---


import k10dashboard from '@site/docs/managed_kubernetes/tutorials/images/k10dashboard.png'
import k10s3location from '@site/docs/managed_kubernetes/tutorials/images/k10s3location.png'
import k10infrabackups from '@site/docs/managed_kubernetes/tutorials/images/k10infrabackups.png'
import k10policies from '@site/docs/managed_kubernetes/tutorials/images/k10policies.png'

## Introduzione

Veeam Kasten K10 è una soluzione di backup e ripristino progettata specificamente per gli ambienti Kubernetes. Nel prodotto Managed Kubernetes di Cloud Temple, Kasten è integrato per consentirvi di proteggere le vostre applicazioni, ripristinare i dati in caso di necessità e garantire la continuità delle vostre attività.

Questo tutorial vi guiderà attraverso i passaggi di base per eseguire il backup e il ripristino di un'applicazione utilizzando Kasten.

## Prerequisiti

Prima di iniziare, assicuratevi di disporre dei seguenti elementi:

- Un cluster Managed Kubernetes attivo.
- L'identificativo del vostro cluster (ad esempio, `ctodev`).
- Un'applicazione distribuita nel vostro cluster che desiderate eseguire il backup.

## 1. Accedere alla dashboard Kasten

La dashboard Kasten è accessibile tramite un URL sicuro, costruito a partire dall'identificativo del vostro cluster.

1. **Costruite l'URL di accesso** :
   L'URL è basato sul seguente modello: `https://k10.external-secured.<identifiant>.mk.ms-cloud-temple.com/k10/`
   Sostituite `<identifiant>` con l'identificativo del vostro cluster. Ad esempio, se il vostro identificativo è `ctodev`, l'URL sarà: `https://k10.external-secured.ctodev.mk.ms-cloud-temple.com/k10/`.
2. **Accedete all'URL** nel vostro browser.

   :::info[Nota sulla sicurezza]

   L'accesso a questo URL è limitato agli indirizzi IP pubblici che avete dichiarato. Se non riuscite a connettervi, assicuratevi che il vostro indirizzo IP sia autorizzato contattando il supporto Cloud Temple.

   :::

<img src={k10dashboard} alt="Tableau de bord Kasten"/>

:::info[Guida di avvio rapido integrata]

La console Kasten include una guida di avvio rapido interattiva sulla sua pagina di benvenuto. Non esitate a seguirla per una prima presa in mano direttamente dall'interfaccia.

:::

## 2. Comprendere l'archiviazione dei backup

Per impostazione predefinita, Kasten è preconfigurato per utilizzare il servizio di object storage (S3) di Cloud Temple per archiviare i vostri backup in modo sicuro e durevole.

Non è necessaria alcuna configurazione. La posizione di archiviazione è già definita nella dashboard Kasten, sotto **Settings > Locations**. Questa configurazione garantisce che i vostri dati siano archiviati su un'infrastruttura sovrana.

<img src={k10s3location} alt="Kasten S3 configuration"/>

:::info[Modello di costo]

Il servizio Veeam Kasten è incluso nel prodotto Managed Kubernetes. L'archiviazione dei backup sul nostro S3 sovrano è fatturata in base all'utilizzo. Consultate le [tariffe pubbliche sul sito Cloud Temple](https://www.cloud-temple.com/nos-tarifs-publics/) per ulteriori dettagli.

:::

## 3. Creare una policy di backup

Una policy di backup (`Policy`) è un insieme di regole che definiscono quando e come eseguire il backup delle vostre applicazioni.

:::warning[Policy di backup esistente]

Una policy di backup denominata `infra-backups` è già configurata nella vostra istanza Kasten. Questa policy garantisce il backup dei componenti essenziali forniti con il cluster.

etcd, che contiene lo stato del cluster, non viene eseguito il backup da Kasten: Cloud Temple ne effettua uno snapshot giornaliero, al di fuori di Kasten, che serve a ricostruire il piano di controllo. Gli obiettivi per la base della piattaforma sono un RPO massimo di 24 ore e un RTO massimo di 4 ore.

:::

<img src={k10infrabackups} alt="Kasten infra backups"/>

**Non modificare e non eliminare questa policy.**

È necessario creare le proprie policy per eseguire il backup delle applicazioni che si distribuiscono.

1. Nella dashboard Kasten, accedete alla sezione **Policies** e fate clic su **Create New Policy**.
2. **Assegnate un nome alla policy**: Date un nome descrittivo, ad esempio `backup-my-app-daily`.
3. **Definite la frequenza (Action)**:

   - **Action**: `Snapshot` (istantanea).
   - **Frequency**: Scegliete la frequenza che preferite (ad esempio, `Daily` alle `02:00`).
4. **Selezionate le risorse da eseguire il backup**:

   - **Select resources by**: È possibile selezionare le applicazioni per nome (`Application Name`), per namespace (`Namespace`) o per etichette.
   - Per eseguire il backup di tutte le applicazioni di un namespace, scegliete `Namespace` e selezionate il namespace desiderato.
5. **Fate clic su `Create Policy`** per salvare.

La policy verrà eseguita automaticamente alla frequenza definita. È inoltre possibile avviare un'esecuzione manuale facendo clic sul pulsante "Play" (▶️) accanto alla policy.


### Policy di backup rapide

Per facilitare la presa in mano di Kasten, Cloud Temple ha fornito *24 policy di backup*, che eseguono un backup a orario fisso, con una ritenzione di 7 giorni in S3.

<img src={k10policies} alt="Kasten policies"/>

Queste policy si applicano ai **namespace che dispongono di un'etichetta che indica quale policy applicare.**

Ad esempio, un namespace con l'etichetta **kasten-daily05-r7d = true** verrà eseguito il backup verso S3 ogni giorno alle 05:00 UTC, con 7 giorni di ritenzione.


## 4. Ripristinare un'applicazione

Kasten facilita il ripristino di un'applicazione al suo stato precedente a partire da un punto di ripristino.

1. Nella dashboard, andate nella sezione **Applications**. Qui vedrete l'elenco delle vostre applicazioni e il loro stato di conformità rispetto alle policy di backup.
2. **Selezionate l'applicazione** che desiderate ripristinare.
3. **Scegliete un punto di ripristino**:
   La pagina dell'applicazione mostra un elenco dei punti di ripristino disponibili. Scegliete quello che desiderate utilizzare e fate clic su **Restore**.
4. **Configurate il ripristino**:

   - È possibile scegliere di ripristinare in un nuovo namespace o di sostituire l'applicazione esistente. Per questo tutorial, sostituiremo l'applicazione esistente.
   - Fate clic su **Restore** per avviare il processo.

Kasten ripristinerà ora l'applicazione allo stato catturato nello snapshot. È possibile seguire i progressi nella dashboard.

## 5. Sicurezza dei backup

La protezione dei vostri dati di backup è una priorità. L'integrazione di Kasten nel prodotto Managed Kubernetes rispetta i più alti standard di sicurezza.

- **Crittografia**: In conformità ai requisiti SecNumCloud, tutti i vostri backup sono crittografati. I dati sono crittografati in transito verso lo storage S3 con il protocollo **TLS 1.3** e a riposo nei bucket di archiviazione con l'algoritmo **AES-256**.
- **Gestione dei permessi**: L'accesso all'interfaccia Kasten e alle sue funzionalità è controllato da un sistema di permessi basato sul RBAC di Kubernetes. Solo gli utenti autorizzati possono creare, modificare o eseguire policy di backup e ripristino, garantendo così una governance rigorosa delle vostre operazioni di backup.

## Conclusione

Avete imparato a utilizzare Veeam Kasten per eseguire operazioni di base di backup e ripristino nel vostro cluster Managed Kubernetes. Kasten offre numerose funzionalità avanzate, come la migrazione di applicazioni tra cluster e policy di ritenzione granulari, che potete esplorare per rafforzare la vostra strategia di protezione dei dati.

Per ulteriori informazioni, consultate la [documentazione ufficiale di Kasten K10](https://docs.kasten.io/latest/).
