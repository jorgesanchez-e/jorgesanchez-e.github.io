---
title: "Домашняя лаборатория с NanoBSD, APU2 и Kubernetes на Raspberry Pi — 1"
description: "Как собрать собственный образ mfsbsd и загрузить FreeBSD на APU2 с SD-карты."
date: 2026-12-28T10:42:33-06:00
draft: false
translationKey: "mfsbsd"
tags: ["localenvironment", "homenetwork", "lab", "mfsbsd", "pcengines", "apu2"]
categories: ["tech", "network", "home", "DIY"]
author: Jorge Sánchez
---

## Какие данные нам нужны

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Прежде чем создавать образ NanoBSD, нужно узнать одну важную вещь: параметры C/H/S
(цилиндр/головка/сектор), которые описывают геометрию диска, который мы будем использовать.
Надёжнее всего получить их с помощью инструментов FreeBSD для просмотра сведений об оборудовании.

И тут возникает небольшая дилемма: чтобы создать образ для нашего APU, нужны эти данные, но на нём ещё
нет работающей FreeBSD, в которой их можно посмотреть. К счастью, есть два выхода:

- **Загрузить APU по сети через PXE.** Для этого пришлось бы настроить специальный DHCP-сервер,
  установить TFTP-сервер и подготовить образ для установки по сети.
- **Загрузиться с SD-карты.** В этом случае мы создаём образ mfsbsd, записываем его на SD-карту и
  вставляем её в слот на материнской плате нашего APU.
{{< /style >}}

## mfsbsd

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Что же такое mfsbsd? Название происходит от *Memory File System FreeBSD*. Это набор инструментов и
скриптов для сборки лёгких загрузочных образов FreeBSD с собственными настройками. Самое интересное, что
такие образы работают целиком в оперативной памяти системы.

Чтобы всё заработало, сделаем три шага:

1. Скачаем проект из официального репозитория.
2. Скачаем ядро и бинарные файлы userland FreeBSD.
3. Создадим и отредактируем файлы, которые настроят нашу итоговую среду FreeBSD.
{{< /style >}}

Начнём с самого простого — скачаем проект:

```bash
git clone https://github.com/mmatuska/mfsbsd.git
```

В результате появится каталог `mfsbsd` со всем необходимым. На экране это выглядит так:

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
Теперь пора адаптировать mfsbsd к нашему APU2. Всё, что нужно настроить, находится в одном месте —
в каталоге `conf/` проекта. Давайте посмотрим, что там есть:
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
Файлов немало, но не волнуйтесь: мы изменим лишь некоторые из них. Файлы с окончанием `.sample` — это
шаблоны; чтобы настроить нужный файл, копируем шаблон без этого расширения и редактируем копию.
Вот за что отвечает каждый из них:

- **`authorized_keys`**: открытые SSH-ключи, с которыми разрешён вход под `root`.
- **`boot.config`**: начальные параметры загрузки, например использование последовательной консоли и её скорость.
- **`hosts`**: локальные соответствия имён и IP-адресов (`/etc/hosts`).
- **`interfaces.conf`**: настройка сетевых интерфейсов по MAC-адресу; полезно, если мы не знаем их имён
  или порядка.
- **`loader.conf`**: модули и параметры, загружаемые при старте, а также собственные переменные mfsbsd:
  пароль `root`, имя хоста или использование DHCP.
- **`rc.conf`**: общая настройка системы: имя хоста, сеть и службы, такие как `sshd`.
- **`rc.local`**: собственные команды, которые выполняются в конце загрузки.
- **`resolv.conf`**: DNS-серверы и домен поиска.
- **`ttys`**: терминалы, доступные для входа в систему, как виртуальные, так и последовательные.
{{< /style >}}

## Файлы конфигурации

### authorized_keys

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Начнём с ключа от входной двери. Создадим SSH-ключ, с которым будем подключаться к mfsbsd, и скопируем
его открытую часть в файл `authorized_keys` в каталоге `conf/`:
{{< /style >}}

```bash
ssh-keygen -t mldsa44-ed25519 -a 100 -f ~/.ssh/mfsbsd-postquantum -C "root@mfsbsd"
cat  ~/.ssh/mfsbsd-postquantum.pub >> mfsbsd/conf/authorized_keys
```

На моём компьютере результат был таким:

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
У APU2 нет видеовыхода, поэтому просто подключить монитор не получится: единственное окно, через которое
можно увидеть загрузку, — это последовательный порт. С помощью этого файла мы просим FreeBSD использовать
его в качестве консоли с самого начала:
{{< /style >}}

