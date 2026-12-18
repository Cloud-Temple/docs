---
title: Guida di avvio rapido
---

import dashboardQuotas from '@site/docs/console/images/dashboard_quotas_options.jpg'
import consoleNavigation from '@site/docs/console/images/console_navigation.jpg'

## Prerequisiti

Prima di iniziare, assicuratevi di disporre dei seguenti elementi :

- Un **Tenant Cloud Temple** attivo
- Un'abbonamento al **Support Standard** minimo per un cliente diretto ; il **Support Basic** è destinato ai clienti accompagnati da un partner formato (vedi la [FAQ](./faq))
- I permessi necessari nella vostra organizzazione Cloud Temple

## Accedere al servizio VM Instances

Accedete alla **Console Cloud Temple** e navigate verso **VM Instances** dal menu principale.

La [dashboard del tenant](../../console/dashboard.md) può essere personalizzata per monitorare VM Instances. Aggiungete una card **Quotas** e spuntate **VM Instances** nelle sue impostazioni per visualizzare l'utilizzo delle quote. Una card **Le mie risorse** consente di visualizzare il contatore di macchine virtuali. Le informazioni disponibili dipendono dai vostri permessi.

<img src={dashboardQuotas} alt="Paramètres de la carte Quotas, avec le produit VM Instances sélectionné" style={{maxWidth: 380}} />

Selezionate **VM Instances** nella barra laterale sinistra.

<img src={consoleNavigation} alt="Menu de la Console contenant l'entrée VM Instances" style={{maxWidth: 270}} />

Arrivate all'elenco delle vostre VM Instances :

![Liste des VM Instances](@site/docs/public_cloud/vm_instances/images/vm_instances_liste.png)

La tabella mostra per ogni VM : il suo nome, il suo stato (Accesa / Spenta), la zona di disponibilità, la famiglia di istanza, il modello, nonché le risorse allocate (CPU, RAM, Dimensione disco).

## Distribuire una macchina virtuale

Fate clic sul pulsante **+ Nuova macchina virtuale** in alto a destra per aprire il wizard di creazione. Questo wizard si svolge in **9 passaggi**.

### Passaggio 1 — Famiglia di istanza

