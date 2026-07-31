# src/rosbag_validate_main.cpp

`rosbag_validate_main.cpp` is the entry point for the
`cartographer_rosbag_validate` executable, which checks that a ROS 2 bag file
contains all the data required by a Cartographer configuration.

## Purpose

Before running a long offline mapping job, it is useful to confirm that the
recorded bag actually has the topics Cartographer needs. This tool reads a
bag file and a Lua configuration and reports which required sensor topics
(and their message types) are present or missing.

## Flags

The executable parses:

- `-bag_filename` — the bag file to inspect (required).
- `-configuration_directory` — the directory containing the Lua configuration.
- `-configuration_basename` — the Lua configuration to check against.

## Behavior

1. Parse the flags and install the `RosLogSink`.
2. Load the `NodeOptions`/`TrajectoryOptions` from the configuration to
   determine the required sensor ids (scan, point cloud, IMU, odometry,
   landmark topics).
3. Open the bag with `rosbag2_cpp::Reader` and scan its storage metadata for
   the set of topics and message types present.
4. Compare the required sensor topics against the bag's topics and report:
   - The topics that are present and correctly typed.
   - The required topics that are missing or have the wrong type.
5. Exit with a non-zero status if required topics are missing, so the tool can
   be used in scripts to gate a pipeline.

This tool does not replay the bag; it only validates its contents.
