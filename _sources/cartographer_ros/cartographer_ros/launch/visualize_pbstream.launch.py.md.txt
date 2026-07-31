# launch/visualize_pbstream.launch.py

`visualize_pbstream.launch.py` loads a saved pose graph and displays it in
RViz without building a new map.

## Launch Arguments

- `pbstream_filename` — the `.pbstream` pose graph to visualize (required).

## Nodes

- **`cartographer_node`** — started with:
  - `-configuration_basename visualize_pbstream.lua`.
  - `-load_state_filename <pbstream_filename>` — loads the saved pose graph.
  - `-load_frozen_state=false`.
  - `-start_trajectory_with_default_topics=false` — no new trajectory is
    created; the node only publishes the loaded state.
- **`rviz2`** — opens `configuration_files/demo_2d.rviz`.

## Usage

```sh
ros2 launch cartographer_ros visualize_pbstream.launch.py \
  pbstream_filename:=/path/to/map.pbstream
```

This publishes the loaded map's submaps and trajectories so they can be
inspected in RViz.
