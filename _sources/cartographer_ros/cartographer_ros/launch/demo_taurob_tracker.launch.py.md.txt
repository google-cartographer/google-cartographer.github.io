# launch/demo_taurob_tracker.launch.py

`demo_taurob_tracker.launch.py` demonstrates 2D SLAM with the Taurob Tracker
robot.

## Launch Arguments

- `bag_filename` — the bag file with the Taurob data (required).

## Nodes and Actions

- **`IncludeLaunchDescription`** — includes
  `launch/taurob_tracker.launch.py` with `use_sim_time` set to `True`.
- **`rviz2`** — opens `configuration_files/demo_3d.rviz`.
- **`ros2 bag play`** — replays the bag with `--clock`.

## Usage

```sh
ros2 launch cartographer_ros demo_taurob_tracker.launch.py \
  bag_filename:=/path/to/taurob_tracker.bag
```

The underlying `taurob_tracker.launch.py` starts `cartographer_node` with the
`taurob_tracker.lua` configuration.
