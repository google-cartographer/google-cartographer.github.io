# src/node_constants.cpp

`node_constants.cpp` implements the definitions of the constants declared in
`include/cartographer_ros/node_constants.h`.

## Content

The file provides the out-of-line definitions for:

- The default topic-name strings used by the node (scan topic, point-cloud
  topics, imu topic, odometry topic, landmark topic).
- The default TF frame names (map, tracking, published, odometry frames).
- The default publish-period values (submap list, pose, trajectory) and the
  default TF lookup timeout.
- The default laser-scan counts and subdivision counts.
- The `NodeDefaults` struct instance that bundles the default topic and frame
  names.

## Purpose

Keeping these definitions in a separate translation unit means the constants
are defined exactly once in the program and can be linked against by
`node.cpp`, `node_options.cpp`, `node_main.cpp`, `offline_node.cpp`, and the
other executables without duplication. The default values are what `LoadOptions`
falls back to when the Lua configuration omits a key.
