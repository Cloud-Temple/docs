---
title: Filtrar los flujos con el cortafuegos
---
import vpcFirewallNewService from '@site/docs/network/vpc/images/vpc_firewall_new_service.png'
import vpcFirewallNewGroup from '@site/docs/network/vpc/images/vpc_firewall_new_group.png'
import vpcFirewallNewPolicySources from '@site/docs/network/vpc/images/vpc_firewall_new_policy_sources.png'
import vpcFirewallNewPolicySummary from '@site/docs/network/vpc/images/vpc_firewall_new_policy_summary.png'
import vpcFirewallPolicies from '@site/docs/network/vpc/images/vpc_firewall_policies.png'
import vpcFirewallMap from '@site/docs/network/vpc/images/vpc_firewall_map.png'
import vpcFirewallActivateModal from '@site/docs/network/vpc/images/vpc_firewall_activate_modal.png'
import vpcFirewallIpStatus from '@site/docs/network/vpc/images/vpc_firewall_ip_status.png'
import vpcFirewallPolicyActions from '@site/docs/network/vpc/images/vpc_firewall_policy_actions.png'

Este tutorial pone en marcha el cortafuegos de un VPC que aloja una aplicación de tres niveles: servidores web expuestos en Internet, servidores de aplicación y una base de datos. Al final, cada nivel solo recibe los flujos que necesita.

El funcionamiento del cortafuegos se describe en [Cortafuegos](../firewall.md).

## Requisitos previos

* Un VPC con la pasarela activada, con una IP pública asociada a cada servidor web: consulte [Configuración de Red de la VM](./vm_configuration.md).
* Una dirección IP estática reservada para la interfaz de red de cada máquina.
* Cada nivel en su propia red privada: el tráfico dentro de una red privada nunca se filtra.
* Los permisos `vpc_firewall_read` y `vpc_firewall_write`.

## Flujos que se deben autorizar

| Origen           | Destino          | Servicios                           | Uso                                  |
|------------------|------------------|-------------------------------------|--------------------------------------|
| **Internet**     | `web-frontend`   | `https` (tcp/443), `http` (tcp/80)  | Acceso de los usuarios al sitio      |
| `web-frontend`   | `app-backend`    | `app-api` (tcp/8080)                | Llamadas a la API de la aplicación   |
| `app-backend`    | `database`       | `postgresql` (tcp/5432)             | Acceso a la base de datos            |
| **Entire VPC**   | **Internet**     | `https` (tcp/443)                   | Actualizaciones de las máquinas      |

Una vez activado el cortafuegos, se rechaza cualquier otro flujo enrutado: los servidores web, por ejemplo, no alcanzan la base de datos.

Los pasos siguientes detallan el flujo `app-backend` hacia `database`; los demás flujos se crean de la misma manera.

## Paso 1: Crear el servicio

Un servicio describe un protocolo y sus puertos. Es común a todos los VPC del tenant: compruebe primero que no exista ya.

1. En el menú de navegación, seleccione **Network** y luego **VPC**, y abra la pestaña **Firewall**.
2. Haga clic en **New service**.
3. Indique el nombre (`postgresql`), el protocolo (`tcp`) y el puerto (`5432`). Varios puertos se separan con comas y un rango se escribe `8000-8100`; **All ports** cubre todos los puertos del protocolo.
4. Haga clic en **Create**.

<img src={vpcFirewallNewService} />

:::tip
Un servicio también puede crearse sin salir del asistente de creación de una política, en el paso **Services**.
:::

## Paso 2: Crear el grupo

Un grupo reúne las direcciones IP estáticas de las máquinas que desempeñan la misma función.

1. En la vista detallada del VPC, abra la pestaña **Firewall** y luego la vista **Groups**.
2. Haga clic en **New group**.
3. Indique el nombre (`database`) y seleccione las direcciones IP estáticas de los servidores de base de datos. Cada dirección se presenta con su red privada.
4. Valide la creación.

