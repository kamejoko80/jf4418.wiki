# BUILD YOCTO FOR JF4418

Download source code by using the following comands : 

```
# git clone https://github.com/pdtechvn/yocto.git
# cd yocto
```

To build minimal yocto rootfs : 

```
# ./manual_build.sh core-image-minimal
```

To build yocto rootfs with graphic support : 

```
# ./manual_build.sh core-image-minimal
# ./manual_build.sh core-image-sato
```

Your ourput (uImage and rootfs) will be stored in build/tmp/deploy/images/jf4418/ when your build is finished