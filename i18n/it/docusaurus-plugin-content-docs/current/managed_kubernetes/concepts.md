---
title: Concetti
---
import cillium from '@site/docs/managed_kubernetes/images/cillium.png'
import grafana from '@site/docs/managed_kubernetes/images/grafana.png'
import archi_overview from '@site/docs/managed_kubernetes/images/archi_overview.png'
import archi_overview_1az from '@site/docs/managed_kubernetes/images/archi_overview_1az.png'
import arch_hld from '@site/docs/managed_kubernetes/images/archmk-prod.png'
import arch_lld from '@site/docs/managed_kubernetes/images/archmck-prod-LLD-FR.png'

:::info[Servizio gestito, fuori dalla Console]

Managed Kubernetes si sottoscrive presso i team Cloud Temple. Non è ordinabile dalla Console Cloud Temple, che non offre per questo servizio né vista né API.

:::

<a id="nos-offres-managed-kubernetes"></a>

## Presentazione

Managed Kubernetes è una piattaforma di orchestrazione di container completamente gestita, basata su standard open source validati dalla CNCF. Ogni cluster viene deployato in un ambiente dedicato al cliente, su una singola zona di disponibilità o su tre. La piattaforma viene consegnata pronta all'uso, con uno stack completo per la rete, la sicurezza, l'archiviazione, il deployment continuo, l'osservabilità, il backup e la gestione dei costi.

Per i team che preferiscono costruire la propria piattaforma su una base minima, l'offerta [Managed Core Kubernetes](../managed_core_kubernetes/concepts.md) fornisce solo i componenti di base.

### Tabella comparativa delle offerte

| Componente                        | Managed Core Kubernetes | Managed Kubernetes          |
| -------------------------------- | ----------------------- | --------------------------- |
| **OS**                           | ✅Talos                 | ✅Talos                     |
| **CNI**                          | ✅Cilium                | ✅Cilium                    |
| **Load Balancer**                | ✅MetalLB               | ✅MetalLB                   |
| **Archiviazione distribuita**    | ✅Rook-Ceph             | ✅Rook-Ceph                 |
| **Archiviazione locale**         | 🔵TopoLVM               | 🔵TopoLVM                   |
| **Osservabilità CNI**            | ❌                      | ✅Hubble                    |
| **Ingress**                      | ❌                      | ✅Ingress Nginx             |
| **Osservabilità**                | ❌                      | ✅Prometheus, Grafana, Loki |
| **Backup e Migrazione**          | ❌                      | ✅Veeam Kasten              |
| **Governance e Sicurezza**       | ❌                      | ✅Kyverno, Capsule          |
| **Gestione dei certificati**     | ❌                      | ✅Cert-Manager              |
| **Deployment Continuo (GitOps)** | ❌                      | ✅ArgoCD (disattivabile)    |
| **Container Registry**           | ❌                      | ✅Harbor (disattivabile)    |
| **Autenticazione SSO**           | ❌                      | ✅Integrazione OIDC (disattivabile) |
| **Autoscaling dei pod**          | ❌                      | 🔵Keda                      |
| **Gestione dei Costi (FinOps)**  | ❌                      | ✅OpenCost (disattivabile)  |
| **Osservabilità (profiling)**    | ❌                      | 🔵Pyroscope + LLM           |

✅ : incluso
🔵 : opzionale
❌ : non incluso

I componenti contrassegnati con ✅ sono inclusi nell'offerta. Quelli indicati come « disattivabile » (ArgoCD, Harbor, OpenCost e l'autenticazione SSO) possono essere disattivati.

### Target e casi d'uso

Managed Kubernetes si rivolge ai team DevOps, agli sviluppatori di applicazioni cloud-native, agli architetti che migrano verso architetture containerizzate, e alle organizzazioni pubbliche o regolamentate. Casi d'uso tipici:

- **Applicazioni cloud-native** : architetture microservizi.
- **Migrazione verso i container** : modernizzazione progressiva di applicazioni esistenti.
- **CI/CD avanzato** : pipeline di deployment automatizzate in GitOps.
- **Ambienti multipli** : separazione sviluppo, test e produzione.
- **Applicazioni critiche** : alta disponibilità su tre zone di disponibilità.
- **Conformità normativa** : deployment soggetti a requisiti di sovranità.

## Vantaggi

