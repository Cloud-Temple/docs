---
title: Gestire le permission con Capsule
---
## Obiettivi

Questo tutorial vi guiderà nell'utilizzo di **Capsule**, lo strumento di multi-tenancy integrato nel vostro cluster **Managed Kubernetes**. Al termine di questa guida, saprete:

- Cos'è un **Tenant Capsule** e come organizza le vostre permissioni.
- Come **creare e gestire i Namespaces** all'interno del vostro Tenant.
- Come le **politiche di sicurezza e i quota** vengono applicati ai vostri progetti.

## Cos'è Capsule ?

Capsule è un controller Kubernetes che introduce il concetto di **Tenant** per raggruppare più Namespaces. Nel prodotto Managed Kubernetes di Cloud Temple, Capsule viene utilizzato per delegarvi la gestione dei vostri Namespaces in piena autonomia, senza bisogno dell'intervento di un amministratore del cluster.

Al momento della consegna del vostro cluster, i team Cloud Temple hanno creato un primo Tenant per voi e vi hanno designato come **proprietario (Tenant Owner)**.

:::info

Per impostazione predefinita, il vostro primo Tenant si chiama `default` e l'account di servizio proprietario è `defaultapp`.

:::

Per ulteriori informazioni sul progetto, potete consultare il [sito web ufficiale di Capsule](https://projectcapsule.dev/).

## Passo 1: Conoscere il nome del vostro Tenant

In qualità di `Tenant Owner`, non disponete delle permissioni per elencare direttamente la risorsa `Tenant`. Il nome del vostro Tenant vi viene comunicato dai team Cloud Temple al momento della consegna del servizio.

Se avete dimenticato il nome del vostro Tenant, potete recuperarlo ispezionando i label dei Namespaces a cui avete accesso. Il comando seguente elenca tutti i namespaces associati a un tenant Capsule e ne mostra i label:

```bash
kubectl get ns -l capsule.clastix.io/tenant --show-labels
```

Cercate il label `capsule.clastix.io/tenant`. Il valore di questo label è il nome del vostro Tenant. Potete quindi utilizzare questo nome per filtrare e visualizzare solo i Namespaces del vostro Tenant:

```bash
# Une fois que vous connaissez le nom de votre tenant, par exemple "my-tenant"
kubectl get ns -l capsule.clastix.io/tenant=my-tenant
```

## Passo 2: Creare un nuovo Namespace

Il vostro principale vantaggio in qualità di `Tenant Owner` è la possibilità di creare Namespaces in autonomia. Potete farlo direttamente con un singolo comando `kubectl`.

Eseguite il comando seguente per creare un namespace denominato `mon-projet-dev`:

```bash
kubectl create namespace mon-projet-dev
```

Capsule interverrà su questa richiesta. Poiché siete proprietari di un Tenant, autorizzerà la creazione del Namespace e lo assocerà automaticamente al vostro Tenant.

## Passo 3: Verificare l'associazione del Namespace

Una volta creato il Namespace, potete verificare che sia stato correttamente associato al vostro Tenant.

```bash
kubectl get ns mon-projet-dev --show-labels
```

Noterete che Capsule ha aggiunto un label al vostro Namespace, indicando a quale Tenant appartiene. È questo meccanismo a garantire l'isolamento tra i diversi Tenants del cluster.

```
NAME             STATUS   AGE   LABELS
mon-projet-dev   Active   1m    capsule.clastix.io/tenant=votre-tenant
```

## Passo 4: Comprendere l'ereditarietà delle politiche

Uno dei più grandi vantaggi di Capsule è che tutte le politiche di sicurezza, i quota di risorse (`ResourceQuota`) e le fasce di risorse (`LimitRange`) definiti a livello di Tenant dagli amministratori vengono **ereditati automaticamente** da tutti i Namespaces che create.

Ciò garantisce che i vostri progetti rispettino i limiti di consumo (CPU, memoria, storage) e le regole di sicurezza (come le politiche di rete predefinite) definiti per il vostro ambiente, senza che dobbiate riconfigurarli per ogni Namespace.

:::info

Sono stati impostati quota specifici sul vostro Tenant Capsule per limitare l'utilizzo dello storage persistente (`ceph-block` e `ceph-filesystem`) allo spazio totale disponibile nel cluster. Se avete bisogno di modificare questi quota per un progetto specifico, formulate una richiesta al supporto Cloud Temple.

:::

## Conclusione

Grazie a Capsule, disponete di una piena autonomia per gestire i Namespaces dei vostri team, beneficiando al contempo di un quadro sicuro e preconfigurato dagli amministratori del cluster. Potete creare, modificare e eliminare Namespaces a piacimento, sapendo che le misure di sicurezza necessarie vengono applicate automaticamente.

Se avete bisogno di creare un nuovo Tenant per isolare un altro insieme di progetti o team, potete farne richiesta al supporto Cloud Temple.
