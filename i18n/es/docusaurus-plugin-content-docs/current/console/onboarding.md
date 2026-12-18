---
title: Guía de inicio (onboarding)
description: "Cree su organización, asegure sus accesos, abra sus entornos, invite a sus equipos y active sus productos. La puesta en marcha en la plataforma Cloud Temple, desde el registro hasta el primer despliegue."
tags: [onboarding]
---
import shivaLogin from '@site/docs/console/images/shiva_login.png'
import dashboardPersonnaliser from '@site/docs/console/images/dashboard_personnaliser.jpg'
import imgSelector from '@site/docs/console/images/shiva_org_selector.png'
import tenantNew from '@site/docs/console/images/shiva_org_tenant_new.png'
import orgAccess from '@site/docs/console/images/shiva_org_access.png'
import shivaOnboard_004 from '@site/docs/console/iam/images/shiva_onboard_004.png'
import shivaOnboard_005 from '@site/docs/console/iam/images/shiva_onboard_005.png'
import supportSelectProduct from '@site/docs/console/images/console_support_new_ticket_select_product.png'
import tenantProductsEdit from '@site/docs/console/images/shiva_org_tenant_products_edit.png'
import shivaOnboard_008 from '@site/docs/console/images/shiva_onboard_008.png'

# Guía de inicio (onboarding)

Crea su organización desde un formulario en línea, en pocos minutos. Sus entornos se crean luego con un clic desde la Consola. Puede activar y desactivar productos en completa autonomía, facturados por uso. Todo ello sobre una infraestructura soberana, operada en Francia. La Consola señala, tenant por tenant y producto por producto, lo que corresponde a la calificación **SecNumCloud**.


## Lo que obtiene al registrarse

- **Sin demora**: un formulario es suficiente. Su organización se crea automáticamente, en pocos minutos, sin intervención de nuestros equipos.
- **Sin compromiso de volumen**: los productos en libre servicio se facturan por uso.
- **Sin adenda**: abra nuevos entornos bajo su contrato existente, en las condiciones que este prevé.
- **Soberano por diseño**: infraestructura operada en Francia, y un perímetro de calificación **SecNumCloud** identificado en la Consola.

<a id="les-trois-parcours"></a>

## Las etapas de su puesta en marcha

Esta página describe su puesta en marcha de principio a fin, en el orden en que la vive. Cada etapa es breve y remite a la documentación de referencia para el detalle.

