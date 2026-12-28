---
title: "Home lab with NanoBSD, APU2 and Kubernetes on Raspberry Pi - 1"
description: "How to build a custom mfsbsd image and boot FreeBSD on an APU2 from an SD card."
date: 2026-12-28T10:42:33-06:00
draft: false
translationKey: "mfsbsd"
tags: ["localenvironment", "homenetwork", "lab", "mfsbsd", "pcengines", "apu2"]
categories: ["tech", "network", "home", "DIY"]
author: Jorge Sánchez
---

## The information we need

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Before building our NanoBSD image, we need one key piece of information: the C/H/S
(Cylinder/Head/Sector) parameters, which describe the geometry of the disk we are going to use.
The most reliable way to get them is with the tools FreeBSD provides for querying hardware
information.

And here we run into a small dilemma: to build the image for our APU we need that data, but we don't
have FreeBSD running on it yet to look it up. Luckily, there are two ways around this:

- **Boot the APU over the network using PXE.** For this we would have to configure a special DHCP
  server, install a TFTP server and prepare the image to be installed over the network.
- **Boot from an SD card.** In this case we create an mfsbsd image, write it to an SD card and insert
  it into the slot built into our APU's motherboard.
{{< /style >}}

## mfsbsd

{{< style "text-align:justify;  margin-bottom:2em;" >}}
So what is mfsbsd? Its name comes from *Memory File System FreeBSD*, and it is a set of tools and
scripts for building lightweight, customized FreeBSD boot images. The interesting part is that these
images run entirely from the system's RAM.

To get it up and running we will follow three steps:

1. Download the project from its official repository.
2. Download the FreeBSD kernel and userland binaries.
3. Create and edit the files that will configure our final FreeBSD environment.
{{< /style >}}

Let's start with the easiest part, downloading the project:

```bash
git clone https://github.com/mmatuska/mfsbsd.git
```

When it finishes, we will have a directory called `mfsbsd` with everything we need. On screen it looks like this:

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
Now it's time to adapt mfsbsd to our APU2. Everything we need to configure lives in a single place,
the project's `conf/` directory, so let's take a look at what's inside:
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
That's quite a few files, but don't worry: we will only touch some of them. The ones ending in
`.sample` are templates; to customize one, we copy it without that extension and edit the copy.
This is what each of them configures:

- **`authorized_keys`**: public SSH keys authorized to log in as `root`.
- **`boot.config`**: early boot options, such as the use of the serial console and its speed.
- **`hosts`**: local mappings between names and IP addresses (`/etc/hosts`).
- **`interfaces.conf`**: configuration of the network interfaces based on their MAC address, useful if
  we don't know their name or order.
- **`loader.conf`**: modules and parameters loaded at boot, plus mfsbsd's own variables, such as the
  `root` password, the hostname or the use of DHCP.
- **`rc.conf`**: general system configuration: hostname, network and services such as `sshd`.
- **`rc.local`**: custom commands that run at the end of the boot process.
- **`resolv.conf`**: DNS servers and search domain.
- **`ttys`**: terminals available for logging in, both virtual and serial.
{{< /style >}}

## Configuration files

### authorized_keys

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Let's begin with the key to the front door. We are going to create the SSH key we will use to connect
to mfsbsd and copy its public part to the `authorized_keys` file, inside the `conf/` directory:
{{< /style >}}

```bash
ssh-keygen -t mldsa44-ed25519 -a 100 -f ~/.ssh/mfsbsd-postquantum -C "root@mfsbsd"
cat  ~/.ssh/mfsbsd-postquantum.pub >> mfsbsd/conf/authorized_keys
```

On my machine, this was the result:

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
The APU2 has no video output, so we can't simply plug in a monitor: the only window we have into the
boot process is its serial port. With this file we ask FreeBSD to use it as the console from the very
first moment:
{{< /style >}}