```bash
echo "-S115200 -h" > mfsbsd/conf/boot.config
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Здесь всего одна строка, но у каждого параметра есть свой смысл:

- **`-S115200`**: задаёт скорость последовательного порта 115200 бод, ту же, что использует прошивка APU2.
- **`-h`**: использует последовательный порт в качестве консоли вместо экрана и клавиатуры.

Запомните это число: позже нашей терминальной программе понадобится та же скорость. Если скорости не
совпадут, мы увидим только нечитаемые символы.

А почему бы не взять шаблон как есть? Потому что в `boot.config.sample` указан параметр `-D`, который
включает сразу две консоли: видео и последовательную. Поскольку у APU2 нет видео, `-h` подходит лучше.
{{< /style >}}

### loader.conf

{{< style "text-align:justify;  margin-bottom:2em;" >}}
А вот этот файл лучше создать на основе шаблона, потому что `loader.conf.sample` содержит строки, без
которых mfsbsd не будет работать. Копируем его и добавляем свои настройки в конец:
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
Посмотрим, что делает каждая строка.

**Последовательная консоль**

- **`console="comconsole"`**: загрузчик FreeBSD использует в качестве консоли последовательный порт вместо видео и клавиатуры.
- **`comconsole_speed="115200"`**: скорость порта в бодах. Должна совпадать со скоростью в `boot.config`.
- **`boot_serial="YES"`**: указывает ядру тоже использовать последовательную консоль. Соответствует параметру `-h` в `boot.config`.

**Загрузка**

- **`autoboot_delay="2"`**: ждёт 2 секунды перед загрузкой на случай, если нам понадобится её прервать.
- **`beastie_disable="YES"`**: отключает загрузочное меню с логотипом FreeBSD, симпатичное, но малополезное в последовательной консоли.
- **`kern.cam.boot_delay="0"`**: сколько миллисекунд ядро ждёт готовности дисков. При значении `0` дополнительного ожидания нет.

**Параметры mfsbsd**

- **`mfsbsd.rootpw="ROOT_PASSWORD"`**: задаёт пароль `root` при загрузке. Замените `ROOT_PASSWORD` своим паролем.
- **`mfsbsd.interfaces="igb0 igb1 igb2"`**: список интерфейсов, которые должен настроить mfsbsd. Сама по себе эта строка ничего не делает: для каждого интерфейса нужна своя строка `mfsbsd.ifconfig_<интерфейс>`.
- **`mfsbsd.autodhcp="NO"`**: не даёт mfsbsd назначать сетевым интерфейсам динамические IP-адреса.
{{< /style >}}

### rc.conf

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Настройка почти закончена! Остался только `rc.conf`, который выполняет ту же роль, что и в любой системе
FreeBSD: задаёт общие настройки и службы, запускаемые вместе с системой. Здесь мы включаем SSH и назначаем
APU2 статический IP-адрес:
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

## Файлы дистрибутива FreeBSD

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Настройки готовы, но не хватает сырья — самой FreeBSD. mfsbsd собирает образ из файлов `base.txz` и
`kernel.txz`, тех же, что использует официальный установщик. Какие именно скачивать, зависит от нужной
версии FreeBSD; в нашем случае это:

- https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/base.txz
- https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/kernel.txz

Создаём для них каталог и скачиваем:
{{< /style >}}

```bash
mkdir dist
wget https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/base.txz -O dist/base.txz
wget https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/kernel.txz -O dist/kernel.txz
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Что внутри каждого из них?

- **`base.txz`**: базовая система FreeBSD без ядра, то есть команды, библиотеки, службы, такие как `sshd`,
  и файлы конфигурации из `/etc`.
- **`kernel.txz`**: ядро `GENERIC` и его модули, которые отвечают за загрузку компьютера и работу с его
  оборудованием.

Хорошая новость: mfsbsd не компилирует FreeBSD с нуля. Он распаковывает оба файла в рабочий каталог,
удаляет лишнее, чтобы уменьшить размер, добавляет наши настройки и упаковывает всё в систему, которая
работает из оперативной памяти.

Важно учесть одну деталь: оба файла должны быть от одной и той же версии FreeBSD и соответствовать
архитектуре компьютера, на котором мы будем их использовать. В нашем случае это 15.2-RELEASE для `amd64`.
{{< /style >}}

## Сборка образа

Пришло время собрать всё воедино. Переходим в каталог `mfsbsd` и запускаем `make`, указывая в `BASE`, где лежат только что скачанные файлы FreeBSD:

