---
title: Panoramica di Managed Kubernetes
---

import archiOverview from '@site/docs/managed_kubernetes/images/archi_overview.png'

# Panoramica di Managed Kubernetes

**Managed Kubernetes** di Cloud Temple è una soluzione di orchestrazione di container basata su standard open source (CNCF). È progettata per offrire un alto livello di sicurezza, resilienza e automazione, ed è disponibile su servizi qualificati SecNumCloud. Ogni cluster viene deployato in un ambiente IaaS Cloud-Temple interamente dedicato al cliente.

Al fine di rispondere al meglio alle esigenze dei vostri team, proponiamo due declinazioni di questo prodotto: **Managed Core Kubernetes** (una base minimalista) e **Managed Kubernetes** (una piattaforma completa "pronta all'uso").

---

## Due approcci per i vostri cluster

### 1. Managed Core Kubernetes (La base minimalista)
Questa offerta è progettata per i team che hanno un'**eccellente padronanza di Kubernetes** e degli strumenti Cloud Native, e che desiderano costruire la propria piattaforma su fondamenta minimaliste e robuste. Si rivolge agli appassionati di open source che cercano una soluzione snella, portabile, senza layer aggiuntivi del costruttore, su un OS minimalista e immutabile progettato per l'automazione e la sicurezza.

- **Gestito da Cloud Temple**: Talos OS, piano di controllo Kubernetes e backup di etcd, Cilium (CNI), MetalLB (Load Balancer).
- **Installati alla consegna, poi gestiti dai vostri team**: Rook-Ceph (storage distribuito, opzionale) e TopoLVM (storage locale).
- **Filosofia**: A partire da questa base performante e standardizzata, siete liberi di integrare i vostri propri strumenti di deployment continuo, osservabilità, backup o sicurezza.
- **Scopri di più**: [Concepts Managed Core Kubernetes](../managed_core_kubernetes/concepts.md).

### 2. Managed Kubernetes (La piattaforma completa)
Questa offerta chiavi in mano è progettata per i team che desiderano una soluzione **nativa, pronta all'uso e all-in-one**, che integra i migliori standard open source per coprire tutti i bisogni del ciclo di vita applicativo senza dover assemblare e mantenere i componenti da soli.

Oltre alla base (Talos, Cilium, MetalLB), di cui lo storage distribuito Rook-Ceph è qui obbligatorio e gestito da Cloud Temple, integra nativamente:
- **Rete e Sicurezza**: Hubble, Ingress Nginx, Cert-Manager, protezione della piattaforma tramite controllo di ammissione nativo, isolamento e quote per tenant con Capsule.
- **Deployment Continuo (GitOps)**: registro di container Harbor; ArgoCD e KEDA, disabilitati di default e attivati su richiesta.
- **Osservabilità**: Stack completo (Prometheus, Grafana, Loki, Pyroscope).
- **Gestione dei Costi (FinOps)**: OpenCost.
- **Backup e Reversibilità**: Veeam Kasten.
- **Identità**: Autenticazione SSO con un Identity Provider Esterno OIDC (Microsoft Entra, FranceConnect, Okta, AWS IAM, Google, Salesforce, ...).

---

## Benefici Chiave Comuni

Qualunque sia l'offerta scelta, i nostri cluster Kubernetes condividono questi benefici fondamentali:

- **Sovranità e Reversibilità**: La soluzione si basa su standard open source per evitare qualsiasi dipendenza tecnologica (*vendor lock-in*) e garantire la portabilità totale delle vostre applicazioni. (Con Veeam Kasten incluso nella versione completa per facilitare le migrazioni inter-cloud).
- **Sicurezza "Zero-Trust" by design**: L'architettura si basa su **Talos OS**, un sistema operativo Linux immutabile ed effimero progettato specificamente per Kubernetes. Non dispone di alcun accesso diretto (né shell, né SSH), il che riduce drasticamente la superficie di attacco.
- **Controllo dei Costi**: Il modello economico è trasparente: il servizio gestito è fatturato per cluster, in aggiunta alle risorse IaaS sottostanti, senza costo di licenza aggiuntivo per l'orchestratore.

---

## Architetture di Deployment

Entrambe le offerte si basano sulla stessa architettura di produzione, distribuita su tre zone di disponibilità.

### Architettura di Produzione (Multi-AZ)

Progettata per la produzione e le applicazioni critiche, questa architettura distribuisce le risorse su tre zone di disponibilità (AZ) per garantire un'alta disponibilità e una resilienza massima.

- **Casi d'uso**: Applicazioni di produzione, servizi critici, piattaforme che richiedono un SLA.
- **Punti chiave**:
  - **Alta Disponibilità**: 3 nodi Control Plane distribuiti su 3 AZ.
  - **Storage Dedicato**: 3 nodi di storage dedicati e distribuiti per performance e resilienza.
  - **Workers Distribuiti**: Al minimo 3 nodi workers, uno per AZ.
  - **Nodi Bare Metal (Opzionale)**: Integrazione possibile di nodi workers di tipo **"Bare Metal"** per esigenze di performance specifiche, in particolare il **supporto dei GPU**.
  - **SLA del 99,95 %**, misurato mensilmente.

<img src={archiOverview} alt="Architecture Multi-AZ" />

---

<div class="card-grid">
  <div class="card">
    <h3>Concepts</h3>
    <p>Scoprite le basi e i principi essenziali per comprendere e padroneggiare la nostra infrastruttura.</p>
    <a href="./managed_kubernetes/concepts" class="card-link">Esplora i concepts &rarr;</a>
  </div>
  <div class="card">
    <h3>Guida di avvio rapido</h3>
    <p>Iniziate rapidamente con le nostre risorse seguendo istruzioni chiare e semplici.</p>
    <a href="./managed_kubernetes/quickstart" class="card-link">Apri la guida di avvio rapido &rarr;</a>
  </div>
  <div class="card">
    <h3>Tutorial</h3>
    <p>Imparate passo dopo passo a configurare e utilizzare i nostri servizi con guide dettagliate.</p>
    <a href="./managed_kubernetes/tutorials" class="card-link">Scopri i tutorial &rarr;</a>
  </div>
  <div class="card">
    <h3>Domande frequenti</h3>
    <p>Trovate le risposte alle domande più comuni su questo prodotto.</p>
    <a href="./managed_kubernetes/faq" class="card-link">Consulta la FAQ &rarr;</a>
  </div>
</div>
