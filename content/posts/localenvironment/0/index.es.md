---
title: "Laboratorio casero con NanoBSD, APU2 y Kubernetes en Raspberry Pi - 0"
description: "Cómo armar un home lab con firewall NanoBSD en APU2, switch PoE y nodos Raspberry Pi 5 para K8s."
date: 2026-07-20T13:22:09-06:00
draft: false
translationKey: "Planning"
tags: ["localenvironment", "homenetwork", "lab"]
categories: ["tech", "network", "home", "DIY"]
author: Jorge Sánchez
---


## Laboratorio casero.

{{< image src="home-lab.jpg" alt="Rack del laboratorio casero con cuatro Raspberry Pi 5, una APU2 y un switch PoE" caption="Así se ve el laboratorio terminado" >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Hace ya algún tiempo que traía en la mente construir un laboratorio casero (cluster de kubernetes) que tenga acceso 
desde y hacia internet para poder investigar/practicar con las tecnologías de mi interés, utilizando componentes de 
bajo consumo energético y que sean lo más resistentes posibles ante posibles cortes de energía, (evitar corrupción
de las unidades de almacenamiento). Para lograrlo he hecho uso del hardware que en algún momento compré porque me 
llegó a interesar, sin dar más vueltas al asunto, veamos un esquema de red de cómo ha quedado este laboratorio:

{{< image src="lab-schema-1.png" alt="Diagram" caption="Esquema del laboratorio" >}}
{{< /style >}}

La idea principal es construir un laboratorio casero utilizando dispositivos de bajo consumo energético y configurando/
construyendo todos los componentes de hardware/software necesarios para poder consumir/exponer servicios de uso personal
desde y hacia internet.

{{< admonition note "Nota" >}}
**APU2 ENV** se refiere al ambiente virtual dentro de un dispositivo embebido utilizando FreeBSD Jails.
{{< /admonition >}}

<br>
<br>

## Hardware.

| Label   | Equipo   | Rol           |
|:-------|:---------|:-------------|
| ISP Wireless router | ISP default       | Punto de acceso a internet/port forwarding |
| APU2                | pcengines.ch      | Router interno/firewall + virtual servers  |
| Virtual Server      | FreeBSD Jail      | Servidores virtuales dentro de APU2        |
| NetGear POE+ switch | ProSAFE MS510TXPP | Switch + PowerOverEthernet para nodos Raspberry Pi |
| Raspberry           | Raspberry Pi 5    | Nodo de kubernetes (kubelet) |

<br>
<br>

### Servidores virtuales

{{< style "text-align:justify;" >}}
El router interno (APU2) ejecuta [NanoBSD](https://docs.freebsd.org/en/articles/nanobsd/), NanoBSD es un proyecto 
de [FreeBSD](https://www.freebsd.org/) que implementa una imagen de FreeBSD para equipos embebidos, dentro de NanoBSD 
es posible crear procesos confinados ([jails](https://wiki.freebsd.org/Jails)) que simulan servidores independientes
y aislados unos de otros y del sistema operativo base, para lograr este aislamiento FreeBSD ha implementado una serie 
de interesantes tecnologías como la virtualización de su stack de red ([VNET](https://wiki.freebsd.org/VIMAGE)), 
Resource limits [rctl](https://wiki.freebsd.org/Hierarchical_Resource_Limits) entre otros.
<br>
<br>
Se puede pensar en las Jails de FreeBSD como el análogo a los contenedores de Docker en Linux.
{{< /style >}}

### APU2

{{< style "text-align:justify;" >}}
Para implementar el router/firewall interno he utilizado una motherboard modelo [APU2](https://openwrt.org/toh/pcengines/apu2)
de [pcengines](https://www.pcengines.ch/), la principal particularidad de este dispositivo es que está pensado como
un dispositivo embebido, es decir, carece de partes móviles como discos duros mecánicos, slots para insertar la memoria
RAM, y es de ventilación pasiva (no requiere ventilador porque es un dispositivo de bajo consumo energético), esto sumado
a las ventajas que nos provee el proyecto [NanoBSD](https://docs.freebsd.org/en/articles/nanobsd/) lo hace ideal para esta
implementación.

La motherboard APU2 cuenta con las siguientes características (entre otras):

* 1 procesador AMD Embedded G series GX-412TC, 1 GHz quad Jaguar core with 64 bit  2MB L2 cache.
* 4 GB DRAM (soldados sobre la placa base).
* 1 slot m-SATA.
* 3 puertos Gigabit Ethernet.

{{< image src="apu2c2_1.jpg" alt="APU2" caption="Motherboard APU2" >}}

Como disco duro se ha utilizado una unidad de estado sólido msata parecido al que se muestra a continuación.

{{< image src="msata16d2.jpg" alt="M2 sata" caption="disco duro de estado sólido." >}}

{{< /style >}}

{{< admonition note "Nota" >}}
Desafortunadamente al momento de escribir este artículo, [pcengines](https://www.pcengines.ch/) ha terminado su desarrollo
y producción de equipos APU2, ([aquí](https://www.pcengines.ch/eol.htm) su comunicado y razones), esperemos que en un futuro
no muy lejano nos vuelvan a sorprender con un desarrollo similar o mejor de estos equipos.
{{< /admonition >}}

<br>
<br>


### Switch NetGear

{{< style "text-align:justify;" >}}
El switch utilizado es el modelo ProSAFE MS510TXPP, mi interés por este switch en particular es debido a las capacidades POE+
(PowerOverEthernet), lo cual permite alimentar a los dispositivos Raspberry Pi 5 mediante el cable de red (se debe adquirir 
un HAT PoE para las raspberries).

<br>

El switch cuenta con las siguientes características:
<br>
<br>

Administración vía página web con las siguientes capacidades:

* **VLANs**: Soporta hasta 256 VLANs basadas en puertos, IEEE 802.1Q, Auto Voice VLAN y Auto Video VLAN.
* **Enrutamiento Estático (Layer 3 Lite)**: Soporta hasta 32 rutas estáticas IPv4 y 32 rutas estáticas IPv6, junto con una tabla ARP de hasta 512 entradas.
* **Agregación de Enlaces / Port Trunking:** Compatible con IEEE 802.3ad LACP (Link Aggregation Control Protocol).
* **Calidad de Servicio (QoS)**: Priorización de tráfico basada en puertos, IEEE 802.1p, DSCP, TCP/UDP y DiffServ con colas WRR (Weighted Round Robin) o prioridad estricta.
* **Monitoreo**: SNMP v1, v2c y v3, RMON (grupos 1, 2, 3 y 9), y syslog remoto.

<br>
<br>

Configuración de Puertos (10 Puertos Totales):

* **Puertos Gigabit estándar (1G)**: 4 puertos RJ-45 (10M/100M/1G) con soporte PoE+.
* **Puertos Multi-Gigabit (2.5G)**: 2 puertos RJ-45 (100M/1G/2.5G) con soporte PoE+ (estándar IEEE 802.3bz / NBASE-T).
* **Puertos Multi-Gigabit (5G)**: 2 puertos RJ-45 (100M/1G/2.5G/5G) con soporte PoE+ (estándar IEEE 802.3bz / NBASE-T).
* **Puerto Uplink de Cobre de 10G**: 1 puerto RJ-45 dedicado (100M/1G/2.5G/5G/10GBASE-T).
* **Puerto Uplink de Fibra 10G SFP+**: 1 puerto SFP+ dedicado (1G/10GBASE-X SFP+).

{{< image src="switch-prosafe-ms510txpp.jpg" alt="APU2" caption="MS510TXPP" >}}
{{< /style >}}

### Raspberry 5

No mucho que decir aquí, para los nodos de kubernetes se utilizaron 4 raspberries Pi 5, al momento de escribir este 
artículo, en la página oficial del proyecto [raspberry](https://www.raspberrypi.com/products/raspberry-pi-5/) se ofrece
 una versión de 16Gb de memoria RAM, los dispositivos utilizados cuentan con la mitad, 8Gb de RAM.

{{< image src="rbp-5.jpg" alt="rbp-5" caption="Raspberry Pi 5" >}}

<br>
<br>

Las memorias mini-sd son relativamente frágiles ante los cortes de energía eléctrica, por tanto se optó por proveer los 
nodos de kubernetes con hats POE (Power over ethernet) para lograr dos objetivos, primero poder reemplazar la tarjeta 
mini-sd por una unidad de disco duro m.2 de estado sólido la cual es más resistente ante cortes de energía y segundo, poder
alimentar las raspberry Pi's mediante el cable de red, como ya se mencionó anteriormente el switch NetGear MS510TXPP es capaz
de alimentar dispositivos de red a través de la conexión ethernet.

{{< image src="poe-hat.png" alt="poe-hat" caption="Power over ethernet hat" >}}

### Rack para Kubernetes

Un problema de montar un cluster de k8s con raspberries es el hecho de la organización de los dispositivos, tanto los nodos
de kubernetes como el router, la compañía [Geeekpi](https://thegeeekpi.com/) maquila racks para raspberries entre otros 
accesorios más para poder organizar este tipo de proyectos, el mini-rack escogido para este laboratorio casero ha sido el 
modelo [T0](https://www.amazon.com.mx/GeeekPi-Armario-servidores-equipos-RackMate/dp/B0FPF8CRYG/ref=asc_df_B0FPF8CRYG?mcid=5b3116fae09b37a6adf5d0d3bd2ab0ba&tag=gledskshopmx-20&linkCode=df0&hvadid=782828334665&hvpos=&hvnetw=g&hvrand=1425340664839516678&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9047091&hvtargid=pla-2441132577982&hvocijid=1425340664839516678-B0FPF8CRYG-&hvexpln=0&language=es_MX&th=1)

{{< image src="t0.png" alt="rack" caption="Geeekpi rack" >}}

### Setup final


<video controls width="100%" playsinline>
  <source src="/videos/home-lab.mp4" type="video/mp4">
</video>


### Siguientes pasos

1. Instalaciónde la imagen NanoBSD.
2. Instalación de rasbian en los nodos Rasberry PI.
3. Creación del cluster de Kubernetes.
