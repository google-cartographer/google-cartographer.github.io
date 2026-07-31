# launch/demo_backpack_3d.launch.py

`demo_backpack_3d.launch.py` is the full 3D backpack demo: it runs the base
3D SLAM launch, plays a recorded bag, and opens RViz.

## Launch Arguments

- `bag_filename` — the ROS 2 bag file to replay (required).

## Nodes and Actions

- **`IncludeLaunchDescription`** — includes `launch/backpack_3d.launch.py`
  with `use_sim_time` set to `True`.
- **`rviz2`** — starts RViz with `configuration_files/demo_3d.rviz`,
  shutting down when RViz exits.
- **`ros2 bag play`** — an `ExecuteProcess` that plays the given bag with
  `--clock`.

## Usage

```sh
ros2 launch cartographer_ros demo_backpack_3d.launch.py \
  bag_filename:=/path/to/backpack_3d.bag
```

This replays the recorded backpack 3D data and shows the live-built 3D map in
RViz.