![Étape 1 : Famille d'instance](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape1_famille.png)

Scegliete la **famiglia di istanza** adatta al vostro carico di lavoro :

| Famiglia | Descrizione | CPU |
|---------|-------------|-----|
| **Development** | Costo ottimizzato, per gli ambienti di test e di accettazione | Condivisi |
| **General Purpose** | Equilibrio ottimale vCPU/RAM per i carichi standard | Condivisi |

:::info
La famiglia **Performance** (vCPU dedicati) è disponibile tramite il template personalizzato.
:::

### Passaggio 2 — Zona di disponibilità

![Étape 2 : Zone de disponibilité](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape2_az.png)

Selezionate la **zona di disponibilità (AZ)** in cui la vostra VM sarà ospitata (es : `fr1-az01`).

Questa scelta non richiede di sottoscrivere l'attivazione AZ a fatturazione dell'offerta
IaaS : questa sottoscrizione non è un prerequisito di VM Instances.

### Passaggio 3 — Scegliere un'immagine

![Étape 3 : Choisir une image](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape3_template.png)

Sfogliate il catalogo di immagini disponibili tramite le schede **OS** e **Appliances** :

- **Debian 13** (Trixie)
- **Rocky Linux**
- E altri sistemi disponibili nella Marketplace Cloud Temple

Selezionate il sistema operativo desiderato e scegliete la versione nel menu a tendina associato.

### Passaggio 4 — Template

![Étape 4 : Gabarit](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape4_gabarit.png)

Scegliete un **template predefinito** o create un **template Custom** :

- `dev-1` : 1 vCPU
- `dev-2` : 2 vCPU / 8 Go RAM (selezionato per impostazione predefinita)
- **Custom** : inserite liberamente il numero di vCPU e la quantità di RAM

### Passaggio 5 — Nome e politica di backup

![Étape 5 : Nom et politique de sauvegarde](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape5_nom_sauvegarde.png)

Compilate :

| Parametro | Descrizione |
|-----------|-------------|
| **Nome** | Nome univoco della vostra VM nel tenant |
| **Politica di backup** | `No Backup` per impostazione predefinita, oppure una politica di ritenzione se l'opzione backup è sottoscritta |

Questo passaggio mostra anche un riepilogo del sistema operativo selezionato e della dimensione del disco di sistema.

### Passaggio 6 — Cloud Init

![Étape 6 : Cloud Init](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape6_cloudinit.png)

Questo passaggio è **facoltativo**. Consente di preconfigurare la vostra VM al primo avvio tramite due editor :

- **Cloud Config** : iniezione di chiavi SSH, configurazione dell'hostname, installazione di pacchetti, ecc.
- **Network Config** : configurazione di rete statica (formato Netplan)

Esempio di Cloud Config minimale :

```yaml
#cloud-config
hostname: mon-serveur-01
ssh_authorized_keys:
  - ssh-rsa AAAA...votre_cle_publique
packages:
  - htop
```

Una casella di spunta consente di **rimuovere il disco di configurazione Cloud Init** dopo il primo avvio (consigliato per la sicurezza).

### Passaggio 7 — Dischi

![Étape 7 : Disques](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape7_disques.png)

Configurate il disco o i dischi della vostra VM :

- **Disco di sistema** : creato automaticamente (`system-disk-1`), dimensione determinata dall'OS
- **Dischi aggiuntivi** : aggiungete volumi supplementari con il nome, la capacità e il tipo di storage desiderati

Sono disponibili due tipi di storage :

| Tipo | IOPS |
|------|------|
| **Standard** | ~1 500 IOPS/To |
| **Enterprise** | ~7 500 IOPS/To |

### Passaggio 8 — Adattatori di rete

![Étape 8 : Adaptateurs Réseaux](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape8_reseau.png)

Associate la vostra VM a una rete dal menu a tendina. Sono disponibili due tipi di rete :

- **Backbone privato** (es : PACKFR) : rete privata condivisa con isolamento logico
- **VPC** : rete privata interamente dedicata con segmentazione avanzata

### Passaggio 9 — Riepilogo

![Étape 9 : Sommaire](@site/docs/public_cloud/vm_instances/images/vm_instances_creation_etape9_sommaire.png)

Verificate il riepilogo completo prima di avviare il provisioning :

- Informazioni generali (famiglia, AZ, modello, nome, backup)
- Template (CPU, RAM)
- Configurazione Cloud Init
- Dischi virtuali
- Rete

Fate clic su **Crea** per avviare il deployment. La VM viene provisionata in pochi minuti.

## Gestire le proprie macchine virtuali

Dall'elenco, fate clic su una VM per aprire il suo pannello di dettaglio.

### Scheda Informazioni

![Détail VM - Informations](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_informations.png)

Consultate e modificate i parametri della vostra VM :
- Nome, UUID, zona di disponibilità
- Famiglia di istanza, modello OS
- CPU, RAM (modificabili a VM spenta)
- Politica di backup

Le icone di azione consentono di **avviare**, **arrestare**, **riavviare** o **aprire la console** della VM.

### Scheda Dischi

![Détail VM - Disques](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_disques.png)

Consultate i dischi allegati e aggiungete volumi supplementari tramite il pulsante **+ Aggiungi un disco**.

Dallo stesso pulsante, è inoltre possibile [importare un'immagine VHD o VMDK dallo storage object](tutorials/import_disks.md) per allegarla come nuovo disco di dati.

### Scheda Adattatori di rete

![Détail VM - Réseau](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_reseau.png)

Consultate le interfacce di rete della VM (nome della rete, indirizzo MAC, indirizzo IPv4/IPv6).

### Scheda Snapshot

![Détail VM - Snapshots](@site/docs/public_cloud/vm_instances/images/vm_instances_detail_snapshots.png)

Create e gestite snapshot della vostra VM tramite il pulsante **+ Crea uno snapshot**. I permessi richiesti sono dettagliati nel tutorial [Creare e gestire gli snapshot](./tutorials/snapshots.md#prerequisiti).

### Scheda Salute

Nella scheda della VM, aprite la scheda **Salute** per consultare la sua cronologia di utilizzo della CPU e della memoria, i tassi di lettura e scrittura per disco e gli IOPS di lettura e scrittura della VM.

I grafici disco misurano l'attività di lettura e scrittura. La capacità provisionata è indicata nella scheda della VM.

Per sfruttare questi dati in Grafana o in un altro strumento compatibile con PromQL, consultate il [riferimento delle metriche VM Instances in Observability](../../console/metrics/concepts.md#metriche-vm-instances-in-prometheus).

## Automazione e Infrastructure as Code

Il servizio VM Instances è completamente automatizzabile :

### Tramite l'API REST

L'API REST Cloud Temple consente il controllo programmatico completo del ciclo di vita delle macchine virtuali.

Riferimento API : [https://shiva.cloud-temple.com/api/](https://shiva.cloud-temple.com/api/)

### Tramite Terraform

Il provider Terraform Cloud Temple consente di gestire le proprie VM Instances in Infrastructure as Code.

```hcl
# Exemple de ressource VM Instances avec Terraform
# Consultez la documentation du provider pour les attributs disponibles
resource "cloudtemple_compute_vm_instance" "example" {
  # ...
}
```

Consultate la [documentazione Terraform](/terraform) per l'installazione e la configurazione del provider.

## Risorse utili

- [Documentazione pubblica Cloud Temple](https://docs.cloud-temple.com/home)
- [Riferimento API](https://shiva.cloud-temple.com/api/)
- [Documentazione Terraform](/terraform)
- [Concetti delle zone di disponibilità](../../additional_content/concepts_regional.md#zone-di-disponibilità)
