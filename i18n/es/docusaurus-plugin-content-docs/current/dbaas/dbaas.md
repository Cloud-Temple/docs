---
title: Visión general de DBaaS
description: Cree y administre instancias de PostgreSQL Solo y Duo desde la Console de Cloud Temple.
---

import Link from '@docusaurus/Link';

# DBaaS

Con **DBaaS** (*Database as a Service*) puede crear y administrar instancias de bases de datos desde la Console de Cloud Temple. Cloud Temple gestiona los servidores, mantiene el motor y realiza las copias de seguridad. Usted gestiona sus bases de datos, sus datos y el acceso de sus aplicaciones.

El motor disponible es **PostgreSQL**. Las instancias se crean en **Bases de datos → Instancias**, con una de estas dos modalidades:

- **Solo**: un servidor, que se vuelve a poner en servicio a partir de las copias de seguridad en caso de fallo;
- **Duo**: dos servidores en dos zonas de disponibilidad, con conmutación al segundo si se pierde el primero.

[Comparar Solo y Duo](./concepts.md#offres).

Si utiliza PostgreSQL en Kubernetes, consulte la documentación de <Link to="/managed_postgresql">PostgreSQL gestionado</Link>.

## Definir el alcance de una instancia

Una instancia de PostgreSQL puede alojar varias bases de datos. Comparten los recursos de cómputo, el almacenamiento y los orígenes de red permitidos. Puede conceder permisos SQL distintos en cada base.

**La restauración abarca todas las bases de la instancia.** Si dos aplicaciones tienen requisitos distintos de recuperación o de acceso a la red, utilice instancias separadas.

## Controlar el consumo

El formulario de creación muestra una estimación según la configuración elegida. Una restauración crea una segunda instancia que se factura por separado. Las tarifas se publican en la [página de producto de DBaaS PostgreSQL](https://www.cloud-temple.com/produits/database-as-a-service-postgresql/).

---

<div class="card-grid">
  <div class="card">
    <h3>Conceptos</h3>
    <p>Descubra las bases y principios esenciales para comprender y dominar nuestra infraestructura.</p>
    <a href="./dbaas/concepts" class="card-link">Explorar los conceptos &rarr;</a>
  </div>
  <div class="card">
    <h3>Guía de inicio</h3>
    <p>Comience rápidamente con nuestros recursos siguiendo instrucciones claras y sencillas.</p>
    <a href="./dbaas/quickstart" class="card-link">Abrir la guía de inicio &rarr;</a>
  </div>
  <div class="card">
    <h3>Tutoriales</h3>
    <p>Aprenda paso a paso a configurar y utilizar nuestros servicios con guías detalladas.</p>
    <a href="./dbaas/tutorials" class="card-link">Descubrir los tutoriales &rarr;</a>
  </div>
  <div class="card">
    <h3>Preguntas frecuentes</h3>
    <p>Encuentre las respuestas a las preguntas más habituales sobre este producto.</p>
    <a href="./dbaas/faq" class="card-link">Consultar las preguntas frecuentes &rarr;</a>
  </div>
</div>
