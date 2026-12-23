---
slug: /dbaas/quickstart
title: Desplegar una instancia de PostgreSQL
sidebar_label: Despliegue
description: Crear una instancia Solo o Duo
---

import Link from '@docusaurus/Link';

import creation from '@site/docs/dbaas/images/dbaas_creation_001.png';
import placement from '@site/docs/dbaas/images/dbaas_placement_001.png';
import configuration from '@site/docs/dbaas/images/dbaas_configuration_001.png';
import acces from '@site/docs/dbaas/images/dbaas_acces_001.png';
import recap from '@site/docs/dbaas/images/dbaas_recap_001.png';
import suivi from '@site/docs/dbaas/images/dbaas_suivi_001.png';

# Crear una instancia y conectarse a PostgreSQL

Al terminar esta guía, habrá abierto una sesión en la base inicial `app` desde un equipo autorizado.

## Antes de empezar

- Seleccione el tenant en el que está activado el servicio. Compruebe que dispone de los permisos `dbaas_read` y `dbaas_write`.
- Identifique la dirección IPv4 pública de salida del equipo que ejecutará el cliente SQL. Su navegador puede utilizar otra dirección.
- Prepare un cliente PostgreSQL compatible con los parámetros TLS de la instancia, por ejemplo `psql` con libpq 16 o una versión posterior.

## 1. Crear la instancia

**Paso 1.** En la Console, abra **Bases de datos → Instancias** y, después, **Nueva instancia**.

**Paso 2.** Asigne un nombre a la instancia, por ejemplo `commandes-exemple`. Seleccione **PostgreSQL** y una de las versiones disponibles. El nombre de una instancia eliminada queda reservado.

<img src={creation} alt="Nombre de la nueva instancia y selección de PostgreSQL en la Console" loading="lazy" />

**Paso 3.** Si su aplicación no depende de una zona concreta, deje **Automática**. El servicio elige una zona de disponibilidad para una instancia Solo, o dos zonas distintas para una instancia Duo. Para elegir usted mismo, seleccione una zona para Solo o dos zonas diferentes para Duo.

<img src={placement} alt="Ubicación automática y zonas de disponibilidad ofrecidas" loading="lazy" />

**Paso 4.** En **Configuración**, indique el almacenamiento deseado, seleccione el tipo **Solo** o **Duo** y, después, elija un tamaño. Duo está disponible a partir del tamaño M. El formulario precisa los límites aplicables al tamaño. [Comparar las modalidades](../../concepts.md#offres) y [los tamaños](../../concepts.md#gabarits).

Para una instancia Duo, elija también el [modo de conmutación](../../concepts.md#bascule). Deje **Automática**, salvo que quiera decidir usted mismo la conmutación si se pierde el servidor principal.

<img src={configuration} alt="Selección del tamaño Solo S entre los tamaños ofrecidos" loading="lazy" />

**Paso 5.** En **Acceso**, añada al menos un origen permitido en formato CIDR. Para una sola dirección, utilice el sufijo `/32`. Debe sustituir el ejemplo ficticio `203.0.113.42/32` por su dirección de salida.

<img src={acces} alt="Adición de una sola dirección IPv4 ficticia con el sufijo /32" loading="lazy" />

**Paso 6.** En **Resumen**, compruebe la modalidad, el tamaño, el almacenamiento, los orígenes y el coste estimado. A continuación, haga clic en **Crear**.

<img src={recap} alt="Resumen del pedido antes de confirmar" loading="lazy" />

En la lista, localice el nombre que ha elegido. Siga la actividad de creación y espere a que su estado pase a **En funcionamiento**. Si la solicitud está en verificación, consulte su estado antes de crear otra instancia.

<img src={suivi} alt="Lista de instancias durante la creación de una instancia de prueba" loading="lazy" />

## 2. Obtener la contraseña de la cuenta principal

Abra la instancia y, después, la pestaña **Cuentas**. En la fila de `app_owner`, seleccione **Renovar contraseña** y confirme. Mantenga la ventana abierta hasta que se entregue la contraseña y guárdela en un gestor de secretos antes de cerrar la ventana.

:::warning[Se muestra una sola vez]
Esta acción sustituye la contraseña de la cuenta. En una instancia ya en uso, las aplicaciones que utilizan esta cuenta deberán recibir la nueva contraseña para volver a conectarse.
:::

## 3. Configurar el cliente SQL {/* #connexion */}

En **Información → Conexión**, anote los parámetros de la instancia. Puede copiar el **URI de conexión** si su cliente lo admite. No contiene la contraseña.

| Parámetro | Valor que debe utilizar |
| --- | --- |
| Host | Host que muestra la Console, conservado tal cual para la verificación del certificado |
| Puerto | Puerto indicado para esta instancia |
| Base de datos | `app` |
| Cuenta | `app_owner` para esta primera conexión |
| Modo SSL | Modo que muestra la Console para esta instancia. `verify-full` verifica la autoridad de certificación y el nombre del servidor. `verify-ca` verifica solo la autoridad |
| Vinculación de canal TLS | `channel_binding=require` |

En el URI que muestra la Console, `sslrootcert=system` indica una autoridad pública. Si falta este parámetro, el URI por sí solo no precisa qué certificado utilizar. Compruebe el campo `trust` de la respuesta a `GET /v1/instances/{id}/connection` en la <Link to="/console/api">API de la Console</Link> o solicite esta información a su administrador. No desactive la verificación del certificado.

- **Autoridad pública** (`public-ca`). Con libpq 16 o una versión posterior, `sslrootcert=system` utiliza el almacén de confianza del sistema.
- **Autoridad DBaaS** (`dbaas-ca`). Descargue el [certificado raíz de DBaaS](https://pki.dbaas.cloud-temple.app/pki/ca/root.pem). Indique la ruta de este archivo en el parámetro `sslrootcert` del cliente.

Conserve el modo de verificación que indica la Console. No utilice `verify-ca` con una autoridad pública: se aceptaría cualquier certificado emitido por esa autoridad. Consulte la [documentación TLS de PostgreSQL](https://www.postgresql.org/docs/current/libpq-ssl.html) si su cliente requiere una configuración particular.

## 4. Comprobar la conexión

Desde el equipo autorizado, abra un terminal. Sustituya los valores entre signos angulares por los parámetros de la instancia, incluido el modo SSL que muestra la Console. Para una instancia que utiliza la autoridad DBaaS, use la ruta del archivo descargado en el paso anterior.

```bash
psql "host=<host> port=<port> dbname=app user=app_owner sslmode=<sslmode> sslrootcert=<root-ca-path> channel_binding=require" -W
```

Para una autoridad pública con libpq 16 o posterior, sustituya `sslrootcert=<root-ca-path>` por `sslrootcert=system`. Introduzca la contraseña cuando el cliente la solicite. Evite incluirla en el comando o en el URI.

En `psql`, introduzca `\conninfo`. Compruebe que la conexión utiliza TLS, que la base es `app` y que la cuenta es `app_owner`. Para cambiar de base o de cuenta, salga con `\q` y repita el comando adaptando `dbname` y `user`.

Ya puede [probar el acceso con psql y Sequelize](./connexion.md). Si creó la instancia únicamente para esta prueba, recuerde [eliminarla](./administration.md#suppression) después de sus comprobaciones.
