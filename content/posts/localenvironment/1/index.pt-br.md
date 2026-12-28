---
title: "Laboratório caseiro com NanoBSD, iniciando o APU2 com mfsbsd - 1"
description: "Como criar uma imagem personalizada do mfsbsd e iniciar o FreeBSD no APU2 a partir de um cartão SD."
date: 2026-12-28T10:42:33-06:00
draft: false
translationKey: "mfsbsd"
tags: ["localenvironment", "homenetwork", "lab", "mfsbsd", "pcengines", "apu2"]
categories: ["tech", "network", "home", "DIY"]
author: Jorge Sánchez
---

## Informações necessárias

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Antes de criar nossa imagem do NanoBSD, precisamos conhecer o disco onde vamos instalá-la: seu nome, seu
tamanho em setores e a geometria C/H/S (Cilindro/Cabeça/Setor) que ele informa. A forma mais confiável de
obter esses dados é com as ferramentas que o FreeBSD oferece para consultar as informações do hardware.

E aqui nos deparamos com um pequeno dilema: para criar a imagem do nosso APU precisamos desses dados,
mas ainda não temos um FreeBSD rodando nele para consultá-los. Por sorte, há duas formas de resolver
isso:

- **Iniciar o APU pela rede via PXE.** Para isso, teríamos que configurar um servidor DHCP especial,
  instalar um servidor TFTP e preparar a imagem que será instalada pela rede.
- **Iniciar a partir de um cartão SD.** Nesse caso, criamos uma imagem do mfsbsd, gravamos em um cartão
  SD e o inserimos no slot que a placa-mãe do nosso APU já traz.
{{< /style >}}

## mfsbsd

{{< style "text-align:justify;  margin-bottom:2em;" >}}
E o que é o mfsbsd? Seu nome vem de *Memory File System FreeBSD*, e ele é um conjunto de ferramentas e
scripts para construir imagens de inicialização do FreeBSD leves e personalizadas. O interessante é que
essas imagens são executadas inteiramente na memória RAM do sistema.

Para colocá-lo em funcionamento, seguiremos três passos:

1. Baixar o projeto do seu repositório oficial.
2. Baixar o kernel e os binários do userland do FreeBSD.
3. Criar e editar os arquivos que vão configurar nosso ambiente final do FreeBSD.
{{< /style >}}

Vamos começar pelo mais simples, baixar o projeto:

```bash
git clone https://github.com/mmatuska/mfsbsd.git
```

Ao terminar, teremos um diretório chamado `mfsbsd` com tudo o que é necessário. Na tela, aparece assim:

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
Agora é hora de adaptar o mfsbsd ao nosso APU2. Tudo o que precisamos configurar fica em um só lugar,
o diretório `conf/` do projeto, então vamos dar uma olhada no que ele traz:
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
São vários arquivos, mas não se preocupe: vamos mexer apenas em alguns. Os que terminam em `.sample`
são modelos; para personalizar um deles, nós o copiamos sem essa extensão e editamos a cópia. Isto é o
que cada um configura:

- **`authorized_keys`**: chaves públicas SSH autorizadas a entrar como `root`.
- **`boot.config`**: opções iniciais de boot, como o uso do console serial e sua velocidade.
- **`hosts`**: associações locais entre nomes e endereços IP (`/etc/hosts`).
- **`interfaces.conf`**: configuração das interfaces de rede de acordo com seu endereço MAC, útil se não
  soubermos seu nome ou sua ordem.
- **`loader.conf`**: módulos e parâmetros carregados no boot, além de variáveis próprias do mfsbsd, como
  a senha de `root`, o hostname ou o uso de DHCP.
- **`rc.conf`**: configuração geral do sistema: hostname, rede e serviços como o `sshd`.
- **`rc.local`**: comandos próprios executados ao final do boot.
- **`resolv.conf`**: servidores DNS e domínio de busca.
- **`ttys`**: terminais disponíveis para iniciar sessão, tanto virtuais quanto seriais.
{{< /style >}}

## Arquivos de configuração

