---
title: Preguntas frecuentes
---

## ¿Se puede importar directamente el disco VMDK de una instancia Amazon EC2?

Un archivo VMDK exportado desde Amazon EC2 no es suficiente para desplegar directamente la máquina virtual completa. Para desplegar una VM desde una plantilla [OVF](./tutorials/deploy_vm_template.md), publique la plantilla en el catálogo. Valide la compatibilidad de la exportación y el método de migración antes de decidir si es necesario reconstruir la VM.

## ¿Dónde se almacenan las copias de seguridad IaaS VMware?

Las copias de seguridad IaaS VMware se almacenan en otra zona de disponibilidad y en otro sitio físico que la máquina virtual. El funcionamiento del servicio se describe en la sección **Copia de seguridad y continuidad** de la documentación [IaaS VMware](./concepts.md).
