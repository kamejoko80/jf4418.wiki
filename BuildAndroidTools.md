# 1. BUILD ANDROID TOOLS
## 1.1 Cross compile fastboot for Windows

```
Ensure mingw has been installed into Linux PC
# sudo apt-get install mingw32 tofrodos
```

```
From Android root source folder
# cd system/core/fastboot
# mma
# m -j2 USE_MINGW=1 fastboot 
```

Image will be generated under out/host/windows-x86/bin