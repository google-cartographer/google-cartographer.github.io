# launch/offline_mir_100_rviz.launch.py

`offline_mir_100_rviz.launch.py` runs offline 2D SLAM with the Mir-100 robot
configuration and displays the result in RViz.

## Launch Arguments

- `bag_filename` — the Mir-100 bag file to replay (required).
- `no_rviz` — whether to start RViz (default `False`).
- `keep_running` — whether the offline node keeps running after the bag is
  consumed (default `False`).

## Nodes

- **`cartographer_offline_node`** — started with:
  - `-configuration_basename mir-100-mapping.lua`.
  - `-urdf_filenames urdf/mir-100.urdf`.
  - `-use_bag_transforms false` (the URDF supplies the fixed transforms).
  - `-keep_running` from the launch argument.
  - Remappings that adapt the config's expected topics to the Mir-100 bag's
    topic names:
    - `f_scan` → `scan_1`
    - `b_scan` → `scan_2`
    - `imu_data` → `imu`
    - `odom` → `ignore_odom`
    - `odom_enc` → `odom`
- **`rviz2`** — opens `configuration_files/demo_2d.rviz`.

## Usage

```sh
ros2 launch cartographer_ros offline_mir_100_rviz.launch.py \
  bag_filename:=/path/to/mir100.bag
```

This replays the Mir-100 bag with its two scanners and IMU, builds the map,
and shows it in RViz.