```bash
echo "-S115200 -h" > mfsbsd/conf/boot.config
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
It's just one line, but each option is there for a reason:

- **`-S115200`**: sets the serial port speed to 115200 baud, the same one used by the APU2 firmware.
- **`-h`**: uses the serial port as the console instead of the screen and keyboard.

Remember this number, because later on our terminal program will have to use the same speed. If they
don't match, all we will see is unreadable characters.

And why not use the template as is? Because `boot.config.sample` comes with `-D`, which enables two
consoles at once: video and serial. Since the APU2 has no video, `-h` is more direct.
{{< /style >}}

### loader.conf

{{< style "text-align:justify;  margin-bottom:2em;" >}}
This file, on the other hand, is best created from its template, because `loader.conf.sample` contains
lines that mfsbsd needs in order to work. We copy it and add our configuration at the end:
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
Let's see what each line does.

**Serial console**

- **`console="comconsole"`**: the FreeBSD loader uses the serial port as its console, instead of video and keyboard.
- **`comconsole_speed="115200"`**: port speed, in baud. It must match the one in `boot.config`.
- **`boot_serial="YES"`**: tells the kernel to use the serial console too. It is equivalent to `-h` in `boot.config`.

**Boot**

- **`autoboot_delay="2"`**: waits 2 seconds before booting, in case we need to interrupt the process.
- **`beastie_disable="YES"`**: disables the boot menu with the FreeBSD logo, which is charming but not very useful on a serial console.
- **`kern.cam.boot_delay="0"`**: milliseconds the kernel waits for the disks to be ready. With `0` there is no additional wait.

**mfsbsd options**

- **`mfsbsd.rootpw="ROOT_PASSWORD"`**: sets the `root` password at boot. Replace `ROOT_PASSWORD` with your own.
- **`mfsbsd.interfaces="igb0 igb1 igb2"`**: list of interfaces mfsbsd should configure. On its own it does nothing: each one needs its own `mfsbsd.ifconfig_<interface>` line.
- **`mfsbsd.autodhcp="NO"`**: prevents mfsbsd from trying to assign a dynamic IP to the network interfaces.
{{< /style >}}

### rc.conf

{{< style "text-align:justify;  margin-bottom:2em;" >}}
We're almost done with the configuration! All that's left is `rc.conf`, which plays the same role as on
any FreeBSD system: defining the general configuration and the services that start with the system.
Here we enable SSH and give the APU2 a static IP address:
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

## FreeBSD distribution files

{{< style "text-align:justify;  margin-bottom:2em;" >}}
With the configuration ready, we are missing the raw material: FreeBSD itself. mfsbsd builds the image
from `base.txz` and `kernel.txz`, the same files used by the official installer. Which ones to download
depends on the FreeBSD version we want; in our case, they are these:

- https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/base.txz
- https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/kernel.txz

We create a directory to store them and download them:
{{< /style >}}

```bash
mkdir dist
wget https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/base.txz -O dist/base.txz
wget https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/kernel.txz -O dist/kernel.txz
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
What's inside each one?

- **`base.txz`**: the FreeBSD base system without the kernel, that is, commands, libraries, services
  such as `sshd` and the configuration files in `/etc`.
- **`kernel.txz`**: the `GENERIC` kernel and its modules, which take care of booting the machine and
  handling its hardware.

The nice thing is that mfsbsd doesn't compile FreeBSD from scratch. It extracts both files into a working
directory, removes whatever isn't needed to reduce the size, adds our configuration and packs everything
into a system that runs from RAM.

There is just one detail to watch: both files must be from the same FreeBSD version and match the
architecture of the machine where we will use them. In our case, 15.2-RELEASE for `amd64`.
{{< /style >}}

## Building the image

The time has come to put all the pieces together. We enter the `mfsbsd` directory and run `make`, using `BASE` to tell it where to find the FreeBSD files we just downloaded:

```bash
cd mfsbsd && sudo make BASE=../dist/
```

This is a good time to grab a coffee while the process runs. On my machine it looks like this:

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

