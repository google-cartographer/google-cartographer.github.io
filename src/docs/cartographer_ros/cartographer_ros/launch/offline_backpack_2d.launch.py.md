# launch/offline_backpack_2d.launch.py

`offline_backpack_2d.launch.py` runs offline 2D SLAM with the backpack
configuration, wrapping the generic `offline_node.launch.py`.

## Launch Arguments

- `bag_filenames` — the bag file(s) to replay (required).
- `no_rviz` — whether to start RViz (default `false`).
- `rviz_config` — default `configuration_files/demo_2d.rviz`.
- `configuration_directory` — default the installed `configuration_files`.
- `configuration_basenames` — default `backpack_2d.lua`.
- `urdf_filenames` — default `urdf/backpack_2d.urdf`.

## Actions

- **`IncludeLaunchDescription`** — includes `launch/offline_node.launch.py`,
  forwarding all the launch arguments.
- **`SetRemap`** — remaps `horizontal_laser_2d` → `echoes` so the demo bag's
  scan topic maps to the offline node's expected topic.

## Usage

```sh
ros2 launch cartographer_ros offline_backpack_2d.launch.py \
  bag_filenames:=/path/to/backpack_2d.bag
```

This replays the bag through the offline node with the backpack 2D
configuration and displays the resulting map in RViz.
