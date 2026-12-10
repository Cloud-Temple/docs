---
title: Concetti
---
import cillium from '@site/docs/managed_kubernetes/images/cillium.png'
import grafana from '@site/docs/managed_kubernetes/images/grafana.png'
import archi_overview from '@site/docs/managed_kubernetes/images/archi_overview.png'
import arch_hld from '@site/docs/managed_kubernetes/images/archmk-prod.png'
import arch_lld from '@site/docs/managed_kubernetes/images/archmck-prod-LLD-FR.png'

:::info[Servizio gestito, fuori dalla Console]

Managed Kubernetes si sottoscrive presso i team Cloud Temple. Non è ordinabile dalla Console Cloud Temple, che non offre per questo servizio né vista né API.

:::

<a id="nos-offres-managed-kubernetes"></a>

## Presentazione

Managed Kubernetes è una piattaforma di orchestrazione di container completamente gestita, basata su standard open source validati dalla CNCF. Ogni cluster viene deployato in un ambiente dedicato al cliente e distribuito su tre zone di disponibilità. La piattaforma viene fornita pronta all'uso, con uno stack completo per la rete, la sicurezza, lo storage, il deployment continuo, l'osservabilità, il backup e la gestione dei costi.

Per i team che preferiscono costruire la propria piattaforma su una base minima, l'offerta [Managed Core Kubernetes](../managed_core_kubernetes/concepts.md) fornisce solo i componenti di base.

### Tabella comparativa delle offerte

| Componente                        | Managed Core Kubernetes | Managed Kubernetes          |
| -------------------------------- | ----------------------- | --------------------------- |
| **OS**                           | ✅Talos                 | ✅Talos                     |
| **CNI**                          | ✅Cilium                | ✅Cilium                    |
| **Load Balancer**                | ✅MetalLB               | ✅MetalLB                   |
| **Storage distribuito**           | ⚙️Rook-Ceph (opzionale) | ✅Rook-Ceph                 |
| **Storage locale**               | ⚙️TopoLVM               | ✅TopoLVM                   |
| **Osservabilità CNI**            | ❌                      | ✅Hubble                    |
| **Ingress**                      | ❌                      | ✅Ingress Nginx             |
| **Osservabilità**                | ❌                      | ✅Prometheus, Grafana, Loki |
| **Backup e Migrazione**          | ❌                      | ✅Veeam Kasten              |
| **Governance e Sicurezza**       | ❌                      | ✅Controllo di ammissione nativo, Capsule |
| **Gestione dei certificati**     | ❌                      | ✅Cert-Manager              |
| **Deployment Continuo (GitOps)** | ❌                      | 🔵ArgoCD                    |
| **Container Registry**           | ❌                      | ✅Harbor (disattivabile)    |
| **Autenticazione SSO**           | ❌                      | ✅Integrazione OIDC (disattivabile) |
| **Autoscaling dei pod**          | ❌                      | 🔵Keda                      |
| **Gestione dei Costi (FinOps)**  | ❌                      | ✅OpenCost (disattivabile)  |
| **Osservabilità (profiling)**    | ❌                      | ✅Pyroscope                 |

✅ : incluso e gestito da Cloud Temple
⚙️ : installato alla consegna, poi gestito dal cliente
🔵 : disattivato di default, attivato su richiesta
❌ : non incluso

I componenti contrassegnati con ✅ sono inclusi nell'offerta. Quelli indicati come « disattivabile » (Harbor, OpenCost e l'autenticazione SSO) possono essere disattivati.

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
| Alta disponibilità           | Il cluster è distribuito su tre zone di disponibilità.                                                           |
| Sicurezza by design            | OS minimalista e immutabile, gestito esclusivamente via API, senza shell né accesso SSH.                                      |
| Piattaforma pronta all'uso   | Rete, osservabilità, backup, governance e certificati sono integrati fin dalla consegna.                      |
| Compatibile CNCF               | Gli standard open source evitano la dipendenza tecnologica e garantiscono la portabilità delle vostre applicazioni. |

<a id="présentation-des-produits-managed-core-kubernetes"></a>

## Funzionalità

