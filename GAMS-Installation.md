# Introduction

We do not currently have an automated build system for GAMS packaging, but we do try to make the build process as seamless and easy as possible. The current method for installing GAMS on your system is via build systems. To find out about the installation process for your operating system and build system, please see the sections below.

***

# Contents

[Linux](#linux)

[Mac OS X](#mac-os-x)

[Windows](#windows-with-java-without-v-rep)

***

# Linux

Several environment variables must be set and are used throughout these instructions. MADARA_ROOT and GAMS_ROOT must be set to the root of their respective repositories. ACE_ROOT must be set to the ACE_wrappers subdirectory of the ACE repository. The CORES environment variable is optional and is used for running multiple build jobs and should be set to the number of logical cores available. 

`$LD_LIBRARY_PATH` must include `$ACE_ROOT/lib`, `$MADARA_ROOT/lib`, and `$GAMS_ROOT/lib`. Set this in a login file (e.g., `.profile`) to have it automatically set:
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$ACE_ROOT/lib:$MADARA_ROOT/lib:$GAMS_ROOT/lib
```

Each of the repositories are in either Subversion or Git. These can be installed through your favorite package manager (e.g., `apt-get install subversion git-core`). 

[Linux without V-REP](#linux-without-v-rep)

[Linux with V-REP](#linux-with-v-rep)

[Linux with Java, without V-REP](#linux-with-java-without-v-rep)

---

## Linux without V-REP

Download ACE, MADARA, and GAMS using subversion and git
```
svn checkout svn://svn.dre.vanderbilt.edu/DOC/Middleware/sets-anon/ACE ace
git clone git://git.code.sf.net/p/madara/code madara
git clone https://github.com/jredmondson/gams.git gams
```

Set platform specific information for ACE
```
cd $ACE_ROOT/ace
echo "#include \"ace/config-linux.h\"" > config.h
cd $ACE_ROOT/include/makeinclude
echo "include \$(ACE_ROOT)/include/makeinclude/platform_linux.GNU" > platform_macros.GNU
```

Navigate to $ACE_ROOT and compile ACE
```
cd $ACE_ROOT
$ACE_ROOT/bin/mwc.pl -type gnuace ACE.mwc
make -j $CORES
```

Compile MADARA:
```
cd $MADARA_ROOT
$ACE_ROOT/bin/mwc.pl -type gnuace MADARA.mwc
make tests=0 -j $CORES
```

Compile GAMS:
```
cd $GAMS_ROOT
ACE_ROOT/bin/mwc.pl -type gnuace gams.mwc
make -j $CORES
```

This process (excluding the downloading) is scripted in `$GAMS_ROOT/scripts/linux/build_linux.sh`. 

***

## Linux with V-REP

Download ACE, MADARA, and GAMS using subversion and git. Download the PRO EDU version of V-REP from [Coppelia Robotics](http://www.coppeliarobotics.com/downloads.html). VREP_ROOT must be set to the directory with `vrep.sh`. 
```
svn checkout svn://svn.dre.vanderbilt.edu/DOC/Middleware/sets-anon/ACE ace
git clone git://git.code.sf.net/p/madara/code madara
git clone https://github.com/jredmondson/gams.git gams
```

Set platform specific information for ACE
```
cd $ACE_ROOT/ace
echo "#include \"ace/config-linux.h\"" > config.h
cd $ACE_ROOT/include/makeinclude
echo "include \$(ACE_ROOT)/include/makeinclude/platform_linux.GNU" > platform_macros.GNU
```

Compile ACE
```
cd $ACE_ROOT
$ACE_ROOT/bin/mwc.pl -type gnuace ACE.mwc
make -j $CORES
```

Compile MADARA:
```
cd $MADARA_ROOT
$ACE_ROOT/bin/mwc.pl -type gnuace MADARA.mwc
make tests=0 -j $CORES
```

Compile GAMS:
```
cd $GAMS_ROOT
ACE_ROOT/bin/mwc.pl -type gnuace gams.mwc
make vrep=1 -j $CORES
```

When running multiple build jobs and compiling with V-REP, a missing file error sometimes occurs with the `extApi.c` file for V-REP. To fix this, run the GAMS compilation with a single thread:
```
make vrep=1
```

This process (excluding the downloading and possible rebuilding) is scripted in `$GAMS_ROOT/scripts/linux/build_linux.sh` by running it with the `vrep` argument:
```
$GAMS_ROOT/scripts/linux/build_linux.sh vrep
```

***

## Linux with Java, without V-REP

The [Oracle JDK](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html) is required, preferably 1.8. JAVA_HOME must be set to JDK install directory

Download ACE, MADARA, and GAMS using subversion and git.

You should use the Oracle JDK for version 8. For Ubuntu, here are the instructions:
http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html

Copy and paste the following into a terminal. You can move the export statements into your .bashrc file and type ". ~/.bashrc" to reload the file, if you like. This assumes 4 cores. If you have less or more than this, you can change the CORES variable accordingly. All it's basically doing is causing make to create $CORES jobs to run the build process in parallel (which will be faster on multiple cores). Also, this will install everything in the $HOME directory. If you would like to install somewhere else, change all instances of $HOME to a variable that represents your target directory. Be careful to specify the correct location of your Java Development Kit (JDK) installation. After installation of the Madara library, you must add $MADARA_ROOT/port/java/lib/MadaraJNI.jar to your java project's build path

```bash
############### ENVIRONMENT VARIABLES. FEEL FREE TO COPY THIS TO YOUR .BASHRC FILE ########################
# We're installing ACE, MADARA, and GAMS to your $HOME directory in a subdir called projects
# Feel free to change PROJECTS_ROOT to point wherever you want these installed
export PROJECTS_ROOT=$HOME/projects
export ACE_ROOT=$PROJECTS_ROOT/ace/ACE_wrappers
export MADARA_ROOT=$PROJECTS_ROOT/madara
export GAMS_ROOT=$PROJECTS_ROOT/gams

# JAVA_HOME will change depending on your system, make sure to set the correct value.
# If you used the copy and paste instructions above, the Oracle VM and JDK should be installed to the following
export JAVA_HOME=/usr/lib/jvm/java-8-oracle

export LD_LIBRARY_PATH=$ACE_ROOT/lib:$MADARA_ROOT/lib:$GAMS_ROOT/lib:$LD_LIBRARY_PATH
export PATH=$ACE_ROOT/bin:$MADARA_ROOT/bin:$GAMS_ROOT/bin:$PATH
################ END ENVIRONMENT VARIABLES. If you have included these in .bashrc, make sure you re-source the
################ .bashrc by either logging out and back in or using "source .bashrc" or ". .bashrc"
################################################################################################


# Make the ace and madara directories in $HOME
mkdir -p $PROJECTS_ROOT
cd $PROJECTS_ROOT

#ACE

svn co svn://svn.dre.vanderbilt.edu/DOC/Middleware/sets-anon/ACE ace
cd $ACE_ROOT/ace
echo "#include \"ace/config-linux.h\"" > config.h
cd $ACE_ROOT/include/makeinclude
echo "include \$(ACE_ROOT)/include/makeinclude/platform_linux.GNU" > platform_macros.GNU
cd $ACE_ROOT/ace
$ACE_ROOT/bin/mwc.pl -type gnuace ace.mwc
make

#MADARA

cd $PROJECTS_ROOT
git clone git://git.code.sf.net/p/madara/code madara
cd $MADARA_ROOT
$ACE_ROOT/bin/mwc.pl -type gnuace -features java=1 MADARA.mwc
make java=1 tests=1

#GAMS
cd $PROJECTS_ROOT
git clone https://github.com/jredmondson/gams.git gams
cd $GAMS_ROOT
$ACE_ROOT/bin/mwc.pl -type gnuace -features java=1 gams.mwc
make java=1 tests=1


```

This process (excluding the downloading) is scripted in `$GAMS_ROOT/scripts/linux/build_linux_java.sh`.

***

# Mac OS X

These instructions have been tested with Mac OS X 10.10.3, but should work for some recent versions as well. 

Several environment variables must be set and are used throughout these instructions. MADARA_ROOT and GAMS_ROOT must be set to the root of their respective repositories. ACE_ROOT must be set to the ACE_wrappers subdirectory of the ACE repository. The CORES environment variable is optional and is used for running multiple build jobs and should be set to the number of logical cores available. 

`$DYLD_LIBRARY_PATH` must include `$ACE_ROOT/lib`, `$MADARA_ROOT/lib`, and `$GAMS_ROOT/lib`. Set this in a login file (e.g., `.profile`) to have it automatically set:
```
export DYLD_LIBRARY_PATH=$LD_LIBRARY_PATH:$ACE_ROOT/lib:$MADARA_ROOT/lib:$GAMS_ROOT/lib
```

Each of the repositories are in either Subversion or Git. The command line tools for Mac OS X can be installed through XCode. They can also be installed without XCode by downloading them from the [Apple Developer Portal](https://developer.apple.com/downloads/index.action). This requires setting up a free account. 

## Prerequisites

* Subversion
* Git

## Instructions

Download ACE, MADARA, and GAMS using subversion and git. Download the PRO EDU version of V-REP from [Coppelia Robotics](http://www.coppeliarobotics.com/downloads.html). VREP_ROOT must be set to the directory with `vrep.sh`. 
```
svn checkout svn://svn.dre.vanderbilt.edu/DOC/Middleware/sets-anon/ACE ace
git clone git://git.code.sf.net/p/madara/code madara
git clone https://github.com/jredmondson/gams.git gams
```

Set platform specific information for ACE. Replace `<os>` with your specific OS (e.g., `config-macosx-yosemite.h` and `platform_macosx_yosemite.GNU`). 
```
cd $ACE_ROOT/ace
echo "#include \"ace/config-macosx-<os>.h\"" > config.h
cd $ACE_ROOT/include/makeinclude
echo "include \$(ACE_ROOT)/include/makeinclude/platform_macosx_<os>.GNU" > platform_macros.GNU
```

Compile ACE. When running `make`, there will be many warnings about deprecation in `semaphore.h`; this is expected. 
```
cd $ACE_ROOT
$ACE_ROOT/bin/mwc.pl -type make ACE.mwc
make -j $CORES
```

Compile MADARA. Expect deprecated warnings again. 
```
cd $MADARA_ROOT
$ACE_ROOT/bin/mwc.pl -type make MADARA.mwc
make tests=0 -j $CORES
```

Compile GAMS with V-REP support. Expect deprecated warnings again. 
```
cd $GAMS_ROOT
$ACE_ROOT/bin/mwc.pl -type make gams.mwc
make vrep=1 -j $CORES
```

When running multiple build jobs and compiling with V-REP, a missing file error sometimes occurs with the `extApi.c` file for V-REP. To fix this, run the GAMS compilation with a single thread:
```
make vrep=1
```

This process (excluding the downloading and possible rebuilding) is scripted in `$GAMS_ROOT/scripts/mac/build_mac_yosemite.sh` by running it with the `vrep` argument:
```
$GAMS_ROOT/scripts/mac/build_mac_yosemite.sh vrep
```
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