# BUILD ENVIRONMENT REQUIREMENT

In able to build Linux for JF4418, a host PC which is running Linux such as Ubuntu is required, bellow is the sample
of PC configuration:

    * CPU Intel core i3 64bit or higher.  
    * RAM 4GB or higher. 
    * Ubuntu distro 12.04 or higher.

Update Ubuntu and install some necessary software packages 

<details>
    <summary><font color="#3377AA">sudo apt-get update</summary><p>
```diff
+ Run this command to update package of your PC Linux
``` 
</details>

<details>
<summary>sudo apt-get install git-core gnupg flex bison gperf build-essential zip curl libc6-dev libncurses5- dev:i386 
x11proto -core -dev libx11-dev:i386 libreadline6 -dev:i386 libgl1-mesa-glx:i386 libgl1 -mesa-dev g++-multilib 
mingw32 openjdk-6-jdk tofrodos python -markdown libxml2-utils xsltproc zlib1g -dev:i386 minicom tftpd uboot -mkimage expect libgl1 -mesa-dri</summary><p>

```diff
+ Run this command to update package of your PC Linux
``` 
</details>
 
$  sudo apt -get install git-core gnupg flex bison gperf build-essential zip curl libc6-dev libncurses5- dev:i386 
x11proto -core -dev libx11-dev:i386 libreadline6 -dev:i386 libgl1-mesa-glx:i386 libgl1 -mesa-dev g++-multilib 
mingw32 openjdk-6-jdk tofrodos python -markdown libxml2-utils xsltproc zlib1g -dev:i386 minicom tftpd uboot -mkimage expect libgl1 -mesa-dri   