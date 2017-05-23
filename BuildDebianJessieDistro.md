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

Reply with < No >.

Some other prompt will appear during the configuration. Reply to them as you like.

When finished the target rootfs will be almost ready to be moved on the target microSD but it still needs some last extra configuration file before using it.

Create a script "jf4418.sh"

```
#!/bin/sh
#Directory contains the target rootfs
TARGET_ROOTFS_DIR="target-rootfs"

#Board hostname
filename=$TARGET_ROOTFS_DIR/etc/hostname
echo jf44> $filename

#Default name servers
filename=$TARGET_ROOTFS_DIR/etc/resolv.conf
echo nameserver 8.8.8.8 > $filename
echo nameserver 8.8.4.4 >> $filename

#Default network interfaces
filename=$TARGET_ROOTFS_DIR/etc/network/interfaces
echo auto eth0 >> $filename
echo allow-hotplug eth0 >> $filename
echo iface eth0 inet dhcp >> $filename
#eth0 MAC address
echo hwaddress ether 00:04:25:12:34:56 >> $filename

#Set the the debug port
filename=$TARGET_ROOTFS_DIR/etc/inittab
echo T0:2345:respawn:/sbin/getty -L vt100 >> $filename

#Set rules to change wlan dongles
filename=$TARGET_ROOTFS_DIR/etc/udev/rules.d/70-persistent-net.rules
echo SUBSYSTEM=='"net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="*", ATTR{dev_id}=="0x0", ATTR{type}=="1", KERNEL=="wlan*", NAME="wlan0"' > $filename

#microSD partitions mounting
filename=$TARGET_ROOTFS_DIR/etc/fstab
echo /dev/mmcblk0p1 /boot vfat noatime 0 1 > $filename
echo /dev/mmcblk0p2 / ext4 noatime 0 1 >> $filename
echo proc /proc proc defaults 0 0 >> $filename

#Add the standard Debian non-free repositories useful to load
#closed source firmware (i.e. WiFi dongle firmware)
filename=$TARGET_ROOTFS_DIR/etc/apt/sources.list
echo deb http://http.debian.net/debian/ jessie main contrib non-free > $filename
```

```
~/debian_jessie$ chmod +x jf4418.sh
~/debian_jessie$ sudo ./jf4418.sh
```

create now the target root login password:

```
~/debian_jessie$ sudo chroot target-rootfs passwd
Enter new UNIX password: type your password
Retype new UNIX password: type your password again
passwd: password updated successfully
```

If you want to take a look to the packages installed type:

```
~/debian_jessie$ sudo chroot target-rootfs dpkg --get-selections | more
```

Check the Debian version installed:

```
~/debian_jessie$ cat target-rootfs/etc/debian_version
8.8
```

Then remove the qemu-arm-static executable:

```
~/debian_jessie$ sudo rm target-rootfs/usr/bin/qemu-arm-static
```

## Enable the root access via ssh

By default the sshd server is installed inhibiting the root login via ssh. To enabled it change in target-rootfs/etc/ssh/sshd_config this line:

```
PermitRootLogin without-password
```

with this:

```
PermitRootLogin yes
```

Now you can copy the rootfs contents on microSD and boot the Debian Jessie distro, enjoy !

---------------------


[Referenced Link](https://www.acmesystems.it/debian_jessie)