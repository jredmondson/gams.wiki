# Introduction

We do not currently have an automated build system for GAMS packaging, but we do try to make the build process as seamless and easy as possible. The current method for installing GAMS on your system is via build systems. To find out about the installation process for your operating system and build system, please see the sections below.


***

# Linux with No VREP

## Prequisites

* Perl
* SVN
* Git

## Notes

To simplify, we will assume you want GAMS, MADARA and ACE installed inside of a projects directory in your $HOME directory. We call this location PROJECTS_HOME, but you can install them anywhere you want. None of these projects have interdependencies that rely on relative position in a directory structure (in other words, put these wherever you want, as long as ACE_ROOT, MADARA_ROOT, and GAMS_ROOT are updated to where the installations are.

The following can be copied and pasted if you want to install everything inside of your $HOME/projects directory. Please check your Java installation and update the export JAVA_HOME to the location of your Sun/Oracle JDK. Do not use OpenJDK, especially with Android.

Also, we use $CORES to signify the number of threads you would like to build with. **For fastest build, set $CORES to the number of cores or hyperthreads available on your machine**.

## Instructions

```
export CORES=4
export PROJECTS_HOME=$HOME/projects

mkdir $PROJECTS_HOME

export ACE_ROOT=$PROJECTS_HOME/ace/ACE_wrappers
export MADARA_ROOT=$PROJECTS_HOME/madara
export GAMS_ROOT=$PROJECTS_HOME/gams
export LD_LIBRARY_PATH=$ACE_ROOT/lib:$MADARA_ROOT/lib:$GAMS_ROOT/lib:$LD_LIBRARY_PATH

#JAVA_HOME will change depending on your system, make sure to set the correct value.
#This should point to where the include directory is located in your JDK installation

export JAVA_HOME=/opt/java/64/jdk1.6.0_45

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

git clone git://git.code.sf.net/p/madara/code madara
cd $MADARA_ROOT
$ACE_ROOT/bin/mwc.pl -type gnuace -features MADARA.mwc
make tests=0 -j $CORES

#GAMS

git clonehttps://github.com/jredmondson/gams.git gams
cd $GAMS_ROOT
$ACE_ROOT/bin/mwc.pl -type gnuace -features java=1,vrep=0 MADARA.mwc
make tests=1 -j $CORES

```

***

# Linux with Java, No VREP

## Prequisites

* Perl
* SVN
* Git
* Oracle or Sun JDK, preferably 1.6 or 1.8

## Notes

To simplify, we will assume you want GAMS, MADARA and ACE installed inside of a projects directory in your $HOME directory. We call this location PROJECTS_HOME, but you can install them anywhere you want. None of these projects have interdependencies that rely on relative position in a directory structure (in other words, put these wherever you want, as long as ACE_ROOT, MADARA_ROOT, and GAMS_ROOT are updated to where the installations are.

The following can be copied and pasted if you want to install everything inside of your $HOME/projects directory. Please check your Java installation and update the export JAVA_HOME to the location of your Sun/Oracle JDK. Do not use OpenJDK, especially with Android.

Also, we use $CORES to signify the number of threads you would like to build with. **For fastest build, set $CORES to the number of cores or hyperthreads available on your machine**.

## Instructions

```
export CORES=4
export PROJECTS_HOME=$HOME/projects

mkdir $PROJECTS_HOME

export ACE_ROOT=$PROJECTS_HOME/ace/ACE_wrappers
export MADARA_ROOT=$PROJECTS_HOME/madara
export GAMS_ROOT=$PROJECTS_HOME/gams
export LD_LIBRARY_PATH=$ACE_ROOT/lib:$MADARA_ROOT/lib:$GAMS_ROOT/lib:$LD_LIBRARY_PATH

#JAVA_HOME will change depending on your system, make sure to set the correct value.
#This should point to where the include directory is located in your JDK installation

export JAVA_HOME=/opt/java/64/jdk1.6.0_45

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

git clone git://git.code.sf.net/p/madara/code madara
cd $MADARA_ROOT
$ACE_ROOT/bin/mwc.pl -type gnuace -features java=1 MADARA.mwc
make java=1 tests=1 -j $CORES

#GAMS

git clonehttps://github.com/jredmondson/gams.git gams
cd $GAMS_ROOT
$ACE_ROOT/bin/mwc.pl -type gnuace -features java=1,vrep=0 MADARA.mwc
make java=1 tests=1 -j $CORES

```

***

# Windows 