1. [Crear su organización](#etapa-1-crear-su-organización): el formulario de registro, y lo que se desencadena detrás.
2. [Conectarse y asegurar sus accesos](#etapa-2-conectarse-y-asegurar-sus-accesos): la conexión, el doble factor y las direcciones IP autorizadas.
3. [Elegir o crear un entorno](#etapa-3-elegir-o-crear-un-entorno): un tenant por uso, creado en pocos minutos y en autonomía.
4. [Invitar a sus colaboradores](#etapa-4-invitar-a-sus-colaboradores): sus cuentas y sus derechos, tenant por tenant.
5. [Activar sus productos](#etapa-5-activar-sus-productos): abrir, detener o solicitar un producto.
6. [Automatizar](#paso-6-automatizar): la API de la Consola y el provider Terraform.

Una vez en marcha, la [visita de la Consola](./console_quickstart) le presenta el resto de la interfaz: panel de control, costos, registro de eventos, soporte.

## El vocabulario, en dos palabras

Toda la plataforma se apoya en dos niveles.

**Su organización**, es usted: su empresa. Ella porta su contrato y su facturación.

**Un tenant**, es un entorno de trabajo dentro de su organización. Puede tener varios, estancos entre sí.

```
Votre organisation
├── Tenant « production »
├── Tenant « recette »
└── Tenant « lab »
```

Concretamente: firma **un** contrato, y abre sus entornos en las condiciones que este prevé, sin mezclar nunca sus datos entre ellos. Aislar una preproducción, separar una filial o montar un laboratorio no requiere adenda.

Dos roles reciben accesos:

- el **propietario de la organización** accede a todo e invita a los demás usuarios
- el **propietario de un tenant** accede a ese entorno

Puede ser la misma persona.

---

<a id="parcours-1-créer-votre-organisation"></a>

## Etapa 1. Crear su organización

Es su punto de entrada a la plataforma. Solo ocurre una vez, y se hace en línea.

### El formulario de registro

Su puesta en marcha comienza con un **formulario de registro en línea**, cuyo acceso le comunica su interlocutor de Cloud Temple.

Es breve y se completa de una sola vez. Le pide cuatro cosas.

**Quiénes son.** El nombre de su organización, su forma jurídica, su país de establecimiento y su número SIREN.

**Quién pilotará la plataforma.** El nombre, el apellido y la dirección de correo electrónico profesional de la persona que será **propietaria de la organización**. Es ella quien recibirá los accesos y quien invitará luego a sus colaboradores.

**Qué va a poner en ella.** Su sector de actividad, y la naturaleza de los datos que su proyecto manipula: datos de salud, datos personales, datos financieros, datos sensibles.

**Desde dónde se conectará.** Las direcciones IP públicas autorizadas a acceder a su Consola.

:::caution[Las direcciones IP no son opcionales]
Solo las direcciones que declare podrán acceder a la Consola.

Piense en incluir **todos** sus sitios y sus salidas VPN. Un olvido no es definitivo: la lista se enriquece luego desde la Consola, en autonomía (ver [Añadir una dirección IP](#añadir-una-dirección-ip)).
:::

Termina declarando que está habilitado para comprometer a su organización, y aceptando las **[condiciones generales](https://www.cloud-temple.com/contracts)**.

### Lo que sucede después

Todo es automático. Su organización se crea a partir de la información que ha introducido, y su espacio se construye en los minutos siguientes: su directorio de identidades, su primer entorno, sus accesos.

No tiene que realizar ninguna gestión durante ese tiempo.

:::tip[Este primer entorno llega vacío]
El entorno creado por su registro no tiene **ningún producto activado**: está montado por nuestro automatismo, sin formulario, por lo tanto sin selección posible. Es deliberado: nada comienza a facturarse hasta que usted no haya activado un producto por sí mismo.

Los cuatro productos en libre servicio están **disponibles** en su Consola desde la apertura. Disponible no significa activado: los activa cuando lo decida, ver [Los productos](#les-produits).
:::

### Lo que recibe

Un correo de **creación de cuenta**, dirigido al propietario designado. En él define su contraseña y activa su segundo factor de autenticación.

Detalles: [Los correos que recibe](#les-courriels-que-vous-recevez).

:::tip[¿Y la parte contractual?]
No le bloquea. La información administrativa y de facturación: datos de facturación, modo de pago, referencia de orden de compra se completan en paralelo, con su interlocutor de Cloud Temple. No espera a que estén finalizadas para tomar la plataforma en mano.
:::

---

<a id="connexion-à-votre-tenant-cloud-temple"></a>

## Etapa 2. Conectarse y asegurar sus accesos

<a id="vous-êtes-connecté"></a>

### Conectarse

La Consola es accesible en la dirección [shiva.cloud-temple.com](https://shiva.cloud-temple.com), o desde la dirección directa que le ha sido comunicada por correo.

1. En la primera página, indique la [organización](./iam/concepts.md#organizaciones) en la que se ha creado su cuenta, y luego haga clic en **Conectarse**.
2. Autentíquese con su contraseña, y luego con el código de un solo uso de su segundo factor.

<img src={shivaLogin} />

Llega a la página de inicio de la Consola. Después de [elegir su tenant de trabajo](#elegir-su-tenant-de-trabajo), el **Panel de control** reúne la información a la que tiene acceso. El botón **Personalizar** permite elegir las tarjetas, sus ajustes y su organización en pestañas: consulte la [guía del panel de control](./dashboard.md).

<img src={dashboardPersonnaliser} alt="Accès à la personnalisation du tableau de bord du tenant" />

### El doble factor es obligatorio

La autenticación de doble factor (MFA) es **obligatoria** para todas las cuentas de la Consola: después de la contraseña, la Consola solicita un código de un solo uso. Lo activa desde el correo de creación de cuenta. Si su organización está federada a su propio directorio, ver los [mecanismos de autenticación](./iam/concepts.md#mecanismos-de-autenticación).

### Añadir una dirección IP

Dado que la Consola está alojada en una infraestructura calificada SecNumCloud, su acceso está limitado a las direcciones IP públicas que ha autorizado.

El **añadido** se hace desde la Consola, en **Administración > Accesos**. La página lista las direcciones públicas autorizadas; el botón **« Añadir una IP »** declara una nueva, en notación CIDR, con una descripción.

Necesita el derecho `console_public_access_read` para consultar la lista, y `console_public_access_write` para enriquecerla.

Calcule una **decena de minutos** antes de que la nueva dirección sea efectiva.

:::caution[Esta lista es la de su organización]
Solo hay una lista para toda la organización. La página es alcanzable desde un tenant, pero **una dirección añadida allí autoriza el acceso a la Consola para toda la organización**, no solo para ese tenant.
:::

La **supresión** de una dirección, en cambio, pasa por una **solicitud de soporte** desde la Consola. Es deliberado: retirar un acceso es una operación irreversible para quienes se conectan detrás.

<img src={orgAccess} />

Para ir más lejos: las [recomendaciones de seguridad](./security/security_recommendations.md) para el acceso a la Consola.

---

<a id="parcours-2-ajouter-un-environnement"></a>

## Etapa 3. Elegir o crear un entorno

### Elegir su tenant de trabajo

Los recursos técnicos (cómputo, almacenamiento, red…) son **propios de cada tenant** y no se comparten entre tenants. Antes de actuar, elija el tenant en el que trabaja:

- desde la barra en la parte superior de la Consola, abra el **selector de tenant** (muestra su organización y, cuando trabaja en un tenant, ese tenant) y haga clic en el tenant deseado en la sección **Tenants**;
- o desde **Administración > Tenants**, utilice la acción **« Conectarse al tenant »** de una fila.

El selector señala con una insignia **SecNumCloud** los tenants calificados.

<img src={imgSelector} />

### Crear un nuevo entorno

Ya tiene una organización y quiere un nuevo entorno, para una preproducción, un nuevo proyecto o una filial.

**Lo hace todo desde la Consola, en las condiciones de su contrato. No es necesaria ninguna gestión hacia nosotros.**

### Las etapas

1. Desde **Administración > Tenants**, haga clic en **« Nuevo tenant »**.
2. Dígale un **nombre** descriptivo: *production*, *recette*, el nombre de un proyecto. El nombre se controla en directo; una descripción es posible.
3. El creador del tenant se convierte en propietario por defecto. Podrá añadir otros responsables luego, mediante la pestaña **Usuarios**, una vez conectado al tenant.
4. Elija los **productos** a activar en él, y luego valide con **« Crear »**.

<img src={tenantNew} />

### Lo que sucede después

Su entorno se construye solo, en pocos minutos. No tiene que hacer nada.

Si el propietario del tenant aún no tiene cuenta, recibe su correo de creación de cuenta. Si ya tiene una, accede al nuevo entorno sin nueva invitación.

:::tip[Nada se activa por defecto]
Elige los productos del tenant **desde el formulario de creación** (la etapa 4 anterior), y hace evolucionar ese perímetro en cualquier momento. Ningún producto se abre sin que usted lo haya marcado: solo paga lo que consume.
:::

---

## Etapa 4. Invitar a sus colaboradores

Las cuentas son **globales a la organización**; los derechos, en cambio, se otorgan **tenant por tenant**.

1. **Invite al colaborador.** Desde **Administración > Usuarios**, el botón **« Nuevo usuario »** solicita su dirección de correo electrónico. Recibe un correo de verificación; su cuenta aparece en gris hasta que no lo haya validado.
2. **Otórguele sus derechos.** Una cuenta recién creada no tiene **ningún derecho**. En el menú **Acciones** del usuario, elija **« Modificar »**, y luego marque los permisos necesarios, en cada tenant donde debe intervenir.

<img src={shivaOnboard_004} />

<img src={shivaOnboard_005} />

Para invitar a un usuario o darle un permiso, necesita el derecho `iam_write`, y solo puede otorgar un permiso que usted mismo posea.

El detalle de los procedimientos (reinscripción, supresión, propietarios de tenant) y la lista de permisos están en la [referencia IAM](./iam/concepts.md). Si su organización utiliza su propio directorio de identidades, ver los [tutoriales de federación de identidad](/console/iam/tutorials).

### Cambiar un responsable

El propietario de la organización gestiona los usuarios y sus derechos directamente desde la Consola: ver [Identidades y accesos](/console/iam).

También puede **delegar** sus derechos a un socio externo o a un jefe de proyecto de Cloud Temple: útil si confía la explotación a un tercero.

---

<a id="parcours-3-faire-évoluer-un-environnement"></a>

## Etapa 5. Activar sus productos

Sus necesidades cambian. Aquí cómo hacer evolucionar el perímetro de un entorno existente.

### Activar un producto

Si el producto forma parte de su catálogo y se integra a la Consola, aparece en ella: **actívelo en completa autonomía** en el tenant concernido. Calcule unos minutos antes de que sea utilizable.

Desde la lista de sus tenants, la acción **« Modificar los productos »** abre el catálogo. Marque los que quiera abrir, desmarque los que quiera detener, y luego **Guardar**.

Si no aparece, es que aún no está en su catálogo, o que se trata de un servicio gestionado fuera de la Consola: ver [Solicitar un producto adicional](#demander-un-produit-supplémentaire).

<img src={tenantProductsEdit} />

### Detener un producto

Puede desactivar un producto que ya no utiliza, y la facturación se detiene con él.

Se realiza una verificación antes: si hay recursos aún consumidos, la desactivación se rechaza y la Consola le indica qué bloquea. Elimine esos recursos, y luego reintente.

Es una protección: evita cortar un servicio aún utilizado y perder sus datos.

### Los productos {/* #les-produits */}

#### Lo que usted activa por sí mismo

Ningún producto se activa por defecto, ni en la creación de su organización, ni en la de un tenant. Cuatro productos están en cambio **disponibles** en su Consola desde la apertura: los activa usted mismo, en el tenant de su elección. Son **facturados por uso**, sin compromiso de volumen ni tramo por negociar: solo paga lo que consume.

| Producto | Para qué sirve | Saber más |
| --- | --- | --- |
| **VM Instances** | Máquinas virtuales bajo demanda | [Documentación](/public_cloud/vm_instances) |
| **VPC** | Una red privada virtual | [Documentación](/network/vpc) |
| **LLMaaS** | Modelos de IA soberanos | [Documentación](/llmaas) |
| **Object Storage** | Almacenamiento compatible S3 | [Documentación](/storage/oss) |

#### El resto del catálogo

Estos productos se abren en el marco de su contrato, con su interlocutor comercial:

- [IaaS VMware](/iaas_vmware) et [IaaS OpenSource](/iaas_opensource)
- [Bare Metal](/iaas_bare-metal)
- [PaaS OpenShift](/paas_openshift) et [Kubernetes managé](/managed_kubernetes)
- Bases de données managées : [PostgreSQL](/managed_postgresql), [MariaDB](/managed_mariadb)
- [Bastion](/bastion)
- [Colocation](/housing)
- [Private Backbone](/network/private_backbone) et [Internet](/network/internet)
- [Marketplace](/marketplace)

Vista general: [nuestros productos en cloud-temple.com](https://www.cloud-temple.com/produits/).

### Solicitar un producto adicional {/* #demander-un-produit-supplémentaire */}

¿El producto que desea no aparece en su Consola? Dos casos:

- **Servicio gestionado fuera de la Consola** (Kubernetes gestionado, bases de datos gestionadas, AIOps): no aparecerá en la Consola. Solicítelo a su interlocutor comercial; los equipos de Cloud Temple lo ponen en servicio.
- **Otro producto**: aún no está en su catálogo. Siga estos pasos:

1. Desde la Consola, cree una **solicitud de soporte**
2. Indique el **producto** concernido y el volumen previsto si lo conoce
3. Nos pondremos en contacto con usted sobre las condiciones
4. Una vez validado, el producto aparece en su Consola
5. Puede activarlo en uno o varios tenants

<img src={supportSelectProduct} />

#### Cambiar de nivel de soporte

Existen tres niveles, presentados en [nuestro sitio](https://www.cloud-temple.com/produits/niveaux-de-support).

Puede subir o bajar de nivel: haga la solicitud a través del soporte desde la Consola, o a su interlocutor comercial.

---

## Paso 6. Automatizar

Todo lo que hace en la Consola también es posible por programa.

- **La API de la Consola** da acceso a la totalidad de sus funcionalidades. Se autentica con una clave API, o *Personal Access Token* (PAT), vinculada a un tenant y al usuario que la creó. El detalle de las llamadas es consultable desde el menú de usuario (su avatar, en la parte superior derecha), entrada **APIs**. Ver la [documentación de la API](./api.md).
- **El provider Terraform** gestiona su plataforma *as code*. Ver [Terraform Provider](/terraform).

<img src={shivaOnboard_008} />

---

## Los correos electrónicos que recibe {/* #les-courriels-que-vous-recevez */}

Solo un correo electrónico requiere una acción de su parte.

### El correo de creación de cuenta

| | |
| --- | --- |
| **Remitente** | `shiva.support@cloud-temple.com` |
| **Quién lo recibe** | El propietario de la organización, luego todo propietario de tenant que aún no tenga cuenta |
| **Qué contiene** | Un enlace para elegir su contraseña y activar su segundo factor (OTP) |
| **Cuándo** | Pocos minutos después de la creación |
| **Validez** | **96 horas** |

:::warning[¿Enlace expirado?]
Más allá de 96 horas, el enlace ya no funciona. Es una medida de seguridad, no una avería.

Escriba a **`shiva.support@cloud-temple.com`**: le enviaremos uno nuevo.

Es el único canal utilizable a esta etapa: sin acceso a la Consola, aún no puede abrir una solicitud.
:::

:::note[¿No ha recibido nada?]
Revise su carpeta de correo no deseado: el mensaje a veces es filtrado. Es enviado por **`shiva.support@cloud-temple.com`**: autorice esta dirección en su mensajería. Si no ha recibido nada en la hora siguiente, contáctenos a esta misma dirección.
:::

---

## Preguntas frecuentes

**¿Cuánto tiempo toma la creación de un entorno?**
Pocos minutos. La creación es automática, ya sea para su primera llegada o para un nuevo entorno.

**¿Cuántos tenants puedo crear?**
Tantos como sea necesario, en las condiciones de su contrato.

**Mi proyecto maneja datos de salud o datos sensibles. ¿Puedo registrarme en línea?**
Sí. Indíquelo en el formulario: su organización se crea normalmente y nuestros equipos le acompañan en la apertura de los servicios concernidos.

**¿Puedo delegar la gestión a un proveedor?**
Sí. El propietario de la organización puede delegar sus derechos a un socio externo o a un jefe de proyecto de Cloud Temple.

**He olvidado una dirección IP, ya no puedo conectarme.**
Si un colega de su organización aún tiene acceso a la Consola, añade la dirección desde **Administración > Acceso**. Si nadie tiene acceso, escriba a **`shiva.support@cloud-temple.com`**: es el canal de respaldo cuando la Consola está inaccesible.

**Acabo de activar un producto, aún no lo veo.**
Espere unos minutos. Si aún no aparece, contacte al soporte.

Otras preguntas sobre cuentas y permisos: ver las [preguntas frecuentes de IAM](./iam/quickstart.md).

---

## Ir más allá

<div class="card-grid">
  <div class="card">
    <h3>Visita de la Consola</h3>
    <p>El resto de la interfaz: panel de control, costos, registro, soporte.</p>
    <a href="./console_quickstart" class="card-link">Hacer la visita &rarr;</a>
  </div>
  <div class="card">
    <h3>Identidades y accesos</h3>
    <p>La referencia de las cuentas, los propietarios y los permisos, tenant por tenant.</p>
    <a href="./iam" class="card-link">Explorar el IAM &rarr;</a>
  </div>
  <div class="card">
    <h3>Solicitar recursos</h3>
    <p>Despliegue sus primeros recursos y siga su disponibilidad.</p>
    <a href="./orders" class="card-link">Ver las solicitudes &rarr;</a>
  </div>
  <div class="card">
    <h3>Facturación</h3>
    <p>Siga su consumo por tenant y por producto, a lo largo del mes.</p>
    <a href="./billing/concepts" class="card-link">Acceder al módulo &rarr;</a>
  </div>
  <div class="card">
    <h3>Responsabilidades compartidas</h3>
    <p>Lo que Cloud Temple opera, lo que queda a su cargo.</p>
    <a href="../shared-responsibility" class="card-link">Leer el modelo &rarr;</a>
  </div>
  <div class="card">
    <h3>Compromisos y SLA</h3>
    <p>Niveles de servicio, disponibilidad y condiciones contractuales.</p>
    <a href="https://www.cloud-temple.com/contracts" class="card-link">Consultar los compromisos &rarr;</a>
  </div>
</div>
