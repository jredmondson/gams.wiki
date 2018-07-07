# Introduction

Each agent in the swarm runs the GAMS controller program. This program initializes the knowledge 
base, algorithm, and platform support and controls the MAPE-K loop. This article covers the 
interaction methods and arguments for the controller.

***

Table of Contents
=================

   * [Introduction](#introduction)
   * [Interaction](#interaction)
      * [Changing the Algorithm](#changing-the-algorithm)
   * [Arguments](#arguments)
         * [-A | --algorithm ](#-a----algorithm-)
         * [-a | --accent ](#-a----accent-)
         * [-b | --broadcast ip:port](#-b----broadcast-ipport)
         * [-d | --domain ](#-d----domain-)
         * [-e | --rebroadcasts ](#-e----rebroadcasts-)
         * [-f | --logfile ](#-f----logfile-)
         * [-i | --id ](#-i----id-)
         * [--madara-level ](#--madara-level-)
         * [--gams-level ](#--gams-level-)
         * [-L | --loop-time ](#-l----loop-time-)
         * [-m | --multicast ip:port](#-m----multicast-ipport)
         * [-M | --madara-file   ...](#-m----madara-file---)
         * [-n | --num_agents ](#-n----num_agents-)
         * [-o | --host ](#-o----host-)
         * [-p | --platform ](#-p----platform-)
         * [-P | --period ](#-p----period-)
         * [-q | --queue-length ](#-q----queue-length-)
         * [-r | --reduced](#-r----reduced)
         * [-t | --target ](#-t----target-)
         * [-u | --udp ip:port](#-u----udp-ipport)

***

# Interaction

Developers interact with the controller through the knowledge base. Updates to the knowledge base 
are read in the analyze phase of the MAPE-K loop. The controller can change the algorithm based on 
new commands in the knowledge base. 

## Changing the Algorithm

The controller reads the `device.{.id}.command` knowledge base entry. If it is set, then the 
current algorithm is deleted and a new one takes its place. Implemented algorithms are listed in 
[[Algorithms|Algorithms]].

***

# Arguments

### -A | --algorithm <type>

This argument selects the algorithm for the controller to run. When used multiple times, the last 
argument will be used. Default is the Debugging Algorithm. 

### -a | --accent <type>

This argument selects an accent algorithm for the controller to run. When used multiple times, each 
selected accent algorithms will be used. Default is no accents.

### -b | --broadcast <ip:port>

The broadcast argument selects a broadcast transport for knowledge base initialization. When used 
multiple times, each IP:Port pair will be used. 

### -d | --domain <domain>

The domain option is used as a filter for the knowledge base. Only messages from knowledges bases 
in the same domain are accepted. Default is to accept messages from all knowledge bases. 

### -e | --rebroadcasts <num>

In disconnected environments, it is possible to eventually reach an agent through rebroadcasting 
messages. This argument specifies the number of hops for a message to rebroadcast. Default is to 
not rebroadcast. When used multiple times, the last selection is used. 

### -f | --logfile <file>

All debugging and logging information will be redirecting to a file. Multiple uses will add 
aditional files for logging. Default is to log to standard error.

### -i | --id <id>

The id specifies the agent by a non-negative integer and is used for platform variables and sending 
commands to the agent. Default is 0.

### --madara-level <level>

The log level for the MADARA logger. Values should be positive integers. Multiple uses will 
overwrite the previous value. Default is 0.

### --gams-level <level>

Same as --madara-level but for GAMS logging

### -L | --loop-time <time>

Duration to execute the GAMS loop. Multiple uses will overwrite the previous value. Default is 50 
seconds. 

### -m | --multicast <ip:port>

Similar to --broadcast, but use a multicast transport. 

### -M | --madara-file <file> <file> ...

List file(s) (space delimited) with MADARA variables to be read into the knowledge base before 
executing the GAMS loop. Multiple uses will add to the list of files to be read. 

### -n | --num_agents <number>

The number of agents in the swarm. Multiple uses will overwrite the previous value. 

### -o | --host <hostname>

The hostname of this process. Defaults to localhost. Multiple uses will overwrite the previous 
value. 

### -p | --platform <type>

Platform to initialize for loop. Must be a valid value for the Platform Factory. Multiple uses will 
overwrite the previous value. 

### -P | --period <period>

Time, in seconds, between control loop executions. Defaults to 1. Multiple uses will overwrite the 
previous value. 

### -q | --queue-length <length>

Length of transport queue in bytes.

### -r | --reduced

Use the reduced message header for the MADARA knowledge base. 

### -t | --target <path>

File system location to save received files in MADARA. Not yet implemented. 

### -u | --udp <ip:port>

Similar to --multicast and --broadcast, but use a UDP transport ip to send to. First <ip:port> is 
used as the ip address and port for the agent to listen on. Multiple uses will add to the IP:port 
addresses to send updated to. 
