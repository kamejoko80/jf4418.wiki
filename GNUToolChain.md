# Build GNU Toolchain for ARM Cortex-A9

## 1> Build Environment (MinGW)

Reference the below link to setup MinGW build environment on Windows:
 
[MinGW Setup](https://github.com/RIOT-OS/RIOT/wiki/Build-RIOT-on-Windows-OS)

## 2> Download the following software packages:

Create a working folder:

```
$ cd C:
$ mkdir gnu
$ pwd
$ /c/gnu
``` 
Download the following software package and store in /c/gnu folder:

```
binutils-2.28.tar.bz2
gcc-6.3.0.tar.bz2
newlib-2.5.0.tar.gz
gmp-6.1.2.tar.bz2
mpfr-3.1.5.tar.bz2
mpc-1.0.2.tar.gz
```
Extract these software packages and make build folder for each:

```
$ mkdir binutils-2.28-build 
$ mkdir gcc-6.3.0-build 
$ mkdir newlib-2.5.0-build 
$ mkdir gmp-6.1.2-build 
$ mkdir mpfr-3.1.5-build 
$ mkdir mpc-1.0.2-build
```
 
