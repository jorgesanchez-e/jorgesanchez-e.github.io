---
title: "Laboratorio casero con NanoBSD, APU2 y Kubernetes en Raspberry Pi - 1"
description: "Obteniendo los parametros de hardware para APU2 de Pcengines"
date: 2026-07-20T13:22:09-06:00
draft: false
translationKey: "Planning"
tags: ["localenvironment", "homenetwork", "lab", "mfsbsd", "pcengines", "apu2"]
categories: ["tech", "network", "home", "DIY"]
author: Jorge Sánchez
---

## Información necesaria.

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Básicamente para poder configurar la creación de la imagen de NanoBSD debemos saber los
parametros de C/H/S (Cilindo/Cabeza/Sector) que describe la geometría del disco duro 
que vamos a utlizar, la forma más fiable de obtener esta información es con las herramientas
que provee FreeBSD para obtener información del hardware, sin embargo, apenas vamos a crear
la imagen de NanoBSD para nuestro equipo APU por tanto debemos obtener esa información previamente
a crear la imagen. Para poder lograr este objetivo tenemos dos alternativas, la primera es 
bootear la APU via red mediante PXE, para lo cual deberemos configurar un servidor DHCP especial,
instalar un servidor tftp y preparar la imagen que será instalada via red, la segunda opción
es crear una imagen de mfsbsd que instaladremos en una memoria SD e insertaremos en la ranura
SD que incorpora la motherboard de nuestro equipo APU.
{{< /style >}}

## mfsbsd

{{< style "text-align:justify;  margin-bottom:2em;" >}}
mfsbsd (Memory File System FreeBSD) es un conjunto de herramientas y scripts diseñados para
construir imágenes de arranque ligeras y personalizadas de FreeBSD que se ejecutan completamente 
en la memoria RAM del sistema (Memory File System).

Para configurar mfsbsd necesitamos descargar el proyecto desde su repositorio oficial, posteriormente
descargar el kernel y la distribución de binarios del userland de FreeBSD y por ultimo crear y editar
los archivos que configurarán nuestro entorno final de FreeBSD.
{{< /style >}}