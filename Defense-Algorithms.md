# Introduction

Defense algorithms are a special set of algorithm implementations that try to protect or defend important areas or agents. In this wiki page, we'll highlight some of the defense algorithms provided in the GAMS repository.

***

Table of Contents
=================

   * [Introduction](#introduction)
   * [Shield](#shield)
   * [Zone Coverage](#zone-coverage)

***

# Shield

This algorithm is under review. When we have an implementation appropriate for groups, we will outline its usage here.

***

# Zone Coverage

Zone coverage is a core algorithm that can be invoked via the device.{.id}.command, swarm.command and other invocation commands. Information on arguments necessary are provided below.

Arguments

| Key       | Value           | Description                         |
|:---------:|:---------------:|:-----------------------------------:|
| command   | "zone coverage" | Command to initialize algorithm     |

The following are all optional arguments to the zone coverage command.

| Arg        | Value       |  Required   |  Default    | Description                               |
|:----------:|:-----------:|:-----------:|:-----------:|:-----------------------------------------:|
| assets     | string      | No. Default |   assets    | group name for asset agents               |
| buffer     | double      | No. Default |    2.0      | Distance between members in meters        |
| distance   | double      | No. Default |    0.5      | Where to position between asset & enemy   |
| enemies    | string      | No. Default |  enemies    | group name for enemy agents               |
| formation  | string      | No. Default |    line     | type of formation (line \| arc \| onion)  |
| protectors | string      | No. Default | protectors  | group name for protector agents           |

Buffer is the distance in meters that the protectors will try to keep between them. This is not a guaranteed separation, and no guarantee of collision avoidance is provided. No attempt is made to avoid collision with enemies, or the protected assets.

The "distance" parameter specifies where the formation should center itself, based on where the asset and enemy is. 0.5, the default, is halfway. Values closer to 1 put the formation closer to the asset, while values closer to 0 put it closer to the enemy. 0 and 1 will center the formation directly on the enemy and asset respectively. Values outside that range are accepted, but will produce non-useful defenses (protectors won't be between the enemy and asset).

Assets, enemies, and protectors specify group names. By default they point to "group.assets", "group.enemies", and "group.protectors", respectively. As with other algorithms like formation sync, you must define members in groups. Currently, for assets and enemies, only group sizes of 1 are supported. If a larger group is specified, on the first member will be used. An arbitrarily large number of protectors may be specified.

The asset/enemies/protectors value provided as an argument is the name of a group that has already been defined in the knowledge base. To define a group, simply create a MADARA `String_Vector` container that points to a location in the knowledge base with the prefix "group." and the postfix ".members". So, if you wanted to define a group called "defender_beta", then you would create a `String_Vector` that pointed to "group.defender_beta.members". You would then add the defender_beta members to the `String_Vector` and send this out to all of the devices that would need to participate in the formation (at the least). The group listing does not have to be in any kind of order, but the order the group listing is specified will determine the position of the device in the formation.

```java
group.protected.members.size=1;
group.protected.members.0="agent.0";
group.defender_2.members.size=4;
group.defender_2.members.0="agent.1";
group.defender_2.members.1="agent.3";
group.defender_2.members.2="agent.4";
group.defender_2.members.3="agent.5";
group.attackers.members.size=1;
group.attackers.members.0="agent.2";

agent.4.command="zone coverage";
agent.4.command.size=0; // dummy for backwards compatibility
agent.4.command.formation="line";
agent.4.command.assets="protected";
agent.4.command.protectors="defender_2";
agent.4.command.enemies="attackers";
```
Arguments may be specified in two formats: a "vector-style" and a "map-style". The vector-style is consistent with older GAMS algorithms. The map-style is newer, and will eventually be the exclusive style available, but for now, is only available for agent.N.command arguments. Other methods of launching commands (e.g., swarm.command) only support vector-style.

In vector-style, the key value pairs are expressed as follows:
```
agent.0.command="zone coverage";
agent.0.command.size=4;        // number of key-value pairs, times two
agent.0.command.0="buffer";    // first key name
agent.0.command.1=3.0;         // first value
agent.0.command.2="formation"; // second key name
agent.0.command.3="arc";       // second value
```
The same semantics expressed in map-style are:
```
agent.0.command="zone coverage";
agent.0.command.size=0;          // dummy required for backwards compatibility
agent.0.command.buffer=3.0;      // first parameter
agent.0.command.formation="arc"; // second parameter
```