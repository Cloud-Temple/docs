---
title: Configuración de Red de la VM
---
import vpcCreateNetworkAdaptersVmModale from '@site/docs/network/vpc/images/vpc_create_network_adapters_vm_modale.png'
import vpcCreateNetworkAdaptersVmSelectNetworks from '@site/docs/network/vpc/images/vpc_create_network_adapters_vm_select_networks.png'
import vpcCreateNetworkAdaptersVm from '@site/docs/network/vpc/images/vpc_create_network_adapters_vm.png'
import vpcDetailIpsPub from '@site/docs/network/vpc/images/vpc_detail_ips_pub.png'
import vpcIpPubAssociate from '@site/docs/network/vpc/images/vpc_ip_pub_associate.png'
import vpcIpPubEditPtr from '@site/docs/network/vpc/images/vpc_ip_pub_edit_ptr.png'
import vpcMacAddressAssociateModale from '@site/docs/network/vpc/images/vpc_mac_address_associate_modale.png'

# Configuración de Red de la VM

Este tutorial le guía para conectar una máquina virtual a una red VPC y asignarle una IP estática (privada), así como una IP pública y su registro PTR si es necesario.

## Requisitos previos

* Tener un VPC y una red privada creados.
* Tener una VM desplegada (IaaS de código abierto o VMware).

## 1. Asignación de una IP privada estática

Puede fijar la IP privada de su máquina virtual de dos maneras.

### Método A: Desde la Máquina Virtual (Recomendado)

Este método le permite configurar la red y la IP en una sola etapa durante la creación de la interfaz.

1. Acceda a la vista detallada de su máquina virtual.
2. Vaya al panel **Network adapters**.
3. Haga clic en el botón **New network adapter** para agregar una interfaz.
<img src={vpcCreateNetworkAdaptersVm} />

4. En el cuadro de diálogo, seleccione su red VPC.
<img src={vpcCreateNetworkAdaptersVmModale} />

5. Una vez seleccionada la red, elija una de las direcciones IP estáticas disponibles.
<img src={vpcCreateNetworkAdaptersVmSelectNetworks} />

6. Confirme la creación.

> **Nota**: Puede editar posteriormente el adaptador de red para cambiar de red si es necesario.

### Método B: Desde la vista Redes Privadas

Este método es útil para reservar una IP antes de crear la VM o para modificar una asociación existente.

1. Acceda a la vista detallada de su VPC, pestaña **Private networks**.
2. Despliegue el grupo de direcciones IP de la red correspondiente.
3. Haga clic en la acción "Associate with a MAC address" para una IP disponible.
4. En el cuadro de diálogo, asocie una de las IPs estáticas a una dirección MAC de una VM.
<img src={vpcMacAddressAssociateModale} />

> **Nota**: Las IPs asignables comienzan en la dirección de red + 10 (por ejemplo `192.168.1.10` para `192.168.1.0/24`). Las direcciones anteriores están reservadas al VPC.

## 2. Asociación de una IP pública (Opcional)

Si desea que su VM sea accesible desde Internet. La pasarela del VPC debe estar activada (consulte la [guía de inicio](../quickstart.md)). Una IP pública se asocia a una sola IP estática a la vez.

:::warning[Limitar los servicios expuestos antes de la asociación]
Mientras el cortafuegos del VPC esté desactivado, todas las nuevas conexiones procedentes de Internet hacia la IP pública llegan a la máquina, sean cuales sean el puerto y el protocolo. Una vez activado el cortafuegos, solo pasan las que autoriza una política desde **Internet**. Antes de la asociación, compruebe por tanto que el [cortafuegos del VPC](../firewall.md) o el de la máquina solo autoriza los servicios que desea publicar.
:::

1. Desde la vista detallada de su VPC, acceda a la pestaña **Public IPs**.  
<img src={vpcDetailIpsPub} />

2. Haga clic en el botón **Associate a public IP**.

3. En el cuadro de diálogo, seleccione la red privada y la IP estática de destino y, a continuación, confirme la asociación.  
<img src={vpcIpPubAssociate} />

4. Una vez realizada la asociación, puede utilizar esta dirección IP pública para acceder a su VM.

## 3. Registro PTR de una IP pública (Opcional)

El registro PTR asocia un nombre a la IP pública, para la resolución DNS inversa.

1. Desde la vista detallada de su VPC, en la pestaña **Public IPs**, abra el menú de acciones de la IP y, a continuación, haga clic en **Edit**. Esta pestaña solo muestra las IP públicas asociadas a una IP estática del VPC: para una IP pública no asociada, utilice la lista **Public IPs** en la raíz del menú VPC, que ofrece la misma acción.

2. En el campo **PTR record**, introduzca el nombre deseado, por ejemplo `mail.example.com`, y, a continuación, haga clic en **Save**.  
<img src={vpcIpPubEditPtr} alt="Introducción del registro PTR de una IP pública en la Consola" />

3. Una vez realizada la modificación, el nombre aparece en la columna **PTR record** de la pestaña **Public IPs**, así como en la lista de IPs estáticas de la red privada, junto a la IP pública asociada. La publicación en el DNS público puede tardar hasta una hora: antes de basarse en este nombre, compruebe que está publicado consultando el DNS inverso, por ejemplo con `dig -x <IP pública>`.

El nombre se compone de letras, cifras, guiones y puntos, sin punto final: 63 caracteres como máximo entre dos puntos, 255 en total. Para retirar el registro, vacíe el campo y, a continuación, guarde. Cuando libera la IP pública, su registro PTR se elimina.

> **Nota**: Cloud Temple no comprueba que el nombre apunte realmente a la dirección. Cree también el registro A correspondiente en su zona DNS.

## Configuración del SO invitado

**Importante**: Para que la dirección IP estática (privada) se asigne correctamente, asegúrese de que la interfaz de red de su sistema operativo invitado (OS) esté configurada en modo **DHCP**. El servicio DHCP del VPC se encargará de asignar la dirección reservada.
