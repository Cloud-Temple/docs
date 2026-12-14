---
title: Domande frequenti
---

## È possibile importare direttamente il disco VMDK di un'istanza Amazon EC2?

Un file VMDK esportato da Amazon EC2 non è sufficiente per distribuire direttamente la macchina virtuale completa. Per distribuire una VM da un modello [OVF](./tutorials/deploy_vm_template.md), pubblicate il modello nel catalogo. Fate validare la compatibilità dell'esportazione e il metodo di migrazione prima di decidere se ricostruire la VM.

## Dove sono memorizzati i backup IaaS VMware?

I backup IaaS VMware sono memorizzati in una diversa zona di disponibilità e su un diverso sito fisico rispetto alla macchina virtuale. Il funzionamento del servizio è descritto nella sezione **Backup e continuità** della documentazione [IaaS VMware](./concepts.md).
