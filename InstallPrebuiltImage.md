# INSTALL USING PREBUILT IMAGE

## A> INSTALL USING WINDOWS PC

For quick installation, just download a tool named Win32DiskImager and Linux pre-built image as below steps :  

1> Download [Win32DiskImager-0.9.5-binary.zip](https://sourceforge.net/projects/win32diskimager/files/Archive/Win32DiskImager-0.9.5-binary.zip)

2> Download [jf4418_buildroot_qt_23102016.rar](https://drive.google.com/open?id=0Bz5BlxpZNJ1nUWZDcEtRWmtzREE)

3> Extract Win32DiskImager-0.9.5-binary.zip and run Win32DiskImager.exe

4> Extract jf4418_buildroot_qt_23102016.rar we will have jf4418_buildroot_qt_23102016.img

5> Select uSD card drive and browse to jf4418_buildroot_qt_23102016.img directory.

6> Press Write button to install pre-built image into the uSD card.

After finishing the above steps we can boot up the Linux OS now. 

## B> INSTALL BY USING LINUX PC

 Or we can install Linux by using pre-built image, not need to configure and build the source code, simply follow the 
below steps : 

<details>
    <summary>git clone https://github.com/pdtechvn/jf4418.git</summary><p>

```diff
+ Run this command to download the necessary script, Linux image from github server.
``` 
</details>

<details>
    <summary>cd jf4418/prebuilt/buildroot</summary><p>

```diff
+ Goto prebuilt image directory.
``` 
</details>

Insert micro SD card into host PC, suppose we have device node /dev/sdc, run the bellow script to copy Linux image 
into micro SD card. 

<details>
    <summary>sudo ./fusing.sh /dev/sdc</summary><p>

```diff
+ This command does the following steps :
+ Erase disk partition if any
+ Make two partitions includes FAT32 and EXT4 to store uImage and Linux rootfs accordingly.
+ Copy uImage into partition 1 (FAT32)
+ Copy rootfs into partition 2 (EXT4) 
``` 
</details>

**IMPORTANT**

When done, insert micro SD card into JF4418 micro SD card socket, power on the board and follow [Booting The Linux](https://github.com/pdtechvn/jf4418/wiki/BootingTheLinux) to bring up Linux system on JF4418.

