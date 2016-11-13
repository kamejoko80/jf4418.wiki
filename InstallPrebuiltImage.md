### INSTALL LINUX BY USING PREBUILT IMAGE ###

# METHOD 1

For quick installation, just download a tool named Win32DiskImager and pre-built image as bellow steps 

1> Download [Win32DiskImager-0.9.5-binary.zip](https://sourceforge.net/projects/win32diskimager/files/Archive/Win32DiskImager-0.9.5-binary.zip)

2> Download [jf4418_buildroot_qt_23102016.img](https://drive.google.com/file/d/0Bz5BlxpZNJ1nX1lpdlJZekhLZDQ/view?usp=sharing)

# METHOD 2

We can install Linux by using prebuilt image, not need to configure and build the source code, simply follow the 
bellow steps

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

When done, insert micro SD card into JF4418 micro SD card socket, power on the board and follow [Booting The Linux](https://github.com/pdtechvn/jf4418/wiki/BootingTheLinux) to bring up Linux system on JF4418.

