---
title: "Localenvironment I"
date: 2026-07-23T13:22:09-06:00
draft: true
translationKey: "Firewall/Router"
tags: ["localenvironment", "NanoBSD", "FreeBSD", "embedded", "Firewall", "Router"]
categories: ["tech", "so", "unix"]
---


# NanoBSD como Firewall/Router casero

## Introduccion

En este post vamos a ver como construir una imagen de NanoBSD que podremos utilizar para
implementar un Firewall/Router casero, el proyecto NanoBSD es perfecto para este tipo de 
aplicaciones ya que nos permite ejecutar un sistema FreeBSD con la particularidad de que 
los archivos de configuración se guardan en una partición oculta que al momento de 
iniciar el sistema son copiados a una particion de memoria RAM y el resto del filesystem 
es montado en modo ReadOnly, adicionalmente NanoBSD ofrece la posibilidad de montar una 
particion adicional como ReadWrite por si queremos escribir información en el disco.

## El hardware

La mejor opcion de hardware para implementar proyectos con NanoBSD es utilizar hardware
embedido (sin componentes fisicos moviles como discos duros mecanicos o ventiladores), 
para construir este proyecto vamos a utilizar un equipo [APU2](https://www.pcengines.ch/apu2.htm) de [pcengines.ch](https://www.pcengines.ch/).

{{< admonition note "Nota" >}}
Los equipos APU2 de pcengines.ch han sido **descontinuados**, pero aún se pueden encontrar de segunda mano.

Al momento de escribir este articulo continuo en la busqueda de un buen reemplazo de esos dispositivos ...
{{< /admonition >}}



{{< mermaid >}}
architecture-beta
    group internet(cloud)[Internet]
    group edge(server)[Edge]
    group lan(server)[LAN]
    service isp(internet)[ISP] in internet
    service modem(disk)[Modem] in edge
    service fw(server)[NanoBSD Firewall] in edge
    service pc(server)[PC] in lan
    service nas(disk)[NAS] in lan
    service wifi(cloud)[WiFi AP] in lan
    isp:R -- L:modem
    modem:R -- L:fw
    fw:R -- L:pc
    fw:R -- L:nas
    fw:R -- L:wifi
{{< /mermaid >}}