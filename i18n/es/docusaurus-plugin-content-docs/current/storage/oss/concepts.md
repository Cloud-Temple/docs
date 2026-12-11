---
title: Concepts
sidebar_position: 2
---

<a id="concepts-du-stockage-objet-oss"></a>

## Presentación

El **Almacenamiento de Objetos** es un servicio de almacenamiento distribuido, escalable y económico, para datos no estructurados. Compatible con el protocolo S3, replica automáticamente los datos en tres zonas de disponibilidad y no cobra por las salidas de datos. Es adecuado para el archivo, la copia de seguridad y el almacenamiento de datos de aplicaciones en un entorno soberano.

### Públicos y casos de uso

- **Desarrolladores de aplicaciones** : almacenamiento para aplicaciones cloud-native y microservicios.
- **Equipos DevOps** : copia de seguridad y archivo de datos críticos.
- **Grandes volúmenes de datos** : gestión económica de grandes volúmenes.
- **Contenidos ricos** : imágenes, vídeos y documentos.
- **Sector público** : archivo a largo plazo conforme a los requisitos de soberanía.

## Ventajas

| Ventaja                  | Descripción                                                                          |
|---------------------------|--------------------------------------------------------------------------------------|
| Escalabilidad               | La arquitectura horizontal se adapta al crecimiento de sus datos.                  |
| Durabilidad y redundancia  | Los datos se distribuyen automáticamente en tres zonas de disponibilidad.         |
| Sin cargos de salida    | La salida de sus datos es gratuita.                                     |
| Compatibilidad S3          | Las herramientas y SDKs S3 existentes se utilizan sin adaptación.                         |

## Funcionalidades

| Funcionalidad           | Descripción                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| API compatible S3        | Acceso mediante la API S3, compatible al 97 % con AWS S3.                          |
| Tipo de bucket           | Un solo tipo : « Performance ». |
| Réplica en 3 zonas  | Redundancia automática en tres zonas de disponibilidad.                    |
| Erasure Coding           | Protección EC 12+4.                                                         |
| Cifrado en reposo     | Cifrado en el lado del servidor, activado a nivel del *namespace*.                  |
| URLs pre-firmadas     | URLs temporales seguras.                                                |
| Modos de acceso de red     | Control de la exposición de red de los buckets (público, privado, personalizado).  |
| Clientes universales       | AWS-CLI, S3CMD, minio-CLI, MC CLI.                                          |

### Componentes principales

- **Objetos** : los datos fundamentales almacenados en el servicio. Un objeto está compuesto por datos (el propio archivo) y metadatos (informaciones descriptivas sobre el objeto).
- **Buckets (contenedores)** : los objetos se organizan en buckets. Un bucket es un contenedor para los objetos, y su nombre debe ser único dentro del servicio.
- **Claves** : cada objeto de un bucket se identifica de manera única por una clave (un nombre de archivo).
- **Endpoints** : las URLs regionales que utiliza para acceder a la API del servicio.

### Puntos de terminación y estilos de direccionamiento

El punto de terminación (*endpoint*) de una cuenta es la URL de su *namespace*: `https://SU_NAMESPACE.s3.fr1.cloud-temple.com`. La región `fr1` es la única disponible. Un bucket se direcciona de dos formas:

| Estilo | Formato de URL |
|---|---|
| *Path-style* | `https://SU_NAMESPACE.s3.fr1.cloud-temple.com/SU_BUCKET/objeto` |
| *Virtual-hosted* (*host-style*) | `https://SU_BUCKET.SU_NAMESPACE.s3.fr1.cloud-temple.com/objeto` |

- La región es la de la URL. El parámetro de región de las herramientas de AWS (`region`, `region_name`) no tiene efecto sobre el servicio: se acepta cualquier valor, incluido `us-east-1`, valor predeterminado de numerosas herramientas.
  El servicio acepta todos los valores de la misma forma; solo cambia el comportamiento de algunas herramientas:
  - con `us-east-1`, Boto3 genera las URL prefirmadas con firma SigV2 (SigV4 con los demás valores); las de las operaciones sobre un bucket, como el listado, se rechazan entonces (`SignatureDoesNotMatch`). Para generar URL prefirmadas, imponga SigV4 con `Config(signature_version="s3v4")`;
  - al crear un bucket, AWS CLI transmite la región (`LocationConstraint`) salvo con `us-east-1`; el bucket se crea en todos los casos.
- En las herramientas (AWS CLI, SDK, Rclone, Restic…), indique siempre la URL del *namespace*, sin el nombre del bucket: con un endpoint que contiene el bucket, las solicitudes fallan (`NoSuchKey`).
- Con este endpoint, AWS CLI y Boto3 utilizan el *path-style* por defecto. Para pasar a *virtual-hosted*, añada `addressing_style = virtual` bajo `s3 =` en el perfil de `~/.aws/config`, o `Config(s3={"addressing_style": "virtual"})` en Boto3.
- El *virtual-hosted* supone un nombre de bucket compatible con DNS; si no, solo es posible el *path-style*. La Consola indica si el certificado TLS de su *namespace* para el *virtual-hosted* está disponible.