```bash
cd mfsbsd && sudo make BASE=../dist/
```

Самое время сходить за кофе, пока идёт сборка. На моём компьютере это выглядит так:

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

Образ готов! Это файл `mfsbsd-15.2-RELEASE-amd64.img`, и теперь его нужно записать на SD-карту, которую мы вставим в слот APU.

## Запись образа на карту

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Чтобы записать образ, понадобится кардридер, например такой:
{{< /style >}}

{{< image src="lector-sd.jpg" alt="Кардридер для SD-карт" >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Подключаем карту и выполняем команду ниже. Прежде чем нажать Enter, убедитесь, что `/dev/da0` — это
действительно ваша SD-карта: `dd` без вопросов сотрёт всё, что есть на этом устройстве:
{{< /style >}}

```bash
sudo dd if=mfsbsd-15.2-RELEASE-amd64.img of=/dev/da0 bs=1m status=progress
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
На моём компьютере это заняло всего несколько секунд:
{{< /style >}}

```console {lineNos=false}
admin@freebsd:/zroot/localenvironment/mfsbsd $  sudo dd if=mfsbsd-15.2-RELEASE-amd64.img of=/dev/da0 bs=1m status=progress
  152043520 bytes (152 MB, 145 MiB) transferred 12.092s, 13 MB/s
155+1 records in
155+1 records out
162832384 bytes transferred in 13.197382 secs (12338234 bytes/sec)
admin@freebsd:/zroot/localenvironment/mfsbsd $
```

## Проверка mfsbsd

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Настал момент истины: вставляем SD-карту в слот APU и проверяем наш образ.

Чтобы увидеть, что происходит, нужно подключиться через последовательный порт. В моём случае настольный
компьютер соединён с APU последовательным кабелем, а в качестве терминальной программы мы используем
[minicom](https://www.freshports.org/comms/minicom/). Устанавливаем его и открываем настройки:

```bash
sudo pkg install minicom
sudo minicom -s
```

В меню выбираем **Serial port setup** и задаём такие значения:

- **A - Serial Device**: `/dev/cuaU0`, если используется переходник с USB на последовательный порт.
- **E - Bps/Par/Bits**: `115200 8N1`, то есть 115200 бод, 8 бит данных, без контроля чётности и 1 стоповый
  бит.
- **F - Hardware Flow Control**: `No`.

Сохраняем через **Save setup as dfl** и выходим через **Exit**, чтобы открыть соединение. В следующий раз
достаточно выполнить `sudo minicom`. Чтобы закрыть программу, нажимаем `Ctrl+A`, а затем `Q`.

Подробности можно найти в этом
[руководстве по minicom](https://developer.ridgerun.com/wiki/index.php/Setting_Up_Minicom) (на английском, для Linux).

Когда всё настроено, открываем minicom:
{{< /style >}}

```bash
sudo minicom
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Нас встречает такой экран: minicom ждёт, когда APU подаст признаки жизни:
{{< /style >}}

{{< image src="minicom-1.png" alt="minicom." >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Включаем APU, и через несколько мгновений появится примерно следующее:
{{< /style >}}

{{< image src="minicom-boot-1.png" alt="minicom-boot1." >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Когда mfsbsd закончит загрузку, мы увидим экран, очень похожий на этот:
{{< /style >}}

{{< image src="minicom-boot-2.png" alt="minicom-boot2." >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Получилось! Теперь можно войти на APU по SSH с закрытым ключом, который мы создали в начале, и получить
оболочку `root`. Оттуда мы сможем узнать данные SSD-диска, необходимые для создания нашего образа NanoBSD:
{{< /style >}}

{{< image src="mfsbsd-ssh.png" alt="minicom-ssh." >}}

## Дополнение: если APU не загружается с SD-карты

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Если ваша SD-карта очень медленная или старая, APU может не успеть её прочитать и перейти к следующему
варианту загрузки. Со мной так и случилось, и даже обновление BIOS не помогло.

К счастью, есть рабочий приём:

1. Сначала загрузите memtest: при этом на SD-карту будет подано питание.
2. Выйдите из memtest, нажав клавишу `Esc`.
3. Теперь загрузитесь с SD-карты.
{{< /style >}}

## Следующие шаги

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Теперь, когда mfsbsd работает на APU, у нас есть инструмент, которого не хватало. Дальше мы получим
сведения об SSD-диске и с их помощью настроим скрипт NanoBSD, который создаст образ для нашего APU.
До встречи в следующей статье!
{{< /style >}}
