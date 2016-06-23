***
[Introduction](#introduction)    
[Getting Help](#getting-help)    
[Generating Sims](#generating-sims)    
***

# Introduction

Shortly before the release of version 1.0.0, a tool called the GAMS Project Configurator (GPC) was released into the master branch. The GPC is a dynamic code and project generation tool that helps developers generate new agent controllers and features like algorithms, platforms, transports, transport filters, and threads. In this wiki page, we will describe the major features of this powerful tool.

***

# Getting Help

As with most other GAMS tools, help can be obtained by passing a -h or --help option or an invalid option to the script. For example, the following command will generate help information.

```bash
$GAMS_ROOT/scripts/projects/gpc.pl --help
```

***

# The Action Script

GPC generates an Action Script into a project directory to aid the developer with compiling and simulating controllers and distributed algorithms. The Action Script comes in two flavors: Linux .sh and Windows .bat. The Linux Action Script can be ran from any terminal. The Windows .bat must be ran inside of a Visual Studio Developer Command Prompt in order to use the compile or compile-vrep option.

Examples (Linux and Windows, .sh and .bat, respectively)
```bash
action.sh|.bat help                   # get help and usage information
action.sh|.bat compile-vrep           # compile the project to include V-REP support
action.sh|.bat compile                # compile the project, potentially without V-REP support
action.sh|.bat compile-vrep vrep sim  # compile the project for V-REP, launch vrep, and run the configured sim
```

***

# Generating Sims

The GPC has dozens of options for generating, modifying, and running V-REP simulations. Configuring a simulation is one of the first target usages of GPC and the tool has many features to make interesting, realistic simulations.

By default, any project you create will have a simulation of one quadcopter in the center of a GPS region. For instance, the following actually generates the default one quadcopter simulation into the current directory:

```bash
$GAMS_ROOT/scripts/projects/gpc.pl
```

We can make this simulation more interesting by scaling the number of agents and giving them random locations in the current region.

```bash
$GAMS_ROOT/scripts/projects/gpc.pl --agents 10 --randomize
```

To run sims that you have configured, simply run the action script with vrep and sim

```bash
action.sh vrep sim  # linux
action.bat vrep sim # windows
```

