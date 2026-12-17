---
title: Introducción a DBaaS PostgreSQL
description: Cree una instancia PostgreSQL Solo en la consola de Cloud Temple, conecte sus aplicaciones y recupere los datos a un momento concreto.
---

import Link from '@docusaurus/Link';

# DBaaS PostgreSQL

Con **DBaaS PostgreSQL**, cree una instancia en la consola de Cloud Temple y acceda con un cliente PostgreSQL. Cloud Temple administra el servidor, instala PostgreSQL y realiza copias de seguridad. Usted controla el acceso de red, crea bases de datos y cuentas SQL y gestiona los datos de sus aplicaciones.

Esta guía cubre **Solo** en **Bases de datos → Instancias**. Para PostgreSQL en Kubernetes, consulte <Link to="/managed_postgresql">PostgreSQL gestionado</Link>.

## ¿Qué bases de datos deben compartir instancia?

Una instancia Solo incluye un servidor PostgreSQL en una zona de disponibilidad. Puede alojar varias bases que comparten recursos, volumen y orígenes de red permitidos. Puede asignar permisos SQL por base.

**La restauración abarca todas las bases de la instancia.** Separe las aplicaciones con requisitos distintos de recuperación o acceso de red en instancias diferentes.

## Por dónde empezar

| Objetivo | Guía |
| --- | --- |
| Elegir un tamaño y entender qué se comparte | [Conceptos](./concepts.md) |
| Desplegar Solo y establecer una conexión cifrada | [Inicio rápido](./quickstart.md) |
| Añadir una base, gestionar permisos y accesos o restaurar datos | [Tutoriales](./tutorials.md) |
| Diagnosticar una conexión rechazada o recuperar una sola base | [Preguntas frecuentes](./faq.md) |

## Control del consumo

El formulario estima el coste de la configuración. La restauración crea una segunda instancia que se factura por separado. Consulte las [tarifas públicas](https://www.cloud-temple.com/nos-tarifs-publics/).
