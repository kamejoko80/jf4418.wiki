## BUILD LINUX SOURCE CODE ##

We can compile Linux source code and install to the miro SD card by following below steps

```
# mkdir jf4418_buildroot 
# cd jf4418_buildroot  
# git clone https://github.com/kamejoko80/jf4418_buildroot_ext.git 
# git clone git://git.buildroot.net/buildroot 
# cd buildroot  
# git checkout 2015.11.x
```
 
There are two buildroot default configurations

```  
- jf4418_defconfig      : for minimum file system  
- jf4418_gui_defconfig  : for large file system  
```

Let’s build minimum Linux image 

``` 
# make BR2_EXTERNAL=../jf4418_buildroot_ext jf4418_defconfig
```

We can include more software package to build, in this case we run menuconfig command

```
# make menuconfig
```

Then select more software packages if we need include them into Linux root file system (rootfs)
 
Finally, run make command to build the Linux

```
# make
```

## INSTALL LINUX IMAGE INTO MICRO SD CARD ##

After building successfully, follow below steps to install Linux image into micro SD card

```
# cd output/deploy  
```

When first build, we need to build u-boot source code by using external toolschain

```
# sudo ./build_uboot.sh
```

Insert uSD card into PC, we'll have device name such as /dev/sdx (x should be b,c, or d...)

```
# sudo ./fusing.sh /dev/sdx  
```  

Then wait for install process complete

When done, insert micro SD card into JF4418 micro SD card socket, power on the board and follow [Booting The Linux](https://github.com/pdtechvn/jf4418/wiki/BootingTheLinux) to bring up Linux system on JF4418.
  