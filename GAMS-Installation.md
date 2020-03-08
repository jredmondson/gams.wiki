***

# Introduction

We do not currently have an automated build system for GAMS packaging, but we do try to make the build process as seamless and easy as possible. The current method for installing GAMS on your system is via build systems. To find out about the installation process for your operating system and build system, please see the sections below.

***

Table of Contents
=================

   * [Introduction](#introduction)
   * [Contents](#contents)
   * [Linux](#linux)
      * [Notes on ROS Support](#notes-on-ros-support)
   * [Mac OS X](#mac-os-x)
   * [Windows](#windows)
      * [Windows Prerequisites](#windows-prerequisites)
      * [Windows Build](#windows-build)
   * [Android Build](#android-build)
   * [Unreal](#unreal)

***

# Linux

To build for Linux, simply download the latest base_build.sh script for Linux builds. One way to do this is with the following:

```bash
sudo apt-get update
sudo apt-get install git-core
git clone -b master --single-branch --depth 1 https://github.com/jredmondson/gams
gams/scripts/linux/base_build.sh prereqs madara gams
(exit your terminal to reload your environment)
```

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

## Notes on ROS Support
If you are intending to build GAMS to work with or along side a ROS based system, please be aware that GAMS is at the moment targeted to support *ROS Kame Kinetic*. It may work with other versions but support and development is targeted towards ROS Kinetic platforms. The above base_build.sh script handles all dependencies that GAMS requires for ROS if this is the case. Because of such ROS versioning, it is recommended that you stick to Ubuntu 16.04, not 18.


***

# Mac OS X


```bash
git clone -b master --single-branch --depth 1 https://github.com/jredmondson/gams
gams/scripts/linux/base_build.sh prereqs madara gams
(exit your terminal to reload your environment)
```

Add loading ~/.gams/env.sh to your .profile, .bashrc, or whatever environment loading profile your Mac OS is using. The installation process should walk you through the rest if your version of Mac is supported.

Update Linux or Mac installation:
```
$GAMS_ROOT/scripts/linux/base_build.sh
```


***

# Windows

At this time, Windows is being temporarily deprecated until we update our Windows installation process. Please do not follow these instructions at this time. There are many changes we need to make, especially involving Cereal and Capnproto installation. There is no reason that Windows shouldn't be supported as far as portability is concerned--it's really just a question of time to figure out and test the process. If you get Windows working again and would like to help update this section, please me know (jedmondson@gmail.com).

***

## Windows Prerequisites

* Install Perl ([ActiveState](https://www.perl.org/get.html#win32))
* Install Git ([TortoiseGit](http://download.tortoisegit.org/tgit/)), which requires [Git for Windows](https://git-scm.com/download/win). It is highly recommended that when prompted to install command line tools, do so. The Windows Builds instructions below expect you to have command line git available. If you don't, download the MADARA repo as you would do normally with how you are comfortable on Windows.
* Download Boost ([Boost](https://www.boost.org/users/download/))
* Install Oracle JDK (if you want Java) ([preferably 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html))
* Install Visual Studio (recommend 2017 but 2019 also works)

***

## Windows Build

We first open a Visual Studio command prompt and set environment variables that will help us install quickly

```bash
:: open a VS command prompt
"C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\Tools\VsDevCmd.bat"
git clone -b windows_fixes https://github.com/jredmondson/gams.git
gams/scripts/windows/base_build.bat setpath vs2017
<close your terminal/command prompt>
```

Next, we reopen the VS command prompt and configure MADARA and GAMS installations

```bash
:: open a VS command prompt
"C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\Tools\VsDevCmd.bat"
git clone -b windows_fixes https://github.com/jredmondson/gams.git
%GAMS_ROOT%/scripts/windows/base_build.bat forceboost forceosc madara gams vs2017
```

Now, we open the MADARA solution and build it.

```bash
:: open your MADARA visual studio solution
cd %MADARA_ROOT%
MADARA.sln
```

Set your target architecture to x64 and select the Release build. Right click on the MADARA project and set `C/C++->General->Multi-Processor Compilation` to `Yes (/MP)`. This will enable all of your cores to compile the main MADARA project to make things go faster. Build the MADARA solution. On Windows, you will likely see 2 errors and MFS and MABUNDLE but you should see a MADARA.dll created in 

Now, we open the GAMS solution and build it.

```bash
:: open your GAMS visual studio solution
cd %GAMS_ROOT%
gams.sln
```

Set your target architecture to x64 and select the Release build. Right click on the GAMS project and set `C/C++->General->Multi-Processor Compilation` to `Yes (/MP)`. This will enable all of your cores to compile the main GAMS project to make things go faster. Build the GAMS solution.

If all is installed correctly, you should see GAMS libraries in %GAMS_ROOT%/lib.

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

# Unreal

## Unreal on Linux

To install [UnrealGAMS](https://github.com/VertexStudio/UnrealGAMS) on Linux, you can simply install MADARA and GAMS normally (e.g.):

```bash
sudo apt-get update
sudo apt-get install git-core
git clone -b master --single-branch --depth 1 https://github.com/jredmondson/gams
gams/scripts/linux/base_build.sh prereqs madara gams
(exit your terminal to reload your environment)
```

After that, you simply need to download the [latest release of UnrealGAMS](https://github.com/VertexStudio/UnrealGAMS/releases).

Alternatively, you can install the Unreal Dev Engine (assuming you have properly signed up with EpicGames for an Unreal License and added your SSH key to their website). Warning: The Unreal Dev Engine is around 8GBs and then there will be 2GB+ worth of content downloads and updates. This is a heavy duty install. Use the [latest release of UnrealGAMS](https://github.com/VertexStudio/UnrealGAMS/releases) to get everything you need in ~200MB.

```
$GAMS_ROOT/scripts/linux/base_build.sh prereqs unreal-dev
```


