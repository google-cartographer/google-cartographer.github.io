# src/dev/pbstream_trajectories_to_rosbag_main.cpp

`pbstream_trajectories_to_rosbag_main.cpp` is the entry point for the
`cartographer_pbstream_trajectories_to_rosbag` development tool, which
converts the trajectories stored in a `.pbstream` pose graph into a ROS 2
bag file.

## Purpose

This development utility takes a serialized pose graph and writes the
trajectory data (the sensor measurements that produced the pose graph, or the
trajectory node poses) as a ROS 2 bag so it can be replayed or analyzed with
standard ROS tools.

## Flags

The executable parses:

- `-pbstream_filename` — the input `.pbstream` pose graph.
- `-output_bag_filename` — the bag file to write.
- `-map_frame` — the frame to use for the output messages.

## Behavior

1. Parse the flags and install the `RosLogSink`.
2. Load the pose graph from the `.pbstream`.
3. Iterate over the trajectories and their nodes, converting each node's
   pose (in the map frame) into `geometry_msgs`/`nav_msgs` messages.
4. Open a `rosbag2_cpp::Writer` and write the messages as a bag, so the
   trajectories can be replayed or inspected.

This is a development/diagnostic tool rather than part of the main mapping
workflow.
