# src/dev/rosbag_publisher_main.cpp

`rosbag_publisher_main.cpp` is the entry point for the
`cartographer_dev_rosbag_publisher` development tool, which republishes the
messages of a ROS 2 bag file on live ROS topics.

## Purpose

This utility reads a bag file and publishes each recorded message on its
original (or remapped) topic, optionally respecting the recorded timing.
It is useful for testing nodes against recorded data without `rosbag play`,
and for checking that a node's subscriptions match the bag's topics.

## Flags

The executable parses:

- `-bag_filename` — the bag file to publish.
- `-loop` — whether to loop the bag indefinitely.
- `-rate` — the publish rate scaling factor (e.g. `-rate 2` plays twice as fast).
- Topic remapping flags mapping configured topic names to bag topic names.

## Behavior

1. Parse the flags and install the `RosLogSink`.
2. Open the bag with `rosbag2_cpp::Reader`.
3. For each message, deserialize it and publish it on the (remapped) topic
   with the `rclcpp` node, sleeping between messages to respect the recorded
   rate scaled by `-rate`.
4. When the bag ends, stop or loop depending on `-loop`.

The node is a development helper for testing and debugging sensor pipelines.
