C++ Guides: [[GAMS Primer|GAMS-Primer-(C)]] | [[Creating Algorithms|Creating-Algorithms-(C)]] | **Creating Platforms** | [[Debugging|Debugging-(C)]]   

***

## Introduction

GAMS provides an extensible platforms infrastructure for encoding robotics platforms, simulated agents, or software agents. The platforms interface is reasonably expressive, though the more extensible aspects are centered around movement rather than grabbing with arms, kicking, etc. In this wiki, we take a look at how to extend the [Base_Platform](https://github.com/jredmondson/gams/blob/master/src/gams/platforms/Base_Platform.h) class and the features that GAMS provides to platform developers.

***

## Methods

The GAMS controller directly calls two platform method during normal execution (_sense_ and _analyze_) and these are the first two methods called at the top of the MAPE-K loop. The majority of calls to platform methods are actually made by algorithms during their analyze and execute phases. Developers will need to provide implementations of each of the methods in the [Base_Platform](https://github.com/jredmondson/gams/blob/master/src/gams/platforms/Base_Platform.h) base class, and the intentions of these methods are the following:

1. _analyze_: Analyzes the state of the platform
1. _home_: Returns to a home location
1. _get_id_: Returns the unique id of the platform. This should be alphanumeric with no special characters or spaces. This id is used in creating underlying platform variables in the knowledge base.  
1. _get_name_: Returns the name of the platform. This can be a verbose name with capitalization.  
1. _get_min_sensor_range_: Returns the minimum sensor range of sensor payloads. This is used for discretization of search regions, generally.  
1. _get_move_speed_: Returns the maximum move speed of the platform  
1. _get_sensor_: Override-able method for getting sensor information  
1. _get_sensor_names_: Override-able method for retrieving all sensors on the platform  
1. _land_: Lands the platform. Can be left stubbed for vehicles that cannot take off  
1. _move_: Moves the platform to a position in a x, y, z coordinate system (can be GPS)
1. _pause_move_: Pauses an ongoing movement
1. _sense_: Polls the sensors and records any useful information
1. _set_move_speed_: Sets the movement speed of the platform
1. _stop_move_: Cancels an ongoing movement
1. _takeoff_: Lifts the platform into the air. Can be left stubbed for vehicles incapable of lifting off.

### _analyze_

Analyze inspects the raw data available and generates higher-level information. An example of this is settings a low battery flag. 

### _move_

_move_ must be non-blocking. Platforms must be resilient to multiple successive calls to _move_ with the same 
arguments. One way to do this is to launch a thread in the platform constructor that can be queried for current 
movement status and ordered a new movement location.

***

## Method implementations: Blocking vs. Non-Blocking

All methods should be non-blocking to allow for platform.sense (), platform.analyze (), and algorithm.analyze () to be called frequently and for updates to the knowledge base to be sent out to other agents or human overseers. If you must use blocking calls, the best way to support them is to create a polling class/infrastructure that launches a thread for the blocking operation and provides a polling mechanism for checking if the blocking operation has completed.

For instance, if you already have a ``move`` function for your robotic platform that currently blocks until the movement is finished, you can still use this function. However, you will probably want to launch a thread that can be polled from the analyze method to see if the movement is complete and immediate return control back to the GAMS controller to perform its next task.

***

## Provided Variables

GAMS provides pre-configured variables based on the invocation of [init_vars](https://github.com/jredmondson/gams/blob/master/src/gams/controllers/Base_Controller.h#L232) on the [Base_Controller](https://github.com/jredmondson/gams/blob/master/src/gams/controllers/Base_Controller). The init_vars function provides the id of the agent along with the estimated number of processes, and this information is used to populate a set of variables in the knowledge base for usage in algorithms and platforms.

The key variables you should know about are the following:

* ``self_``: the [Self](https://github.com/jredmondson/gams/blob/master/src/gams/variables/Self.h) class is a self-referencing variable based on the id of the agent. ``self_->device`` is a container for all variables that begin with ``device.{.id}`` in the knowledge base (where ``.id`` is the id passed in through init_vars). ``self_->id`` is an Integer container that directly maps to ``.id`` in the knowledge base.
* ``status_``: [Platform_Status](https://github.com/jredmondson/gams/blob/master/src/gams/variables/Platform_Status.h) is a set of flags that may be useful for algorithms, especially ones implemented as finite state machines. There are flags here that may be enabled to let other agents know you are deadlocked, waiting, ok, etc.
* ``sensors_``: [Sensor](https://github.com/jredmondson/gams/blob/master/src/gams/variables/Sensor.h) is a facade for representing sensor readings, typically over a geographic area. Sensors can be configured with ranges to aid with discretization of search spaces, for instance.

***

## Controller Platform Factory

A factory class must be added for each new platform. This class must inherit from 
[Platform_Factory](https://github.com/jredmondson/gams/blob/master/src/gams/algorithms/Platform_Factory.h#L70). 
The only method that must be overwritten is 
[create](https://github.com/jredmondson/gams/blob/master/src/gams/algorithms/Platform_Factory.h#L94). 
The create method can check the arguments for reasonable values if required. If the arguments are valid, 
then create shall construct the algorithm and return a pointer to it. 

The new derived Platform_Factory class must be added to the Controller_Platform_Factory. There are two options 
to add new Platform_Factory classes. The first option is to add the platform to the list of default options 
in [initialize_default_mappings](https://github.com/jredmondson/gams/blob/master/src/gams/platforms/Controller_Algorithm_Factory.cpp#L90). 
Resize the aliases variables to the number of commands selected for the new algorithm. Populate the 
variable. Add the new Platform with the new Factory. For example, here is how the VREP_Summit platform 
([Controller_Platform_Factory.cpp:125](https://github.com/jredmondson/gams/blob/master/src/gams/platforms/Controller_Platform_Factory.cpp#L125))
is added:
```
aliases.resize (2);
aliases[0] = "vrep-summit";
aliases[1] = "vrep_summit";

add (aliases, new VREP_Summit_Factory ());
```
Multiple additions of the same name will overwrite previous additions. 

The other option is to use the [add function](https://github.com/jredmondson/gams/blob/master/src/gams/platforms/Controller_Platform_Factory.cpp#L152). 
This allows other algorithms to be added after the Controller_Platform_Factory has been created. 

C++ Guides: [[GAMS Primer|GAMS-Primer-(C)]] | [[Creating Algorithms|Creating-Algorithms-(C)]] | **Creating Platforms**   
