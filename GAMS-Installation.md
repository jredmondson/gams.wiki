# Introduction

We do not currently have an automated build system for GAMS packaging, but we do try to make the build process as seamless and easy as possible. The current method for installing GAMS on your system is via build systems. To find out about the installation process for your operating system and build system, please see the sections below.

***

# Contents

[Linux](#linux)

[Mac OS X](#mac-os-x)

[Windows](#windows-with-java-without-v-rep)

***

# Linux

These instructions have been tested with XUbuntu 14.04, but should work for all Debian-based Linux variants and most others. Commands that should be entered into a terminal are split out. 

The necessary compilers and build tools can be found in the `build-essential` package:
```
sudo apt-get install build-essential
```

The ACE, MADARA, and GAMS code bases must be acquired. Each of the repositories are in either Subversion or Git. These can be installed through your package manager. On Ubuntu this would be apt. Get the necessary packages by running this command:
```
sudo apt-get install subversion git-core
```
Enter your password when prompted and confirm the install. 

Several environment variables need to be set. `$HOME` is the users home directory. The `$PROJECT_HOME` environment variable is optional and will be used throughout these instructions as the common download directory for each of the repositories. `$ACE_ROOT`, `$MADARA_ROOT`, and `$GAMS_ROOT` are the repositories. `$CORES` is optional and used to parallelize the build jobs. `$LD_LIBRARY_PATH` must include `$ACE_ROOT/lib`, `$MADARA_ROOT/lib`, and `$GAMS_ROOT/lib`. Editing `$PATH` allows running the compiled binaries without specifying the full path to the binary. Run these commands to add these line to your `.bashrc` file and have the environment variables set every time you login. Log out and log back in or run `source ~/.bashrc` to have these changes applied.
```
echo "export PROJECT_HOME=\$HOME/projects" >> ~/.bashrc
echo "export ACE_ROOT=\$PROJECT_HOME/ace/ACE_wrappers" >> ~/.bashrc
echo "export MADARA_ROOT=\$PROJECT_HOME/madara" >> ~/.bashrc
echo "export GAMS_ROOT=\$PROJECT_HOME/gams" >> ~/.bashrc
echo "export LD_LIBRARY_PATH=\$LD_LIBRARY_PATH:\$ACE_ROOT/lib:\$MADARA_ROOT/lib:\$GAMS_ROOT/lib" >> ~/.bashrc
echo "export PATH=\$ACE_ROOT/bin:\$MADARA_ROOT/bin:\$GAMS_ROOT/bin:\$PATH" >> ~/.bashrc
echo "export CORES=4" >> ~/.bashrc

# ANDROID ONLY
echo "export LOCAL_CROSS_PREFIX=\$HOME/bin/arm_tools/bin/android-linux-armeabi-" >> ~/.bashrc
echo "export SYSROOT=\$HOME/bin/arm_tools/sysroot" >> ~/.bashrc
```

Download the repositories using subversion and git. 
```
svn checkout svn://svn.dre.vanderbilt.edu/DOC/Middleware/sets-anon/ACE $PROJECT_HOME/ace
git clone git://git.code.sf.net/p/madara/code $PROJECT_HOME/madara
git clone https://github.com/jredmondson/gams $PROJECT_HOME/gams
```

Download the PRO EDU version of V-REP from [Coppelia Robotics](http://www.coppeliarobotics.com/downloads.html). `VREP_ROOT` is required for compiling VREP simulation support. Adjust the path for your own VREP. Run the following command to add this line to your `.bashrc` file and have the change applied. 
```
echo "export VREP_ROOT=\$HOME/bin/V-REP_PRO_EDU_V3_2_0_rev6_64_Linux" >> ~/.bashrc
```

The [Oracle JDK](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html) is required for Java support, preferably 1.8. JAVA_HOME must be set to JDK install directory. Java and Android builds require `JAVA_HOME`. Adjust the path for your setup. Run the following command to add this to your `.bashrc` file. 
```
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
echo "export JAVA_HOME=/usr/lib/jvm/java-8-oracle" >> ~/.bashrc
```

Android builds require a cross compiler. Adjust for your desired compiler. Run the following command to add this to your `.bashrc` file.
```
echo "export LOCAL_CROSS_PREFIX=arm-linux-androideabi-" >> ~/.bashrc
```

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
export JAVA_HOME=/usr/lib/jvm/java-8-oracle

# Cross compiler for Android
export LOCAL_CROSS_PREFIX=$HOME/bin/android_arm_tools/arm-linux-androideabi-

################ END ENVIRONMENT VARIABLES. If you have included these in .bashrc, make sure you re-source the
################ .bashrc by either logging out and back in or using "source ~/.bashrc" or ". ~/.bashrc"
################################################################################################
```

The build scripts are located in `$GAMS_ROOT/scripts/linux`. Each of the files `build_*.sh` files calls `base_build.sh` with the expected arguments already filled in. `build_c++.sh` builds the C++ version of GAMS with V-REP support. `build_java.sh` builds the Java and C++ version of the GAMS. The C++ version is required due to extensive use of JNI in the Java JAR. `build_android.sh` builds the Java and C++ version of GAMS using a cross-compiler. 

`base_build.sh` can be called directly to compile GAMS. The available options are `tests`, `vrep`, `ros`, `java`, and `android`. The `tests` option compiles the test executables. The `vrep` option adds support for VREP. The `ros` option adds the ROS platforms to the library. The `java` option additionally compiles the JAR for using GAMS in Java. The `android` option uses the cross-compiler specified in `$LOCAL_CROSS_PREFIX` to compile GAMS for Android. 

***

# Mac OS X

These instructions have been tested with Mac OS X Yosemite, but should work for versions since Mac OS X Lion.

The ACE, MADARA, and GAMS code bases must be acquired. Each of the repositories are in either Subversion or Git. Subversion and Git are part of the XCode command line tools package and can be downloaded through XCode or on the command line with `xcode-select --install`. Download the repositories:

```
svn checkout svn://svn.dre.vanderbilt.edu/DOC/Middleware/sets-anon/ACE $HOME/ace
git clone git://git.code.sf.net/p/madara/code $HOME/madara
git clone https://github.com/jredmondson/gams.git $HOME/gams
```

Several environment variables must be set and are used throughout these instructions. MADARA_ROOT and GAMS_ROOT must be set to the root of their respective repositories. ACE_ROOT must be set to the ACE_wrappers subdirectory of the ACE repository. The CORES environment variable is optional and is used for running multiple build jobs and should be set to the number of logical cores available. Set these (and other environment variables) in a login file (e.g., `.profile`) to have them automatically set:

```
export CORES=4    # set this to the desired number of logical cores
export MADARA_ROOT=$HOME/madara
export GAMS_ROOT=$HOME/gams
export ACE_ROOT=$HOME/ace/ACE_wrappers
```

Download the PRO EDU version of V-REP from [Coppelia Robotics](http://www.coppeliarobotics.com/downloads.html). `VREP_ROOT` is required for compiling VREP simulation support, update for your VREP version. Add this to your `.profile` file.
```
export VREP_ROOT=$HOME/V-REP_PRO_EDU_V3_2_1_Mac
```

The [Oracle JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) is required, preferably 1.8. JAVA_HOME must be set to JDK install directory. Java and Android builds require `JAVA_HOME`, update for your setup. Add this to your `.profile` file.
```
export JAVA_HOME=`/usr/libexec/java_home`
```

Android builds require a cross compiler, update for your desired compiler. Add this to your `.profile` file.
```
export LOCAL_CROSS_PREFIX=arm-linux-androideabi-
```

`$DYLD_LIBRARY_PATH` must include `$ACE_ROOT/lib`, `$MADARA_ROOT/lib`, and `$GAMS_ROOT/lib`. Add this to your `.profile` file.
```
export DYLD_LIBRARY_PATH=$LD_LIBRARY_PATH:$ACE_ROOT/lib:$MADARA_ROOT/lib:$GAMS_ROOT/lib
```

Here is an example `.profile` file addendum. Make special note of the HOME variable.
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

export DYLD_LIBRARY_PATH=$ACE_ROOT/lib:$MADARA_ROOT/lib:$GAMS_ROOT/lib:$LD_LIBRARY_PATH
export PATH=$ACE_ROOT/bin:$MADARA_ROOT/bin:$GAMS_ROOT/bin:$PATH
################ END ENVIRONMENT VARIABLES. Log out and back in for this to take effect
################################################################################################
```

The build scripts are located in `$GAMS_ROOT/scripts/mac`. Each of the files `build_*.sh` files calls `base_build.sh` with the arguments expected. `build_c++.sh` builds the C++ version of GAMS with V-REP support. `build_java.sh` builds the Java and C++ version of the GAMS. The C++ version is required due to extensive use of JNI in the Java JAR. `build_android.sh` builds the Java and C++ version of GAMS using a cross-compiler. Each of the `build_*.sh` scripts can take one argument, the Mac version to build ("lion", "mountainlion", "mavericks", or "yosemite"). If the version is missing, then the script attempts to auto-detect it. 

`base_build.sh` can be called directly to compile GAMS. The available options are <mac_version>, `tests`, `vrep`, `java`, and `android`. The `tests` option compiles the test executables. The `vrep` option adds support for VREP. The `java` option additionally compiles the JAR for using GAMS in Java. The `android` option uses a cross-compiler to compile GAMS for Android. <mac_version> is the version of Mac to compile for which to compile GAMS ("lion", "mountainlion", "mavericks", or "yosemite"). If it is not included, then the script attempts to auto-detect it. These scripts have only been tested with OS X Yosemite. 

***

# Windows with Java, without V-REP

## Prequisites

* Perl ([ActiveState](https://www.perl.org/get.html#win32))
* SVN ([TortoiseSVN](http://tortoisesvn.net/downloads.html))
* Git ([TortoiseGit](http://download.tortoisegit.org/tgit/))
* Oracle JDK ([preferably 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html))

## Notes

We will use %PROJECTS_DIR% to note a root directory for installing ACE, MADARA, and GAMS softwares into. This is for simplifying the explanation, and you can change the %PROJECTS_DIR% pointer to anywhere you like. In fact, you can download each wherever you want, as long as you update ACE_ROOT, MADARA_ROOT, and GAMS_ROOT environment variables appropriately.

Please check your Java installation and update the export JAVA_HOME to the location of your Sun/Oracle JDK. Do not use OpenJDK, especially with Android.

## Download ACE, MADARA, GAMS

Create three directories inside of %PROJECTS_DIR%: ace, madara, and gams. Right click on each of them and use TortoiseSVN and TortoiseGit to checkout or clone the appropriate repos to the target directories.

* ACE: TortoiseSVN Checkout svn://svn.dre.vanderbilt.edu/DOC/Middleware/sets-anon/ACE
* MADARA: TortoiseGit Clone git://git.code.sf.net/p/madara/code (note that TortoiseGit will try to create a code directory by default. You can force it to not create the code directory by deleting that directory from the TortoiseGit window that comes up when you clone).
* GAMS: TortoiseGit Clone https://github.com/jredmondson/gams.git (note that TortoiseGit will try to create a gams directory by default. You can force it to not create the gams directory by deleting that directory from the TortoiseGit window that comes up when you clone).

## Set Environment Variables

You're going to want to set a few environment variables in order to refer to ACE, MADARA, and GAMS in your installation. Most of them are required for your installation and programs to function correctly.

On Windows, to change environment variables, you need to do the following. First, click your Start Menu, right click on "Computer", and then right click "Properties". This is shown in the image below.

![Click Properties from your Computer](http://i.imgur.com/fXDJVpP.png)

Click the "Environment Variables" button, and then set your environment variables in the User section. You can set them in the System section if you want other users to be able to develop GAMS applications. Here are the variables you need to setup.

* ACE_ROOT needs to be set to inside the ACE_wrappers directory where you downloaded ACE to (e.g., %PROJECTS_DIR%\ace\ACE_wrappers)
* MADARA_ROOT needs to be set to the directory MADARA is downloaded to (e.g., %PROJECTS_DIR%\madara)
* GAMS_ROOT needs to be set to the directory GAMS is downloaded to (e.g., %PROJECTS_DIR%\gams)
* PATH will need to have %ACE_ROOT%\lib;%ACE_ROOT%\bin;%MADARA_ROOT%\lib;%GAMS_ROOT%\lib added to it either in User or System

And this is what the resulting Environment Variables dialog might look like:

![Example Environment Variables setup](http://i.imgur.com/574VCbg.png)

**IMPORTANT**: the ACE_ROOT, MADARA_ROOT, and GAMS_ROOT should point to locations that have "lib" directories inside of them. If you do not see a "lib" directory inside of %ACE_ROOT%, %MADARA_ROOT%, or %GAMS_ROOT%, adjust your environment variables to the locations that do have that directory inside of them.


## Generate Visual Studio Projects

Open a terminal window by clicking your Start button and typing "cmd". This should bring up a terminal. Once inside the terminal, do the following. Keep in mind that vc12 is for Visual Studio 2012, vc10 is for Visual Studio 2010, etc.

```bash

cd %ACE_ROOT%\ace
echo "#include \"ace/config-win32.h\"" > config.h
%ACE_ROOT%\bin\mwc.pl -type vc12 ace.mwc

cd %MADARA_ROOT%
%ACE_ROOT%\bin\mwc.pl -type vc12 -features java=1 MADARA.mwc

cd %GAMS_ROOT%
%ACE_ROOT%\bin\mwc.pl -type vc12 -features java=1,vrep=0 MADARA.mwc
```

## Open the Visual Studio solutions and compile them

Compile the Visual Studio solutions in the following order:

1. %ACE_ROOT%\ace\ace.sln
2. %MADARA_ROOT%\MADARA.sln
3. %GAMS_ROOT%\gams.sln