I cluster si basano su Talos Linux ([https://www.talos.dev/](https://www.talos.dev/)), un sistema operativo dedicato a Kubernetes, leggero e sicuro. È immutabile, senza shell né accesso SSH, e configurato esclusivamente in modo dichiarativo tramite un'API gRPC. L'installazione standardizzata include un insieme di componenti, prevalentemente open source e validati dalla CNCF.

### Rete ed esposizione dei servizi

- **CNI Cilium**, con l'interfaccia di osservabilità **Hubble** : Cilium gestisce la rete dei container (*Container Network Interface*) : sicurezza, load balancing, service mesh, osservabilità, cifratura. L'interfaccia grafica **Hubble** consente di visualizzare i flussi Cilium.

  <img src={cillium} alt="Visualisation des flux réseau dans Hubble" />

  Il CNI gestisce il traffico tra i pod. Quando i pod si trovano su nodi diversi, Cilium incapsula questo traffico per trasportarlo sulla rete dei nodi.

- **Gateway API**. Le CRD Gateway API (≥ v1.6.1) vengono installate prima di Cilium. Sono richieste per utilizzare Gateway API con Cilium ≥ 1.20.

- **MetalLB** e **nginx** : per l'esposizione delle applicazioni web, sono integrate tre *ingress-class* **nginx** :
  - *nginx-external-secured* : esposizione su un IP pubblico, filtrato sul firewall per autorizzare solo IP noti (utilizzata per le interfacce grafiche dei diversi prodotti e per l'API Kubernetes) ;
  - *nginx-external* : esposizione su un secondo IP pubblico non filtrato (o con un filtraggio specifico del cliente) ;
  - *nginx-internal* : esposizione su un IP interno esclusivamente.

  Per i servizi « non web », il load-balancer **MetalLB** espone servizi in interno o su IP pubblici, consentendo di deployare altri ingress, ad esempio un WAF.

> Nota : la versione open source di nginx utilizzata è quella *mantenuta da F5 Networks*, e non la versione originale, deprecata.

### Storage

- **Storage distribuito Rook-Ceph** : storage **Ceph** open source per i volumi persistenti (PV). Fornisce le *storage-classes* *ceph-block* (blocco, replicato multi-zona) e *ceph-filesystem* (file, replicato multi-zona). Lo storage utilizzato offre **7 500 IOPS**.
- **Storage locale TopoLVM** : la *storage-class* *topolvm-ssd* memorizza localmente dati *sui Worker nodes*. È la classe da utilizzare per uno storage non replicato. È utile per le applicazioni che replicano autonomamente i propri dati (Kafka, MongoDB, PostgreSQL…) e beneficiano di uno storage ultra-rapido, a bassa latenza. Serve generalmente a dedicare dei *Worker nodes* a un carico di lavoro specifico.

### Osservabilità

Lo stack open source **Prometheus** viene fornito in standard:

- **Prometheus**, per la raccolta delle metriche ;
- **Grafana**, con numerosi dashboard ;
- **Alloy**, per la raccolta dei log e delle metriche, in sostituzione di Promtail ;
- **Loki** : i log della piattaforma vengono esportati verso lo Storage Oggetto Cloud Temple e integrati in Grafana ;
- **Pyroscope** : piattaforma di profiling continuo, i cui flamegraph vengono visualizzati in Grafana.

<img src={grafana} alt="Tableau de bord Grafana" />

I log dei container e il log di audit delle vostre azioni possono anche essere inviati verso un log sink a vostra scelta (SIEM, Kafka in mTLS), in aggiunta a Loki. L'invio è supervisionato: un'allerta viene attivata se l'invio fallisce per 15 minuti. La sua configurazione per un sink specifico è una prestazione di progetto.

### Governance e sicurezza

- **Protezione della piattaforma** : disponete di un accesso amministratore al cluster, e tutte le vostre azioni sono auditate. I namespace della piattaforma e di sistema, incluso `kube-system`, sono protetti da un controllo di ammissione nativo (`ValidatingAdmissionPolicy`), valutato direttamente dal server API Kubernetes, senza webhook. Questo controllo riserva anche le classi di priorità `system-cluster-critical` e `system-node-critical` ai componenti della piattaforma. Si applica solo alle vostre identità. Su richiesta, può passare in modalità audit (le azioni che verrebbero rifiutate vengono tracciate senza essere bloccate) o concedere eccezioni nominate per risorse specifiche.
- **Capsule** ([https://projectcapsule.dev/](https://projectcapsule.dev/)) : quote di risorse e gestione dei permessi con il concetto di *tenant*, che centralizza e delega diritti su più namespace. Può essere utilizzato per limitare i diritti dei vostri team o di fornitori a determinati namespace, ad esempio con i ruoli `view` o `edit`.
- **Kyverno** ([https://kyverno.io/](https://kyverno.io/)) : motore di policy installato e mantenuto da Cloud Temple. Non gestisce più la protezione della piattaforma.
- **Cert-Manager** : gestore di certificati open source integrato nativamente.
- **Autenticazione SSO** (incluso, disattivabile) : integrazione con un provider di identità esterno OIDC (Microsoft Entra, FranceConnect, Okta, AWS IAM, Google, Salesforce…).

### Deployment e automazione

- **ArgoCD** (disattivato di default, attivato su richiesta) : deployment automatizzati in GitOps, all'interno di una catena **CI/CD**.
- **Harbor** (incluso, disattivabile) : **registro di container** che memorizza le immagini dei vostri container e i vostri chart Helm direttamente nel cluster. Esegue **scansioni di vulnerabilità** sulle vostre immagini e si sincronizza con altri registri ([https://goharbor.io/](https://goharbor.io/)).
- **KEDA** (disattivato di default, attivato su richiesta) : autoscaling dei pod a partire da metriche avanzate, ad esempio un numero di connessioni HTTP.
- **OpenCost** (incluso, disattivabile, [https://github.com/opencost/opencost](https://github.com/opencost/opencost)) : monitoraggio FinOps del consumo delle risorse Kubernetes e rifatturazione per progetto o namespace.

### Backup

**Veeam Kasten** (anche chiamato K10) esegue il backup di un deployment completo (manifesti, volumi…) verso lo Storage Oggetto Cloud Temple. Si basa su **Kanister** per backup applicativi coerenti, ad esempio per i database ([https://docs.kasten.io/latest/usage/blueprints/](https://docs.kasten.io/latest/usage/blueprints/)).

## Architettura

### Produzione (multi-zona)

<img src={archi_overview} />

Il cluster di produzione è distribuito su tre zone di disponibilità:

- **Control Plane** : tre nodi, uno per zona ;
- **nodi di storage** : tre nodi Rook-Ceph dedicati, uno per zona ;
- **nodi Worker** : almeno tre, uno per zona, regolabili in base alle vostre esigenze ;
- **nodi Worker Bare Metal** (opzionale) : server fisici, con o senza GPU, aggiunti in gruppi di tre ;
- **Git Runner** : un nodo per le pipeline CI/CD ;
- **firewall gestito** : una coppia di firewall in alta disponibilità (attivo-passivo), un membro per zona, che filtra gli IP pubblici dell'API Kubernetes e degli ingress sicuri. Se il membro attivo cade, l'altro riprende i suoi indirizzi, le sue sessioni e il suo routing in pochi secondi. Un firewall esistente del cliente può essere riutilizzato.

Oltre al pool di worker standard, un cluster può ospitare più **pool di nodi dedicati**, ciascuno con il proprio numero di nodi, dimensionamento e label e taint Kubernetes: ad esempio un pool memoria per i database e un pool calcolo per elaborazioni batch. I pool sono dichiarati all'ordine e modificabili durante il ciclo di vita; ciascuno è distribuito sulle tre zone.

#### Pre-produzione

Un ambiente di **pre-produzione equivalente alla produzione** è **obbligatorio** in Managed Kubernetes: stessa topologia, stessa configurazione e stessa policy di sicurezza. Consente di validare ogni aggiornamento della base e delle vostre applicazioni prima della produzione. Un'offerta Managed Kubernetes di produzione comprende quindi due cluster di 9 nodi. In Managed Core Kubernetes, la pre-produzione è fortemente raccomandata, senza essere obbligatoria.

#### Schemi di architettura

<img src={arch_hld} alt="Vue d'ensemble de l'architecture Managed Kubernetes" />

<img src={arch_lld} alt="Vue détaillée de l'architecture Managed Kubernetes" />

### Integrazioni

- **Storage Oggetto Cloud Temple** : log (Loki) e backup (Kasten).
- **Provider di identità** : integrazione via OIDC, inclusa e disattivabile.
- **IaaS Cloud Temple** : interconnessione dei cluster con risorse virtualizzate, come database o componenti middleware.

## Regioni e zone di disponibilità

Managed Kubernetes è disponibile nella regione FR1. Ogni cluster è distribuito su tre zone di disponibilità. I dati sono ospitati in Francia.

<a id="noeuds-kubernetes"></a>

## Caratteristiche tecniche

### Nodi di un cluster di produzione

| **AZ** | **Macchina**         | **vCores** | **RAM** | **Archiviazione locale**                    |
| ------ | ------------------- | ---------- | ------- | ------------------------------------- |
| AZ07   | Git Runner          | 4          | 8 GB    | OS: 30 GB                             |
| AZ05   | Control Plane 1     | 8          | 12 GB   | OS: 128 GB                             |
| AZ06   | Control Plane 2     | 8          | 12 GB   | OS: 128 GB                             |
| AZ07   | Control Plane 3     | 8          | 12 GB   | OS: 128 GB                             |
| AZ05   | Storage Node 1 (**) | 12         | 24 GB   | OS: 128 GB + Ceph 500 GB minimum (***) |
| AZ06   | Storage Node 2 (**) | 12         | 24 GB   | OS: 128 GB + Ceph 500 GB minimum (***) |
| AZ07   | Storage Node 3 (**) | 12         | 24 GB   | OS: 128 GB + Ceph 500 GB minimum (***) |
| AZ05   | Worker Node 1 (*)   | 12         | 24 GB   | OS: 128 GB + dati 100 GB (TopoLVM)  |
| AZ06   | Worker Node 2 (*)   | 12         | 24 GB   | OS: 128 GB + dati 100 GB (TopoLVM)  |
| AZ07   | Worker Node 3 (*)   | 12         | 24 GB   | OS: 128 GB + dati 100 GB (TopoLVM)  |

(*) : la dimensione e il numero dei Worker Node si adattano al vostro bisogno di capacità di calcolo. È consigliato aumentarne il numero per lotti di 3 per mantenere una distribuzione multi-zona coerente, e di avere Worker Node di dimensione identica, come consiglia la CNCF.

(**) : la dimensione dei Storage Node può essere aumentata in base alla dimensione dell'archiviazione Ceph associata (ad esempio 24 core e 128 GB di RAM per 10 TB di Ceph).

(***) : ogni nodo di archiviazione è fornito con almeno 500 GB di spazio su disco, per un'archiviazione utile Ceph distribuita di 500 GB (i dati sono replicati su ogni zona, quindi tre volte). Lo spazio libero disponibile per il client è di circa 350 GB. Questa dimensione iniziale può essere aumentata alla costruzione o in seguito. Sono applicate quote su Ceph, con una ripartizione blocco / file.

### Template minimo

Sotto il template predefinito, un cluster può scendere fino a 9 nodi per un totale di 42 vCPU e 96 GB di RAM :

| Ruolo | Numero | Dimensione minima |
| --- | --- | --- |
| Control Plane | 3 | 4 vCPU, 8 GB di RAM |
| Nodo Ceph (un disco dati) | 3 | 6 vCPU, 16 GB di RAM |
| Worker Node | 3 | 4 vCPU, 8 GB di RAM |

La piattaforma occupa circa 1 vCPU e 2,5 GB di RAM per Worker Node. Al template minimo, gli aggiornamenti e le ricostruzioni Ceph sono più lenti, senza bloccare il cluster.

### Limiti

| Parametro                          | Valore                             |
|------------------------------------|------------------------------------|
| Numero di Worker Node             | 3 minimo (1 per zona), 100 massimo consigliato |
| Dimensione massima di un Worker Node   | Dimensione dell'hypervisor, fino a 112 core e 1 536 GB di RAM (blade Performance 3) |
| Pod per Worker Node               | 110 di default                     |

### Classi di archiviazione e quote

La piattaforma occupa circa 180 Gi sul cluster Ceph.

La tabella dettagli gli usi delle classi di archiviazione. Per un'archiviazione non replicata, utilizzare `topolvm-ssd`. Il [tutorial sui volumi persistenti](./tutorials/usingstorage.md) fornisce esempi per ogni classe.

| StorageClass | Backend | Modalità di accesso | Uso tipico |
| --- | --- | --- | --- |
| `ceph-block` | Ceph RBD (blocco distribuito) | ReadWriteOnce | Database, workload mono-pod |
| `ceph-filesystem` | CephFS (file system distribuito) | ReadWriteMany | Volumi condivisi tra pod |
| `topolvm-ssd` | TopoLVM (LVM locale al nodo) | ReadWriteOnce | Archiviazione locale a bassa latenza, non replicata, backupizzata da Kasten **in modalità blueprint** esclusivamente (vedi [Backup e continuità](#backup-e-continuità)) |

Le seguenti quote si applicano di default. Sono regolabili per cluster all'ordine e in corso di vita.

| Ambito | RBD (blocco) | CephFS |
| --- | --- | --- |
| Limite massima del pool, tutti i tenant inclusi | 300 Gi | 125 Gi |
| Limite massima del tenant predefinito, applicata da Capsule | 115 Gi | 100 Gi |

Con il dimensionamento di produzione predefinito, tre nodi Ceph da 500 GB forniscono 1 500 GB grezzi, cioè 500 GB utili dopo replicazione su tre nodi.

### Pacchetti Helm gestiti (al 11/2026)

Le tabelle indicano le versioni del modello di deployment di riferimento. I componenti opzionali o disattivabili sono identificati nella tabella comparativa delle offerte. Un cluster in servizio può utilizzare versioni precedenti tra due finestre di manutenzione.

#### Componenti della base

| **Componente** | **Versione** | **Repository** | **Ruolo principale** |
| --- | --- | --- | --- |
| **Cilium** | 1.20.4 | https://helm.cilium.io/ | CNI avanzato, politiche di rete e osservabilità (Hubble), API Gateway |
| **Gateway API** | v1.6.1 | https://gateway-api.sigs.k8s.io/ | CRDs Gateway API, installati prima di Cilium (Cilium ≥ 1.20 richiede ≥ v1.6.1) |
| **MetalLB** | 0.16.1 | https://metallb.github.io/metallb | LoadBalancer BGP (BFD) che espone due range, interno ed esterno, in TCP/UDP |
| **Rook-Ceph** | 1.20.1 | https://charts.rook.io/release | Archiviazione distribuita ad alta disponibilità (blocco RBD + CephFS) |
| **TopoLVM** | 17.3.0 | https://github.com/topolvm/topolvm | Archiviazione LVM locale al nodo per workload a bassa latenza |
| **Metrics Server** | 3.13.1 | https://github.com/kubernetes-sigs/metrics-server | API di metriche risorse (`kubectl top`, HPA) |
| **kubelet-cert-approver** | v0.12.0 | https://github.com/alex1989hu/kubelet-serving-cert-approver | Approvazione automatica dei certificati kubelet |

#### Servizi della piattaforma gestita

| **Componente** | **Versione** | **Repository** | **Ruolo principale** |
| --- | --- | --- | --- |
| **Cert-Manager** | v1.21.3 | https://charts.jetstack.io | Gestione automatizzata dei certificati TLS (ZeroSSL integrato) |
| **NGINX Ingress** | 2.8.0 | https://helm.nginx.com/stable | Controller Ingress: interno, esterno ed esterno-sicuro (con filtraggio IP) |
| **Kyverno** | 3.9.2 | https://kyverno.github.io/kyverno/ | Applicazione delle politiche di sicurezza |
| **Capsule** | 0.13.11 | https://projectcapsule.github.io/charts/ | Multi-tenancy e isolamento dei namespace con politiche di sicurezza |
| **ArgoCD** | 10.11.6 | https://argoproj.github.io/argo-helm | GitOps / deployment continuo |
| **Prometheus Stack** | 87.21.0 | https://prometheus-community.github.io/helm-charts | Monitoraggio & alerting |
| **Alloy** | 1.11.0 | https://grafana.github.io/helm-charts | Agente di raccolta log/metriche (sostituisce Promtail) |
| **Loki** | 18.7.0 | https://grafana.github.io/helm-charts | Centralizzazione dei log (log archiviati su S3 Cloud Temple) |
| **Pyroscope** | 2.1.0 | https://grafana.github.io/helm-charts | Profiling continuo & analisi delle prestazioni (flamegraphs in Grafana) |
| **Harbor** | 1.19.4 | https://helm.goharbor.io | Registry di immagini (immagini archiviate su S3 Cloud Temple) |
| **Kasten K10** | 9.0.9 | https://charts.kasten.io/ | Backup & ripristino (backup esportati su S3 Cloud Temple) |
| **OpenCost** | 2.5.28 | https://opencost.github.io/opencost-helm-chart/ | Osservabilità e monitoraggio dei costi |
| **KEDA** | 2.21.0 | https://kedacore.github.io/charts | Autoscaling event-driven (Beta) |

## Sicurezza e conformità

Managed Kubernetes è certificato HDS e ISO 27001, e disponibile su servizi qualificati SecNumCloud e conformi C5.

- **OS immutabile** : senza shell né accesso SSH, gestito esclusivamente via API.
- **Crittografia** : dati cifrati a riposo e in transito, crittografia fisica dei link tra zone di disponibilità.
- **Crittografia del traffico tra nodi** : il piano di controllo ed etcd sono sempre protetti da TLS. Il traffico tra pod di nodi diversi, incluso verso gli OSD Ceph, può inoltre essere cifrato con WireGuard, supportato da Cilium. Questa opzione è disabilitata di default e si attiva per cluster, su richiesta. Può estendersi al traffico tra nodi al di fuori dei pod, o passare in modalità strict, che rifiuta tutto il traffico non cifrato tra pod.
- **Governance** : protezione della piattaforma tramite controllo di ammissione nativo, isolamento e quote per tenant con Capsule, log di audit completo.
- **Residenza dei dati** : Francia (FR1), in formati Kubernetes standard.

## Backup e continuità

- **Backup dei workload** : Veeam Kasten esegue il backup dei vostri deployment (manifesti e volumi) verso lo Storage Object Cloud Temple, con backup applicativi coerenti.
- **Replicazione dell'archiviazione** : in produzione, i volumi Ceph replicati vengono copiati sulle tre zone di disponibilità.
- **Alta disponibilità** : in produzione, il Control Plane e i nodi di archiviazione sono distribuiti su tre zone.

### Backup dell'infrastruttura (perimetro gestito)

- **Backup del cluster tramite Kasten K10** (sezione Disaster Recovery e Infrastructure), con test di disaster recovery.
- **Perimetro base** : namespace e PVC (Ceph RBD), oggetti CRD critici infrastrutturali, osservabilità, operator standard.
- **etcd (stato del cluster)** : snapshot giornaliero eseguito da Cloud Temple al di fuori di Kasten, con la configurazione dei nodi Talos ; serve a ricostruire il piano di controllo. Gli snapshot sono conservati per 2 giorni al di fuori del cluster, su una macchina a sua volta backupizzata quotidianamente con 35 giorni di retention.
- **Frequenza** : giornaliera (retention 7 g) e settimanale (retention 4 sett).
- **Impegni** : il RPO è di 24 ore massimo e il RTO di 4 ore massimo. La ricostruzione del cluster e il ripristino dei componenti tramite Kasten sono automatizzati.
- **Destinazione** : S3 Cloud Temple (FR), crittografia lato server.

### Backup dei workload client

I label permettono di iscrivere i vostri workload a una politica di backup.

- **Meccanismo** : iscrivere risorse (namespace, PVC, ecc.) in una politica di backup tramite label specifici.
- **Politiche disponibili** : 24 politiche orarie, che coprono ogni ora della giornata (00 a 23 UTC).
- **Formato del label** : `kasten-dailyHH-r7d: "true"` (dove `HH` è l'ora in formato 24 ore, es. `00`, `14`, `23`).
- **Frequenza** : giornaliera all'ora specificata (UTC). **Retention** : 7 giorni su S3.
- **Esempio** : per eseguire il backup di un namespace ogni giorno alle 14:00 UTC, aggiungere il label `kasten-daily14-r7d: "true"` al namespace.
- **Volumi TopoLVM** : `topolvm-ssd` non gestisce gli snapshot ; senza precauzioni, un namespace backupizzato contenente un volume TopoLVM vede l'intero backup fallire, inclusi i volumi Ceph. Questi volumi vengono backupizzati con Kasten **in modalità blueprint** (Kanister) : Kasten esegue un backup applicativo (dump del database, export dei dati) inviato su S3, e il ripristino esegue l'operazione inversa. Il blueprint è specifico per ogni applicazione e viene implementato **su analisi**, su richiesta del client.
- **Perimetro applicativo** : RPO e RTO definiti dal client.

<a id="politique-de-versions--cycle-de-vie"></a>

## Versioni e ciclo di vita

### Versioni di riferimento (novembre 2026)

- **Kubernetes** v1.36.6
- **Talos** v1.14.6

Le versioni esatte deployate sono riportate nel dossier di architettura tecnica (DAT) di ogni cluster. Le versioni di riferimento evolvono con gli aggiornamenti della base.

### Politica di supporto

- **Kubernetes supportato :** N-2 (tre release maggiori all'anno, circa ogni quattro mesi). Ogni release è supportata ufficialmente per 12 mesi, cioè una finestra di supporto di circa 16 mesi massimo per versione.
- **Talos OS :** allineato alle versioni stabili di Kubernetes.
  - Ogni branch è mantenuto per circa 12 mesi, patch di sicurezza inclusi.
  - Ritmo di upgrade consigliato : tre volte all'anno, in coerenza con gli upgrade Kubernetes.
  - I patch critici (CVE, kernel) vengono applicati in rolling upgrade (vedi [Manutenzione](#responsabilità)).
- **Aggiornamenti :**
  - **maggiori** (Kubernetes N+1, Talos X+1) : pianificate tre volte all'anno, in rolling upgrade ;
  - **minori** : applicati automaticamente entro 30-60 giorni.
- **Deprecation :** la versione N-3 raggiunge la fine del supporto 90 giorni dopo il rilascio della versione N.

<a id="sla--information-sur-le-support"></a>

## Disponibilità del servizio

| Elemento                     | Obiettivo di disponibilità, misurato su un mese |
|-----------------------------|-----------------------------------------------|
| Cluster di produzione (API Kubernetes) | 99,95 %                            |
| Archiviazione di produzione (volumi Ceph)  | 99,90 %                            |

### Tempi di supporto

| Livello | Definizione | Prendita in carico | Ripristino target |
| --- | --- | --- | --- |
| **P1** | Produzione non disponibile | Immediata (24/7) | ≤ 4 h |
| **P2** | Degrado maggiore | ≤ 1 h (24/7) | ≤ 8 h |
| **P3** | Degrado minore | ≤ 4 h (ore lavorate) | ≤ 2 g lavorativi |
| **P4** | Domanda / miglioramento | ≤ 1 g lavorativo | Da pianificare |

<a id="raci"></a>

## Responsabilità

La ripartizione delle responsabilità tra il client e Cloud Temple è dettagliata nella [matrice delle responsabilità (RACI) Managed Kubernetes](../contractual/kubernetes/raci.md). In sintesi :

- **Cloud Temple** è responsabile della base Kubernetes e dei servizi gestiti : sicurezza, backup del cluster, monitoraggio, aggiornamenti e operator inclusi.
- **Il client** è responsabile dei propri progetti applicativi, dei propri operator di business, dei propri pipeline CI/CD e dei backup delle proprie applicazioni.
- **Supporto** : livelli 1, 2 e 3 inclusi per la base (infrastruttura e operator standard). I tempi dipendono dalla [gravità dell'incidente](#tempi-di-supporto).
- **Manutenzione** : patching regolare di Talos, Kubernetes e operator standard, in rolling upgrade, nodo per nodo. Le applicazioni deployate con più repliche non subiscono interruzioni ; un'applicazione con una sola replica viene interrotta per pochi minuti a ogni riavvio del suo nodo. Il registry Harbor è non disponibile per pochi minuti durante il proprio aggiornamento.

## Reversibilità

I cluster si basano su standard open source e formati Kubernetes standard, garantendo la portabilità delle vostre applicazioni.

| Operazione                | Consegna                    | Tempo       | Costo       |
|--------------------------|-----------------------------|-------------|------------|
| Export delle applicazioni  | Manifesti YAML Kubernetes  | 15 giorni    | Gratuito |
| Backup dei volumi   | Backup Veeam Kasten    | In continuo  | Incluso     |
| Assistenza alla migrazione | Supporto tecnico          | Su richiesta | Su preventivo  |

**Veeam Kasten** funziona anche con altri cluster Kubernetes (OpenShift, hyperscaler…). Può quindi essere utilizzato per scenari di reversibilità o migrazione, gestendo gli adattamenti necessari tramite *transformations* (ad esempio un cambio di ingress-class), ma anche di « refresh », come il ripristino pianificato di un ambiente di produzione in pre-produzione.

## Tariffazione

Il servizio gestito è fatturato mensilmente, per cluster ; l'infrastruttura IaaS sottostante (compute, archiviazione, rete) è fatturata in aggiunta, in base al dimensionamento. I prezzi sono pubblicati sulla pagina prodotto del sito Cloud Temple :
[Managed Kubernetes — prezzi](https://www.cloud-temple.com/produits/managed-kubernetes/).
