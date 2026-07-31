# launch/demo_backpack_2d_localization.launch.py

`demo_backpack_2d_localization.launch.py` demonstrates 2D localization: it
loads a previously built map and localizes a robot within it using a bag of
live sensor data.

## Launch Arguments

- `bag_filename` — the bag file with the localization data (required).
- `load_state_filename` — the `.pbstream` map to localize against (required).

## Nodes and Actions

- **`robot_state_publisher`** — publishes the TF tree from
  `urdf/backpack_2d.urdf`.
- **`cartographer_node`** — started with:
  - `-configuration_basename backpack_2d_localization.lua`.
  - `-load_state_filename <load_state_filename>` — loads the map to localize
    within.
  - A remapping of `echoes` → `horizontal_laser_2d`.
- **`cartographer_occupancy_grid_node`** — publishes the occupancy grid at
  0.05 m resolution.
- **`rviz2`** — opens `configuration_files/demo_2d.rviz`.
- **`ros2 bag play`** — replays the bag with `--clock`.

## Usage

```sh
ros2 launch cartographer_ros demo_backpack_2d_localization.launch.py \
  bag_filename:=/path/to/localization.bag \
  load_state_filename:=/path/to/map.pbstream
```

The node localizes the robot within the loaded map, and RViz shows the robot
pose tracking the live data.
