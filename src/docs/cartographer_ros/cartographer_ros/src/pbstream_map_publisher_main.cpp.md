# src/pbstream_map_publisher_main.cpp

`pbstream_map_publisher_main.cpp` is the entry point for the
`cartographer_pbstream_map_publisher` executable, which loads a saved
Cartographer pose graph (`.pbstream` file) and publishes its maps as ROS
topics.

## Purpose

This tool lets you inspect a previously built pose graph without a live
robot or a bag file. It loads the `.pbstream`, builds the Cartographer map
builder state, and publishes the submap list and the reconstructed
occupancy grid on the usual topics so RViz can display the map.

## Flags

The executable parses:

- `-pbstream_filename` — the `.pbstream` file to load (required).
- `-map_frame` / `-tracking_frame` — the frames to use for the map (defaults
  from `node_constants.h`).
- `-resolution` — the occupancy-grid resolution in meters per cell.
- `-publish_period_sec` — how often to publish the map.
- `-submap_list_topic` — the topic for `SubmapList` messages.

## Behavior

1. Parse the flags and install the `RosLogSink`.
2. Create a `MapBuilderInterface` (2D or 3D depending on the `.pbstream`'s
   options).
3. Load the pose graph from the `.pbstream` with `LoadState`.
4. Publish the submap list and the derived occupancy grid on the configured
   topics, updating them periodically.

This is the tool behind the `visualize_pbstream.launch.py` launch file, which
combines the map publisher with RViz (`demo_2d.rviz`) for interactive
inspection of a saved map.
