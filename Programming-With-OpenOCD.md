# Quick Installation

## 1. Download [arm-none-eabi-gdb](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm)

 **Download "arm-none-eabi-gdb" which is included on the "gcc-arm-none-eabi" from
 [ARM Developer](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads)**
    
  **Linux Exception**
    
    Linux users will need to download the pre-compiled version instead of "apt-get install arm-none-eabi" in order to get the arm gdb 

# 2. Download [OpenOCD](http://openocd.org/)

**Linux**

    sudo apt-get install openocd

**MacOS**

    sudo brew install openocd


**Unofficial binary packages**

Some special circumstances might make using a package manager or self-compiling OpenOCD impractical, so several nice community members provide regularly updated binary builds on their web-sites.

Liviu Ionescu maintains multi-platform binaries [Windows 32/64-bit, Intel GNU/Linux 32/64-bit, Arm GNU/Linux 32/64-bit, and Intel macOS 64-bit](https://github.com/xpack-dev-tools/openocd-xpack/releases) as part of The xPack OpenOCD project.
The official Github mirror automatically generates Windows binary archives for [releases](https://github.com/ntfreak/openocd/releases) and all master commits.

# Usage

Execute OpenOCD calling your configuration file for your microcontroller

You can create your own configuration file but also you can download our [owns in the main repository](https://github.com/ElectronicCats/DAP-Cat-Programmer/tree/master/scripts) 

    sudo openocd -f saml21.cfg
    
The flag " -f " loads an specific file from your system, above is asumed that you have the file saml21.cfg in the same folder you're executing openocd.

**Windows** In windows theres no " sudo " command, execute the cmd as administrator.

If your microcontroller is well connected you should see 

![openOCDRunning][https://raw.githubusercontent.com/ElectronicCats/DAP-Cat-Programmer/master/Docs/openOCDRunning.png]
