---
title: "Laboratorio casero con NanoBSD, APU2 y Kubernetes en Raspberry Pi - 1"
description: "Cómo crear una imagen personalizada de mfsbsd y arrancar FreeBSD en una APU2 desde una tarjeta SD."
date: 2026-12-28T10:42:33-06:00
draft: false
translationKey: "mfsbsd"
tags: ["localenvironment", "homenetwork", "lab", "mfsbsd", "pcengines", "apu2"]
categories: ["tech", "network", "home", "DIY"]
author: Jorge Sánchez
---

## Información necesaria

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Antes de crear nuestra imagen de NanoBSD, necesitamos conocer un dato clave: los parámetros
C/H/S (Cilindro/Cabeza/Sector), que describen la geometría del disco duro que vamos a utilizar.
La forma más fiable de obtenerlos es con las herramientas que FreeBSD ofrece para consultar
la información del hardware.

Aquí nos topamos con un pequeño dilema: para crear la imagen de nuestro equipo APU necesitamos
esos datos, pero todavía no tenemos un FreeBSD corriendo en él para consultarlos. Por suerte,
hay dos formas de resolverlo:

- **Arrancar la APU vía red mediante PXE.** Para ello tendríamos que configurar un servidor DHCP
  especial, instalar un servidor TFTP y preparar la imagen que se instalará vía red.
- **Arrancar desde una memoria SD.** En este caso creamos una imagen de mfsbsd, la instalamos en
  una memoria SD y la insertamos en la ranura que incorpora la tarjeta madre de nuestra APU.
{{< /style >}}

## mfsbsd

{{< style "text-align:justify;  margin-bottom:2em;" >}}
¿Y qué es mfsbsd? Su nombre viene de *Memory File System FreeBSD*, y es un conjunto de herramientas
y scripts para construir imágenes de arranque de FreeBSD ligeras y personalizadas. Lo interesante
es que estas imágenes se ejecutan completamente en la memoria RAM del sistema.

Para ponerlo en marcha seguiremos tres pasos:

1. Descargar el proyecto desde su repositorio oficial.
2. Descargar el kernel y los binarios del userland de FreeBSD.
3. Crear y editar los archivos que configurarán nuestro entorno final de FreeBSD.
{{< /style >}}

Empecemos por lo más sencillo, descargar el proyecto:

```bash
git clone https://github.com/mmatuska/mfsbsd.git
```

Al terminar tendremos un directorio llamado `mfsbsd` con todo lo necesario. En pantalla se ve así:

```console {lineNos=false}
git clone https://github.com/mmatuska/mfsbsd.git
Cloning into 'mfsbsd'...
remote: Enumerating objects: 1321, done.
remote: Counting objects: 100% (69/69), done.
remote: Compressing objects: 100% (39/39), done.
remote: Total 1321 (delta 56), reused 30 (delta 30), pack-reused 1252 (from 2)
Receiving objects: 100% (1321/1321), 267.41 KiB | 900.00 KiB/s, done.
Resolving deltas: 100% (808/808), done.
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Ahora toca adaptar mfsbsd a nuestra APU2. Todo lo que necesitamos configurar vive en un solo lugar,
el directorio `conf/` del proyecto, así que echemos un vistazo a lo que trae:
{{< /style >}}

```console {lineNos=false}
admin@freebsd:/zroot/localenvironment/mfsbsd/conf $ ls -la
total 46
drwxr-xr-x  2 admin admin   11 Dec 27 17:05 .
drwxr-xr-x  9 admin admin   16 Dec 27 17:05 ..
-rw-r--r--  1 admin admin   50 Dec 27 17:05 authorized_keys.sample
-rw-r--r--  1 admin admin    3 Dec 27 17:05 boot.config.sample
-rw-r--r--  1 admin admin  156 Dec 27 17:05 hosts.sample
-rw-r--r--  1 admin admin  592 Dec 27 17:05 interfaces.conf.sample
-rw-r--r--  1 admin admin 1392 Dec 27 17:05 loader.conf.sample
-rw-r--r--  1 admin admin  689 Dec 27 17:05 rc.conf.sample
-rw-r--r--  1 admin admin   40 Dec 27 17:05 rc.local.sample
-rw-r--r--  1 admin admin  108 Dec 27 17:05 resolv.conf.sample
-rw-r--r--  1 admin admin  898 Dec 27 17:05 ttys.sample
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Son bastantes archivos, pero no te preocupes: solo vamos a tocar unos cuantos. Los que terminan en
`.sample` son plantillas; para personalizar uno, lo copiamos sin esa extensión y editamos la copia.
Esto es lo que configura cada uno:

