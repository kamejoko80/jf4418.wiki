# 1. 6LOWPAN WITH JF4418
## 1.1 Introduction

6LoWPAN (IPv6 over Low-Power Wireless Personal Area Networks), is a wireless mesh network with low-power, where every node have its own IPv6 address, which allows it to connect directly with the Internet using open standards. With 6LoWPAN, it’s possible to connect more things to the cloud. This technology is great option to use it with IoT (Internet of Things) applications.

![](https://github.com/pdtechvn/jf4418/raw/master/images/6LowPANNetwork.png)

## 1.2 6LowPAN In Linux

* Firstly the project is called Linux ZigBee (which is admittedly a confusing name, considering that it does not implement ZigBee itself for the aforementioned licensing reasons) is the epicenter for both 802.15.4 and 6LoWPAN support.

* First release in kernel 3.2 by Alexander Aring

* Unser program is maintained under http://wpan.cakelab.org/

# 2. IMPLEMENTATION

## 2.1 Hardware Connection

## 2.2 Linux Kernel Configuration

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

## 2.3 Buildroot Configuration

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

# 3. DEMO

## 3.1 Testing MRF24J40 Hardware

We need two boards JF4418 and MRF24J40 to test the RF connection

```
On device 1 run :

# iz add wpan-phy0
Registered new device ('wpan0') on phy wpan-phy0
# iz set wpan0 777 8001 11
# ifconfig wpan0 up
# izchat 777 8001 8002
> hello JF4418
how are you ? 
``` 

```
On device 2 run :

# iz add wpan-phy0
Registered new device ('wpan0') on phy wpan-phy0
# iz set wpan0 777 8002 11
# ifconfig wpan0 up
# izchat 777 8002 8001
hello JF4418
how are you ? 
``` 