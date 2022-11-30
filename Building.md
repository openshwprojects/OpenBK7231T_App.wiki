Building OpenBK requires different steps for different platforms. Please follow the right guide for your device. For information on **flashing your device**, see our [**Flashing** guide](./Flashing).

- [BK7231T & BK7231N](#bk7231t--bk7231n)
- [XR809](#xr809)
- [W600 & W601](#W600--W601)
- [W800 & W801](#W800--W801)

old link: https://github.com/openshwprojects/OpenBK7231T_App/wiki/W600-W601

## [W800 & W801](./building-other) 

## Preparations

For guides on how to connect your device to a serial programmer, please refer to these rich resources, some from other projects:

- Tasmota (ESPxxxx): [Hardware Preparation](https://tasmota.github.io/docs/Getting-Started/#hardware-preparation)
- 

## BK7231T & BK7231N
In order to build the OpenBK repository for your device, you will need a valid installation of [Cygwin](https://www.cygwin.com/). You will also need [Git](https://www.cygwin.com/packages/summary/git.html) installed.

> ⚠️ The build process for OpenBK has not been verified to work with [Git Bash](https://git-scm.com/downloads) (MinGW). Use it at your own risk.

### 1) Download the SDK

Navigate to your workspace (eg. C:\OpenBK), and clone the repository.

```bash
cd C:/OpenBK
git clone https://github.com/openshwprojects/OpenBK7231N
```

**BK7231T:** Replace references to "BK7231N" with "BK7231T". We will be using the BK7231N in this guide.

Download SDK:

  - openshwprojects / [OpenBK7231N](https://github.com/openshwprojects/OpenBK7231N) – for BK7231<u>N</u>
  - openshwprojects / [OpenBK7231T](https://github.com/openshwprojects/OpenBK7231T) – for BK7231<u>T</u>

> ❗Take note to download the SDK version that is appropriate for your device. If you're not sure, then <a href="./">check your module</a> type before proceeding

### 2) Install the app repository

Move into the just-downloaded folder *(repository name)*, and clone the app repository openshwprojects / [OpenBK7231T_App](https://github.com/openshwprojects/OpenBK7231T_App) into the `apps` folder. 

```bash
cd ./OpenBK7231N
git clone https://github.com/openshwprojects/OpenBK7231T_App apps\OpenBK7231T_App
```

The application should now be located (in your project directory) at `C:\OpenBK\OpenBK7231N\apps\OpenBK7231T_App\`.

### 3) Build the project

**These next steps will require a Cygwin terminal.**

→ To get started, **open a Cygwin prompt**. 

Next, build the project at its root directory (eg. C:/OpenBK/OpenBK7231N).   
The *Advanced build* can be used when you have an app folder that differs from the one in [step 2](#2-install-the-app-repository)

```bash
Default build:
./b.sh

Advanced build:
./build_app.sh apps/openbk_custom-app openbk_custom-app 1.0.0
```

## XR809

Get XR809 SDK:
https://github.com/openshwprojects/OpenXR809

Clone [this repository](https://github.com/openshwprojects/OpenBK7231T_App) to openxr809/project/oxr_sharedApp/shared/
  
Run ./build_oxr_sharedapp.sh

## W800 & W801

To build for W800 & W801, you need the [OpenW800 SDK fork](https://github.com/openshwprojects/OpenW800)

Clone [this repository](https://github.com/openshwprojects/OpenBK7231T_App), and place it into the `OpenW800\sharedAppContainer\sharedApp\src\devicegroups` directory in the SDK folder.

To compile, you only need C-Sky Development Suite for CK-CPU C/C++ Developers (V5.2.11 B20220512). 
Get it here: <https://occ.t-head.cn/community/download> *(registration required)*

The IDE/compiler bundle used in this guide was `cds-windows-mingw-elf_tools-V5.2.11-20220512-2012.zip`
