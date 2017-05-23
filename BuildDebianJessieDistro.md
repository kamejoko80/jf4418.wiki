# Create Debian Jessie rootfs from scratch

To create the rootfs contents you need an Ubuntu PC (ex Ubuntu 12.04) with some packages installed. Type these commands to install them:

```
~$ sudo apt-get install multistrap
~$ sudo apt-get install qemu
~$ sudo apt-get install qemu-user-static
~$ sudo apt-get install binfmt-support
~$ sudo apt-get install dpkg-cross
```
