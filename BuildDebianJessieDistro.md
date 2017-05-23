# Create Debian Jessie rootfs from scratch

## Requirements

To create the rootfs contents you need an Ubuntu PC (ex Ubuntu 12.04) with some packages installed. Type these commands to install them:

```
~$ sudo apt-get install multistrap
~$ sudo apt-get install qemu
~$ sudo apt-get install qemu-user-static
~$ sudo apt-get install binfmt-support
~$ sudo apt-get install dpkg-cross
```

## Use Multistrap to generate the rootfs contents

"Multistrap is a tool that automates the creation of complete, bootable, Debian root filesystems. It can merge packages from different repositories. Extra packages are added to the rootfs simply by listing them. All dependencies are taken care of.".

Create a working directory in your home directory:

```
~$ mkdir debian_jessie
~$ cd debian_jessie
~/debian_jessie$
```

Create the configuration file for your board with named multistrap_jf4418.conf:

```
[General]
directory=target-rootfs
cleanup=true
noauth=true
unpack=true
debootstrap=Debian Net Utils
aptsources=Debian 

[Debian]
packages=apt kmod lsof
source=http://cdn.debian.net/debian/
keyring=debian-archive-keyring
suite=jessie
components=main contrib non-free

[Net]
#Basic packages to enable the networking
packages=netbase net-tools ethtool udev iproute iputils-ping ifupdown isc-dhcp-client ssh
source=http://cdn.debian.net/debian/

[Utils]
#General purpose utilities
packages=locales adduser nano less wget dialog usbutils
source=http://cdn.debian.net/debian/
```

## Create the root filesystem

When your multistrap.conf file is ready launch type:

- Configure without FPU support:

```
~/debian_jessie$ sudo multistrap -a armel -f multistrap_jf4418.conf
```

- Configure with FPU support:

```
~/debian_jessie$ sudo multistrap -a armhf -f multistrap_jf4418.conf
```

At the end of this procedure the directory target-rootfs directory will contents the whole rootfs tree to be moved into the second partition of an Acme board bootable microSD.

Configure now the Debian packages using the armel CPU emulator QEMU and chroot to create a jail where dpkg will see the target-rootfs as its root (/) directory.

```
~/debian_jessie$ sudo cp /usr/bin/qemu-arm-static target-rootfs/usr/bin
~/debian_jessie$ sudo mount -o bind /dev/ target-rootfs/dev/
~/debian_jessie$ sudo LC_ALL=C LANGUAGE=C LANG=C chroot target-rootfs dpkg --configure -a
```

At this prompt:

![Config dash](https://raw.githubusercontent.com/pdtechvn/jf4418/master/images/configuring_dash.jpg)


