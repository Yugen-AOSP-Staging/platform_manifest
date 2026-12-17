# YugenProject-Staging

This is the YugenProject staging manifest for Android 17 QPR2 test builds.

## Getting Started

To get started with the YugenProject source code, you'll need to be
familiar with [Git and Repo](https://source.android.com/setup/build/downloading).

To initialize your local repository, run:

```bash
repo init -u https://github.com/Yugen-AOSP-Staging/platform_manifest.git -b 17.2 --git-lfs
```

Then, sync the repository:

```bash
repo sync
```

## Building the System

Initialize the ROM build environment by sourcing the envsetup.sh script:

```bash
source build/envsetup.sh
```

After cloning the device-specific sources, use yugem to configure the build for your device:

```bash
yugen devicecodename user/userdebug/eng
```

Start the compilation:

```bash
yugenify
```

### Flags
```bash
WITH_GMS := true/false                                   
WITH_GMS_FLAVOUR := full/mini/pico/full_tablet_wifionly
YUGEN_MAINTAINER := yourname                         
YUGEN_PROCESSOR := yourprocessor                  
YUGEN_CAMERA_FRONT_INFO :=                       
YUGEN_CAMERA_REAR_INFO :=
```

- Example
```bash
WITH_GMS := true                                     
YUGEN_MAINTAINER := zer0static                          
YUGEN_PROCESSOR := Mediatek_Dimensity_7300_Pro                   
YUGEN_CAMERA_FRONT_INFO := 16                           
YUGEN_CAMERA_REAR_INFO := 50,8,2  
```