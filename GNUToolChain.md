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
Extract the software packages and make build folder for each:

```
$ mkdir binutils-2.28-build 
$ mkdir gcc-6.3.0-build 
$ mkdir newlib-2.5.0-build 
$ mkdir gmp-6.1.2-build 
$ mkdir mpfr-3.1.5-build 
$ mkdir mpc-1.0.2-build
```

## 3> Build Binutils:
```
$ cd binutils-2.28-build
$ ./binutils-2.28/configure \
--target=arm-a9-eabi \
--prefix=/c/gnu/out \
--disable-win32-registry \ 
--with-cpu=cortex-a9 \
--with-fpu=neon \
--with-float=hard \
--with-mode=thumb \
--enable-interwork \
--with-gnu-as \
--with-gnu-ld \
--disable-nls
$ make
$ make install-strip   
```
## 3> Build GMP Library:

```
$ cd gmp-6.1.2-build
$ ../gmp-6.1.2/configure \
--prefix=/c/gnu/install/
$ make
$ make install   
```

## 4> Build MPFR Library:

```
$ cd mpfr-3.1.5-build
$ ../mpfr-3.1.5/configure \
--prefix=/c/gnu/install/ \
--with-gmp=/c/gnu/install/ \
--enable-static \
--disable-shared
$ make
$ make install   
```

## 5> Build MPC Library:

```
$ cd mpc-1.0.2-build
$ ../mpc-1.0.2/configure \
--prefix=/c/gnu/install/ \
--with-gmp=/c/gnu/install/ \
--with-mpfr=/c/gnu/install/ \
--enable-static \
--disable-shared
$ make
$ make install   
```

## 6> Build GCC:

```
$ cd gcc-6.3.0-build
$ ../gcc-6.3.0/configure \
--target=arm-a9-eabi \ 
--prefix=/c/gnu/out/ \
--with-arch=armv7-a \ 
--with-tune=cortex-a9 \ 
--with-fpu=neon \
--with-float=hard \
--enable-languages=c,c++ \
--disable-win32-registry \
--disable-libffi \ 
--disable-libgomp \ 
--disable-libmudflap \ 
--disable-libquadmath \ 
--disable-libssp \ 
--disable-libstdcxx-pch \ 
--disable-nls \ 
--disable-shared \ 
--disable-threads \ 
--disable-tls \ 
--with-gnu-as \ 
--with-gnu-ld \ 
--with-headers=yes \
--with-headers=../newlib-2.5.0/newlib/libc/include \ 
--with-newlib \ 
--with-gmp=/c/gnu/install \ 
--with-mpfr=/c/gnu/install \ 
--with-mpc=/c/gnu/install \
--with-host-libstdcxx='-static-libgcc -Wl,-Bstatic,-lstdc++,-Bdynamic -lm' \ 
--with-pkgversion='GNU Tools for ARM Cortex-A9'
$ make
$ make install
```

## 7> Build Newlib:

```
$cd newlib-2.5.0-build
$ ../newlib-2.5.0/configure \
--target=arm-a9-eabi \ 
--prefix=/c/gnu/out \ 
--with-cpu=cortex-a9 \ 
--with-fpu=neon \ 
--with-float=hard \ 
--with-mode=thumb \ 
--enable-interwork \ 
--disable-multilib \ 
--with-gnu-as \
--with-gnu-ld \
--disable-nls \
--disable-newlib-supplied-syscalls 
```
