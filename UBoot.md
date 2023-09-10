# BUILD U-BOOT

First clone u-boot source code from Github:

```
# git clone https://github.com/kamejoko80/u-boot-jf4418.git
```

Run the below script to build u-boot:

```
# cd u-boot-jf4418
# ./build_uboot.sh
```

# COPY TO uSD CARD

```
# ./fusing.sh /dev/sdb
```
Type yes to accept yes/no promt

```
Are you sure to update boot loader! Continue ? [y/n]
y
[Unmounting all existing partitions on the device]
umount: /dev/sdb: not mounted
umount: /dev/sdb1: not mounted
umount: /dev/sdb2: not mounted
[Generate bootloader...]

 ------------------------------------------------------------
|               JF4418 Boot Image Generator                  |
|             Copyright @2016 PDTECH, Co.LTD                 |
 ------------------------------------------------------------

 Generate output file : bootloader.bin
[Disk size = 3963617280 bytes]
[Write MBR...]
[Done]
```



