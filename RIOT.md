# BUILD RIOT FOR JF4418

This guideline shows how to build RIOT and run RIOT on the JF4418 development kit.

## 1> Hardware Connection

![Hardware Connection](https://github.com/pdtechvn/jf4418/raw/master/images/6LowPANConnection.png)

## 2> Windows 7 environment setting:

  [Please follow this link](https://github.com/RIOT-OS/RIOT/wiki/Build-RIOT-on-Windows-OS)

## 3> Install GCC Toolchain:

  Download GCC toolchain as bellow link:

  [arm-a9-eabi-6.3.0-2017q2-20170504-win32.zip](https://github.com/pdtechvn/toolschain/raw/master/arm-a9-eabi-6.3.0-2017q2-20170504-win32.zip)

  Extract the tarball and copy into installation directory i.e C:\arm-a9-eabi, then update the windows PATH environment variable before using the compiler.
   
## 4> Get RIOT source code:

```
$ git clone https://github.com/kamejoko80/RIOT.git
$ cd RIOT
$ git fetch origin
$ git checkout --track origin/S5P4418
```

## 5> Build RIOT for JF4418:

Open MinGW shell and do the following commands:

```
$ cd RIOT/examples/gnrc_networking
$ make TARGET_ARCH=arm-a9-eabi BOARD=jellyfish
```
After that, we have the executable under 

```
examples/gnrc_networking/bin/jellyfish/gnrc_networking.elf
```

## 6> Running RIOT on JF4418:
 
First, we convert executable file .elf to .bin

```
$ arm-a9-eabi-objcopy -O binary gnrc_networking.elf gnrc_networking.bin
```

Copy gnrc_networking.bin into micro SDCard (FAT partition), we copy binary image to DDR RAM by using u-boot commands

```
u-boot > fatload mmc 0:1 0x48000000 gnrc_networking.bin
``` 

Then run the RIOT OS:

```
u-boot> go 0x48000000
```

# YOUTUBE DEMO CLIP

[Demo](https://www.youtube.com/watch?v=UWRXe6LUaw4)