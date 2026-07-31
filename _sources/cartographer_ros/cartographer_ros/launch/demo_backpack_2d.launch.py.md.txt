# launch/demo_backpack_2d.launch.py

`demo_backpack_2d.launch.py` is the full 2D backpack demo: it runs the base
2D SLAM launch, plays a recorded bag, and opens RViz.

## Launch Arguments

- `bag_filename` — the ROS 2 bag file to replay (required).

## Nodes and Actions

- **`IncludeLaunchDescription`** — includes `launch/backpack_2d.launch.py`
  with `use_sim_time` set to `True` (so the nodes follow the bag's clock).
- **`rviz2`** — starts RViz with `configuration_files/demo_2d.rviz`,
  shutting down when RViz exits.
- **`ros2 bag play`** — an `ExecuteProcess` that plays the given bag with
  `--clock` so the `/clock` topic drives simulated time.

## Usage

```sh
ros2 launch cartographer_ros demo_backpack_2d.launch.py \
  bag_filename:=/path/to/backpack_2d.bag
```

This replays the recorded backpack 2D data and shows the live-built map in
RViz.
