### BOOTING THE LINUX ###

##  FIRST BOOT SETTINGS  ##

To boot the Linux, we need to configure u-boot parameters such as bootcmd, bootargs… 
Insert micro SD into micro SD card socket on JF4418, after power on, the board runs u-boot with console prompt  
s5p4418#, run the bellow commands to set up u-boot environment variables

<details>
    <summary>s5p4418# setenv bootcmd 'fatload mmc 0:1 0x48000000 uImage; bootm 0x48000000'</summary><p>
```diff
+ Run this command to update package of your PC Linux
``` 
</details> 