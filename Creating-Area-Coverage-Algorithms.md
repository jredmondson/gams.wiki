# Prerequisites

[[Creating Algorithms (C)|Creating-Algorithms-(C)]] or [[Creating Algorithms (Java)|Creating-Algorithms-(Java)]]

***

# Introduction

This tutorial will cover defining custom area coverage algorithm in the C++ version of GAMS. Area 
Coverage algorithms in GAMS are special algortihms that are defined by a platform moving to 
specific locations. The [gams::algorithms::Area_Coverage::BaseAreaCoverage](../blob/master/src/gams/algorithms/area_coverage/BaseAreaCoverage.h) 
class is derived from [gams::algorithms::Base](../blob/master/src/gams/algorithms/Base_Algorithm.h) (henceforth 
referred to as `area_coverage::Base` and `algorithms::Base`, respectively). `algorithms::Base` 
contains three virtual functions: `analyze`, `plan`, and `execute`. An additional pure virtual 
function, `generate_new_position` is declared in `area_coverage::Base`. By overloading these 
functions, area coverage algorithms can designed for many different area coverage tasks. For this 
tutorial, we will walkthrough developing a perimeter patrol algorithm. The source code for this 
tutorial can be found in [gams::algorithms::area_coverage::PerimeterPatrol](../blob/master/src/gams/algorithms/area_coverage/PerimeterPatrol.cpp).

***

