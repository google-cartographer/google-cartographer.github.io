# launch/demo_backpack_3d_localization.launch.py

`demo_backpack_3d_localization.launch.py` demonstrates 3D localization: it
loads a previously built 3D map and localizes a robot within it using a bag
of live sensor data.

## Launch Arguments

- `bag_filename` — the bag file with the localization data (required).
- `load_state_filename` — the `.pbstream` map to localize against (required).

## Nodes and Actions

- **`robot_state_publisher`** — publishes the TF tree from
  `urdf/backpack_3d.urdf`.
- **`cartographer_node`** — started with:
  - `-configuration_basename backpack_3d_localization.lua`.
  - `-load_state_filename <load_state_filename>`.
  - Remappings of `points2_1` → `horizontal_laser_3d` and `points2_2` →
    `vertical_laser_3d`.
- **`cartographer_occupancy_grid_node`** — publishes the occupancy grid at
  0.05 m resolution.
- **`rviz2`** — opens `configuration_files/demo_3d.rviz`.
- **`ros2 bag play`** — replays the bag with `--clock`.

## Usage

```sh
ros2 launch cartographer_ros demo_backpack_3d_localization.launch.py \
  bag_filename:=/path/to/localization.bag \
  load_state_filename:=/path/to/map.pbstream
```

The node localizes the robot within the loaded 3D map.
