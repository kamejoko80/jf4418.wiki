# Create Debian Wheezy rootfs from scratch

First of all we need to install the support packages into the pc

```
# sudo apt-get install qemu-user-static debootstrap binfmt-support
```

Next choose the version of Debian in this case we are building a wheezy image.

```
# targetdir=rootfs
# distro=wheezy
```

Now we will build first stage of Debian rootfs

```
# mkdir $targetdir
# sudo debootstrap --arch=armhf --foreign $distro $targetdir
```

Next copy the qemu-arm-static binary into the right place for the binfmt packages to find it and copy in resolv.conf from the host.

```
# sudo cp /usr/bin/qemu-arm-static $targetdir/usr/bin/
# sudo cp /etc/resolv.conf $targetdir/etc
```

If everything is right we now have a minimal Debian Rootfs

```
# sudo chroot $targetdir
``` 

Inside the chroot we need to set up the environment again

```
# distro=wheezy
# export LANG=C
``` 

Now we are setup the second stage of debootstrap needs to run install the packages downloaded earlier

```
# /debootstrap/debootstrap --second-stage
```