- **`authorized_keys`**: llaves públicas SSH autorizadas para entrar como `root`.
- **`boot.config`**: opciones iniciales de arranque, como el uso de la consola serial y su velocidad.
- **`hosts`**: asociaciones locales entre nombres y direcciones IP (`/etc/hosts`).
- **`interfaces.conf`**: configuración de las interfaces de red según su dirección MAC, útil si no
  conocemos su nombre u orden.
- **`loader.conf`**: módulos y parámetros que se cargan al arrancar, además de variables propias de
  mfsbsd, como la contraseña de `root`, el hostname o el uso de DHCP.
- **`rc.conf`**: configuración general del sistema: hostname, red y servicios como `sshd`.
- **`rc.local`**: comandos propios que se ejecutan al final del arranque.
- **`resolv.conf`**: servidores DNS y dominio de búsqueda.
- **`ttys`**: terminales disponibles para iniciar sesión, tanto virtuales como seriales.
{{< /style >}}

## Archivos de configuración

### authorized_keys

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Comencemos por la llave de entrada. Vamos a crear la llave SSH con la que nos conectaremos a mfsbsd y
a copiar su parte pública al archivo `authorized_keys`, dentro del directorio `conf/`:
{{< /style >}}

```bash
ssh-keygen -t mldsa44-ed25519 -a 100 -f ~/.ssh/mfsbsd-postquantum -C "root@mfsbsd"
cat  ~/.ssh/mfsbsd-postquantum.pub >> mfsbsd/conf/authorized_keys
```

En mi equipo, el resultado fue este:

```console {lineNos=false}
admin@freebsd:/zroot/localenvironment/mfsbsd/conf $ ssh-keygen -t mldsa44-ed25519 -a 100 -f ~/.ssh/mfsbsd-postquantum -C "root@mfsbsd"
Generating public/private mldsa44-ed25519 key pair.
Enter passphrase for "/home/admin/.ssh/mfsbsd-postquantum" (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/admin/.ssh/mfsbsd-postquantum
Your public key has been saved in /home/admin/.ssh/mfsbsd-postquantum.pub
The key fingerprint is:
SHA256:RHlcYVf136iA7quGZuIQUovQlSqQwGW4rezsuTvHCAU root@mfsbsd
The key's randomart image is:
+[MLDSA44-ED25519-+
|+.oo..  .o .+...+|
|E+...  .. o. .  .|
|o.=.    ..      .|
|o+oo   . .     .o|
|=oo     S .   . o|
|o+     .   . .   |
|= o  .  .   .    |
| *oo+ ..         |
|.**+ ...o.       |
+----[SHA256]-----+
admin@freebsd:/zroot/localenvironment $ cat  ~/.ssh/mfsbsd-postquantum.pub >> mfsbsd/conf/authorized_keys
```

### boot.config

{{< style "text-align:justify;  margin-bottom:2em;" >}}
La APU2 no tiene salida de video, así que no podemos simplemente conectarle un monitor: la única
ventana que tenemos para ver el arranque es su puerto serial. Con este archivo le pedimos a FreeBSD
que lo use como consola desde el primer momento:
{{< /style >}}

```bash
echo "-S115200 -h" > mfsbsd/conf/boot.config
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Es una sola línea, pero cada opción tiene su razón de ser:

- **`-S115200`**: fija la velocidad del puerto serial en 115200 baudios, la misma que usa el firmware
  de la APU2.
- **`-h`**: usa el puerto serial como consola en lugar de la pantalla y el teclado.

Recuerda este número, porque más adelante nuestro programa de terminal deberá usar la misma velocidad.
Si no coinciden, solo veremos caracteres ilegibles.

¿Y por qué no usar la plantilla tal cual? Porque `boot.config.sample` trae `-D`, que activa dos
consolas a la vez: video y serial. Como la APU2 no tiene video, `-h` es más directo.
{{< /style >}}

### loader.conf

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Este archivo sí conviene crearlo a partir de su plantilla, porque `loader.conf.sample` contiene líneas
que mfsbsd necesita para funcionar. La copiamos y agregamos nuestra configuración al final:
{{< /style >}}

```bash
cp mfsbsd/conf/loader.conf.sample mfsbsd/conf/loader.conf;
cat << 'EOF' >> mfsbsd/conf/loader.conf
console="comconsole"
comconsole_speed="115200"
boot_serial="YES"
autoboot_delay="2"
beastie_disable="YES"
kern.cam.boot_delay="0"
mfsbsd.rootpw="ROOT_PASSWORD"
mfsbsd.interfaces="igb0 igb1 igb2"
mfsbsd.autodhcp="NO"
EOF
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Veamos qué hace cada línea.

