---
slug: /dbaas/quickstart
title: Desplegar una instancia de PostgreSQL
description: Despliegue PostgreSQL Solo en la Console y pruebe una conexión TLS a app.
---

import Link from '@docusaurus/Link';

import creation from '@site/docs/dbaas/images/dbaas_creation_001.png';
import placement from '@site/docs/dbaas/images/dbaas_placement_001.png';
import configuration from '@site/docs/dbaas/images/dbaas_configuration_001.png';
import acces from '@site/docs/dbaas/images/dbaas_acces_001.png';
import recap from '@site/docs/dbaas/images/dbaas_recap_001.png';
import suivi from '@site/docs/dbaas/images/dbaas_suivi_001.png';

# Crear una instancia y conectarse a PostgreSQL

Se conectará a la base inicial `app` desde un equipo autorizado.

## Antes de empezar

- Elija el tenant con el servicio activo. Compruebe los permisos `dbaas_read` y `dbaas_write`.
- Identifique la IPv4 pública de salida del equipo del cliente SQL. El navegador puede usar otra.
- Use un cliente PostgreSQL compatible con la configuración TLS, como `psql` con libpq 16 o posterior.

## 1. Crear la instancia

**Paso 1.** Abra **Bases de datos → Instancias** y luego **Nueva instancia** en la Console.

**Paso 2.** Asigne un nombre como `commandes-exemple`. Elija **PostgreSQL** y una versión disponible. Los nombres eliminados quedan reservados.

<img src={creation} alt="Nombre de instancia y selección de PostgreSQL" loading="lazy" />

**Paso 3.** Deje **Automática** si su aplicación no requiere una zona concreta. El servicio elige una de las zonas de disponibilidad ofrecidas al crear la instancia. Si la aplicación y la base deben estar en la misma zona, selecciónela en la lista.

<img src={placement} alt="Ubicación automática y zonas disponibles" loading="lazy" />

**Paso 4.** En **Configuración**, elija **Solo** si hay varias ofertas. Seleccione el tamaño e indique el almacenamiento dentro de los límites mostrados. [Comparar tamaños](../../concepts.md#gabarits).

<img src={configuration} alt="PostgreSQL Solo S con 5 GiB de almacenamiento" loading="lazy" />

**Paso 5.** En **Acceso**, añada al menos un origen en formato CIDR. Use `/32` para una dirección. Sustituya `203.0.113.42/32` por su IP de salida con prefijo.

<img src={acces} alt="IPv4 de ejemplo con /32" loading="lazy" />

**Paso 6.** En **Resumen**, revise tamaño, almacenamiento, orígenes y coste estimado. Pulse **Crear**.

<img src={recap} alt="Resumen antes de confirmar" loading="lazy" />

Busque la instancia en la lista. Siga la actividad hasta que esté **En funcionamiento**. Si hay una verificación pendiente, compruebe el resultado antes de repetir la solicitud.

<img src={suivi} alt="Lista durante la creación" loading="lazy" />

## 2. Obtener la contraseña principal

Abra **Cuentas** en la instancia. Seleccione **Renovar contraseña** para `app_owner` y confirme. Espere a que aparezca y guárdela en un gestor de secretos antes de cerrar la ventana.

:::warning[Se muestra una sola vez]
La contraseña cambia. Las aplicaciones que usan esta cuenta necesitan la nueva para reconectarse.
:::

## 3. Configurar el cliente SQL {/* #connexion */}

Consulte **Información → Conexión**. Si su cliente admite el **URI de conexión**, puede copiarlo. No incluye contraseña.

| Parámetro | Valor |
| --- | --- |
| Host | Nombre DNS exacto de la Console para verificar el certificado |
| Puerto | Puerto de la instancia |
| Base de datos | `app` |
| Cuenta | `app_owner` para la primera conexión |
| Modo SSL | `verify-full` verifica la cadena de certificados y el host |
| Vinculación de canal TLS | `channel_binding=require` |

En la URI de la Console, `sslrootcert=system` indica una autoridad pública. Si falta este parámetro, la URI por sí sola no indica qué certificado usar. Consulte el campo `trust` de la respuesta a `GET /v1/instances/{id}/connection` en la <Link to="/console/api">API de la Console</Link> o pregunte a su administrador. Mantenga activada la verificación del certificado.

- **Autoridad pública** (`public-ca`). Con libpq 16 o posterior, `sslrootcert=system` usa el almacén de confianza del sistema.
- **Autoridad DBaaS** (`dbaas-ca`). Descargue el [certificado raíz de DBaaS](https://pki.dbaas.cloud-temple.app/pki/ca/root.pem) e indique su ruta en `sslrootcert`.

Mantenga activa la verificación del nombre del servidor. Consulte la [documentación TLS de PostgreSQL](https://www.postgresql.org/docs/current/libpq-ssl.html) para ajustes específicos.

## 4. Probar la conexión

Abra un terminal en el equipo autorizado. Sustituya los valores entre signos angulares por los de la instancia. Para la autoridad DBaaS use la ruta del archivo descargado.

```bash
psql "host=<host> port=<port> dbname=app user=app_owner sslmode=verify-full sslrootcert=<root-ca-path> channel_binding=require" -W
```

Para una autoridad pública con libpq 16 o superior sustituya `sslrootcert=<root-ca-path>` por `sslrootcert=system`. Introduzca la contraseña cuando se solicite. Evite incluirla en comandos o URI.

En `psql` ejecute `\conninfo`. Verifique TLS, la base `app` y la cuenta `app_owner`. Para cambiar, salga con `\q` y ajuste `dbname` y `user` al repetir el comando.

Ya puede [comprobar el acceso con psql y Sequelize](./connexion.md). Si solo quería probar la instancia, [elimínela](./administration.md#suppression) al terminar.
