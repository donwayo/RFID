# RFID
My notes on RFID exploration. I recently got a Proxmark 5, and I've been playing around with it. I'm using [ProxSpace](https://github.com/Gator96100/ProxSpace) on Windows. 

# Proxmark 5
## 1. Introduction
[HackingPain's Beginner's Guide](https://github.com/HackingPain/proxmark5-notes/blob/master/docs/proxmark5-beginners-guide.md) - Comprehensive guide about what is the Proxmark 5 and how to set it up. What works, what doesn't. 
[HackingPain's Runbook](https://github.com/HackingPain/proxmark5-notes/blob/master/docs/proxmark5-runbook.md) - Info about flashing, building the client, problems, what works and what doesn't. 

## 2. Setup
[Official setup instructions](https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/md/Installation_Instructions/Proxmark5-Instructions.md)

### Windows and ProxSpace

As of Aug 2025, ProxSpace has not been updated and will give an error when trying to compile the Proxmark3. I got it working by changing packages.txt and switching to ucrt64. Here's the howto:

1. Install ProxSpace
2. Before running for the first time `runme64.bat`, replace the contents of `setup/packages.txt`. Modify `runme64.bat` and replace both instances of `-mingw64` for `-ucrt64`.
3. Run `runme64.bat`.
4. Clone the official [Proxmark repo](https://github.com/RfidResearchGroup/proxmark3).
5. Go into the repo directory `proxmark3`, create a copy of `Makefile.platform.sample` and call it `Makefile.platform`.
6. Open `Makefile.platform` and comment out `PLATFORM=PM3RDV4` --> `#PLATFORM=PM3RDV4`, and uncomment `#PLATFORM=PM5` --> `PLATFORM=PM5`.
7. Run `make`.
8. Run `./pm3` for the client. 

packages.txt
```
##############################
#         General           #
##############################
git
make
pkg-config
mingw-w64-ucrt-x86_64-cmake
procps
base-devel
##############################
#         Proxmark3         #
##############################
mingw-w64-ucrt-x86_64-gcc
mingw-w64-ucrt-x86_64-arm-none-eabi-gcc
mingw-w64-ucrt-x86_64-arm-none-eabi-gdb
https://repo.msys2.org/mingw/ucrt64/mingw-w64-ucrt-x86_64-arm-none-eabi-binutils-2.46.1-1-any.pkg.tar.zst
mingw-w64-ucrt-x86_64-arm-none-eabi-newlib
mingw-w64-ucrt-x86_64-readline
mingw-w64-ucrt-x86_64-libsndfile
mingw-w64-ucrt-x86_64-lua
mingw-w64-ucrt-x86_64-bzip2
mingw-w64-ucrt-x86_64-python
mingw-w64-ucrt-x86_64-python-pip
mingw-w64-ucrt-x86_64-python-setuptools
mingw-w64-ucrt-x86_64-python-cryptography
mingw-w64-ucrt-x86_64-jansson
mingw-w64-ucrt-x86_64-qt6-base
mingw-w64-ucrt-x86_64-gdb
mingw-w64-ucrt-x86_64-openocd
mingw-w64-ucrt-x86_64-opencl-icd
mingw-w64-ucrt-x86_64-lz4
mingw-w64-ucrt-x86_64-libgd
mingw-w64-ucrt-x86_64-openssl
##############################
#       ChameleonMini       #
##############################
#mingw-w64-ucrt-x86_64-dfu-programmer
#mingw-w64-ucrt-x86_64-avrdude
#mingw-w64-ucrt-x86_64-avr-binutils
#mingw-w64-ucrt-x86_64-avr-gcc
#mingw-w64-ucrt-x86_64-avr-gdb
#mingw-w64-ucrt-x86_64-avr-libc

```



## 3. Usage
[Official Proxmark 3 documentation](https://github.com/RfidResearchGroup/proxmark3/)
[RFID Attack Matrix](https://redteam.vip/ram/)


## 4. Extras
### Battery
[Wireless battery firmware repo](https://github.com/RfidResearchGroup/Proxmark5_BWM_esp32)

[Wireless battery add-on installation instructions](https://github.com/RfidResearchGroup/Proxmark5_BWM_esp32/blob/master/INSTALL.md) - with pictures :)

### Flipper Zero
[Application repository](https://github.com/RfidResearchGroup/Proxmark5_FlipperZero_FAP)
[Limerx's fork of the Flipper Zero FAP](https://github.com/limerx/Proxmark5_FlipperZero_FAP) - Status: experimental. Requires a matching PM5 firmware built with CEP enabled (see companion branch below). 

### Proxmark 5 Developer notes
[Development notes](https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/md/Development/Proxmark5.md)
[Firmware development VERE Technical manual](github.com/RfidResearchGroup/proxmark3/blob/master/doc/md/Development/PM5_VERE_Hardware_RM.md) - hardware overview manual for firmware devs