We have our image! It's the file `mfsbsd-15.2-RELEASE-amd64.img`, and the next step is to write it to the SD card we will insert into the APU's slot.

## Writing the image to the card

{{< style "text-align:justify;  margin-bottom:2em;" >}}
To write the image we need a card reader like this one:
{{< /style >}}

{{< image src="lector-sd.jpg" alt="SD card reader" >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
We plug in the card and run the command below. Before pressing Enter, check that `/dev/da0` really is
your SD card, because `dd` erases everything on that device without asking:
{{< /style >}}

```bash
sudo dd if=mfsbsd-15.2-RELEASE-amd64.img of=/dev/da0 bs=1m status=progress
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
On my machine it took just a few seconds:
{{< /style >}}

```console {lineNos=false}
admin@freebsd:/zroot/localenvironment/mfsbsd $  sudo dd if=mfsbsd-15.2-RELEASE-amd64.img of=/dev/da0 bs=1m status=progress
  152043520 bytes (152 MB, 145 MiB) transferred 12.092s, 13 MB/s
155+1 records in
155+1 records out
162832384 bytes transferred in 13.197382 secs (12338234 bytes/sec)
admin@freebsd:/zroot/localenvironment/mfsbsd $
```

## Testing mfsbsd

{{< style "text-align:justify;  margin-bottom:2em;" >}}
The moment of truth has arrived: we insert the SD card into the APU's slot and test our image.

To see what's going on, we need to connect through the serial port. In my case, a serial cable links my
desktop computer to the APU, and as the terminal program we will use
[minicom](https://www.freshports.org/comms/minicom/). We install it and open its configuration:

```bash
sudo pkg install minicom
sudo minicom -s
```

In the menu we choose **Serial port setup** and adjust these values:

- **A - Serial Device**: `/dev/cuaU0`, if we are using a USB-to-serial adapter.
- **E - Bps/Par/Bits**: `115200 8N1`, that is, 115200 baud, 8 data bits, no parity and 1 stop bit.
- **F - Hardware Flow Control**: `No`.

We save with **Save setup as dfl** and leave with **Exit** to open the connection. From then on, running
`sudo minicom` is enough. To close it, we press `Ctrl+A` and then `Q`.

If you want to know more, you can check out this
[minicom guide](https://developer.ridgerun.com/wiki/index.php/Setting_Up_Minicom) (written for Linux).

With everything configured, we open minicom:
{{< /style >}}

```bash
sudo minicom
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
And it greets us with this screen, waiting for the APU to show signs of life:
{{< /style >}}

{{< image src="minicom-1.png" alt="minicom." >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
We power on the APU and, after a few moments, something like this will start to appear:
{{< /style >}}

{{< image src="minicom-boot-1.png" alt="minicom-boot1." >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
When mfsbsd finishes booting, we will see a screen very similar to the following:
{{< /style >}}

{{< image src="minicom-boot-2.png" alt="minicom-boot2." >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
We did it! We can now log in to the APU over SSH with the private key we created at the beginning and get
a `root` shell. From there we can look up the SSD information we need to build our NanoBSD image:
{{< /style >}}

{{< image src="mfsbsd-ssh.png" alt="minicom-ssh." >}}

## Additional note: if the APU doesn't boot from the SD card

{{< style "text-align:justify;  margin-bottom:2em;" >}}
If your SD card is very slow or old, the APU may not manage to read it in time and may move on to the
next boot option. It happened to me, and not even updating the BIOS fixed it.

Luckily, there is a trick that works:

1. Boot the memtest option first, which will power up the SD card.
2. Exit memtest by pressing the `Esc` key.
3. Now, boot from the SD card.
{{< /style >}}

## Next steps

{{< style "text-align:justify;  margin-bottom:2em;" >}}
With mfsbsd running on the APU, we now have the tool we were missing. The next steps will be to get the
SSD's information and use it to configure the NanoBSD script that will create the image for our APU.
See you in the next installment!
{{< /style >}}
