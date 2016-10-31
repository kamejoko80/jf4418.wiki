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

**MRF24J40MA Features**

<img src="https://github.com/pdtechvn/jf4418/raw/master/images/MRF24J40MA.jpg" width="100">

* 2.4GHz IEEE 802.15.4 Transceiver module supports ZigBee™, MiWi™, and MiWi P2P protocols

* FCC (USA), IC (Canade), ETSI (Europe) Certified

* Integrated PCB Antenna with simple four-wire SPI interface to PIC® microcontroller

* Low current consumption (Tx 23mA, Rx 19mA, Sleep 2uA)

* Hardware CSMA-CA Mechanism

* Automatic ACK response

* Hardware security engine (AES-128)

* Automatic packet retransmit capable

* Surface Mountable

**Hardware connection as bellow image**

![](https://github.com/pdtechvn/jf4418/raw/master/images/6LowPANConnection.png)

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

## 3.2 Testing IPV6 Connection

```
On device 1 run :

# iz add wpan-phy0
# ip link set wpan0 address a0:0:0:0:0:0:0:1
# iz set wpan0 777 8001 11
# ifconfig wpan0 up
# ip link add link  wpan0 name lowpan0 type lowpan
# ip link set lowpan0 address a0:0:0:0:0:0:0:1
# ip -6 addr add 2001:0db8:0:f101::1/64 dev lowpan0
# ifconfig lowpan0 up
```

```
On device 2 run :

# iz add wpan-phy0
# ip link set wpan0 address a0:0:0:0:0:0:0:2
# iz set wpan0 777 8002 11
# ifconfig wpan0 up
# ip link add link  wpan0 name lowpan0 type lowpan
# ip link set lowpan0 address a0:0:0:0:0:0:0:2
# ip -6 addr add 2001:0db8:0:f101::2/64 dev lowpan0
# ifconfig lowpan0 up
```

```
On device 1 we can ping device 2:
# ping6 2001:0db8:0:f101::2
PING 2001:0db8:0:f101::2 (2001:db8:0:f101::2): 56 data bytes
64 bytes from 2001:db8:0:f101::2: seq=0 ttl=64 time=18.159 ms
64 bytes from 2001:db8:0:f101::2: seq=1 ttl=64 time=17.818 ms
64 bytes from 2001:db8:0:f101::2: seq=2 ttl=64 time=19.033 ms
```
    