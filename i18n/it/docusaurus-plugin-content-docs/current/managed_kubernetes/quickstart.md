---
title: Guida di avvio
---
Benvenuti nella guida di avvio di **Managed Kubernetes** Cloud Temple.

L'obiettivo di questa sezione è orientarvi verso le risorse necessarie per prendere in mano il vostro cluster.

---

## Prima di iniziare

Per interagire con il vostro cluster, diversi elementi sono indispensabili:

1. **Il file `kubeconfig`** : Questo file, che vi viene fornito dai team Cloud Temple alla consegna del servizio, contiene tutte le informazioni per connettervi in modo sicuro.
2. **Lo strumento `kubectl`** : Si tratta dell'interfaccia a riga di comando standard per gestire un cluster Kubernetes.
3. **Lo strumento `kubelogin`** (se viene utilizzato OIDC) : Se il vostro cluster è configurato per autenticarsi tramite un provider di identità OIDC (come Entra ID/Azure AD), dovete installare lo strumento `kubelogin` per gestire il flusso di autenticazione. Seguite la [guida all'installazione di kubelogin](https://github.com/int128/kubelogin).

:::tip[Strumenti grafici consigliati]

Per un'esperienza più visiva e una gestione semplificata delle vostre risorse, vi consigliamo **Lens**. Questo strumento consente di esplorare il vostro cluster, di gestire le vostre applicazioni e di visualizzarne lo stato in modo grafico. Alcuni tutorial lo utilizzano per illustrare le operazioni. Potete scaricarlo su [https://k8slens.dev/](https://k8slens.dev/).

:::

---

## Accedere al vostro cluster

Il vostro cluster è identificato da un codice breve. Questo codice serve a costruire gli URL delle diverse interfacce. Nei tutorial, utilizziamo **"ctodev"**.

L'API Kubernetes, utilizzata nel file `kubeconfig`, è accessibile all'indirizzo seguente :

- **Managed Kubernetes** : `<identifiant>.mk.ms-cloud-temple.com:6443`, quindi nel nostro esempio `https://ctodev.mk.ms-cloud-temple.com:6443` ;
- **Managed Core Kubernetes** : `<identifiant>.mck.ms-cloud-temple.com:6443`.

In Managed Kubernetes, le interfacce dei servizi gestiti sono pubblicate agli URL seguenti :

- k10.external-secured.**identifiant**.mk.ms-cloud-temple.com
- grafana.external-secured.**identifiant**.mk.ms-cloud-temple.com
- harbor.external-secured.**identifiant**.mk.ms-cloud-temple.com
- opencost.external-secured.**identifiant**.mk.ms-cloud-temple.com
- opencost-mcp.external-secured.**identifiant**.mk.ms-cloud-temple.com

:::info[URL sicure]

Gli URL sopra indicati sono accessibili solo da IP pubbliche note, configurate nel firewall della soluzione. Per aggiungere un'IP pubblica, effettuate una richiesta di supporto.

:::

:::info[URL interne]

Gli URL seguenti non sono esposti su Internet. Sono accessibili solo dalla rete interna del cluster :

- ceph.internal.**identifiant**.mk.ms-cloud-temple.com
- argocd.internal.**identifiant**.mk.ms-cloud-temple.com
- hubble.internal.**identifiant**.mk.ms-cloud-temple.com

:::

---

## I vostri permessi

### Managed Kubernetes

Disponete di un **accesso amministratore** al cluster. Tutte le vostre azioni sono **auditate**, per garantire la tracciabilità e la conformità.

I componenti gestiti da Cloud Temple restano protetti da un controllo di ammissione nativo (`ValidatingAdmissionPolicy`), valutato direttamente dal server API Kubernetes :

- i namespace della piattaforma e di sistema, inclusi `kube-system`, non possono essere modificati dalle vostre identità ;
- le classi di priorità `system-cluster-critical` e `system-node-critical` sono riservate ai componenti della piattaforma ;
- restate liberi di gestire i webhook di ammissione dei vostri operatori, tranne quelli che chiamano un servizio di un namespace della piattaforma o di sistema.

Se un'azione legittima viene bloccata, Cloud Temple può concedere, su vostra richiesta, un'eccezione nominata per una risorsa specifica di un namespace protetto.

L'account di servizio che vi è stato affidato è anche **proprietario di un primo *tenant* Capsule**. I namespace che create vi sono associati, e Capsule vi applica le quote di risorse. Potete utilizzare Capsule per restringere i diritti dei vostri team o di fornitori esterni, ad esempio con i ruoli `view` o `edit` su determinati namespace. Gli account esterni (OIDC) sono membri di questo tenant. Consultate il tutorial [Gestire i permessi con Capsule](./tutorials/usingcapsule.md).

Potete installare le CRD dei vostri operatori e applicazioni, ad esempio con il chart Helm di un operatore. In base al vostro contratto di managed service, Cloud Temple può anche gestirli.

Gli strumenti gestiti da Cloud Temple restano soggetti ai seguenti limiti d'uso :

| Strumento o namespace | Cosa potete fare |
| --- | --- |
| Capsule | Gestire i diritti e l'isolamento dei vostri team, creare gruppi e nuovi tenant. |
| ArgoCD | Utilizzarlo per i vostri deploy applicativi, una volta installato. |
| cert-manager | Aggiungere `ClusterIssuer` e gestire i vostri certificati, senza modificare lo strumento stesso. |
| Harbor | Archiviare le vostre immagini o utilizzarlo come cache. |
| Kasten | Aggiungere etichette ai vostri oggetti per gestire i backup applicativi, senza modificare la configurazione di Kasten. |
| Kyverno | Nessun aggiunta diretta di policy : ogni richiesta va indirizzata a Cloud Temple. |
| Supervisione | Consultare in sola lettura la supervisione e l'insieme dei log del cluster. |
| OpenCost | Consultare i costi, senza diritto di modifica. |
| Rook-Ceph | Nessun accesso al backend di storage. |
| Namespace di sistema (`owner=cloud-temple`) | Sola lettura ; ogni modifica (ad esempio di CoreDNS) passa tramite una richiesta a Cloud Temple. |

### Managed Core Kubernetes

Disponete di un accesso amministratore completo (`cluster-admin`) su tutti i vostri ambienti. Nessuna policy è imposta da Cloud Temple : siete completamente liberi, ma responsabili degli errori di configurazione che comprometterebbero la stabilità del cluster, ad esempio un webhook difettoso che blocca l'API.

---

<div class="row">
  <div class="col col--4">
    <div className="card">
      <div className="card__header">
        <h3>Tutorial : Deploy della vostra prima applicazione</h3>
      </div>
      <div className="card__body">
        <p>Seguite una guida dettagliata per connettervi, deployare un'applicazione "Hello World" ed esporla su Internet.</p>
      </div>
      <div className="card__footer">
        <a href="./tutorials/firstdeploy" className="button button--primary button--block">Inizia il tutorial →</a>
      </div>
    </div>
  </div>
  <div class="col col--4">
    <div className="card">
      <div className="card__header">
        <h3>Tutorial : Comprendere la rete</h3>
      </div>
      <div className="card__body">
        <p>Scoprite il piano di indirizzamento, gli Ingress Controller e come esporre i vostri servizi in modo sicuro.</p>
      </div>
      <div className="card__footer">
        <a href="./tutorials/networking" className="button button--primary button--block">Vedi il tutorial di rete →</a>
      </div>
    </div>
  </div>
  <div class="col col--4">
    <div className="card">
      <div className="card__header">
        <h3>Tutorial : Gestire i permessi con Capsule</h3>
      </div>
      <div className="card__body">
        <p>Imparate a utilizzare Capsule per creare tenant e delegare permessi ai vostri team.</p>
      </div>
      <div className="card__footer">
        <a href="./tutorials/usingcapsule" className="button button--primary button--block">Scopri Capsule →</a>
      </div>
    </div>
  </div>
</div>
