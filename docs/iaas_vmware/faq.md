---
title: Questions fréquentes
---

## Peut-on importer directement le disque VMDK d'une instance Amazon EC2 ?

Un fichier VMDK exporté depuis Amazon EC2 ne suffit pas à déployer directement la machine virtuelle complète. Pour déployer une VM depuis un modèle [OVF](./tutorials/deploy_vm_template.md), publiez le modèle dans le catalogue. Faites valider la compatibilité de l'export et la méthode de migration avant de décider s'il faut reconstruire la VM.

## Où sont stockées les sauvegardes IaaS VMware ?

Les sauvegardes IaaS VMware sont stockées dans une autre zone de disponibilité et sur un autre site physique que la machine virtuelle. Le fonctionnement du service est décrit dans la section **Sauvegarde et continuité** de la documentation [IaaS VMware](./concepts.md).