<img src={vpcFirewallNewGroup} />

Cree de la misma manera los grupos `web-frontend` y `app-backend`. Los grupos **Internet** y **Entire VPC** los proporciona la plataforma.

## Paso 3: Crear la política

1. En la vista **Policies**, haga clic en **New policy**.
2. Paso **Sources**: elija el grupo `app-backend`. **Add a group** añade otro origen; **New group** crea un grupo sin salir del asistente.
   <img src={vpcFirewallNewPolicySources} />
3. Paso **Destinations**: elija el grupo `database`.
4. Paso **Services**: elija el servicio `postgresql`.
5. Paso **Summary**: compruebe el sentido del flujo. La opción **Enable the policy as soon as it is created** está marcada por defecto; desmárquela para preparar la política sin aplicarla.
   <img src={vpcFirewallNewPolicySummary} />
6. Haga clic en **Create the policy**.

La política autoriza a `app-backend` a abrir conexiones hacia `database`, no a la inversa. Las respuestas de la base de datos pasan sin otra política.

Un origen y un destino no pueden tener miembros en una misma red privada: ese tráfico no pasa por el router, y la política se rechaza.

Cree a continuación las políticas de los demás flujos de la tabla. La vista **Policies** las lista con sus servicios y su estado: mientras el cortafuegos está desactivado, una política activada aparece como **Paused**.

<img src={vpcFirewallPolicies} />

## Paso 4: Comprobar con el mapa

Antes de la activación, la vista **Map** muestra los flujos que se autorizarán. Cada grupo figura en ella con sus redes privadas, y cada flecha representa una política, en su sentido:

* una flecha continua es un flujo autorizado;
* una flecha naranja a trazos es una política sin efecto: no produce ninguna regla;
* una flecha de puntos es un flujo inactivo: política desactivada, o flujo con Internet sin pasarela.

<img src={vpcFirewallMap} />

El recuadro **In no group** reúne las máquinas que no pertenecen a ningún grupo: solo les afectan las políticas de **Entire VPC**.

## Paso 5: Activar el cortafuegos

1. En la pestaña **Firewall** del VPC, haga clic en **Enable firewall**.
2. La ventana de confirmación describe el efecto de la activación:
   * las máquinas aisladas en su red privada, a las que ninguna política abre flujos;
   * las IP públicas inaccesibles desde Internet, a falta de una política que autorice la entrada hacia ellas;
   * las políticas sin efecto.
   <img src={vpcFirewallActivateModal} />
3. Si este balance corresponde a su intención, confirme con **Enable firewall**. Si no, cancele y complete las políticas.

La activación se aplica a todas las instancias del VPC. Una vez terminada, el cortafuegos del VPC aparece como **Enabled** y las políticas **Paused** pasan al estado **Enabled**.

## Paso 6: Comprobar el estado de una máquina

En la pestaña **Private networks** del VPC, despliegue una red: la columna **Firewall** indica si cada dirección IP estática está **Allowed** o **Blocked**. Haga clic en el estado para mostrar su detalle: la causa de un bloqueo, los flujos posibles con Internet y con las demás redes privadas, los grupos de la dirección y las acciones para remediarlo, como **Add to a group** o **Write a policy**.

<img src={vpcFirewallIpStatus} />

## Paso 7: Modificar o desactivar una política

El menú **⋮** de una política propone **Edit**, **Disable** y **Delete**. Una política desactivada ya no autoriza nada pero conserva su configuración: el mismo menú propone entonces **Enable**.

<img src={vpcFirewallPolicyActions} />

:::info
Desactivar o eliminar una política rechaza las nuevas conexiones. Una conexión ya establecida continúa mientras transporte tráfico.
:::

Para automatizar esta configuración, consulte [Configurar el cortafuegos mediante la API](../firewall.md#configurar-el-cortafuegos-mediante-la-api).
