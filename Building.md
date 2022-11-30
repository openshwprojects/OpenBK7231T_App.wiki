Building OpenBK requires different steps for different platforms. Please follow the right guide for your device.

## Preparations

For guides on how to connect your device to a serial programmer, please refer to these rich resources, some from other projects:

- Tasmota (ESPxxxx): [Hardware Preparation](https://tasmota.github.io/docs/Getting-Started/#hardware-preparation)
- 

## [BK7231T & BK7231N]
In order to build the OpenBK repository for your device, you will need a valid installation of [Cygwin](https://www.cygwin.com/). You will also need [Git](https://www.cygwin.com/packages/summary/git.html) installed.

> ⚠️ Warning   
> The build process for OpenBK has not been verified to work with [Git Bash](https://git-scm.com/downloads) (MinGW). Use it at your own risk.

Remember to replace all references to a specific SDK/chip (eg. BK7231N) with the appropriate version for your SDK. We will be using the BK7231N in this guide.

### 1) Download the appropriate SDK for your device:

❗Take note to download the SDK version that is appropriate for your device. If you're not sure, then [check your module] type first before proceeding.

Repositories:

  - [BK7231<u>N</u>](https://github.com/openshwprojects/OpenBK7231N)
  - [BK7231<u>T</u>](https://github.com/openshwprojects/OpenBK7231T)

Navigate to your workspace (eg. C:\OpenBK), and clone the repository

```bash
cd C:/OpenBK
git clone https://github.com/openshwprojects/OpenBK7231N
```

### 2) Install the app repository

Move into the just-downloaded folder *(repository name)*, and clone the app repository [(openshwprojects/OpenBK7231T_App)](https://github.com/openshwprojects/OpenBK7231T_App) into the `apps` folder. 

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

Repositories used:
- openshwprojects / [OpenBK7231T_App](https://github.com/openshwprojects/OpenBK7231T_App)
- openshwprojects / [OpenBK7231N](https://github.com/openshwprojects/OpenBK7231N) – for BK7231<u>N</u>
- openshwprojects / [OpenBK7231T](https://github.com/openshwprojects/OpenBK7231T) – for BK7231<u>T</u>

## [XR809]

Get XR809 SDK:
https://github.com/openshwprojects/OpenXR809

Checkout [this repository](https://github.com/openshwprojects/OpenBK7231T_App) to openxr809/project/oxr_sharedApp/shared/
  
Run ./build_oxr_sharedapp.sh
  
# Flashing for XR809
  
Get USB to UART converter, start phoenixMC.exe from OpenXR809 repository and follow this guide: https://www.elektroda.com/rtvforum/topic3806769.html

## [W600 & W601](./building-other) 

old link: https://github.com/openshwprojects/OpenBK7231T_App/wiki/W600-W601

## [W800 & W801](./building-other) 

old link: https://github.com/openshwprojects/OpenBK7231T_App/wiki/W800-W801