---
title: "Home lab with NanoBSD, NanoBSD and mfsbsd - 1"
description: "Obtaining the hardware parameters for PC Engines APU2"
date: 2026-07-20T13:22:09-06:00
draft: false
translationKey: "Planning"
tags: ["localenvironment", "homenetwork", "lab", "mfsbsd", "pcengines", "apu2"]
categories: ["tech", "network", "home", "DIY"]
author: Jorge Sánchez
---

## Información necesaria.

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Basically, to configure the creation of the NanoBSD image, we must know the C/H/S (Cylinder/Head/Sector) parameters that describe the geometry of the hard drive we are going to use; the most reliable way to obtain this information is with the tools provided by FreeBSD to get hardware information.
{{< /style >}}