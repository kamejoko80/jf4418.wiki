# 1. 6LOWPAN WITH JF4418
## 1.1 INTRODUCTION

6LoWPAN (IPv6 over Low-Power Wireless Personal Area Networks), is a wireless mesh network with low-power, where every node have its own IPv6 address, which allows it to connect directly with the Internet using open standards. With 6LoWPAN, it’s possible to connect more things to the cloud. This technology is great option to use it with IoT (Internet of Things) applications.

![](https://github.com/pdtechvn/jf4418/raw/master/images/6LowPANNetwork.png)

## 1.2 6LOWPAN IN LINUX

* Firstly the project is called Linux ZigBee (which is admittedly a confusing name, considering that it does not implement ZigBee itself for the aforementioned licensing reasons) is the epicenter for both 802.15.4 and 6LoWPAN support.

* First release in kernel 3.2 by Alexander Aring

* Unser program is maintained under http://wpan.cakelab.org/

# 2. IMPLEMENTATION

## 2.1 HARDWARE CONNECTION

## 2.2 LINUX KERNEL CONFIGURATION

To build 6LowPAN stack for Linux we follow the bellow steps

```
# export ARCH=arm 
# export CROSS_COMPILE=arm-cortexa9-linux-gnueabihf- 
# make jf4418_linux_defconfig
# make menuconfig 

To enable IEEE 802.15.04 LowPAN stack, navigate to :

[*] Networking support --->
       Networking options --->

Then select options as bellow image :
``` 

![](https://github.com/pdtechvn/jf4418/raw/master/images/Kernel6LowPANConfig_01.jpg)

```
To enable MRF24J40 driver, navigate to :

    Device Drivers --->
       [*] Network device support --->
           <*> IEEE 802.15.4 drivers --->
 
Then select options as bellow image :
``` 

![](https://github.com/pdtechvn/jf4418/raw/master/images/Kernel6LowPANConfig_02.jpg)

```
Then save kernel configuration file and recompile kernel again :
# make uImage 
``` 

## 2.3 BUILDROOT CONFIGURATION

We need some user program such as iz, ping6... to setting 6lowPAN network device, with buildroot we can do as bellow steps

```
Goto buildroot folder :

# cd buildroot
# make menuconfig

Navigate to
  Target packages --->
    Networking applications --->

Then select options as bellow image :
``` 

![](https://github.com/pdtechvn/jf4418/raw/master/images/BuildRootAppConfig_01.jpg) 

```
Enable ping6 under busybox menuconfig :

# cd buildroot
# make busybox-menuconfig

Navigate to
  Networking Ultilities --->

Then select options as bellow image :
``` 

![](https://github.com/pdtechvn/jf4418/raw/master/images/BuildRootAppConfig_02.jpg) 
