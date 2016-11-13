# 1. BUILD ANDROID TOOLS
## 1.1 Cross compile fastboot for Windows

The purpose is adding download feature into fastboot client so we can load the kernel uImage into DRAM and boot the Linux. This is useful for kernel development. First change fastboot.c to support Linux kernel downloading, add new function load_image() as bellow

```c
void *load_image(const char *kernel, const char *ramdisk,
                          unsigned *sz, const char *cmdline)
{
    void *kdata = 0;
    unsigned ksize = 0, rsize = 0;

    if(kernel == 0) {
        fprintf(stderr, "no image specified\n");
        return 0;
    }

    kdata = load_file(kernel, &ksize);
    if(kdata == 0) {
        fprintf(stderr, "cannot load '%s': %s\n", kernel, strerror(errno));
        return 0;
    }
    
    fprintf(stderr,"boot image - %d bytes\n", ksize);
    
    *sz = ksize;

    return kdata;
}
```

In function main() add new command "download" option

```c
...
else if(!strcmp(*argv, "download")) {
            char *kname = 0;
            char *rname = 0;
            skip(1);
            if (argc > 0) {
                kname = argv[0];
                skip(1);
            }
            if (argc > 0) {
                rname = argv[0];
                skip(1);
            }
            data = load_image(kname, rname, &sz, cmdline);
            if (data == 0) return 1;
            fb_queue_download("boot.img", data, sz);
            fb_queue_command("boot", "booting");
        }
...
```

Ensure MinGW has been installed into Linux PC
```
# sudo apt-get install mingw32 tofrodos
```
From Android root source folder

```csharp 
# . build/envsetup.sh
# lunch sdk-eng
# cd system/core/fastboot
# mma
# m -j2 USE_MINGW=1 fastboot 
```

Image will be generated under out/host/windows-x86/bin

You can download pre-built exe file at this [link](https://github.com/pdtechvn/jf4418/raw/master/tool/fastboot_pdtech.zip)

ADB USB driver [link](https://github.com/pdtechvn/jf4418/raw/master/tool/latest_usb_driver_windows.zip) 