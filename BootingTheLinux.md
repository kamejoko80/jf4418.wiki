### BOOTING THE LINUX ###

##  FIRST BOOT SETTINGS  ##

To boot the Linux, we need to configure u-boot parameters such as bootcmd, bootargs ...

**Note that we do this steps just once time right after installing Linux image into micro SD card.**

Insert micro SD into micro SD card socket on JF4418, after power on, the board runs u-boot with console prompt s5p4418#, run the bellow commands to set up u-boot environment variables

<details>
    <summary>setenv bootcmd 'fatload mmc 0:1 0x48000000 uImage; bootm 0x48000000'</summary><p>
```diff
+ The CPU runs bootcmd to boot the Linux OS, firstly it loads uImage from SD card (in FAT32 partition) into DRAM at address 0x48000000, then start the Linux kernel.
``` 
</details>

<details>
    <summary>setenv bootargs 'console=ttyAMA0,115200n8 root=/dev/mmcblk0p2 rootfstype=ext4 rootwait 
init=/sbin/init systemd.show_status=false g_ether.host_addr=82:cf:ce:fa:44:18 lcd=HDMI720P60'</summary><p>
```diff
+ bootargs is an u-boot environment variable, it defines parameters which are transferred to Linux kernel when system starts up.
``` 
</details>

<details>
    <summary>save</summary><p>
```diff
+ After running setenv command, the contain of new u-boot environment variables are stored into RAM, if we reset or power off the board these new environment variables maybe lost.
+ Run this command to save u-boot environment variables into SD card so that the new environment variables won't be lost event we reset or power off the board. 
``` 
</details>

<details>
    <summary>reset</summary><p>
```diff
+ This is software reset of u-boot, by using it we don't have to power off/on or press reset button of the board. 
``` 
</details>

After reset, Linux system will boot up and requests user login on UART console as bellow

```
Welcome to Buildroot
buildroot login:
```

User name is root with no password.
 
**When use SSH console, we must create password for user account**  

```
# passwd  
Changing password for root 
New password: 
```

##  LINUX SETTINGS  ##

First, to configure WIFI connection, we follow below steps

```
# wpa_passphrase ssid 
```
    