# src/pbstream_to_ros_map_main.cpp

`pbstream_to_ros_map_main.cpp` is the entry point for the
`cartographer_pbstream_to_ros_map` executable, which converts a saved
`.pbstream` pose graph into a static ROS map on disk.

## Purpose

This tool produces the classic ROS map files (`.pgm` + `.yaml`) from a
Cartographer pose graph without running the full assets writer pipeline. It
is useful when you only need a static 2D occupancy grid for a map server.

## Flags

The executable parses:

- `-pbstream_filename` — the input `.pbstream` pose graph (required).
- `-map_filestem` — the output file stem; the tool writes `<map_filestem>.pgm`
  and `<map_filestem>.yaml` (required).
- `-resolution` — the grid resolution in meters per cell (default 0.05).
- `-map_frame` — the frame for the map origin (defaults to the map frame
  constant).

## Behavior

1. Parse the flags and install the `RosLogSink`.
2. Create a `MapBuilderInterface` and load the pose graph from the
   `.pbstream`.
3. Compute the occupancy grid over the map limits using Cartographer's
   probability grid.
4. Build a `nav_msgs/OccupancyGrid` message and write it with
   `RosMap::WriteFile` to `<map_filestem>.pgm` / `<map_filestem>.yaml`.

The resulting map can be loaded by a ROS map server for navigation.
