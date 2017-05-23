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
