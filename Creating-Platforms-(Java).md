Java Guides: [[GAMS Primer|GAMS-Primer-(Java)]] | [[Creating Algorithms|Creating-Algorithms-(Java)]] | **Creating Platforms** | [[Debugging|Debugging-(Java)]]  

***

# Introduction

GAMS provides an extensible platforms infrastructure for encoding robotics platforms, simulated agents, or software agents. The platforms interface is reasonably expressive, though the more extensible aspects are centered around movement rather than grabbing with arms, kicking, etc. In this wiki, we take a look at how to extend the [BasePlatform](https://github.com/jredmondson/gams/blob/master/port/java/src/main/java/ai/gams/platforms/BasePlatform.java) class and the features that GAMS provides to platform developers.

***

Table of Contents
=================

   * [Introduction](#introduction)
   * [Methods](#methods)
   * [Method implementations: Blocking vs. Non-Blocking](#method-implementations-blocking-vs-non-blocking)
   * [Provided Variables](#provided-variables)

***

# Methods

The GAMS controller directly calls two platform method during normal execution (_sense_ and _analyze_) and these are the first two methods called at the top of the MAPE-K loop. The majority of calls to platform methods are actually made by algorithms during their analyze and execute phases. Developers will need to provide implementations of each of the methods in the [BasePlatform](https://github.com/jredmondson/gams/blob/master/port/java/src/main/java/ai/gams/platforms/BasePlatform.java) base class, and the intentions of these methods are the following:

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
1. _sense_: Polls the platform's sensors and records any useful information
1. _set_move_speed_: Sets the movement speed of the platform
1. _stop_move_: Cancels an ongoing movement
1. _takeoff_: Lifts the platform into the air. Can be left stubbed for vehicles incapable of lifting off.

***

# Method implementations: Blocking vs. Non-Blocking

All methods should be non-blocking to allow for platform.sense (), platform.analyze (), and algorithm.analyze () to be called frequently and for updates to the knowledge base to be sent out to other agents or human overseers. If you must use blocking calls, the best way to support them is to create a polling class/infrastructure that launches a thread for the blocking operation and provides a polling mechanism for checking if the blocking operation has completed.

For instance, if you already have a ``move`` function for your robotic platform that currently blocks until the movement is finished, you can still use this function. However, you will probably want to launch a thread that can be polled from the analyze method to see if the movement is complete and immediate return control back to the GAMS controller to perform its next task.

***

# Provided Variables

GAMS provides pre-configured variables based on the invocation of [initVars](https://github.com/jredmondson/gams/blob/master/port/java/src/main/java/ai/gams/controllers/BaseController.java#L244) on the [BaseController](https://github.com/jredmondson/gams/blob/master/port/java/src/main/java/ai/gams/controllers/BaseController.java). The init_vars function provides the id of the agent along with the estimated number of processes, and this information is used to populate a set of variables in the knowledge base for usage in algorithms and platforms.

The key variables you should know about are the following:

* ``self_``: the [Self](https://github.com/jredmondson/gams/blob/master/port/java/src/main/java/ai/gams/variables/Self.java) class is a self-referencing variable based on the id of the agent. ``self_->device`` is a container for all variables that begin with ``device.{.id}`` in the knowledge base (where ``.id`` is the id passed in through init_vars). ``self_->id`` is an Integer container that directly maps to ``.id`` in the knowledge base.
* ``status_``: [PlatformStatus](https://github.com/jredmondson/gams/blob/master/port/java/src/main/java/ai/gams/variables/PlatformStatus.java) is a set of flags that may be useful for algorithms, especially ones implemented as finite state machines. There are flags here that may be enabled to let other agents know you are deadlocked, waiting, ok, etc.
* ``sensors_``: [SensorMap](https://github.com/jredmondson/gams/blob/master/port/java/src/main/java/ai/gams/variables/SensorMap.java) is a map of sensor names to [Sensor](https://github.com/jredmondson/gams/blob/master/port/java/src/main/java/ai/gams/variables/Sensor.java) objects. Sensor objects are facades for representing sensor readings, typically over a geographic area. Sensors can be configured with ranges to aid with discretization of search spaces, for instance.

***

Java Guides: [[GAMS Primer|GAMS-Primer-(Java)]] | [[Creating Algorithms|Creating-Algorithms-(Java)]] | **Creating Platforms** | [[Debugging|Debugging-(Java)]]  