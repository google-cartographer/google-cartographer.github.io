# configuration_files/visualize_pbstream.lua

`visualize_pbstream.lua` is the configuration used to load a saved pose graph
for visualization without building a new map.

## Purpose

When a `.pbstream` pose graph is loaded for inspection (via
`cartographer_pbstream_map_publisher` or `cartographer_node` with
`-load_state_filename`), the node must not start a new trajectory. This
configuration disables the automatic trajectory start so the node only loads
and publishes the existing state.

## Structure

The file defines:

- **`map_builder`**: 2D trajectory builder enabled (to display a 2D map).
- **`map_frame` / `tracking_frame` / `published_frame` / `odom_frame`**: the
  TF frames.
- **`trajectory_builder_2d`** and **`pose_graph`** options (from
  `transform.lua`).

## Usage

The `visualize_pbstream.launch.py` launch file starts `cartographer_node`
with this configuration together with:

- `-load_state_filename <pbstream>`
- `-load_frozen_state=false`
- `-start_trajectory_with_default_topics=false`

so the node publishes the loaded map's submaps and trajectories in RViz
(`demo_2d.rviz`) without creating a new trajectory.