**Consola serial**

- **`console="comconsole"`**: el cargador de FreeBSD usa el puerto serial como consola, en vez de video y teclado.
- **`comconsole_speed="115200"`**: velocidad del puerto, en baudios. Debe coincidir con la de `boot.config`.
- **`boot_serial="YES"`**: indica al kernel que también use la consola serial. Equivale al `-h` de `boot.config`.

**Arranque**

- **`autoboot_delay="2"`**: espera 2 segundos antes de arrancar, por si necesitamos interrumpir el proceso.
- **`beastie_disable="YES"`**: desactiva el menú de arranque con el logo de FreeBSD, simpático pero poco útil en una consola serial.
- **`kern.cam.boot_delay="0"`**: milisegundos que el kernel espera a que los discos estén listos. Con `0` no hay espera adicional.

**Opciones de mfsbsd**

- **`mfsbsd.rootpw="ROOT_PASSWORD"`**: define la contraseña de `root` al arrancar. Cambia `ROOT_PASSWORD` por la tuya.
- **`mfsbsd.interfaces="igb0 igb1 igb2"`**: lista de interfaces que debe configurar mfsbsd. Por sí sola no hace nada: cada una necesita su línea `mfsbsd.ifconfig_<interfaz>`.
- **`mfsbsd.autodhcp="NO"`**: evita que mfsbsd intente asignar una IP dinámica a las interfaces de red.
{{< /style >}}

### rc.conf

{{< style "text-align:justify;  margin-bottom:2em;" >}}
¡Ya casi terminamos con la configuración! Solo falta `rc.conf`, que cumple la misma función que en
cualquier sistema FreeBSD: definir la configuración general y los servicios que se inician con el
sistema. Aquí activamos SSH y le damos a la APU2 una dirección IP fija:
{{< /style >}}

```bash
cat << 'EOF' >> mfsbsd/conf/rc.conf
sshd_enable="YES"
sendmail_enable="NONE"
cron_enable="NO"
local_enable="YES"
ifconfig_igb0="inet 192.168.1.1 netmask 255.255.255.0"
EOF
```

## Archivos de distribución de FreeBSD

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Con la configuración lista, nos falta la materia prima: el propio FreeBSD. mfsbsd construye la imagen
a partir de `base.txz` y `kernel.txz`, los mismos archivos que usa el instalador oficial. Cuáles
descargar depende de la versión de FreeBSD que queramos; en nuestro caso son estos:

- https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/base.txz
- https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/kernel.txz

Creamos un directorio para guardarlos y los descargamos:
{{< /style >}}

```bash
mkdir dist
wget https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/base.txz -O dist/base.txz
wget https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/kernel.txz -O dist/kernel.txz
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
¿Qué hay dentro de cada uno?

- **`base.txz`**: el sistema base de FreeBSD sin el kernel, es decir, comandos, bibliotecas, servicios
  como `sshd` y los archivos de configuración de `/etc`.
- **`kernel.txz`**: el kernel `GENERIC` y sus módulos, que se encargan de arrancar el equipo y manejar
  su hardware.

Lo bueno es que mfsbsd no compila FreeBSD desde cero. Extrae ambos archivos en un directorio de trabajo,
elimina lo que no hace falta para reducir el tamaño, agrega nuestra configuración y empaqueta todo en un
sistema que se ejecuta desde la memoria RAM.

Solo hay que cuidar un detalle: los dos archivos deben ser de la misma versión de FreeBSD y corresponder a la
arquitectura del equipo donde los usaremos. En nuestro caso, 15.2-RELEASE para `amd64`.
{{< /style >}}

## Construyendo la imagen

Llegó el momento de juntar todas las piezas. Entramos en el directorio `mfsbsd` y ejecutamos `make`, indicándole con `BASE` dónde están los archivos de FreeBSD que acabamos de descargar:

```bash
cd mfsbsd && sudo make BASE=../dist/
```

Es buen momento para ir por un café mientras el proceso avanza. En mi equipo se ve así:

```console {lineNos=false}
admin@freebsd:/zroot/localenvironment $ cd mfsbsd && sudo make BASE=../dist/
Extracting base and kernel ... done
Removing selected files from distribution ... done
Copying out cdboot and EFI loader ... done
Installing configuration scripts and files ... done
Generating SSH host keys ... done
Configuring boot environment ...x ./
x ./kernel
x ./linker.hints
 done