Table of Contents
=================

   * [Prerequisites](#prerequisites)
   * [Introduction](#introduction)
   * [Base Area Coverage Class](#base-area-coverage-class)
      * [Analyze](#analyze)
      * [Plan](#plan)
      * [Generate New Position](#generate-new-position)
      * [Execute](#execute)
   * [Perimeter Patrol](#perimeter-patrol)
      * [Initialization](#initialization)
      * [Analyze](#analyze-1)
      * [Plan](#plan-1)
      * [Generate New Position](#generate-new-position-1)
      * [Execute](#execute-1)
   * [Algorithm Factory](#algorithm-factory)
   * [Creating a Simulation](#creating-a-simulation)
   * [See Also](#see-also)

***

# Base Area Coverage Class

`area_coverage::Base` provides definitions for the `analyze`, `plan`, and `execute` functions 
declared in algorithms::Base functions. In addition to these three functions, 
`generate_new_position` is declared and must be defined. 

## Analyze

The analyze function defined in area_coverage::Base is very simple. It just increments the 
execution counter for the algorithm. Of the area_coverage::Base functions that are defined, this is 
the one that is most likely to be redefined for use with virtual sensor-based coverages. 

## Plan

The plan function checks if the GPSPosition member variable `next_position_` has been reached. If 
it has, then `generate_new_position` is called to generate a new `next_position_`.

## Generate New Position

This function must be defined in new area coverage classes and should update `next_position_` for 
the next desired location to which the agent should move. 

## Execute

This function calls the platform::move function to move to `next_position_`.

***

# Perimeter Patrol

Our `area_coverage::PerimeterPatrol` class will have an agent move along the perimeter of a 
specified polygon. This is basically a series of waypoints that will be repeated _ad infinitum_. We 
can represent this in pseudocode as:

```
waypoints[n] = vertices of polygon
move_to_position (waypoints[0])
move_to_position (waypoints[1])
move_to_position (waypoints[2])
...
move_to_position (waypoints[n-2])
move_to_position (waypoints[n-1])
move_to_position (waypoints[0])
move_to_position (waypoints[1])
...
```

The next step is to convert this code to the loop based architecture. 

```
waypoints[n] = vertices of polygon
i = 0
while (1):
  move_to_position (waypoints[i])
  i = (i + 1) % n
```

## Initialization

This pseudocode must be written in terms of an initialization (constructor) followed by iterations 
of the MAPE (analyze, plan, execute) loop. For initialization, we need to determine the waypoints 
and assign the first waypoint. 

[PerimeterPatrol.cpp](../blob/master/src/gams/algorithms/area_coverage/PerimeterPatrol.cpp#L67):67-120
```
gams::algorithms::area_coverage::PerimeterPatrol::PerimeterPatrol (
  const madara::knowledge::KnowledgeRecord& region_id,
  madara::Knowledge::KnowledgeBase * knowledge,
  platforms::Base * platform,
  variables::Sensors * sensors,
  variables::Self * self) :
  BaseAreaCoverage (knowledge, platform, sensors, self)
{
  // initialize some status variables
  status_.init_vars (*knowledge, "ppac");

  // get waypoints
  utility::Region reg = utility::parse_search_area (
    *knowledge, region_id.to_string ()).get_convex_hull ();
  vector<utility::GPSPosition> vertices = reg.points;

  // find closest waypoint as starting point
  size_t closest = 0;
  utility::GPSPosition current;
  current.from_container (self_->agent.location);
  double min_distance = current.distance_to (vertices[0]);
  for (size_t i = 1; i < vertices.size (); ++i)
  {
    double dist = current.distance_to (vertices[i]);
    if (min_distance > dist)
    {
      dist = min_distance;
      closest = i;
    }
  }

  // add some intermediate points
  const size_t NUM_INTERMEDIATE_PTS = 5;
  for (size_t i = 0; i < vertices.size(); ++i)
  {
    utility::GPSPosition start = vertices[(i + closest) % vertices.size ()];
    utility::GPSPosition end = vertices[(i + closest + 1) % vertices.size ()];
    double lat_dif = start.latitude () - end.latitude ();
    double lon_dif = start.longitude () - end.longitude ();

    for (size_t j = 0; j < NUM_INTERMEDIATE_PTS; ++j)
    {
      utility::GPSPosition temp (
        start.latitude () - lat_dif * j / NUM_INTERMEDIATE_PTS,
        start.longitude () - lon_dif * j / NUM_INTERMEDIATE_PTS,
        2.0);
      waypoints_.push_back (temp);
    }
  }
  
  // set next_position_
  cur_waypoint_ = 0;
  next_position_ = waypoints_[cur_waypoint_];
}
```

## Analyze

There is nothing special to be done for analyze beyond what is done in `area_coverage::Base`, so we 
will use that version.

[BaseAreaCoverage.cpp](../blob/master/src/gams/algorithms/area_coverage/BaseAreaCoverage.cpp#L83):83-88
```
int
gams::algorithms::area_coverage::BaseAreaCoverage::analyze ()
{
  ++executions_;
  return 0;
}
```

## Plan

Plan needs to determine if we have reached the current waypoint and, if so, update the waypoint to 
the next one. This is already defined in area_coverage::Base.

[BaseAreaCoverage.cpp](../blob/master/src/gams/algorithms/area_coverage/BaseAreaCoverage.cpp#L97):97-110
```
int
gams::algorithms::area_coverage::BaseAreaCoverage::plan ()
{
  // generate new next position if necessary
  utility::GPSPosition current;
  current.from_container (self_->agent.location);
  if (current.approximately_equal(next_position_,
    platform_->get_gps_accuracy ()))
  {
    generate_new_position();
  }

  return 0;
}
```

## Generate New Position

`generate_new_position` updates `next_position_` after an agent reaches `next_position_`. Since 
this is a preplanned algorithm, this is a simple operation. 

[PerimeterPatrol.cpp](../blob/master/src/gams/algorithms/area_coverage/PerimeterPatrol.cpp#L138):138-143
```
void
gams::algorithms::area_coverage::PerimeterPatrol::generate_new_position ()
{
  cur_waypoint_ = (cur_waypoint_ + 1) % waypoints_.size ();
  next_position_ = waypoints_[cur_waypoint_];
}
```

## Execute

Execute on area coverage algorithms tells moves the platform to move to `next_position_`.

[BaseAreaCoverage.cpp](../blob/master/src/gams/algorithms/area_coverage/BaseAreaCoverage.cpp#L90):90-95
```
int
gams::algorithms::area_coverage::BaseAreaCoverage::execute ()
{
  platform_->move(next_position_);
  return 0;
}
```

***

# Algorithm Factory

For this algorithm, we will use the `cover` agent command. The first argument will be 
`perimeter patrol` or `ppac` (perimeter patrol area coverage). `cover` is already implemented as a 
command, so [BaseController.cpp::system_analyze](../blob/master/src/gams/controller/BaseController.cpp#L86) does 
not need to be updated. We still need to update [AlgorithmFactory.cpp](../blob/master/src/gams/algorithms/AlgorithmFactory.cpp) 
with the new include file and update [`create`](../blob/master/src/gams/algorithms/AlgorithmFactory.cpp#L83) with 
the new coverage type. 

[AlgorithmFactory.cpp](../blob/master/gams/algorithms/AlgorithmFactory.cpp#L61):61
```
#include "gams/algorithms/area_coverage/PerimeterPatrol.h"
```

[AlgorithmFactory.cpp](../blob/master/src/gams/algorithms/AlgorithmFactory.cpp#L143):143-148]
```
  else if (type == "perimeter patrol" || type == "ppac")
  {
    if (knowledge_ && sensors_ && self_ && args.size () > 0)
      result = new area_coverage::PerimeterPatrol (args[0] /* search area id*/,
        knowledge_, platform_, sensors_, self_);
  }     
```

***

# Creating a Simulation

The [scripts/simulation/perimeter_patrol](../blob/master/scripts/simulation/perimeter_patrol) folder contains 
simulation files for the new algorithm. 

[perimeter_patrol.pl](../blob/master/scripts/simulation/perimeter_patrol/perimeter_patrol.pl)
```
#!/usr/bin/perl
use lib "$ENV{GAMS_ROOT}/scripts/simulation";
use simulation;

$gams_root = $ENV{GAMS_ROOT};
$time = 3600;
$madara_debug = 0;
$period = 0.5;
$num = 1;
$sim = "perimeter_patrol";
$area = "small";
$plants = "region.0";

simulation::run($num, $time, $period, $sim, $area, $madara_debug, $plants);
```

[perimeter_patrol.pl](../blob/master/scripts/simulation/perimeter_patrol/perimeter_patrol.pl) stores the parameters that 
will be passed to the simulation module. `perimeter_patrol.pl` is the file that should be executed 
to start the simulation. 

[madara_init_0.mf](../blob/master/scripts/simulation/perimeter_patrol/madara_init_0.mf)
```
.vrep_port=19906;

.initial_x=10;
.initial_y=10;

agent.0.command="cover";
agent.0.command.size=2;
agent.0.command.0="ppac";
agent.0.command.1="region.0";
```

[madara_init_0.mf](../blob/master/scripts/simulation/perimeter_patrol/madara_init_0.mf) is the command file for 
agent 0 in the simulation. V-REP connection parameters, initialization parameters, and commands are 
located here.

***

# See Also

For other planned path area coverage algorithms, see 
[SnakeAreaCoverage.cpp](../blob/master/src/gams/algorithms/area_coverage/SnakeAreaCoverage.cpp). 
For virtual sensor based coverages, see 
[LocalPheremoneAreaCoverage.cpp](../blob/master/src/gams/algorithms/area_coverage/LocalPheremoneAreaCoverage.cpp) 
or [MinTimeAreaCoverage.cpp](../blob/master/src/gams/algorithms/area_coverage/MinTimeAreaCoverage.cpp). 
For more information on simulations, see [[Simulation|Simulation]].
