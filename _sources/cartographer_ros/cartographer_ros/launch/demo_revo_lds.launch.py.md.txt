# launch/demo_revo_lds.launch.py

`demo_revo_lds.launch.py` demonstrates 2D SLAM with the Revo LDS laser
scanner.

## Launch Arguments

- `bag_filename` — the bag file with the Revo LDS data (required).

## Nodes and Actions

- **`robot_state_publisher`** — publishes the TF tree from
  `urdf/backpack_2d.urdf` (used for the fixed sensor frames).
- **`cartographer_node`** — started with:
  - `-configuration_basename revo_lds.lua`.
  - A remapping of `scan` → `horizontal_laser_2d` so the demo bag's scan topic
    maps to the node's expected topic.
- **`cartographer_occupancy_grid_node`** — publishes the occupancy grid at
  0.05 m resolution.
- **`rviz2`** — opens `configuration_files/demo_2d.rviz`.
- **`ros2 bag play`** — replays the bag with `--clock`.

## Usage

```sh
ros2 launch cartographer_ros demo_revo_lds.launch.py \
  bag_filename:=/path/to/revo_lds.bag
```