### authorized_keys

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Vamos começar pela chave da porta de entrada. Criaremos a chave SSH com a qual vamos nos conectar ao
mfsbsd e copiaremos sua parte pública para o arquivo `authorized_keys`, dentro do diretório `conf/`:
{{< /style >}}

```bash
ssh-keygen -t mldsa44-ed25519 -a 100 -f ~/.ssh/mfsbsd-postquantum -C "root@mfsbsd"
cat  ~/.ssh/mfsbsd-postquantum.pub >> mfsbsd/conf/authorized_keys
```

Na minha máquina, o resultado foi este:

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
O APU2 não tem saída de vídeo, então não podemos simplesmente conectar um monitor: a única janela que
temos para ver o boot é sua porta serial. Com este arquivo, pedimos ao FreeBSD que a use como console
desde o primeiro momento:
{{< /style >}}

```bash
echo "-S115200 -h" > mfsbsd/conf/boot.config
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
É uma única linha, mas cada opção tem sua razão de ser:

- **`-S115200`**: define a velocidade da porta serial em 115200 bauds, a mesma usada pelo firmware do
  APU2.
- **`-h`**: usa a porta serial como console em vez da tela e do teclado.

Guarde esse número, porque mais adiante nosso programa de terminal deverá usar a mesma velocidade. Se
elas não coincidirem, veremos apenas caracteres ilegíveis.

E por que não usar o modelo como está? Porque o `boot.config.sample` traz `-D`, que ativa dois consoles
ao mesmo tempo: vídeo e serial. Como o APU2 não tem vídeo, `-h` é mais direto.
{{< /style >}}

### loader.conf

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Já este arquivo convém criar a partir do modelo, porque o `loader.conf.sample` contém linhas de que o
mfsbsd precisa para funcionar. Nós o copiamos e adicionamos nossa configuração ao final:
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
Vejamos o que cada linha faz.

**Console serial**

- **`console="comconsole"`**: o carregador do FreeBSD usa a porta serial como console, em vez de vídeo e teclado.
- **`comconsole_speed="115200"`**: velocidade da porta, em bauds. Deve coincidir com a do `boot.config`.
- **`boot_serial="YES"`**: indica ao kernel que também use o console serial. Equivale ao `-h` do `boot.config`.

**Boot**

- **`autoboot_delay="2"`**: espera 2 segundos antes de iniciar, caso precisemos interromper o processo.
- **`beastie_disable="YES"`**: desativa o menu de boot com o logo do FreeBSD, simpático, mas pouco útil em um console serial.
- **`kern.cam.boot_delay="0"`**: milissegundos que o kernel espera até que os discos estejam prontos. Com `0`, não há espera adicional.

**Opções do mfsbsd**

- **`mfsbsd.rootpw="ROOT_PASSWORD"`**: define a senha de `root` no boot. Troque `ROOT_PASSWORD` pela sua.
- **`mfsbsd.interfaces="igb0 igb1 igb2"`**: lista de interfaces que o mfsbsd deve configurar. Sozinha, ela não faz nada: cada uma precisa da sua linha `mfsbsd.ifconfig_<interface>`.
- **`mfsbsd.autodhcp="NO"`**: evita que o mfsbsd tente atribuir um IP dinâmico às interfaces de rede.
{{< /style >}}

### rc.conf

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Estamos quase terminando a configuração! Só falta o `rc.conf`, que cumpre a mesma função que em qualquer
sistema FreeBSD: definir a configuração geral e os serviços que são iniciados com o sistema. Aqui ativamos
o SSH e damos ao APU2 um endereço IP fixo:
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

## Arquivos de distribuição do FreeBSD

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Com a configuração pronta, falta a matéria-prima: o próprio FreeBSD. O mfsbsd constrói a imagem a partir
de `base.txz` e `kernel.txz`, os mesmos arquivos usados pelo instalador oficial. Quais baixar depende da
versão do FreeBSD que quisermos; no nosso caso, são estes:

- https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/base.txz
- https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/kernel.txz

Criamos um diretório para guardá-los e fazemos o download:
{{< /style >}}

```bash
mkdir dist
wget https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/base.txz -O dist/base.txz
wget https://download.freebsd.org/ftp/releases/amd64/15.2-RELEASE/kernel.txz -O dist/kernel.txz
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
O que há dentro de cada um?