Creating EFI boot image ...Creating `/zroot/localenvironment/mfsbsd/work/cdboot/efiboot.img'
/zroot/localenvironment/mfsbsd/work/cdboot/efiboot.img: 4039 sectors in 4039 FAT12 clusters (512 bytes/cluster)
BytesPerSec=512 SecPerClust=1 ResSectors=1 FATs=2 RootDirEnts=512 Sectors=4096 Media=0xf0 FATsecs=12 SecPerTrack=63 Heads=255 HiddenSecs=0
Populating `/zroot/localenvironment/mfsbsd/work/cdboot/efiboot.img'
Image `/zroot/localenvironment/mfsbsd/work/cdboot/efiboot.img' complete
 done
Installing pkgng ... done
Installing user packages ...
Updating FreeBSD-ports repository catalogue...
Fetching meta.conf: 100%     168 B   0.2 kB/s    00:01
Fetching data: 100%  9301 KiB   4.8 MB/s    00:02
Processing entries: 100%
FreeBSD-ports repository update completed. 38365 packages processed.
Fetching files: 100%    28 MiB   7.3 MB/s    00:04
Compressing files: 100%
Updating FreeBSD-ports-kmods repository catalogue...
Fetching meta.conf: 100%     168 B   0.2 kB/s    00:01
Fetching data: 100%    45 KiB  45.7 kB/s    00:01
Processing entries: 100%
FreeBSD-ports-kmods repository update completed. 287 packages processed.
All repositories are up to date.
Checking integrity... done (0 conflicting)
The following 16 package(s) will be affected (of 0 checked):

New packages to be INSTALLED:
	cpdup-FreeBSD: 1.1.0 [FreeBSD-ports]
	dmidecode: 3.7 [FreeBSD-ports]
	gettext-runtime: 1.0_2 [FreeBSD-ports] (required by nano)
	indexinfo: 0.3.1_1 [FreeBSD-ports]
	ipmitool: 1.8.19_4 [FreeBSD-ports]
	libevent: 2.1.13_1 [FreeBSD-ports]
	libiconv: 1.18_1 [FreeBSD-ports]
	liblz4: 1.10.0_3,1 [FreeBSD-ports] (required by rsync, zstd)
	nano: 9.2 [FreeBSD-ports]
	readline: 8.3.6_1 [FreeBSD-ports]
	rsync: 3.5.1_2 [FreeBSD-ports]
	smartmontools: 7.5_3 [FreeBSD-ports]
	tmux: 3.7c_1 [FreeBSD-ports]
	utf8proc: 2.12.0 [FreeBSD-ports]
	xxhash: 0.8.4 [FreeBSD-ports] (required by rsync)
	zstd: 1.5.7_3 [FreeBSD-ports] (required by rsync)

Number of packages to be installed: 16

The process will require 29 MiB more space.
[ 1/16] Installing cpdup-FreeBSD-1.1.0...
[ 1/16] Extracting cpdup-FreeBSD-1.1.0: 100%
[ 2/16] Installing dmidecode-3.7...
[ 2/16] Extracting dmidecode-3.7: 100%
[ 3/16] Installing indexinfo-0.3.1_1...
[ 3/16] Extracting indexinfo-0.3.1_1: 100%
[ 4/16] Installing gettext-runtime-1.0_2...
[ 4/16] Extracting gettext-runtime-1.0_2: 100%
[ 5/16] Installing libevent-2.1.13_1...
[ 5/16] Extracting libevent-2.1.13_1: 100%
[ 6/16] Installing libiconv-1.18_1...
[ 6/16] Extracting libiconv-1.18_1: 100%
[ 7/16] Installing liblz4-1.10.0_3,1...
[ 7/16] Extracting liblz4-1.10.0_3,1: 100%
[ 8/16] Installing nano-9.2...
[ 8/16] Extracting nano-9.2: 100%
[ 9/16] Installing readline-8.3.6_1...
[ 9/16] Extracting readline-8.3.6_1: 100%
[10/16] Installing ipmitool-1.8.19_4...
[10/16] Extracting ipmitool-1.8.19_4: 100%
[11/16] Installing smartmontools-7.5_3...
[11/16] Extracting smartmontools-7.5_3: 100%
[12/16] Installing tmux-3.7c_1...
[12/16] Extracting tmux-3.7c_1: 100%
[13/16] Installing utf8proc-2.12.0...
[13/16] Extracting utf8proc-2.12.0: 100%
[14/16] Installing xxhash-0.8.4...
[14/16] Extracting xxhash-0.8.4: 100%
[15/16] Installing zstd-1.5.7_3...
[15/16] Extracting zstd-1.5.7_3: 100%
[16/16] Installing rsync-3.5.1_2...
[16/16] Extracting rsync-3.5.1_2: 100%
=====
Message from smartmontools-7.5_3:

--
smartmontools has been installed

To check the status of drives, use the following:

	/usr/local/sbin/smartctl -a /dev/ad0	for first ATA/SATA drive
	/usr/local/sbin/smartctl -a /dev/da0	for first SCSI drive
	/usr/local/sbin/smartctl -a /dev/ada0	for first SATA drive

To include drive health information in your daily status reports,
add a line like the following to /etc/periodic.conf:
	daily_status_smart_devices="/dev/ad0 /dev/da0"
substituting the appropriate device names for your SMART-capable disks.

To enable drive monitoring, you can use /usr/local/sbin/smartd.
A sample configuration file has been installed as
/usr/local/etc/smartd.conf.sample
Copy this file to /usr/local/etc/smartd.conf and edit appropriately

To have smartd start at boot
	echo 'smartd_enable="YES"' >> /etc/rc.conf

To enable verification of the drivedb updates, install the "security/gnupg"
package.
=====
Message from rsync-3.5.1_2:

--
Some scripts provided by rsync, such as rrsync,
require Python, which is not installed by default.
  100 %       136.8 MiB / 522.6 MiB = 0.262    16 MiB/s       0:32
 done
Installing roothack ... done
Creating and compressing mfsroot ... done
Creating image file ...1+0 records in
1+0 records out
1024 bytes transferred in 0.000043 secs (24078254 bytes/sec)
Calculated size of `./mfsbsd-15.2-RELEASE-amd64.img.iiVAuNo2xv': 160694272 bytes, 44 inodes
Extent size set to 32768
./mfsbsd-15.2-RELEASE-amd64.img.iiVAuNo2xv: 153.2MB (313856 sectors) block size 32768, fragment size 4096
	using 1 cylinder groups of 153.25MB, 4904 blks, 256 inodes.
