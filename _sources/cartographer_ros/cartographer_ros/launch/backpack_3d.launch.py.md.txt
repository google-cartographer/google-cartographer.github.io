# launch/backpack_3d.launch.py

`backpack_3d.launch.py` is the ROS 2 launch file for online 3D SLAM with the
Cartographer backpack.

## Launch Arguments

- `use_sim_time` — whether to use simulated time (default `False`).

## Nodes

The launch file starts three nodes:

- **`robot_state_publisher`** — publishes the TF tree from
  `urdf/backpack_3d.urdf` (passed as `robot_description`).
- **`cartographer_node`** — the online SLAM node, started with:
  - `-configuration_directory` pointing at the installed `configuration_files`.
  - `-configuration_basename backpack_3d.lua`.
  - Remappings of `points2_1` → `horizontal_laser_3d` and `points2_2` →
    `vertical_laser_3d` so the demo bag's 3D point-cloud topics map to the
    node's expected topics.
- **`cartographer_occupancy_grid_node`** — publishes the 2D occupancy grid
  at 0.05 m resolution.

## Usage

```sh
ros2 launch cartographer_ros backpack_3d.launch.py
```

This is the base 3D mapping launch. The demo variant
(`demo_backpack_3d.launch.py`) includes this file and adds bag playback and
RViz (`demo_3d.rviz`).
