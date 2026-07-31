# launch/taurob_tracker.launch.py

`taurob_tracker.launch.py` is the base ROS 2 launch file for SLAM with the
Taurob Tracker robot.

## Launch Arguments

- `use_sim_time` — whether to use simulated time (default `False`).

## Nodes

- **`cartographer_node`** — started with:
  - `-configuration_basename taurob_tracker.lua`.
  - Remappings of `scan` → `/spin_laser/scan` and `imu` → `/imu/data`.
- **`cartographer_occupancy_grid_node`** — publishes the occupancy grid at
  0.05 m resolution.

## Usage

```sh
ros2 launch cartographer_ros taurob_tracker.launch.py
```

The demo variant (`demo_taurob_tracker.launch.py`) includes this launch and
adds bag playback and RViz.
