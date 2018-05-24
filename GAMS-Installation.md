***

# Introduction

We do not currently have an automated build system for GAMS packaging, but we do try to make the build process as seamless and easy as possible. The current method for installing GAMS on your system is via build systems. To find out about the installation process for your operating system and build system, please see the sections below.

***

# Contents

**Linux Build Options**
* [Linux Build Scripts](#linux-build-scripts)  (*preferred!*)
* [Linux MPC Build](#linux)

**Mac Build Options**
* [Mac OS X MPC Build](#mac-os-x)

**Windows Build Options**
* [Windows Build Scripts](#windows-build-scripts)   
* [Windows Installer](#windows-automated-installer)
* [Windows MPC Build](#windows-with-v-rep)  

***

# Linux

These instructions have been tested with XUbuntu 14.04, but should work for all Debian-based Linux variants and most others. Commands that should be entered into a terminal are split out. We assume that the apt package manager is being used. 

Several environment variables need to be set. `$HOME` is the users home directory. The `$PROJECT_HOME` environment variable is optional and will be used throughout these instructions as the common download directory for each of the repositories. `$ACE_ROOT`, `$MADARA_ROOT`, and `$GAMS_ROOT` are the repositories. `$CORES` is optional and used to parallelize the build jobs. `$LD_LIBRARY_PATH` must include `$ACE_ROOT/lib`, `$MADARA_ROOT/lib`, and `$GAMS_ROOT/lib`. Editing `$PATH` allows running the compiled binaries without specifying the full path to the binary. Run these commands to add these line to your `.bashrc` file and have the environment variables set every time you login. Log out and log back in or run `source ~/.bashrc` to have these changes applied.
```
echo "export PROJECT_HOME=\$HOME/projects" >> ~/.bashrc
echo "export ACE_ROOT=\$PROJECT_HOME/ace/ACE_wrappers" >> ~/.bashrc
echo "export MADARA_ROOT=\$PROJECT_HOME/madara" >> ~/.bashrc
echo "export GAMS_ROOT=\$PROJECT_HOME/gams" >> ~/.bashrc
echo "export LD_LIBRARY_PATH=\$LD_LIBRARY_PATH:\$ACE_ROOT/lib:\$MADARA_ROOT/lib:\$GAMS_ROOT/lib" >> ~/.bashrc
echo "export PATH=\$ACE_ROOT/bin:\$MADARA_ROOT/bin:\$GAMS_ROOT/bin:\$PATH" >> ~/.bashrc
echo "export CORES=4" >> ~/.bashrc
```

Download the PRO EDU version of V-REP from [Coppelia Robotics](http://www.coppeliarobotics.com/downloads.html). `VREP_ROOT` is required for compiling VREP simulation support. Adjust the path for your own VREP. Run the following command to add this line to your `.bashrc` file and have the change applied. 
```
echo "export VREP_ROOT=\$HOME/bin/V-REP_PRO_EDU_V3_2_0_rev6_64_Linux" >> ~/.bashrc
```

The [Oracle JDK](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html) is required for Java support, preferably Java 8. JAVA_HOME must be set to JDK install directory. Java and Android builds require `JAVA_HOME`. Adjust the path for your setup. Run the following command to add this to your `.bashrc` file. 
```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-set-default
echo "export JAVA_HOME=/usr/lib/jvm/java-8-oracle" >> ~/.bashrc
```

The necessary compilers and build tools can be found in the `build-essential` package. Subversion and Git are also required:
```
sudo apt-get install build-essential subversion git-core
```
Enter your password when prompted and confirm the install. 

Download the repositories using subversion and git. 
```
svn checkout svn://svn.dre.vanderbilt.edu/DOC/Middleware/sets-anon/ACE $PROJECT_HOME/ace
git clone git://git.code.sf.net/p/madara/code $PROJECT_HOME/madara
git clone https://github.com/jredmondson/gams $PROJECT_HOME/gams
```

Please note that there is an alternate MADARA repository on Github that is mirrored as much as possible. If there are any problems accessing the repository at Sourceforge, please try downloading from the Github project here: https://github.com/jredmondson/madara

The Android build requires the [Android NDK](https://developer.android.com/ndk/downloads/index.html). 
The Linux version is a self-extracting binary. After downloading the binary, do the following in a 
terminal in the directory with the binary:

1. Make the binary executable: `chmod +x android-ndk-r10e-linux-x86_64.bin`
2. Execute the binary: `./android-ndk-r10e-linux-x86_64.bin`
3. Navigate to the created folder: `cd android-ndk-r10e`
4. Create a standalone compiler: 
```
./build/tools/make-standalone-toolchain.sh --toolchain=arm-linux-androideabi-4.9 --arch=arm --platform=android-14 --install-dir=../android_arm_tools
```

The `../android_arm_tools` folder will have the toolchain. The NDK environment variable is 
assumed to be the standalone toolchain directory. The LOCAL_CROSS_PREFIX and SYSROOT environment 
variables must be set. 
```
echo "export NDK=\$HOME/bin/android_arm_tools" >> ~/.bashrc
echo "export LOCAL_CROSS_PREFIX=\$NDK/bin/arm-linux-androideabi-" >> ~/.bashrc
echo "export SYSROOT=\$NDK/sysroot" >> ~/.bashrc
```
This has been confirmed to work with ARM based Android devices. Other devices, such as x86-based, will need to modify 
step 4 with the desired architecture. Android is only officially supported when using Java 7. Set Java 7 to be the 
default JDK with this: 
```
sudo apt-get install oracle-java7-set-default
```

#ROS Support
If you are intending to build GAMS to work with or along side a ROS based system, please be aware that GAMS is at the moment targeted to support *ROS Kame Kinetic*. It may work with other versions but support and development is targeted towards ROS Kinetic platforms. The base_build.sh script handles all dependencies that GAMS requires for ROS and manual effort is not required here. To see how to invoke a GAMS build w/ ROS enabled, continue reading.


After following these instructions, the following values should be in your `.bashrc` file, an example is shown below:
```bash
############### ENVIRONMENT VARIABLES. FEEL FREE TO COPY THIS TO YOUR .BASHRC FILE ########################
# We are installing ACE, MADARA, and GAMS to your $HOME directory in a subdir called projects
# Feel free to change PROJECTS_ROOT to point wherever you want these installed
export PROJECTS_ROOT=$HOME/projects
export ACE_ROOT=$PROJECTS_ROOT/ace/ACE_wrappers
export MADARA_ROOT=$PROJECTS_ROOT/madara
export GAMS_ROOT=$PROJECTS_ROOT/gams
export VREP_ROOT=$HOME/bin/V-REP_PRO_EDU_V3_2_0_rev6_64_Linux
export LD_LIBRARY_PATH=$ACE_ROOT/lib:$MADARA_ROOT/lib:$GAMS_ROOT/lib:$LD_LIBRARY_PATH
export PATH=$ACE_ROOT/bin:$MADARA_ROOT/bin:$GAMS_ROOT/bin:$PATH

# JAVA_HOME will change depending on your system, make sure to set the correct value.
# If you used the copy and paste instructions above, the Oracle VM and JDK should be installed to the following
export JAVA_HOME=/usr/lib/jvm/java-7-oracle

# Cross compiler for Android
export NDK=$HOME/bin/android_arm_tools
export LOCAL_CROSS_PREFIX=$NDK/bin/arm-linux-androideabi-
export SYSROOT=$NDK/sysroot
################ END ENVIRONMENT VARIABLES. If you have included these in .bashrc, make sure you re-source the
################ .bashrc by either logging out and back in or using "source ~/.bashrc" or ". ~/.bashrc"
################################################################################################
```

The build scripts are located in `$GAMS_ROOT/scripts/linux`. Each of the files `build_*.sh` files calls `base_build.sh` with the expected arguments already filled in. `build_c++.sh` builds the C++ version of GAMS with V-REP support. `build_java.sh` builds the Java and C++ version of the GAMS. The C++ version is required due to extensive use of JNI in the Java JAR. `build_android.sh` builds the Java and C++ version of GAMS using a cross-compiler. The C++, Java, and Android build can take the same arguments as `base_build.sh` (explained in the next paragraph) and will be passed directly to it. 

For VREP help, please [[Simulation|Simulation]]. Pay especial focus to the Setup section, which covers port setup with the remoteApiConnectionsGen.pl script.

`base_build.sh` can be called directly to compile GAMS. The available options are `tests`, `vrep`, `ros`, `java`, `android`, and `strip`. The `tests` option compiles the test executables. The `vrep` option adds support for VREP. The `ros` option adds the ROS platforms to the library. The `java` option additionally compiles the JAR for using GAMS in Java. The `android` option uses the cross-compiler specified in `$LOCAL_CROSS_PREFIX` to compile GAMS for Android. The `strip` option uses the strip utility to strip the debugging symbols from the libraries. This reduces the total size of the libraries from about 60 MB to about 4 MB.

For example, to build the android libraries and strip the binaries, execute `./scripts/linux/build_android.sh strip`. This is equivalent to `./scripts/linux/base_build.sh android strip` or `./scripts/linux/base_build.sh strip android`.

***

# Linux Build Scripts

YOU NO LONGER HAVE TO DO ANYTHING BUT THE FOLLOWING STEPS TO INSTALL GAMS. Any prerequisites are attempted to be done by the scripts.

Do the following to download the GAMS repo. (note that CORES should ideally be set to the number of CPU cores on your computer). GAMS_ROOT should be set to wherever you would like GAMS to be installed to.

```bash
export GAMS_ROOT=$HOME/gams
export CORES=4
git clone -b master --single-branch https://github.com/jredmondson/gams $GAMS_ROOT
```

After you've downloaded GAMS via the above, you have a lot of choices. You can run any of the following scripts at any time. If you have already built GAMS once, calling these again will upgrade from repository to latest version. Note that when upgrading, you can choose which upgrades you want to do. For instance, if you want to only upgrade GAMS, you can call `base_build.sh` with no options. However, tests will be required to build GAMS and MADARA tests.

Build C++ with Tests
```bash
$GAMS_ROOT/scripts/linux/base_build.sh prereqs ace madara gams vrep tests
```

Build C++ with Tests and Java support
```bash
$GAMS_ROOT/scripts/linux/base_build.sh prereqs ace madara gams vrep tests java
```

Build C++ with Tests and Android support
```bash
$GAMS_ROOT/scripts/linux/base_build.sh prereqs ace madara gams vrep tests android
```

Build C++ with ROS support
```bash
$GAMS_ROOT/scripts/linux/base_build.sh prereqs ace madara gams ros
```

NOTES: 

If you have trouble downloading/installing MADARA from Sourceforge, try installing it from the mirrored Github repository instead at https://github.com/jredmondson/madara.

By default, the `base_build.sh` script will download ACE, GAMS, MADARA, and VREP to the directory you are calling `base_build.sh` from. If you want it to rebuild pre-existing installations, then you need to set ACE_ROOT, GAMS_ROOT, MADARA_ROOT, and VREP_ROOT to other locations on your harddrive.

To update an existing installation, you can call the above scripts again with the arguments detailing what you would like to update (e.g. madara for updating MADARA), and the script will only update what you ask it to update.

For instance, if you just want to update GAMS and rebuild it with ROS support, simply do the following:

```bash
$GAMS_ROOT/scripts/linux/base_build.sh gams ros
```

This will not attempt to install prereqs or any of the other software (such as ACE or MADARA), but will do a git pull inside of the `$GAMS_ROOT` directory and then remake GAMS with ROS support.

Help is built-in. To print options, pass in an argument that doesn't exist--such as "help"

```bash
$GAMS_ROOT/scripts/linux/base_build.sh help
```


***

# Mac OS X

These instructions have been tested with Mac OS X Yosemite, but should work for versions since Mac OS X Lion.

Several environment variables need to be set. `$HOME` is the users home directory. The `$PROJECT_HOME` environment variable is optional and will be used throughout these instructions as the common download directory for each of the repositories. `$ACE_ROOT`, `$MADARA_ROOT`, and `$GAMS_ROOT` are the repositories. `$CORES` is optional and used to parallelize the build jobs. `$LD_LIBRARY_PATH` must include `$ACE_ROOT/lib`, `$MADARA_ROOT/lib`, and `$GAMS_ROOT/lib`. Editing `$PATH` allows running the compiled binaries without specifying the full path to the binary. Run these commands to add these line to your `.bashrc` file and have the environment variables set every time you login. 
```
echo "export PROJECT_HOME=\$HOME/projects" >> ~/.profile
echo "export ACE_ROOT=\$PROJECT_HOME/ace/ACE_wrappers" >> ~/.profile
echo "export MADARA_ROOT=\$PROJECT_HOME/madara" >> ~/.profile
echo "export GAMS_ROOT=\$PROJECT_HOME/gams" >> ~/.profile
echo "export LD_LIBRARY_PATH=\$LD_LIBRARY_PATH:\$ACE_ROOT/lib:\$MADARA_ROOT/lib:\$GAMS_ROOT/lib" >> ~/.profile
echo "export PATH=\$ACE_ROOT/bin:\$MADARA_ROOT/bin:\$GAMS_ROOT/bin:\$PATH" >> ~/.profile
echo "export CORES=4" >> ~/.profile
```

Download the PRO EDU version of V-REP from [Coppelia Robotics](http://www.coppeliarobotics.com/downloads.html). `VREP_ROOT` is required for compiling VREP simulation support. Adjust the path for your own VREP. Run the following command to add this line to your `.profile` file and have the change applied. 
```
echo "export VREP_ROOT=\$HOME/V-REP_PRO_EDU_V3_2_1_Mac" >> ~/.profile
```

The [Oracle JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) is required, preferably 1.8. Follow the instructions from Oracle to install Java. 

JAVA_HOME must be set to JDK install directory. Java and Android builds require `JAVA_HOME`, update for your setup. Add this to your `.profile` file with the following command. 
```
echo "export JAVA_HOME=`/usr/libexec/java_home`" >> ~/.profile
```
Log out and log back in or run `source ~/.profile` to have all environment variable changes applied.

The ACE, MADARA, and GAMS code bases must be acquired. Each of the repositories are in either Subversion or Git. Subversion and Git are part of the XCode command line tools package and can be downloaded through XCode or through Terminal:
```
xcode-select --install
```

Download the repositories:
```
svn checkout svn://svn.dre.vanderbilt.edu/DOC/Middleware/sets-anon/ACE $PROJECT_HOME/ace
git clone git://git.code.sf.net/p/madara/code $PROJECT_HOME/madara
git clone https://github.com/jredmondson/gams $PROJECT_HOME/gams
```

After following these instructions, the following values should be in your `.profile` file, an example is shown below:
```bash
############### ENVIRONMENT VARIABLES. FEEL FREE TO COPY THIS TO YOUR .BASHRC FILE ########################
# We are installing ACE, MADARA, and GAMS to your $HOME directory in a subdir called projects
# Feel free to change PROJECTS_ROOT to point wherever you want these installed
export HOME=/Users/aldukeman   # update this with your actual HOME directory
export PROJECTS_ROOT=$HOME/projects
export ACE_ROOT=$PROJECTS_ROOT/ace/ACE_wrappers
export MADARA_ROOT=$PROJECTS_ROOT/madara
export GAMS_ROOT=$PROJECTS_ROOT/gams

# JAVA_HOME will change depending on your system, make sure to set the correct value.
# If you used the copy and paste instructions above, the Oracle VM and JDK should be installed to the following
export JAVA_HOME=`/usr/libexec/java_home`

export LD_LIBRARY_PATH=$ACE_ROOT/lib:$MADARA_ROOT/lib:$GAMS_ROOT/lib:$LD_LIBRARY_PATH
export PATH=$ACE_ROOT/bin:$MADARA_ROOT/bin:$GAMS_ROOT/bin:$PATH
################ END ENVIRONMENT VARIABLES. Log out and back in for this to take effect
################################################################################################
```

The build scripts are located in `$GAMS_ROOT/scripts/mac`. Each of the files `build_*.sh` files calls `base_build.sh` with the arguments expected. `build_c++.sh` builds the C++ version of GAMS with V-REP support. `build_java.sh` builds the Java and C++ version of the GAMS. The C++ version is required due to extensive use of JNI in the Java JAR. `build_android.sh` builds the Java and C++ version of GAMS using a cross-compiler. Each of the `build_*.sh` scripts can take arguments to add to the ones required for C++ or Java. One of the arguments can be the version of Mac to compile for ("lion", "mountainlion", "mavericks", or "yosemite"). If the version is missing, then the script attempts to auto-detect it. The other arguments are identical to the ones available in `base_build.sh` and are explained in the next paragraph. 

`base_build.sh` can be called directly to compile GAMS. The available options are <mac_version>, `tests`, `vrep`, `java`, and `android`. The `tests` option compiles the test executables. The `vrep` option adds support for VREP. The `java` option additionally compiles the JAR for using GAMS in Java. The `android` option uses a cross-compiler to compile GAMS for Android. <mac_version> is the version of Mac to compile for which to compile GAMS ("lion", "mountainlion", "mavericks", or "yosemite"). If it is not included, then the script attempts to auto-detect it. These scripts have only been tested with OS X Yosemite, but should work for versions as old as OS X Lion. 

***

# Windows with V-REP

## Prequisites

* Perl ([ActiveState](https://www.perl.org/get.html#win32))
* SVN ([TortoiseSVN](http://tortoisesvn.net/downloads.html))
* Git ([TortoiseGit](http://download.tortoisegit.org/tgit/)), which requires [Git for Windows](https://git-scm.com/download/win)
* Oracle JDK ([preferably 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html))

## Notes

We will use %PROJECTS_DIR% to note a root directory for installing ACE, MADARA, and GAMS softwares into. This is for simplifying the explanation, and you can change the %PROJECTS_DIR% pointer to anywhere you like. In fact, you can download each wherever you want, as long as you update ACE_ROOT, MADARA_ROOT, and GAMS_ROOT environment variables appropriately.

Please check your Java installation and update the export JAVA_HOME to the location of your Sun/Oracle JDK. Do not use OpenJDK, especially with Android.

## Download ACE, MADARA, GAMS, V-REP

Create three directories inside of %PROJECTS_DIR%: ace, madara, and gams. Right click on each of them and use TortoiseSVN and TortoiseGit to checkout or clone the appropriate repos to the target directories.

* ACE: TortoiseSVN Checkout svn://svn.dre.vanderbilt.edu/DOC/Middleware/sets-anon/ACE
* MADARA: TortoiseGit Clone git://git.code.sf.net/p/madara/code (note that TortoiseGit will try to create a code directory by default. You can force it to not create the code directory by deleting that directory from the TortoiseGit window that comes up when you clone).
* GAMS: TortoiseGit Clone https://github.com/jredmondson/gams.git (note that TortoiseGit will try to create a gams directory by default. You can force it to not create the gams directory by deleting that directory from the TortoiseGit window that comes up when you clone).
* VREP: Download VREP from http://www.coppeliarobotics.com/downloads.html.

## Set Environment Variables

You're going to want to set a few environment variables in order to refer to ACE, MADARA, and GAMS in your installation. Most of them are required for your installation and programs to function correctly.

On Windows, to change environment variables, you need to do the following. First, click your Start Menu, right click on "Computer", and then right click "Properties". This is shown in the image below.

![Click Properties from your Computer](http://i.imgur.com/fXDJVpP.png)

Click the "Environment Variables" button, and then set your environment variables in the User section. You can set them in the System section if you want other users to be able to develop GAMS applications. Here are the variables you need to setup.

* ACE_ROOT needs to be set to inside the ACE_wrappers directory where you downloaded ACE to (e.g., %PROJECTS_DIR%\ace\ACE_wrappers)
* MADARA_ROOT needs to be set to the directory MADARA is downloaded to (e.g., %PROJECTS_DIR%\madara)
* GAMS_ROOT needs to be set to the directory GAMS is downloaded to (e.g., %PROJECTS_DIR%\gams)
* PATH will need to have %ACE_ROOT%\lib;%ACE_ROOT%\bin;%MADARA_ROOT%\lib;%GAMS_ROOT%\lib added to it either in User or System
* VREP_ROOT needs to be set to the directory where you can see the vrep executable

And this is what the resulting Environment Variables dialog might look like:

![Example Environment Variables setup](http://i.imgur.com/574VCbg.png)

**IMPORTANT**: the ACE_ROOT, MADARA_ROOT, and GAMS_ROOT should point to locations that have "lib" directories inside of them. If you do not see a "lib" directory inside of %ACE_ROOT%, %MADARA_ROOT%, or %GAMS_ROOT%, adjust your environment variables to the locations that do have that directory inside of them.

Do remember that if you are including VREP support, then VREP_ROOT will also need to be set appropriately.

----

## WINDOWS BUILD SCRIPTS

You can either generate the ACE, MADARA and GAMS projects by hand and compile them, or you can use the provided build scripts in the GAMS repo. Either should work, though the former requires more manual effort. If you would like to do things by hand, go to [Generate Visual Studio Projects](#generate-visual-studio-projects). If you would like to use the scripts, continue reading.

### WINDOWS BUILD SCRIPTS: Prerequisite Downloads

* ACE: TortoiseSVN Checkout svn://svn.dre.vanderbilt.edu/DOC/Middleware/sets-anon/ACE
* MADARA: TortoiseGit Clone git://git.code.sf.net/p/madara/code (note that TortoiseGit will try to create a code directory by default. You can force it to not create the code directory by deleting that directory from the TortoiseGit window that comes up when you clone).
* GAMS: TortoiseGit Clone https://github.com/jredmondson/gams.git (note that TortoiseGit will try to create a gams directory by default. You can force it to not create the gams directory by deleting that directory from the TortoiseGit window that comes up when you clone).
* VREP: Download VREP from http://www.coppeliarobotics.com/downloads.html.

### WINDOWS BUILD SCRIPTS: Environment Variables

* ACE_ROOT needs to be set to inside the ACE_wrappers directory where you downloaded ACE to (e.g., %PROJECTS_DIR%\ace\ACE_wrappers)
* MADARA_ROOT needs to be set to the directory MADARA is downloaded to (e.g., %PROJECTS_DIR%\madara)
* GAMS_ROOT needs to be set to the directory GAMS is downloaded to (e.g., %PROJECTS_DIR%\gams)
* PATH will need to have %ACE_ROOT%\lib;%ACE_ROOT%\bin;%MADARA_ROOT%\lib;%GAMS_ROOT%\lib added to it either in User or System
* VREP_ROOT needs to be set to the directory where you can see the vrep executable

### WINDOWS BUILD SCRIPTS: How to run the scripts

Open a Visual Studio developer command prompt by going to Start->All programs->Visual Studio 20XX->Visual Studio Tools->Developer Command Prompt. Once there, build the project using any of the following (assuming you have set environment variables and downloaded the repositories to their appropriate directories).

### WINDOWS BUILD SCRIPTS: Default GAMS build

```bash
%GAMS_ROOT%\scripts\windows\build_c++.bat tests
```

The `build_c++.bat` script is itself an alias to a specific argument list call of `base_build.bat`. Specifically, `build_c++.bat` does the following:

```bash
%GAMS_ROOT%\scripts\windows\base_build.bat ace madara gams vrep vrep-config
```

So, by passing in tests to build_c++.bat, we are essentially appending the option to the list of arguments to base_build.bat. tests asks the build system to also compile the GAMS and MADARA tests. If we had only specified building GAMS and tests, then the system would have only built the GAMS tests.

### BUILD SCRIPTS: Java and other options

To build Java support, you can pass java on the command line. To build tests and tutorials, simply provide those as options. For instance, to do all of the above along with ACE, VREP, MADARA and GAMS, you can call the following with the `build_c++.bat` script.

```bash
%GAMS_ROOT%\scripts\windows\build_c++.bat java tests tutorials
```

### WINDOWS BUILD SCRIPTS: Rebuilding GAMS after Updates

The scripts allow you to selectively build what has been updated. You can call the scripts exactly as you did during the initial install to rebuild everything from scratch. However, you can also selectively rebuild layers of the GAMS stack.

If MADARA has been updated, then you will still need to build GAMS because GAMS depends on MADARA and something in the interface may have changed. The nice thing is that you wouldn't have to rebuild ACE. Here is how you could tell the build system to only build MADARA and GAMS with VREP and no tests or tutorials.

```bash
%GAMS_ROOT%\scripts\windows\base_build.bat madara gams vrep
```

If you only need to rebuild GAMS and VREP (i.e., MADARA has not been updated), then you can do the following:

```bash
%GAMS_ROOT%\scripts\windows\base_build.bat gams vrep
```


----

The following section is for generating Windows Visual Studio projects by hand and compiling them through the IDE.

## Generate Visual Studio Projects

Open a terminal window by clicking your Start button and typing "cmd". This should bring up a terminal. Once inside the terminal, do the following. Keep in mind that vc12 is for Visual Studio 2012, vc10 is for Visual Studio 2010, etc.

```bash

cd %ACE_ROOT%\ace
echo #include "ace/config-win32.h" > config.h
%ACE_ROOT%\bin\mwc.pl -type vc12 ace.mwc

cd %MADARA_ROOT%
%ACE_ROOT%\bin\mwc.pl -type vc12 -features java=1 MADARA.mwc

cd %GAMS_ROOT%
%ACE_ROOT%\bin\mwc.pl -type vc12 -features java=1,vrep=0 gams.mwc
```

## Open the Visual Studio solutions and compile them

Compile the Visual Studio solutions in the following order:

1. %ACE_ROOT%\ace\ace.sln
2. %MADARA_ROOT%\MADARA.sln
3. %GAMS_ROOT%\gams.sln

***

# Windows automated installer

This type of installation is typically not recommended but marginally supported (and very behind in version). We have uploaded a Windows Nullsoft installer for GAMS, MADARA and ACE installation with Visual Studio 2013 and VREP 3.3.1 linkage. You can find the installer here:

[GAMS 1.0.0 Installer for Visual Studio 2013](https://github.com/jredmondson/gams/blob/installers/gams_1.0.0_installer.exe?raw=true)

In general, if you are a robotics systems developer and you would like to use GAMS on your Windows host environment, it is far more recommended that you use the build scripts from the section of the Wiki above.