super-block backups (for fsck -b #) at:
 64
Populating `./mfsbsd-15.2-RELEASE-amd64.img.iiVAuNo2xv'
Image `./mfsbsd-15.2-RELEASE-amd64.img.iiVAuNo2xv' complete
160040+0 records in
160040+0 records out
163880960 bytes transferred in 0.359363 secs (456031960 bytes/sec)
md0 created
md0p1 added
partcode written to md0p1
bootcode written to md0
md0p2 added
16+0 records in
16+0 records out
2097152 bytes transferred in 0.233597 secs (8977641 bytes/sec)
md0p3 added
1226+0 records in
1226+0 records out
160694272 bytes transferred in 46.902803 secs (3426112 bytes/sec)


 done
-rw-r--r--  1 root admin 163880960 Dec 27 19:11 mfsbsd-15.2-RELEASE-amd64.img
admin@freebsd:/zroot/localenvironment/mfsbsd $
```

¡Ya tenemos nuestra imagen! Es el archivo `mfsbsd-15.2-RELEASE-amd64.img`, y lo siguiente es grabarlo en la tarjeta SD que insertaremos en la ranura de la APU.

## Grabando la imagen en la tarjeta

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Para grabar la imagen necesitamos un lector de tarjetas como el siguiente:
{{< /style >}}

{{< image src="lector-sd.jpg" alt="Lector de tarjetas SD" >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Conectamos la tarjeta y ejecutamos el comando de abajo. Antes de pulsar Enter, comprueba que `/dev/da0`
sea realmente tu tarjeta SD, porque `dd` borra sin preguntar todo lo que haya en ese dispositivo:
{{< /style >}}

```bash
sudo dd if=mfsbsd-15.2-RELEASE-amd64.img of=/dev/da0 bs=1m status=progress
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
En mi equipo tardó apenas unos segundos:
{{< /style >}}

```console {lineNos=false}
admin@freebsd:/zroot/localenvironment/mfsbsd $  sudo dd if=mfsbsd-15.2-RELEASE-amd64.img of=/dev/da0 bs=1m status=progress
  152043520 bytes (152 MB, 145 MiB) transferred 12.092s, 13 MB/s
155+1 records in
155+1 records out
162832384 bytes transferred in 13.197382 secs (12338234 bytes/sec)
admin@freebsd:/zroot/localenvironment/mfsbsd $
```

## Probando mfsbsd

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Llegó la hora de la verdad: insertamos la tarjeta SD en la ranura de la APU y probamos nuestra imagen.

Para ver qué ocurre necesitamos conectarnos por el puerto serial. En mi caso, un cable serial une mi
equipo de escritorio con la APU, y como programa de terminal usaremos
[minicom](https://www.freshports.org/comms/minicom/). Lo instalamos y abrimos su configuración:

```bash
sudo pkg install minicom
sudo minicom -s
```

En el menú elegimos **Serial port setup** y ajustamos estos valores:

- **A - Serial Device**: `/dev/cuaU0`, si usamos un adaptador USB a serial.
- **E - Bps/Par/Bits**: `115200 8N1`, es decir, 115200 baudios, 8 bits de datos, sin paridad y 1 bit
  de parada.
- **F - Hardware Flow Control**: `No`.

Guardamos con **Save setup as dfl** y salimos con **Exit** para abrir la conexión. Las siguientes
veces basta con ejecutar `sudo minicom`. Para cerrarlo, presionamos `Ctrl+A` y después `Q`.

Si quieres conocer más detalles, puedes consultar esta
[guía de minicom](https://developer.ridgerun.com/wiki/index.php/Setting_Up_Minicom) (en inglés y para Linux).

Con todo configurado, abrimos minicom:
{{< /style >}}

```bash
sudo minicom
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Y nos recibe con esta pantalla, a la espera de que la APU dé señales de vida:
{{< /style >}}

{{< image src="minicom-1.png" alt="minicom." >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Encendemos la APU y, en unos momentos, comenzará a aparecer algo parecido a esto:
{{< /style >}}

{{< image src="minicom-boot-1.png" alt="minicom-boot1." >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Cuando mfsbsd termine de iniciar, veremos una pantalla muy similar a la siguiente:
{{< /style >}}

{{< image src="minicom-boot-2.png" alt="minicom-boot2." >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
¡Lo logramos! Ya podemos entrar a la APU por SSH con la llave privada que creamos al principio y obtener
una shell de `root`. Desde ahí podremos consultar los datos del disco SSD que necesitamos para crear
nuestra imagen de NanoBSD:
{{< /style >}}

{{< image src="mfsbsd-ssh.png" alt="minicom-ssh." >}}

## Nota adicional: si la APU no arranca desde la SD

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Si tu tarjeta SD es muy lenta o antigua, es posible que la APU no logre leerla a tiempo y pase a la
siguiente opción de arranque. A mí me ocurrió, y ni siquiera actualizar el BIOS lo solucionó.

Por suerte, hay un truco que funciona:

1. Arranca primero con la opción de memtest, lo que dará energía a la tarjeta SD.
2. Sal de memtest presionando la tecla `Esc`.
3. Ahora sí, arranca desde la tarjeta SD.
{{< /style >}}

## Próximos pasos

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Con mfsbsd funcionando en la APU, ya tenemos la herramienta que nos faltaba. Lo siguiente será obtener la
información del disco SSD y, con esos datos, configurar el script de NanoBSD que creará la imagen para
nuestra APU. ¡Nos vemos en la próxima entrega!
{{< /style >}}