- **`base.txz`**: o sistema base do FreeBSD sem o kernel, ou seja, comandos, bibliotecas, serviços como o
  `sshd` e os arquivos de configuração de `/etc`.
- **`kernel.txz`**: o kernel `GENERIC` e seus módulos, que se encarregam de iniciar a máquina e lidar com
  seu hardware.

O bom é que o mfsbsd não compila o FreeBSD do zero. Ele extrai os dois arquivos em um diretório de
trabalho, elimina o que não é necessário para reduzir o tamanho, adiciona nossa configuração e empacota
tudo em um sistema que é executado a partir da memória RAM.

Só é preciso cuidar de um detalhe: os dois arquivos devem ser da mesma versão do FreeBSD e corresponder à
arquitetura da máquina onde vamos usá-los. No nosso caso, 15.2-RELEASE para `amd64`.
{{< /style >}}

## Construindo a imagem

Chegou a hora de juntar todas as peças. Entramos no diretório `mfsbsd` e executamos `make`, indicando com `BASE` onde estão os arquivos do FreeBSD que acabamos de baixar:

```bash
cd mfsbsd && sudo make BASE=../dist/
```

É um bom momento para buscar um café enquanto o processo avança. Na minha máquina, aparece assim:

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
[...]
 done
Installing roothack ... done
Creating and compressing mfsroot ... done
Creating image file ...
[...]
 done
-rw-r--r--  1 root admin 163880960 Dec 27 19:11 mfsbsd-15.2-RELEASE-amd64.img
admin@freebsd:/zroot/localenvironment/mfsbsd $
```

Já temos nossa imagem! É o arquivo `mfsbsd-15.2-RELEASE-amd64.img`, e o próximo passo é gravá-lo no cartão SD que vamos inserir no slot do APU.

## Gravando a imagem no cartão

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Para gravar a imagem, precisamos de um leitor de cartões como este:
{{< /style >}}

{{< image src="lector-sd.jpg" alt="Leitor de cartões SD" >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Conectamos o cartão e executamos o comando abaixo. Antes de pressionar Enter, confira se `/dev/da0` é
realmente o seu cartão SD, porque o `dd` apaga sem perguntar tudo o que houver nesse dispositivo:
{{< /style >}}

```bash
sudo dd if=mfsbsd-15.2-RELEASE-amd64.img of=/dev/da0 bs=1m status=progress
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Na minha máquina, levou apenas alguns segundos:
{{< /style >}}

```console {lineNos=false}
admin@freebsd:/zroot/localenvironment/mfsbsd $  sudo dd if=mfsbsd-15.2-RELEASE-amd64.img of=/dev/da0 bs=1m status=progress
  152043520 bytes (152 MB, 145 MiB) transferred 12.092s, 13 MB/s
155+1 records in
155+1 records out
162832384 bytes transferred in 13.197382 secs (12338234 bytes/sec)
admin@freebsd:/zroot/localenvironment/mfsbsd $
```

## Testando o mfsbsd

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Chegou a hora da verdade: inserimos o cartão SD no slot do APU e testamos nossa imagem.

