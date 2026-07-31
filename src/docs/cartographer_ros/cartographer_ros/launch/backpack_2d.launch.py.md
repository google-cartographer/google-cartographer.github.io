# launch/backpack_2d.launch.py

`backpack_2d.launch.py` is the ROS 2 launch file for online 2D SLAM with the
Cartographer backpack.

## Launch Arguments

- `use_sim_time` — whether to use simulated time (default `False`).

## Nodes

The launch file starts three nodes:

- **`robot_state_publisher`** — publishes the TF tree from
  `urdf/backpack_2d.urdf` (read from the package share and passed as the
  `robot_description` parameter), so the fixed transforms between the laser,
  the IMU, and the base frame are available.
- **`cartographer_node`** — the online SLAM node, started with:
  - `-configuration_directory` pointing at the installed `configuration_files`.
  - `-configuration_basename backpack_2d.lua`.
  - A remapping of `echoes` to `horizontal_laser_2d` so the demo bag's scan
    topic maps to the node's expected topic.
- **`cartographer_occupancy_grid_node`** — publishes the 2D occupancy grid
  at 0.05 m resolution.

## Usage

```sh
ros2 launch cartographer_ros backpack_2d.launch.py
```

This is the base 2D mapping launch. The demo variants
(`demo_backpack_2d.launch.py`) include this file and add bag playback and
RViz.
