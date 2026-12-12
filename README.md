# YugenProject-Staging

This is the YugenProject staging manifest for Android 17 QPR2 test builds.

## Getting Started

To get started with the YugenProject source code, you'll need to be
familiar with [Git and Repo](https://source.android.com/setup/build/downloading).

To initialize your local repository, run:

```bash
repo init -u https://github.com/Yugen-AOSP-Staging/platform_manifest.git -b seventeen-qpr2 --git-lfs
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

After cloning the device-specific sources, use breakfast to configure the build for your device:

```bash
breakfast devicecodename
```

Start the compilation:

```bash
m pixelos
```