Para ver o que acontece, precisamos nos conectar pela porta serial. No meu caso, um cabo serial liga meu
computador de mesa ao APU, e como programa de terminal usaremos o
[minicom](https://www.freshports.org/comms/minicom/). Nós o instalamos e abrimos sua configuração:

```bash
sudo pkg install minicom
sudo minicom -s
```

No menu, escolhemos **Serial port setup** e ajustamos estes valores:

- **A - Serial Device**: `/dev/cuaU0`, se usarmos um adaptador USB-serial.
- **E - Bps/Par/Bits**: `115200 8N1`, ou seja, 115200 bauds, 8 bits de dados, sem paridade e 1 bit de
  parada.
- **F - Hardware Flow Control**: `No`.

Salvamos com **Save setup as dfl** e saímos com **Exit** para abrir a conexão. Nas próximas vezes, basta
executar `sudo minicom`. Para fechá-lo, pressionamos `Ctrl+A` e depois `Q`.

Se quiser conhecer mais detalhes, você pode consultar este
[guia do minicom](https://developer.ridgerun.com/wiki/index.php/Setting_Up_Minicom) (em inglês e para Linux).

Com tudo configurado, abrimos o minicom:
{{< /style >}}

```bash
sudo minicom
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
E ele nos recebe com esta tela, à espera de que o APU dê sinais de vida:
{{< /style >}}

{{< image src="minicom-1.png" alt="minicom." >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Ligamos o APU e, em alguns instantes, começará a aparecer algo parecido com isto:
{{< /style >}}

{{< image src="minicom-boot-1.png" alt="minicom-boot1." >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Quando o mfsbsd terminar de iniciar, veremos uma tela muito parecida com a seguinte:
{{< /style >}}

{{< image src="minicom-boot-2.png" alt="minicom-boot2." >}}

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Conseguimos! Já podemos entrar no APU por SSH com a chave privada que criamos no início e obter um shell
de `root`. A partir dali, poderemos consultar os dados do SSD de que precisamos para criar nossa imagem do
NanoBSD:
{{< /style >}}

{{< image src="mfsbsd-ssh.png" alt="minicom-ssh." >}}

## Problemas que encontrei

### O console serial mostra as letras duplicadas

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Na primeira vez que iniciei a imagem, o minicom me recebeu com isto:
{{< /style >}}

```console
 Coonnssoolleess::  iinntteerrnnaall  vviiddeeoo//kkeeyybbooaarrdd    sseerriiaall  ppoorrtt

 BIIOOSS  ddrriivvee  CC::  iiss  ddiisskk00

 BIIOOSS  ddrriivvee  DD::  iiss  ddiisskk11
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
O cabo e a velocidade estavam corretos. A pista estava nessa mesma linha que, sem as repetições, diz
`Consoles: internal video/keyboard  serial port`: o FreeBSD estava escrevendo em dois consoles ao mesmo tempo,
vídeo e serial. Como o APU2 não tem vídeo, o mais provável é que seu firmware também envie essa saída para a porta
serial, e por isso cada letra chegava duas vezes.

O culpado? Eu tinha criado o `boot.config` fora do diretório `mfsbsd/conf/`. Como o mfsbsd não o encontrou, usou
seu modelo, que traz `-D` e ativa os dois consoles. A solução foi colocá-lo no lugar certo e reconstruir a imagem:
{{< /style >}}

```bash
echo "-S115200 -h" > mfsbsd/conf/boot.config
cd mfsbsd && sudo make clean && sudo make BASE=../dist/
```

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Não pule o `make clean`: sem ele, o `make` considera concluídos os passos anteriores e não copia a configuração
novamente. Depois, é preciso gravar a nova imagem no cartão SD.

Se tudo deu certo, ao iniciar você verá apenas `Consoles: serial port`, com cada letra uma única vez.
{{< /style >}}

### O APU não inicia pelo cartão SD

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Se o seu cartão SD for muito lento ou antigo, é possível que o APU não consiga lê-lo a tempo e passe para
a próxima opção de boot. Aconteceu comigo, e nem mesmo atualizar o BIOS resolveu.

Por sorte, há um truque que funciona:

1. Inicie primeiro com a opção do memtest, o que vai energizar o cartão SD.
2. Saia do memtest pressionando a tecla `Esc`.
3. Agora sim, inicie a partir do cartão SD.
{{< /style >}}

## Próximos passos

{{< style "text-align:justify;  margin-bottom:2em;" >}}
Com o mfsbsd funcionando no APU, já temos a ferramenta que faltava. Os próximos passos serão obter as
informações do SSD e, com esses dados, configurar o script do NanoBSD que criará a imagem para o nosso
APU. Até o próximo artigo!
{{< /style >}}
