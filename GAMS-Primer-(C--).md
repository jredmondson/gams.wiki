# Introduction

The Group Autonomy for Mobile Systems (GAMS) project is intended to provide portable algorithms and platforms for AI research into robotic, simulation and software agents. GAMS is provided as middleware for C++ and Java developers to build solutions on top of and is meant to facilitate portable interactions between heterogeneous agents in the most challenging real-world environments (including frequently disconnected environments).

Collaboration amongst agents is facilitated via the [MADARA project](https://sourceforge.net/projects/madara/), which provides portable threading, networking, and knowledge and reasoning services for C++, Java, and Python (we hope to support Python via MADARA once the C++ and Java libraries are solid). MADARA supports Intel and ARM architectures as well as operating systems like Windows, Linux, Android, Mac, etc. For networking, it provides several stock transports like UDP unicast, broadcast and multicast as well as two vendor implementations of the OMG DDS standard (namely [PrismTech's](http://www.prismtech.com/dds-community) and [RTTI's](http://www.rti.com/products/dds/) implementations).

# Agent Model

The execution of agent logic in the GAMS middleware is based on the IBM MAPE-K loop construct. In MAPE-K, an agent's internal logic is broken down into a Monitor, Analyze, Plan and Execute phase (MAPE), guided by and while interacting with a knowledge base (K). Any information a developer feels is necessary for the agent's logic is typically stored in this knowledge base in whatever form is appropriate--e.g., strings, doubles, integers, binary files, images, etc. This information is used by the agent or other agents who have been informed of knowledge to help with responding to the environment, planning future steps, avoiding danger areas, etc.

![GAMS Architecture](http://i.imgur.com/uLB6xv0.png)

The most common interaction with GAMS is via creating a custom platform to be used by stock GAMS algorithms like area coverage, force protection, and formation movement. Another intended interaction is the creation of custom GAMS algorithms that may work with stock GAMS platforms like VREP simulation quadcopters and other types of simulated and real robotics systems.

# Creating Custom Platforms

# Creating Custom Algorithms

# Debugging Your Work