| Vantaggio                      | Descrizione                                                                                                        |
|-------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Completamente gestito            | Configurazione, deployment e ciclo di vita del cluster sono supportati.                                         |
| Alta disponibilità           | In produzione, il cluster è distribuito su tre zone di disponibilità.                                            |
| Sicurezza by design            | OS minimalista e immutabile, gestito esclusivamente tramite API, senza shell né accesso SSH.                                      |
| Piattaforma pronta all'uso   | Rete, osservabilità, backup, governance e certificati sono integrati fin dalla consegna.                      |
| Compatibile CNCF               | Gli standard open source evitano la dipendenza tecnologica e garantiscono la portabilità delle vostre applicazioni. |

<a id="présentation-des-produits-managed-core-kubernetes"></a>

## Funzionalità

I cluster si basano su Talos Linux ([https://www.talos.dev/](https://www.talos.dev/)), un sistema operativo dedicato a Kubernetes, leggero e sicuro. È immutabile, senza shell né accesso SSH, e configurato esclusivamente in modo dichiarativo tramite un'API gRPC. L'installazione standardizzata include un insieme di componenti, prevalentemente open source e validati dalla CNCF.

### Rete ed esposizione dei servizi

- **CNI Cilium**, con l'interfaccia di osservabilità **Hubble** : Cilium gestisce la rete dei container (*Container Network Interface*) : sicurezza, load balancing, service mesh, osservabilità, cifratura. L'interfaccia grafica **Hubble** consente di visualizzare i flussi Cilium.

  <img src={cillium} alt="Visualizzazione dei flussi di rete in Hubble" />

  Il CNI gestisce il traffico tra i pod. Quando i pod si trovano su nodi diversi, Cilium incapsula questo traffico per trasportarlo sulla rete dei nodi.

- **Gateway API**. Le CRD Gateway API (≥ v1.6.1) vengono installate prima di Cilium. Sono richieste per utilizzare Gateway API con Cilium ≥ 1.20.

- **MetalLB** e **nginx** : per l'esposizione delle applicazioni web, sono integrate tre *ingress-class* **nginx** :
  - *nginx-external-secured* : esposizione su un IP pubblico, filtrato sul firewall per autorizzare solo IP noti (utilizzata per le interfacce grafiche dei diversi prodotti e per l'API Kubernetes) ;
  - *nginx-external* : esposizione su un secondo IP pubblico non filtrato (o con un filtraggio specifico del cliente) ;
  - *nginx-internal* : esposizione su un IP interno esclusivamente.

  Per i servizi « non web », il load-balancer **MetalLB** espone dei servizi in interno o su IP pubblici, il che consente di deployare altri ingress, ad esempio un WAF.

> Nota : la versione open source di nginx utilizzata è quella *mantenuta da F5 Networks*, e non la versione originale, deprecata.

### Archiviazione

- **Archiviazione distribuita Rook-Ceph** : archiviazione **Ceph** open source per i volumi persistenti (PV). Fornisce le *storage-classes* *ceph-block* (blocco, replicato multi-zona), *ceph-block-norepl* (blocco, non replicato) e *ceph-filesystem* (file, replicato multi-zona). Lo storage utilizzato offre **7 500 IOPS**.
- **Archiviazione locale TopoLVM** (opzionale) : la *storage-class* *topolvm-ssd* archivia localmente dei dati *sui Worker nodes*. Questa opzione è utile per le applicazioni che replicano autonomamente i propri dati (Kafka, MongoDB, PostgreSQL…) e beneficiano di uno storage ultra-rapido, a bassa latenza. Serve generalmente a dedicare dei *Worker nodes* a un carico di lavoro specifico.

### Osservabilità

La stack open source **Prometheus** è fornita di serie :

- **Prometheus**, per la raccolta delle metriche ;
- **Grafana**, con numerosi dashboard ;
- **Alloy**, per la raccolta dei log e delle metriche, in sostituzione di Promtail ;
- **Loki** : i log della piattaforma vengono esportati verso lo Stockage Objet Cloud Temple e integrati in Grafana ;
- **Pyroscope** (opzionale) : piattaforma di profiling continuo, interrogabile tramite un LLM.

<img src={grafana} />

### Governance e sicurezza

- **Kyverno** ([https://kyverno.io/](https://kyverno.io/)) : controller di ammissione che applica strategie di sicurezza e governance.
- **Capsule** ([https://projectcapsule.dev/](https://projectcapsule.dev/)) : gestione dei permessi con il concetto di *tenant*, che centralizza e delega diritti su più namespace. Gli utenti della piattaforma dispongono così di diritti limitati ai soli loro namespace.
- **Cert-Manager** : gestore di certificati open source integrato nativamente.
- **Autenticazione SSO** (inclusa, disattivabile) : integrazione con un provider di identità esterno OIDC (Microsoft Entra, FranceConnect, Okta, AWS IAM, Google, Salesforce…).

### Deployment e automazione

- **ArgoCD** (incluso, disattivabile) : deployment automatizzati in GitOps, all'interno di una catena **CI/CD**.
- **Harbor** (incluso, disattivabile) : **registro di container** che archivia le immagini dei vostri container e i vostri chart Helm direttamente nel cluster. Esegue **scansioni delle vulnerabilità** sulle vostre immagini e si sincronizza con altri registri ([https://goharbor.io/](https://goharbor.io/)).
- **Keda** (opzionale) : autoscaling dei pod a partire da metriche avanzate, ad esempio un numero di connessioni HTTP.
- **OpenCost** (incluso, disattivabile, [https://github.com/opencost/opencost](https://github.com/opencost/opencost)) : monitoraggio FinOps del consumo delle risorse Kubernetes e rifatturazione per progetto o namespace.

### Backup

**Veeam Kasten** (anche chiamato K10) esegue il backup di un deployment completo (manifesti, volumi…) verso lo Stockage Objet Cloud Temple. Si basa su **Kanister** per backup applicativi coerenti, ad esempio per i database ([https://docs.kasten.io/latest/usage/blueprints/](https://docs.kasten.io/latest/usage/blueprints/)).

## Architettura

### Produzione (multi-zona)

<img src={archi_overview} />

Il cluster di produzione è distribuito su tre zone di disponibilità :

- **Control Plane** : tre nodi, uno per zona ;
- **nodi di archiviazione** : tre nodi Rook-Ceph dedicati, uno per zona ;
- **nodi Worker** : almeno tre, uno per zona, regolabili in base alle vostre esigenze ;
- **nodi Worker Bare Metal** (opzionale) : per esigenze di performance specifiche, in particolare i GPU ;
- **Git Runner** : un nodo per i pipeline CI/CD ;
- **firewall gestito** : due macchine virtuali, che filtrano gli IP pubblici dell'API Kubernetes e degli ingress sicuri.

#### Schemi di architettura

<img src={arch_hld} alt="Vue d'ensemble de l'architecture Managed Kubernetes" />

<img src={arch_lld} alt="Vue détaillée de l'architecture Managed Kubernetes" />

<a id="devtest-mono-ou-dual-zone"></a>

### Dev/test (mono zona)

<img src={archi_overview_1az} />

Il cluster di sviluppo e test è deployato su una singola zona di disponibilità, con un Control Plane, tre nodi Worker al minimo e un Git Runner. L'archiviazione Ceph è mutualizzata sui nodi Worker.

### Integrazioni

- **Stockage Objet Cloud Temple** : log (Loki) e backup (Kasten).
- **Provider di identità** : integrazione tramite OIDC, inclusa e disattivabile.
- **IaaS Cloud Temple** : interconnessione dei cluster con risorse virtualizzate, come database o componenti middleware.

## Regioni e zone di disponibilità

Managed Kubernetes è disponibile nella regione FR1. Un cluster di produzione è distribuito su tre zone di disponibilità ; un cluster di sviluppo e test è deployato su una sola. I dati sono ospitati in Francia.

<a id="noeuds-kubernetes"></a>

## Caratteristiche tecniche

### Nodi di un cluster di produzione

| **AZ** | **Macchina**        | **vCores** | **RAM** | **Archiviazione locale**                    |
| ------ | ------------------- | ---------- | ------- | ------------------------------------------- |
| AZ07   | Git Runner          | 4          | 8 Go    | OS: 256 Go                                  |
| AZ05   | Control Plane 1     | 8          | 12 Go   | OS: 128 Go                                  |
| AZ06   | Control Plane 2     | 8          | 12 Go   | OS: 128 Go                                  |
| AZ07   | Control Plane 3     | 8          | 12 Go   | OS: 128 Go                                  |
| AZ05   | Storage Node 1 (**) | 12         | 24 Go   | OS: 128 Go + Ceph 500 Go minimo (***)       |
| AZ06   | Storage Node 2 (**) | 12         | 24 Go   | OS: 128 Go + Ceph 500 Go minimo (***)       |
| AZ07   | Storage Node 3 (**) | 12         | 24 Go   | OS: 128 Go + Ceph 500 Go minimo (***)       |
| AZ05   | Worker Node 1 (*)   | 12         | 24 Go   | OS: 128 Go                                  |
| AZ06   | Worker Node 2 (*)   | 12         | 24 Go   | OS: 128 Go                                  |
| AZ07   | Worker Node 3 (*)   | 12         | 24 Go   | OS: 128 Go                                  |

(*) : la dimensione e il numero dei Worker Nodes si adattano alla vostra esigenza di capacità di calcolo. È raccomandato aumentarne il numero per lotti di 3 per mantenere una distribuzione multi-zona coerente, e di avere Worker Nodes di dimensione identica, come consiglia la CNCF.

(**) : la dimensione dei Storage Nodes può essere aumentata in funzione della dimensione dello storage Ceph associato (ad esempio 24 core e 128 Go di RAM per 10 To di Ceph).

(***) : ogni nodo di archiviazione è fornito con almeno 500 Go di spazio disco, per uno storage utile Ceph distribuito di 500 Go (i dati sono replicati su ogni zona, quindi tre volte). Lo spazio libero disponibile per il cliente è di circa 350 Go. Questa dimensione iniziale può essere aumentata alla costruzione o in seguito. Vengono applicati dei quota su Ceph, con una ripartizione blocco / file.

### Nodi di un cluster di sviluppo e test

| **AZ** | **Macchina**      | **vCores** | **RAM** | **Archiviazione locale**                   |
| ------ | ----------------- | ---------- | ------- | ------------------------------------------ |
| AZ0n   | Git Runner        | 4          | 8 Go    | OS: 256 Go                                 |
| AZ0n   | Control Plane     | 8          | 12 Go   | OS: 128 Go                                  |
| AZ0n   | Worker Node 1 (*) | 12         | 24 Go   | OS: 128 Go + Ceph 300 Go minimo (**)       |
| AZ0n   | Worker Node 2 (*) | 12         | 24 Go   | OS: 128 Go + Ceph 300 Go minimo (**)       |
| AZ0n   | Worker Node 3 (*) | 12         | 24 Go   | OS: 128 Go + Ceph 300 Go minimo (**)       |

(*) : la dimensione e il numero dei Worker Nodes si adattano alla vostra esigenza. Il minimo di tre Worker Nodes è imposto dalla replicazione dello storage.

(**) : tre Worker Nodes fungono da nodi di archiviazione e sono forniti con almeno 300 Go di spazio disco, per uno storage utile distribuito di 300 Go (i dati sono replicati tre volte). Lo spazio libero disponibile per il cliente è di circa 150 Go. Questa dimensione iniziale può essere aumentata alla costruzione o in seguito.

### Limiti

| Paramètre                          | Production                         | Développement et test              |
|------------------------------------|------------------------------------|------------------------------------|
| Nombre de Worker Nodes             | 3 minimum (1 par zone), 100 maximum | 3 minimum, 100 maximum            |
| Taille minimale d'un Worker Node   | 12 cœurs, 24 Go de RAM             | 12 cœurs, 24 Go de RAM             |
| Taille maximale d'un Worker Node   | Taille de l'hyperviseur, jusqu'à 112 cœurs et 1 536 Go de RAM (lames Performance 3) | Idem |
| Pods par Worker Node               | 110                                | 110                                |

### Classi di storage e quote

La piattaforma occupa circa 180 Gi sul cluster Ceph, sia in produzione che in pre-produzione.

La tabella dettagliata gli usi delle classi di storage replicate e dello storage locale. Il [tutorial sui volumi persistenti](./tutorials/usingstorage.md) descrive anche lo storage a blocchi non replicato.

| StorageClass | Backend | Modalità di accesso | Uso tipico |
| --- | --- | --- | --- |
| `ceph-block` | Ceph RBD (blocchi distribuiti) | ReadWriteOnce | Database, carichi di lavoro mono-pod |
| `ceph-filesystem` | CephFS (file system distribuito) | ReadWriteMany | Volumi condivisi tra pod |
| `topolvm-ssd` | TopoLVM (LVM locale al nodo) | ReadWriteOnce | Storage locale a bassa latenza, non replicato, backup tramite Kasten **solo in modalità blueprint** (vedi [Backup e continuità](#backup-e-continuità)) |

Le seguenti quote si applicano per impostazione predefinita. Sono regolabili per cluster su richiesta e nel corso del ciclo di vita.

| Ambito | RBD (blocchi) | CephFS |
| --- | --- | --- |
| Limite del pool, tutti i tenant inclusi | 300 Gi | 125 Gi |
| Limite del tenant predefinito, applicato da Capsule | 115 Gi | 100 Gi |

Con il dimensionamento di produzione predefinito, tre nodi Ceph da 500 Go forniscono 1 500 Go grezzi, ovvero 500 Go utili dopo la replica su tre nodi.

### Pacchetti Helm gestiti (al 11/2026)

Le tabelle indicano le versioni del modello di deployment di riferimento. I componenti opzionali o disattivabili sono identificati nella tabella comparativa delle offerte. Un cluster in servizio può utilizzare versioni precedenti tra due finestre di manutenzione.

#### Componenti della base

| **Componente** | **Versione** | **Repository** | **Ruolo principale** |
| --- | --- | --- | --- |
| **Cilium** | 1.20.4 | https://helm.cilium.io/ | CNI avanzata, policy di rete e osservabilità (Hubble), API Gateway |
| **Gateway API** | v1.6.1 | https://gateway-api.sigs.k8s.io/ | CRD Gateway API, installate prima di Cilium (Cilium ≥ 1.20 richiede ≥ v1.6.1) |
| **MetalLB** | 0.16.1 | https://metallb.github.io/metallb | LoadBalancer BGP (BFD) che espone due range, interno ed esterno, in TCP/UDP |
| **Rook-Ceph** | 1.20.1 | https://charts.rook.io/release | Storage distribuito ad alta disponibilità (blocchi RBD + CephFS) |
| **TopoLVM** | 17.3.0 | https://github.com/topolvm/topolvm | Storage LVM locale al nodo per carichi di lavoro a bassa latenza |
| **Metrics Server** | 3.13.1 | https://github.com/kubernetes-sigs/metrics-server | API di metriche risorse (`kubectl top`, HPA) |
| **kubelet-cert-approver** | v0.12.0 | https://github.com/alex1989hu/kubelet-serving-cert-approver | Approvazione automatica dei certificati kubelet |

#### Servizi della piattaforma gestita

| **Componente** | **Versione** | **Repository** | **Ruolo principale** |
| --- | --- | --- | --- |
| **Cert-Manager** | v1.21.3 | https://charts.jetstack.io | Gestione automatizzata dei certificati TLS (ZeroSSL integrato) |
| **NGINX Ingress** | 2.8.0 | https://helm.nginx.com/stable | Controller Ingress: interno, esterno ed esterno-sicuro (con filtraggio IP) |
| **Kyverno** | 3.9.2 | https://kyverno.github.io/kyverno/ | Applicazione delle policy di sicurezza |
| **Capsule** | 0.13.11 | https://projectcapsule.github.io/charts/ | Multi-tenancy e isolamento dei namespace con policy di sicurezza |
| **ArgoCD** | 10.11.6 | https://argoproj.github.io/argo-helm | GitOps / deployment continuo |
| **Prometheus Stack** | 87.21.0 | https://prometheus-community.github.io/helm-charts | Monitoraggio e alerting |
| **Alloy** | 1.11.0 | https://grafana.github.io/helm-charts | Agente di raccolta log/metriche (sostituisce Promtail) |
| **Loki** | 18.7.0 | https://grafana.github.io/helm-charts | Centralizzazione dei log (log archiviati su S3 Cloud Temple) |
| **Pyroscope** | 2.1.0 | https://grafana.github.io/helm-charts | Profiling continuo e analisi delle prestazioni (flamegraph in Grafana) |
| **Harbor** | 1.19.4 | https://helm.goharbor.io | Registro di immagini (immagini archiviate su S3 Cloud Temple) |
| **Kasten K10** | 9.0.9 | https://charts.kasten.io/ | Backup e ripristino (backup esportati su S3 Cloud Temple) |
| **OpenCost** | 2.5.28 | https://opencost.github.io/opencost-helm-chart/ | Osservabilità e monitoraggio dei costi |
| **KEDA** | 2.21.0 | https://kedacore.github.io/charts | Autoscaling event-driven (Beta) |

## Sicurezza e conformità

Managed Kubernetes è certificato HDS e ISO 27001, ed è disponibile su servizi qualificati SecNumCloud e conformi C5.

- **OS immutabile**: senza shell né accesso SSH, gestito esclusivamente tramite API.
- **Crittografia**: dati cifrati a riposo e in transito, crittografia fisica dei link tra zone di disponibilità.
- **Governance**: policy Kyverno, permessi per tenant con Capsule, log di audit completo.
- **Residenza dei dati**: Francia (FR1), in formati Kubernetes standard.

## Backup e continuità

- **Backup dei workload**: Veeam Kasten esegue il backup dei deployment (manifesti e volumi) verso lo Storage Oggetto Cloud Temple, con backup applicativi coerenti.
- **Replica dello storage**: in produzione, i volumi Ceph replicati vengono copiati sulle tre zone di disponibilità.
- **Alta disponibilità**: in produzione, il Control Plane e i nodi di storage sono distribuiti su tre zone.

### Backup dell'infrastruttura (perimetro gestito)

- **Backup del cluster tramite Kasten K10** (parte Disaster Recovery e Infrastruttura), con test di disaster recovery.
- **Perimetro base**: namespace e PVC (Ceph RBD), oggetti CRD critici infrastrutturali, osservabilità, operatori standard.
- **etcd (stato del cluster)**: snapshot giornaliero eseguito da Cloud Temple al di fuori di Kasten, con la configurazione dei nodi Talos; serve a ricostruire il piano di controllo. Gli snapshot sono conservati per 2 giorni sulla VM di management, essa stessa backup a livello IaaS con una policy giornaliera e 35 giorni di ritenzione.
- **Frequenza**: giornaliera (ritenzione 7 g) e settimanale (ritenzione 4 sett).
- **Impegni in produzione su tre zone**. Il RPO è di 24 h massimo e il RTO di 4 h massimo. La ricostruzione del cluster e il ripristino dei componenti tramite Kasten sono automatizzati. I cluster mono-AZ dispongono di backup senza impegno di RTO.
- **Destinazione**: S3 Cloud Temple (FR), crittografia lato server.

### Backup dei carichi di lavoro del cliente

I label consentono di iscrivere i carichi di lavoro a una politica di backup.

- **Meccanismo** : iscrivere risorse (namespaces, PVC, ecc.) a una politica di backup tramite label specifici.
- **Politiche disponibili** : 24 politiche orarie, che coprono ogni ora della giornata (00 a 23 UTC).
- **Formato del label** : `kasten-dailyHH-r7d: "true"` (dove `HH` è l'ora in formato 24 h, ad es. `00`, `14`, `23`).
- **Frequenza** : giornaliera all'ora specificata (UTC). **Retenzione** : 7 giorni su S3.
- **Esempio** : per eseguire il backup di un namespace ogni giorno alle 14:00 UTC, aggiungere il label `kasten-daily14-r7d: "true"` al namespace.
- **Volumi TopoLVM** : `topolvm-ssd` non gestisce gli snapshot; senza precauzioni, un namespace backup che contiene un volume TopoLVM vede **l'intero** backup fallire, inclusi i volumi Ceph. Questi volumi vengono eseguiti in backup con Kasten **in modalità blueprint** (Kanister): Kasten esegue un backup applicativo (dump del database, esportazione dei dati) inviato su S3, e il ripristino riproduce l'operazione inversa. Il blueprint è specifico per ogni applicazione e viene implementato **su studio**, su richiesta del cliente.
- **Perimetro applicativo** : RPO e RTO definiti dal cliente.

<a id="politique-de-versions--cycle-de-vie"></a>

## Versioni e ciclo di vita

### Versioni di riferimento (novembre 2026)

- **Kubernetes** v1.36.6
- **Talos** v1.13.12

Le versioni esatte deployate figurano nel fascicolo di architettura tecnica (DAT) di ogni cluster. Le versioni di riferimento evolvono con gli aggiornamenti della piattaforma.

### Politica di supporto

- **Kubernetes supportato :** N-2 (tre release maggiori all'anno, circa ogni quattro mesi). Ogni release è supportata ufficialmente per 12 mesi, per una finestra di supporto di circa 16 mesi massimo per versione.
- **Talos OS :** allineato alle versioni stabili di Kubernetes.
  - Ogni branch è mantenuto per circa 12 mesi, patch di sicurezza incluse.
  - Ritmo di upgrade consigliato: tre volte all'anno, in coerenza con gli upgrade Kubernetes.
  - Le patch critiche (CVE, kernel) vengono applicate in rolling upgrade, senza interruzione del servizio.
- **Aggiornamenti :**
  - **maggiori** (Kubernetes N+1, Talos X+1) : pianificati tre volte all'anno, in rolling update ;
  - **minori** : applicati automaticamente entro un termine di 30 a 60 giorni.
- **Deprecazione :** la versione N-3 raggiunge la fine del supporto 90 giorni dopo il rilascio della versione N.

<a id="sla--information-sur-le-support"></a>

## Disponibilità del servizio

| Elemento                     | Obiettivo di disponibilità, misurato su un mese |
|-----------------------------|-----------------------------------------------|
| Cluster di produzione (API Kubernetes) | 99,95 %                            |
| Storage di produzione (volumi Ceph)  | 99,90 %                            |

I cluster di sviluppo e test non hanno un obiettivo di disponibilità.

### Tempi di supporto

| Livello | Definizione | Assunzione | Ripristino target |
| --- | --- | --- | --- |
| **P1** | Produzione non disponibile | Immediata (24 h/24, 7 g/7) | ≤ 4 h |
| **P2** | Degrado maggiore | ≤ 1 h (24 h/24, 7 g/7) | ≤ 8 h |
| **P3** | Degrado minore | ≤ 4 h (ore lavorate) | ≤ 2 g lavorativi |
| **P4** | Domanda / miglioramento | ≤ 1 g lavorativo | Da pianificare |

<a id="raci"></a>

## Responsabilità

La ripartizione delle responsabilità tra il cliente e Cloud Temple è dettagliata nella [matrice delle responsabilità (RACI) Managed Kubernetes](../contractual/kubernetes/raci.md). In sintesi :

- **Cloud Temple** è responsabile della piattaforma Kubernetes e dei servizi gestiti : sicurezza, backup del cluster, supervisione, aggiornamenti e operatori inclusi.
- **Il cliente** è responsabile dei propri progetti applicativi, dei propri operatori di business, dei propri pipeline CI/CD e dei backup delle proprie applicazioni.
- **Supporto** : livelli 1, 2 e 3 inclusi per la piattaforma (infrastruttura e operatori standard). I tempi dipendono dalla [gravità dell'incidente](#tempi-di-supporto).
- **Manutenzione** : patching regolare di Talos, di Kubernetes e degli operatori standard, in rolling upgrade, senza interruzione del servizio.

## Reversibilità

I cluster si basano su standard open source e formati Kubernetes standard, il che garantisce la portabilità delle applicazioni.

| Operazione                | Consegna                    | Tempo       | Costo       |
|--------------------------|-----------------------------|-------------|------------|
| Esportazione delle applicazioni  | Manifesti YAML Kubernetes  | 15 giorni    | Senza costi |
| Backup dei volumi   | Backup Veeam Kasten    | In continuo  | Incluso     |
| Assistenza alla migrazione | Supporto tecnico          | Su richiesta | Su preventivo  |

**Veeam Kasten** funziona anche con altri cluster Kubernetes (OpenShift, hyperscaler…). Può quindi essere utilizzato per scenari di reversibilità o di migrazione, gestendo le adattamenti necessari tramite *transformations* (ad esempio un cambio di ingress-class), ma anche per operazioni di « refresh », come il ripristino pianificato di un ambiente di produzione in pre-produzione.

## Tariffazione

Il servizio gestito è fatturato mensilmente, per cluster ; l'infrastruttura IaaS sottostante (compute, storage, rete) è fatturata in aggiunta, in base al dimensionamento. I prezzi sono pubblicati sulla pagina prodotto del sito Cloud Temple :
[Managed Kubernetes — tariffe](https://www.cloud-temple.com/produits/managed-kubernetes/).
