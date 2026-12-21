---
title: Introducción a DBaaS
description: Conozca DBaaS, las modalidades Solo y Duo de PostgreSQL y los recursos que comparten las bases de datos de una instancia.
---

import Link from '@docusaurus/Link';

# DBaaS

Con **DBaaS** (*Database as a Service*) puede crear y administrar instancias de bases de datos desde la Console de Cloud Temple. Cloud Temple gestiona los servidores, mantiene el motor y realiza las copias de seguridad. Usted gestiona sus bases de datos, sus datos y el acceso de sus aplicaciones.

**PostgreSQL** es el único motor disponible actualmente. Puede contratar **Solo**. **Duo** está reservado a las organizaciones que participan en el programa piloto. [Comparar Solo y Duo](./concepts.md#offres).

Los tutoriales cubren **PostgreSQL Solo** en **Bases de datos → Instancias**. Para PostgreSQL en Kubernetes, consulte <Link to="/managed_postgresql">PostgreSQL gestionado</Link>.

## ¿Qué bases de datos deben compartir instancia?

Una instancia de PostgreSQL puede alojar varias bases de datos. Comparten recursos de cómputo, almacenamiento y orígenes de red permitidos. Puede asignar permisos SQL distintos a cada base.

**La restauración abarca todas las bases de la instancia.** Separe las aplicaciones con requisitos distintos de recuperación o acceso de red en instancias diferentes.

## Por dónde empezar

| Objetivo | Guía |
| --- | --- |
| Comparar tamaños Solo y Duo | [Conceptos](./concepts.md#gabarits) |
| Desplegar Solo y establecer una conexión cifrada | [Inicio rápido](./tutorials/postgresql/quickstart.md) |
| Añadir una base, gestionar permisos y accesos o restaurar datos | [Tutoriales](./tutorials/postgresql/administration.md) |
| Diagnosticar una conexión rechazada o recuperar una sola base | [Preguntas frecuentes](./faq.md) |
| Preparar una conmutación o restauración de Duo | [FAQ](./faq.md#duo) |

## Control del consumo

El formulario estima el coste de la configuración. La restauración crea una segunda instancia que se factura por separado. Consulte las [tarifas públicas](https://www.cloud-temple.com/nos-tarifs-publics/).
