# launch/offline_backpack_3d.launch.py

`offline_backpack_3d.launch.py` runs offline 3D SLAM with the backpack
configuration, wrapping the generic `offline_node.launch.py`.

## Launch Arguments

- `bag_filenames` — the bag file(s) to replay (required).
- `no_rviz` — whether to start RViz (default `false`).
- `rviz_config` — default `configuration_files/demo_3d.rviz`.
- `configuration_directory` — default the installed `configuration_files`.
- `configuration_basenames` — default `backpack_3d.lua`.
- `urdf_filenames` — default `urdf/backpack_3d.urdf`.

## Actions

- **`IncludeLaunchDescription`** — includes `launch/offline_node.launch.py`,
  forwarding all the launch arguments.
- **`SetRemap`** — remaps `horizontal_laser_3d` → `points2_1` and
  `vertical_laser_3d` → `points2_2` so the demo bag's 3D point-cloud topics
  map to the offline node's expected topics.

## Usage

```sh
ros2 launch cartographer_ros offline_backpack_3d.launch.py \
  bag_filenames:=/path/to/backpack_3d.bag
```

This replays the bag through the offline node with the backpack 3D
configuration and displays the resulting map in RViz.
