# ros2gams

ros2gams is a tool which converts rosbag files to madara checkpoints.
Each message in the rosbag will increase the lamport clock and result in a new checkpoint.
The conversion process is defined in a mapfile which assigns a madara variable name to each rostopic.

***

# Commandline arguments
```
  [-r|--rosbag file]                        Path to the rosbag file
  [-scp|--save-checkpoint-prefix prfx] prefix of knowledge to save in checkpoint
  [-sb|--save-binary]                  save the resulting knowledge base as a binary checkpoint
  [-sk|--save-karl]                    save the resulting knowledge base as a karl checkpoint
  [-sj|--save-json]                    save the resulting knowledge base as a json checkpoint
  [-m|--map-file file]                 File with filter and mapping information
  [-y|--frequency hz]                  Checkpoint frequency (default: checkpoint with each message in the bagfile [= checkpoint with each lamportclock tick])
```

***

# Output format

ros2gams supports three output formats - binary, karl and json. It is possible to convert to a single or multiple formats in one run. Simply add the corresponding commandline arguments (`-sb`, `-sk`, `-sj`).
If no output format is specified the file is stored in the karl-format by default.

***

# Mapfile
The mapfile defines the conversion process and selects the topics which should be converted.
It consists of two components. The first component is the definition of the handling of the transform tree. To do so the `world_frame:` and `base_frame:` have to be defined. These frames are used to calculate the agents location and orientation (`agents.[id].location` and `agents.[id].orientation`). In addition to that the topic `/tf` has to be enabled for conversion.
See the following example for the transform tree conversion. In this case the agent's pose is defined by the transform between the ROS frames `p1/base_link` and `geo`.
```
base_frame: p1/base_link
world_frame: geo

/tf
```
The second component of the file is the mapping between ROS topics and Madara variables.
The asignment process for each topic is handled in a line which consists of the ROS topic name and the Madara variable name separated by a whitespace.
See the following example:
```
map_compressed .sensors.slam
camera/image_raw .sensors.camera.0
```
This example would map the ROS topic `map_compressed` to the Madara variable `.sensors.slam` and `camera/image_raw` to `.sensors.camera.0`.
## Known limitations
- Topic types which are non ROS standard types are converted via topic introspection. Due to limitations in this process the size of arrays for these types is limited to 100 elements. This may change in future.