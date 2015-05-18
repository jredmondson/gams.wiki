# Introduction

We do not currently have an automated build system for GAMS packaging, but we do try to make the build process as seamless and easy as possible. The current method for installing GAMS on your system is via build systems. To find out about the installation process for your operating system and build system, please see the sections below.

## Notes

To simplify, we will assume you want GAMS, MADARA and ACE installed inside of a projects directory in your $HOME directory. We call this location PROJECTS_HOME, but you can install them anywhere you want. None of these projects have interdependencies that rely on relative position in a directory structure (in other words, put these wherever you want, as long as the ACE_ROOT, MADARA_ROOT, and GAMS_ROOT environment variables are updated to where the installations are.

The following can be copied and pasted if you want to install everything inside of your $HOME/projects directory. Please check your Java installation and update the export JAVA_HOME to the location of your Sun/Oracle JDK. Do not use OpenJDK, especially with Android.

Also, we use $CORES to signify the number of threads you would like to build with. **For fastest build, set $CORES to the number of cores or hyperthreads available on your machine**.

***

# Contents

[Linux without V-REP](#linux-without-v-rep)

[Linux with V-REP](#linux-with-v-rep)

[Linux with Java, without V-REP](#linux-with-java-without-v-rep)

[Windows with Java, without V-REP](#windows-with-java-without-v-rep)

***

# Linux without V-REP

## Prequisites

* Perl
* SVN
* Git

## Notes

To simplify, we will assume you want GAMS, MADARA and ACE installed inside of a projects directory in your $HOME directory. We call this location PROJECTS_HOME, but you can install them anywhere you want. None of these projects have interdependencies that rely on relative position in a directory structure (in other words, put these wherever you want, as long as ACE_ROOT, MADARA_ROOT, and GAMS_ROOT are updated to where the installations are.

The following can be copied and pasted if you want to install everything inside of your $HOME/projects directory. Please check your Java installation and update the export JAVA_HOME to the location of your Sun/Oracle JDK. Do not use OpenJDK, especially with Android.

Also, we use $CORES to signify the number of threads you would like to build with. **For fastest build, set $CORES to the number of cores or hyperthreads available on your machine**.

## Instructions

```bash
export CORES=4
export PROJECTS_HOME=$HOME/projects

mkdir $PROJECTS_HOME

export ACE_ROOT=$PROJECTS_HOME/ace/ACE_wrappers
export MADARA_ROOT=$PROJECTS_HOME/madara
export GAMS_ROOT=$PROJECTS_HOME/gams
export LD_LIBRARY_PATH=$ACE_ROOT/lib:$MADARA_ROOT/lib:$GAMS_ROOT/lib:$LD_LIBRARY_PATH

#Make the ace, madara, and gams directories in $PROJECTS_HOME
cd $PROJECTS_HOME

#ACE

svn co svn://svn.dre.vanderbilt.edu/DOC/Middleware/sets-anon/ACE ace
cd $ACE_ROOT/ace
echo "#include \"ace/config-linux.h\"" > config.h
cd $ACE_ROOT/include/makeinclude
echo "include \$(ACE_ROOT)/include/makeinclude/platform_linux.GNU" > platform_macros.GNU
cd $ACE_ROOT/ace
$ACE_ROOT/bin/mwc.pl -type gnuace ace.mwc
make -j $CORES

#MADARA
cd $PROJECTS_HOME

git clone git://git.code.sf.net/p/madara/code madara
cd $MADARA_ROOT
$ACE_ROOT/bin/mwc.pl -type gnuace -features tests=0 MADARA.mwc
make tests=0 -j $CORES

#GAMS
cd $PROJECTS_HOME

git clone https://github.com/jredmondson/gams.git gams
cd $GAMS_ROOT
$ACE_ROOT/bin/mwc.pl -type gnuace -features java=0,vrep=0 gams.mwc
make tests=1 -j $CORES

```
***

# Linux with V-REP

  1. Follow the instructions for Linux without V-REP up to the GAMS instructions. 
  2. V-REP can be downloaded from [Coppelia Robotics](http://www.coppeliarobotics.com/downloads.html)
  3. Install V-REP anywhere and set $VREP_ROOT to the install directory
  4. Clone the GAMS repository from https://github.com/jredmondson/gams.git (`git clone https://github.com/jredmondson/gams.git gams`)
  5. Navigate to $GAMS_ROOT in a terminal
  6. Run MWC with the vrep feature activated (`$ACE_ROOT/bin/mwc.pl -type gnuace -features vrep=1 gams.mwc`)
  7. Compile GAMS (`make tests=1 vrep=1 -j $CORES`)

When running multiple build jobs and compiling with V-REP, a missing file error can occur with the extApi.c file for V-REP. Rerun step 7, leaving off `-j $CORES`. 

***

# Linux with Java, without V-REP

## Prequisites

* Perl
* SVN
* Git
* [Oracle JDK](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html), preferably 1.8

## Notes

To simplify, we will assume you want GAMS, MADARA and ACE installed inside of a projects directory in your $HOME directory. We call this location PROJECTS_HOME, but you can install them anywhere you want. None of these projects have interdependencies that rely on relative position in a directory structure (in other words, put these wherever you want, as long as ACE_ROOT, MADARA_ROOT, and GAMS_ROOT are updated to where the installations are.

The following can be copied and pasted if you want to install everything inside of your $HOME/projects directory. Please check your Java installation and update the export JAVA_HOME to the location of your Sun/Oracle JDK. Do not use OpenJDK, especially with Android.

Also, we use $CORES to signify the number of threads you would like to build with. **For fastest build, set $CORES to the number of cores or hyperthreads available on your machine**.

## Instructions

```bash
export CORES=4
export PROJECTS_HOME=$HOME/projects

mkdir $PROJECTS_HOME

export ACE_ROOT=$PROJECTS_HOME/ace/ACE_wrappers
export MADARA_ROOT=$PROJECTS_HOME/madara
export GAMS_ROOT=$PROJECTS_HOME/gams
export LD_LIBRARY_PATH=$ACE_ROOT/lib:$MADARA_ROOT/lib:$GAMS_ROOT/lib:$LD_LIBRARY_PATH
export PATH=$ACE_ROOT/bin:$MADARA_ROOT/bin:$PATH

#JAVA_HOME will change depending on your system, make sure to set the correct value.
#This should point to where the include directory is located in your JDK installation
export JAVA_HOME=/usr/lib/jvm/java-8-oracle/include

#Make the ace, madara, and gams directories in $PROJECTS_HOME
cd $PROJECTS_HOME

#ACE

svn co svn://svn.dre.vanderbilt.edu/DOC/Middleware/sets-anon/ACE ace
cd $ACE_ROOT/ace
echo "#include \"ace/config-linux.h\"" > config.h
cd $ACE_ROOT/include/makeinclude
echo "include \$(ACE_ROOT)/include/makeinclude/platform_linux.GNU" > platform_macros.GNU
cd $ACE_ROOT/ace
$ACE_ROOT/bin/mwc.pl -type gnuace ace.mwc
make -j $CORES

#MADARA

cd $PROJECTS_HOME
git clone git://git.code.sf.net/p/madara/code madara
cd $MADARA_ROOT
$ACE_ROOT/bin/mwc.pl -type gnuace -features java=1 MADARA.mwc
make java=1 tests=1 -j $CORES

#GAMS

cd $PROJECTS_HOME
git clone https://github.com/jredmondson/gams.git gams
cd $GAMS_ROOT
$ACE_ROOT/bin/mwc.pl -type gnuace -features java=1,vrep=0 gams.mwc
make java=1 tests=1 -j $CORES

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
