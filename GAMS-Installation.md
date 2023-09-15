***

# Introduction

We do not currently have an automated build system for GAMS packaging, but we do try to make the build process as seamless and easy as possible. The current method for installing GAMS on your system is via build systems. To find out about the installation process for your operating system and build system, please see the sections below.

***

Table of Contents
=================

   * [Introduction](#introduction)
   * [Contents](#contents)
   * [Linux](#linux)
      * [Notes on Linux Cmake](#notes-on-linux-cmake)
      * [Notes on ROS Support](#notes-on-ros-support)
      * [Notes on Scrimmage Support](#notes-on-scrimmage-support)
   * [Mac OS X](#mac-os-x)
      * [Notes on Mac Cmake](#notes-on-mac-cmake)
   * [Windows](#windows)
      * [Windows Prerequisites](#windows-prerequisites)
      * [Windows Build](#windows-build)
      * [Notes on Windows Build](#notes-on-windows-build)
   * [Android Build](#android-build)
   * [Unreal](#unreal)
      * [GamsPlugins (official)](#gamsplugins)
      * [UnrealGams (unofficial)](#unrealgams-on-linux)

***

# Linux

To build for Linux, simply download the latest base_build.sh script for Linux builds. One way to do this is with the following:

```bash
sudo apt-get update
sudo apt-get install git-core
export CORES=4
git clone -b master --single-branch --depth 1 https://github.com/jredmondson/gams
gams/scripts/linux/base_build.sh prereqs madara gams
(exit your terminal to reload your environment)
```

Note that the `export CORES=4` assumes you have 4 cores available to run installation tasks. If you do not have that many cores available, adjust this to what you do have to speed up the installation/compilation processes.

After you've downloaded GAMS via the above, you have a lot of choices. You can run any of the following scripts at any time. If you have already built GAMS once, calling these again will upgrade from repository to latest version. Note that when upgrading, you can choose which upgrades you want to do. For instance, if you want to only upgrade GAMS, you can call `base_build.sh` with no options. However, tests will be required to build GAMS and MADARA tests.

Build C++ with Tests
```bash
gams/scripts/linux/base_build.sh prereqs madara gams tests
```

Build C++ with Tests and Java support
```bash
gams/scripts/linux/base_build.sh prereqs madara gams tests java
```

Build C++ with Tests and Android support
```bash
gams/scripts/linux/base_build.sh prereqs madara gams tests android
```

Build C++ with ROS support
```bash
gams/scripts/linux/base_build.sh prereqs madara gams ros
```

Build C++ with SCRIMMAGE support
```bash
gams/scripts/linux/base_build.sh prereqs madara gams scrimmage
```

Build C++ with Unreal support (default works just fine)
```bash
gams/scripts/linux/base_build.sh prereqs madara gams
```

Help is built-in. To print options, pass in an argument that doesn't exist--such as "help"

To update GAMS and MADARA, simply run the base_build.sh script with no arguments and it will also do a "noclean" to build with just `make depend` and not doing a `make clean` (which takes much longer). Updating in this manner should take less than a minute for most build profiles and machines.

Update Linux or Mac installation:
```
$GAMS_ROOT/scripts/linux/base_build.sh
```

***

## Notes on Linux Cmake

In release 1.3.0 of GAMS, we are adding basic Cmake support for most common types of builds. This includes `tests`, `tutorials`, `simtime`, `osc`, and other features. We do not currently support Cmake for `java`, `python`, `android`, and other language-related builds yet and are still fine-tuning the features as we learn more about Cmake and especially the `find_package` system which is not really as intuitive as we had hoped with Boost and other packages. If you have suggestions for how our Cmake system is setup, please let us know. Unlike the Windows build, which forces Cmake builds, the Linux and Mac builds allow for an optional Cmake feature. To invoke cmake, which creates a separate lib and binary set that does not interfere with the regular build system, please add `cmake` to your options like so:

```bash
$GAMS_ROOT/scripts/linux/base_build.sh gams madara simtime cmake
``` 

GAMS 1.3.0 is currently deployed in master.

***

## Notes on ROS Support

If you are intending to build GAMS to work with or along side a ROS based system, please be aware that GAMS is at the 
moment targeted to support *ROS Kame Kinetic*. It may work with other versions but support and development is targeted towards ROS Kinetic platforms. The above base_build.sh script handles all dependencies that GAMS requires for ROS if this is the case. Because of such ROS versioning, it is recommended that you stick to Ubuntu 16.04, not 18.

GAMS 1.2.2 is the last stable support of ROS. You can checkout this support via:

```
export CORES=4
git clone -b v3.2.3-final --single-branch --depth 1 https://github.com/jredmondson/madara
git clone -b v1.2.2-final --single-branch --depth 1 https://github.com/jredmondson/gams
gams/scripts/linux/base_build.sh prereqs madara gams ros
```

***

## Notes on Scrimmage Support

We have only tested Scrimmage installation on Ubuntu 18.04. We are not sure if the scrimmage simulation extensions will work on other distributions or Mac.

Please see our [Using SCRIMMAGE with GAMS page](https://github.com/jredmondson/gams/wiki/Using-SCRIMMAGE-with-GAMS) for more information.

***

# Mac OS X


```bash
git clone -b master --single-branch --depth 1 https://github.com/jredmondson/gams
gams/scripts/mac/base_build.sh prereqs madara gams
(exit your terminal to reload your environment)
```

Add loading ~/.gams/env.sh to your .profile, .bashrc, or whatever environment loading profile your Mac OS is using. The installation process should walk you through the rest if your version of Mac is supported.

Update Linux or Mac installation:
```
$GAMS_ROOT/scripts/linux/base_build.sh
```

***

## Notes on Mac Cmake

In release 1.2.3 of GAMS, we are adding basic Cmake support for most common types of builds. This includes `tests`, `tutorials`, `simtime`, `osc`, and other features. We do not currently support Cmake for `java`, `python`, `android`, and other language-related builds yet and are still fine-tuning the features as we learn more about Cmake and especially the `find_package` system which is not really as intuitive as we had hoped with Boost and other packages. If you have suggestions for how our Cmake system is setup, please let us know. Unlike the Windows build, which forces Cmake builds, the Linux and Mac builds allow for an optional Cmake feature. To invoke cmake, which creates a separate lib and binary set that does not interfere with the regular build system, please add `cmake` to your options like so:

```bash
$GAMS_ROOT/scripts/mac/base_build.sh gams madara simtime cmake
``` 

***

# Windows

At this time, Windows is being temporarily deprecated until we update our Windows installation process. Please do not follow these instructions at this time. There are many changes we need to make, especially involving Cereal and Capnproto installation. There is no reason that Windows shouldn't be supported as far as portability is concerned--it's really just a question of time to figure out and test the process. If you get Windows working again and would like to help update this section, please me know (jedmondson@gmail.com).

***

## Windows Prerequisites

* Install Perl ([ActiveState](https://www.perl.org/get.html#win32))
* Install Git ([TortoiseGit](http://download.tortoisegit.org/tgit/)), which requires [Git for Windows](https://git-scm.com/download/win). It is highly recommended that when prompted to install command line tools, do so. The Windows Builds instructions below expect you to have command line git available. If you don't, download the MADARA repo as you would do normally with how you are comfortable on Windows.
* Install Visual Studio (recommend 2017 but 2019 also works)
* (Optional but HIGHLY RECOMMENDED) Download [Pathed Tools](http://www.p-nand-q.com/download/gtools/gtools-current.exe) (allows us to automate adding MADARA and GAMS libraries to your PATH). If you don't do this, you will need to go to Start->Edit Environment Variables and add `%MADARA_ROOT%\install\lib`, `%MADARA_ROOT%\install\bin`, `%GAMS_ROOT%\install\lib`, `%GAMS_ROOT%\install\bin` if you would like to use GAMS and MADARA libraries in your own applications. Install the Pathed tools to `C:\tools\gtools` and set %PATHED_ROOT% to the install location of `C:\tools\gtools` to automate the process of updating your PATH.

***

## Windows Build

```bash
# this will set a variable that will help automate updating Windows PATH for MADARA/GAMS
set PATHED_ROOT=C:\tools\gtools
cd <whatever directory you want GAMS/MADARA and all prerequisites installed to>

# this is all that is needed to install GAMS/MADARA on your system
git clone https://github.com/jredmondson/gams.git
gams\scripts\windows\base_build.bat prereqs madara gams setenv
```

***

## Notes on Windows Build

That was too easy for a Windows build and install from source, right? Well, there's a lot going on under the hood. So, let's explain some of it to put any worries to bed.

We have added Cmake support to help with crossplatform builds, especially streamlining Windows installations. Our installation process now installs MADARA and GAMS libraries with Debug and Release modes for libs, and with the `setenv` parameter, we add several environment variables you may need and update the `PATH` variable using PATHED, if you installed it in the optional prerequisites. If you didn't do the PATHED route, make sure you go to Start->Edit Environment Variables and add the following to your User `PATH` variable:

```bash
%MADARA_ROOT%\install\lib
%MADARA_ROOT%\install\bin
%GAMS_ROOT%\install\lib
%GAMS_ROOT%\install\bin
```

Again, the above is ONLY NECESSARY if you did not download the PATHED tool in the prerequisites section and set the `PATHED_ROOT` variable to the directory where the pathed tool is. We recommend installing the tool to `C:\tools\gtools` rather than `Program Files` because of 1) spaces in the name (which confuses many installation tools) and 2) you don't have to run the exe as an Admin to successfully install the PATHED tool.

If you didn't set that and want to update your PATH at any time, download the PATHED tool and run the following (and accept the prompt to run as administrator when it comes up):

```bash
set PATHED_ROOT=C:\tools\gtools
%GAMS_ROOT%\scripts\windows\base_build.bat setenv
```

And you should be all set to start developing.

***

# Android Build

Currently Android build is supported only on Linux. So the instructions for building `android` version of GAMS & MADARA are similar to that of building them on Linux.

Prerequisites:
* Linux & corresponding dependencies for GAMS & MADARA as mentioned above.
* Android NDK  [`r16b` at the time of writing this wiki instruction]. In case NDK is already available set `NDK_ROOT` to avoid downloading it automatically.
* Boost for Android [`1.65.1` at the time of writing this wiki instruction]. In case Boost for Android libraries are already available, set `BOOST_ANDROID_ROOT` environment variable to point it to the root directory. If you want to build Boost-for-Android manually, check out the repo [here](https://github.com/amsurana/Boost-for-Android)

To cross-compile GAMS & MADARA for android: 

```
$GAMS_ROOT/scripts/linux/base_build.sh prereqs gams madara android
```

If `prereqs` option is used with `base_build` the corresponding NDK and Boost for Android libraries are downloaded and installed automatically in the `$INSTALL_DIR` directory. 

By default the build cross-compiles GAMS & MADARA libraries for `armeabi-v7a` architecture. In case different architecture is required, export `ANDROID_ARCH` environment variable. The `ANDROID_ARCH` variable can be either of `armeabi-v7a`, `arm64`, `x86` or `x86_64`

##### Android Tests
Using `android-tests` option with `base_build` will generate and run an Android app on a real android device or an emulator. Connect the device via USB or start an emulator before executing this command. The command will execute instrumentation tests on device/emulator, show the results on command line and remove the instrumentation apps from device/emulator after tests are executed. This command expects `adb` is pre-installed in the system.

***

# Unreal

## GamsPlugins

The official support for using GAMS and MADARA in Unreal Engine is through the [GamsPlugins project](https://github.com/jredmondson/GamsPlugins). This project specializes in high-performance, high-fidelity sims that can scale to thousands of collaborating agents. Please check out the installation page at GamsPlugins.

[GamsPlugins Installation](https://github.com/jredmondson/GamsPlugins/wiki/Installation)

It's worth noting that GamsPlugins installation process includes a stable version of both GAMS and MADARA, so you do not have to install anything on this page to work with it. If you only want to run simulations with different parameters in GamsPlugins and you have no interest in developing new distributed algorithms or platforms, you can just download the latest release here:

[GamsPlugins Official Releases](https://github.com/jredmondson/GamsPlugins/releases)

***

## UnrealGams on Linux

To install [UnrealGAMS](https://github.com/VertexStudio/UnrealGAMS) on Linux, you can simply install MADARA and GAMS normally (e.g.):

```bash
sudo apt-get update
sudo apt-get install git-core
git clone -b master --single-branch --depth 1 https://github.com/jredmondson/gams
gams/scripts/linux/base_build.sh prereqs madara gams osc cmake
(exit your terminal to reload your environment)
```

After that, you simply need to download the [latest release of UnrealGAMS](https://github.com/VertexStudio/UnrealGAMS/releases).

Alternatively, you can install the Unreal Dev Engine (assuming you have properly signed up with EpicGames for an Unreal License and added your SSH key to their website). Warning: The Unreal Dev Engine is around 8GBs and then there will be 2GB+ worth of content downloads and updates. This is a heavy duty install. Use the [latest release of UnrealGAMS](https://github.com/VertexStudio/UnrealGAMS/releases) to get everything you need in ~200MB.

```
$GAMS_ROOT/scripts/linux/base_build.sh prereqs unreal-dev
```


