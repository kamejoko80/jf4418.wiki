# BUILD ENVIRONMENT REQUIREMENT

In able to build Linux for JF4418, a host PC which is running Linux such as Ubuntu is required, bellow is the sample
of PC configuration:

    * CPU Intel core i3 64bit or higher.  
    * RAM 4GB or higher. 
    * Ubuntu distro 16.04 LTS 64bit or higher.

Update Ubuntu and install some necessary software packages 

<details>
    <summary>sudo apt-get update</summary><p>

```diff
+ Run this command to update software package pool for your PC Linux
``` 
</details>

<details>
<summary>sudo apt-get install git-core gnupg flex bison gperf build-essential zip curl libc6-dev 
libncurses5-dev x11proto-core-dev libx11-dev libreadline6-dev libgl1-mesa-glx libgl1-mesa-dev g++-multilib tofrodos python-markdown libxml2-utils xsltproc zlib1g-dev minicom tftpd u-boot-tools expect libgl1-mesa-dri</summary><p>

```diff
+ This command will install necessary software packages which are required for built environment.
``` 
</details>