<a id="architecture-technique"></a>

## Arquitectura

El servicio se construye sobre una arquitectura distribuida que garantiza una alta durabilidad y una alta disponibilidad de los datos. Los objetos se almacenan de manera redundante en varios nodos de almacenamiento, distribuidos en tres zonas de disponibilidad.

- **Erasure Coding EC 12+4** : los datos se dividen en 12 segmentos y se complementan con 4 segmentos de paridad.
- **Distribución** : los segmentos se distribuyen en diferentes nodos y racks.
- **Red** : red de alto rendimiento, hasta 100 Gb/s.

El acceso al servicio se realiza mediante una API RESTful estándar, compatible con el protocolo S3, lo que permite utilizar una amplia gama de herramientas y SDKs existentes. El servicio se integra en la Consola Cloud Temple y también se gestiona como Infrastructure as Code con Terraform.

## Regiones y zonas de disponibilidad

El Almacenamiento de Objetos está disponible en la región FR1. Los datos se distribuyen en tres zonas de disponibilidad.

## Características técnicas

| Parámetro             | Valor                                |
|-----------------------|---------------------------------------|
| Compatibilidad         | 97 % AWS S3                           |
| Durabilidad de un objeto | 99,9999999 % (nueve nueves) por año, en una región |
| Erasure Coding        | EC 12+4                               |
| Rendimiento de red    | 1 Gbps garantizado, hasta 100 Gb/s      |
| Cifrado           | TLS 1.2 / 1.3 en tránsito, AES-256 en reposo |

La durabilidad se refiere a la conservación de cada objeto almacenado, para un uso del servicio conforme a las buenas prácticas y a los estándares vigentes. No cubre las modificaciones o supresiones que usted realice, intencionales o accidentales, ni un uso del servicio en modo bloque, por ejemplo mediante FUSE, que no está autorizado.

### Límites

- 999 buckets por tenant.
- 10 buckets accesibles por cuenta de almacenamiento.
- 5 To por objeto.

<a id="sécurité-et-chiffrement"></a>

## Seguridad y cumplimiento

El Almacenamiento de Objetos está certificado HDS e ISO 27001, conforme C5 y calificado SecNumCloud.

La seguridad de sus datos es una prioridad. El servicio integra mecanismos de cifrado para proteger sus datos, ya estén almacenados (en reposo) o en tránsito por la red.

### Cifrado de datos en reposo (Data at Rest Encryption - D@RE)

Para proteger sus datos almacenados, el servicio utiliza el cifrado en el lado del servidor.

- **Activación** : el cifrado D@RE se activa a nivel del *namespace* (espacio de nombres).
- **Algoritmo** : cifrado **AES 256 bits** certificado **FIPS 140-3**, mediante la biblioteca de software **RSA BSAFE Crypto-J** en versión **7.x**.
- **Funcionamiento** : cuando escribe un objeto en un bucket donde D@RE está activado, el servicio cifra automáticamente sus datos antes de escribirlos en los discos. En la lectura, el objeto se descifra de manera transparente. La gestión de las claves de cifrado está completamente a cargo del servicio.

### Cifrado de datos en tránsito

Todas las comunicaciones con la API del servicio, ya sea para subir, descargar o gestionar sus datos, deben estar seguras.

- **Protocolo** : se impone el uso del protocolo **TLS (Transport Layer Security)**, versiones **1.2 y 1.3**.
- **Funcionamiento** : al utilizar HTTPS para todas sus solicitudes API, los datos intercambiados entre su cliente y los servidores están cifrados, y protegidos contra la interceptación o la alteración durante su tránsito.

## Disponibilidad del servicio

El objetivo de disponibilidad del servicio es del 99,99 %, medido sobre un mes, incluyendo las ventanas de mantenimiento.

## Responsabilidades

La distribución de las responsabilidades entre el cliente y Cloud Temple se detalla en la [matriz de responsabilidades (RACI) del almacenamiento de objetos](../../contractual/iaas/raci_s3.md).

## Reversibilidad

Recupera sus datos en cualquier momento, de manera autónoma, con las herramientas S3 estándar.

| Operación                   | Descripción                                                                                  | Coste       |
|-----------------------------|----------------------------------------------------------------------------------------------|------------|
| Recuperación de datos    | Descarga de la totalidad de sus objetos mediante la API S3.                                     | Sin cargo |
| Salida de datos           | Sin cargos de salida al transferir sus datos a otro proveedor.            | Sin cargo |
| Asistencia en la migración   | Soporte técnico bajo demanda para operaciones de migración complejas.                    | Bajo presupuesto  |

## Próximas evoluciones

Siga la evolución del producto en la [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3A%22Object+Storage%22).

## Tarificación

El servicio se factura según la capacidad realmente utilizada, sin cargos de salida. Los precios se publican en la página de producto del sitio Cloud Temple :
[Almacenamiento de Objetos — tarifas](https://www.cloud-temple.com/produits/stockage-objet/).
