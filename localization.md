---
title: Pure localization
parent: Maps and localization
nav_order: 1
---

# Pure localization
{: .no_toc }

Localization means tracking the robot in a saved map without changing it. Cartographer has no separate mode for this. It runs normal SLAM next to the frozen map, keeps only the last few submaps, and matches them against the map. It replaces AMCL, so don't run both.

1. TOC
{:toc}

## Configuration

Save this next to your mapping configuration, for example as `my_robot_2d_localization.lua`:

```lua
include "my_robot_2d.lua"

TRAJECTORY_BUILDER.pure_localization_trimmer = {
  max_submaps_to_keep = 3,
}
POSE_GRAPH.optimize_every_n_nodes = 20

return options
```

- The **trimmer** makes it localization: older submaps are deleted, and the new trajectory is thrown away when it finishes.
- A smaller **`optimize_every_n_nodes`** corrects the position more often. It can't be `0`, because both the corrections and the trimmer run as part of the optimization.

## Start

```bash
ros2 run cartographer_ros cartographer_node \
  -configuration_directory ~/config -configuration_basename my_robot_2d_localization.lua \
  -load_state_filename ~/maps/office.pbstream
```

The map is trajectory 0, state `FROZEN`. The live trajectory is number 1.

For navigation you also need `/map`. Either run Nav2's map server with the [converted map](maps.md#convert-to-a-ros-map), which uses the same `map` frame, or publish only the loaded submaps:

```bash
ros2 run cartographer_ros cartographer_occupancy_grid_node -include_unfrozen_submaps=false
```

*Source: core library `mapping/pose_graph_trimmer.cc`, `mapping/map_builder.cc`, `mapping/internal/2d/pose_graph_2d.cc`.*

## How it finds itself

Without help, the robot is first shown **at the origin of the map**, wherever it really is. The position isn't used for matching yet. Instead, the live trajectory counts as *unconnected*, and a small sample of nodes (`global_sampling_ratio`) is searched for in *whole* submaps. A match above `global_localization_min_score` connects the two and moves the robot to the right place.

Once connected, nodes are matched only against nearby submaps, as in normal loop closure. That is fast and reliable. If no match succeeds for `global_constraint_search_after_n_seconds` (10 s), the whole-submap search starts again.

In our simulated building, which has some symmetry, the first search took 10 to 20 seconds and jumped to wrong places first. Until the pose is right, don't let the robot navigate. Cartographer publishes no "localized" signal and no covariance.

## Give an initial pose

An initial pose avoids that search, because it counts as a connection. Start the node without a trajectory:

```bash
ros2 run cartographer_ros cartographer_node … -start_trajectory_with_default_topics=false
```

Then start one with a pose:

```bash
ros2 service call /start_trajectory cartographer_ros_msgs/srv/StartTrajectory "{
  configuration_directory: '$HOME/config',
  configuration_basename: 'my_robot_2d_localization.lua',
  use_initial_pose: true,
  initial_pose: {position: {x: 2.0, y: 0.5}, orientation: {z: 0.0, w: 1.0}},
  relative_to_trajectory_id: 0}"
```

{: .warning }
> The pose is relative to the **first node of trajectory 0**, not to the `map` frame. The two are close if the robot was level and nothing moved that node, but not in general. `trajectory_query` returns the first node's pose in the `map` frame.

The pose doesn't need to be exact. The error must be smaller than the loop closure search window, which is 7 m and 30° by default in 2D, but closer is safer. The connection lasts 10 s, so give the pose when sensor data is already flowing.

## Use RViz's "2D Pose Estimate"

Cartographer doesn't listen to `/initialpose`, so that button does nothing by itself. This script connects the two. It finishes the live trajectory and starts a new one at the pose you clicked. It is also the way to recover a robot that is lost.

```python
#!/usr/bin/env python3
"""Restart Cartographer's localization at the pose set with RViz's "2D Pose Estimate"."""
import math
import sys

import rclpy
from cartographer_ros_msgs.srv import (
    FinishTrajectory, GetTrajectoryStates, StartTrajectory, TrajectoryQuery)
from geometry_msgs.msg import PoseWithCovarianceStamped
from rclpy.node import Node

MAP_TRAJECTORY = 0   # trajectory of the loaded map
ACTIVE = 0           # value of TrajectoryStates.ACTIVE


def yaw(q):
    return math.atan2(2 * (q.w * q.z + q.x * q.y), 1 - 2 * (q.y * q.y + q.z * q.z))


class Relocalize(Node):

    def __init__(self, directory, basename):
        super().__init__('relocalize')
        self.directory, self.basename = directory, basename
        self.pose = None
        self.create_subscription(PoseWithCovarianceStamped, 'initialpose', self.on_pose, 1)

    def on_pose(self, msg):
        self.pose = msg.pose.pose

    def call(self, srv_type, name, **fields):
        client = self.create_client(srv_type, name)
        client.wait_for_service()
        future = client.call_async(srv_type.Request(**fields))
        rclpy.spin_until_future_complete(self, future)
        self.destroy_client(client)
        return future.result()

    def restart(self, goal):
        states = self.call(GetTrajectoryStates, 'get_trajectory_states').trajectory_states
        for tid, state in zip(states.trajectory_id, states.trajectory_state):
            if state == ACTIVE:
                self.call(FinishTrajectory, 'finish_trajectory', trajectory_id=tid)

        # start_trajectory wants the pose relative to the map's first node.
        origin = self.call(TrajectoryQuery, 'trajectory_query',
                           trajectory_id=MAP_TRAJECTORY).trajectory[0].pose
        dx = goal.position.x - origin.position.x
        dy = goal.position.y - origin.position.y
        a = yaw(origin.orientation)
        b = yaw(goal.orientation) - a

        request = StartTrajectory.Request()
        request.configuration_directory = self.directory
        request.configuration_basename = self.basename
        request.use_initial_pose = True
        request.relative_to_trajectory_id = MAP_TRAJECTORY
        request.initial_pose.position.x = math.cos(a) * dx + math.sin(a) * dy
        request.initial_pose.position.y = -math.sin(a) * dx + math.cos(a) * dy
        request.initial_pose.orientation.z = math.sin(b / 2)
        request.initial_pose.orientation.w = math.cos(b / 2)
        client = self.create_client(StartTrajectory, 'start_trajectory')
        future = client.call_async(request)
        rclpy.spin_until_future_complete(self, future)
        self.get_logger().info(future.result().status.message)


def main():
    rclpy.init()
    node = Relocalize(sys.argv[1], sys.argv[2])
    while rclpy.ok():
        rclpy.spin_once(node)
        if node.pose is not None:
            goal, node.pose = node.pose, None
            node.restart(goal)


if __name__ == '__main__':
    main()
```

```bash
python3 relocalize.py $HOME/config my_robot_2d_localization.lua
```

It is written for 2D maps. The clicked pose is used for `tracking_frame`, so a sensor offset of a few centimeters is ignored, and matching corrects it. In a test, the robot started about 10 m off and was within 0.2 m of the pose from the mapping run a few seconds after the click.

## Tuning localization

| Problem | Try |
|:--|:--|
| Takes too long to find itself | Give an initial pose, or raise `POSE_GRAPH.global_sampling_ratio`, for example to `0.01` |
| Jumps to a wrong place | Raise `constraint_builder.min_score` and `global_localization_min_score` |
| Never finds itself, or drifts away from the map | Lower the same two scores a little, and check that `max_range` and the sensors are the same as when mapping |
| Reacts too slowly | Lower `optimize_every_n_nodes` |
| Uses too much CPU | Lower `constraint_builder.sampling_ratio` and `global_sampling_ratio`. `backpack_2d_localization_evaluation.lua` shows such values. |
| Pose jumps disturb the controller | Control in the `odom` frame, and use `map` only for planning. The jumps are how corrections arrive. |

All of these start with `POSE_GRAPH.`; see [Pose graph options](config-global.md#pose-graph).

## Good to know

- **The live trajectory is not saved.** `write_state` writes only the loaded map again. When the trajectory finishes, its state becomes `DELETED`.
- **Changes in the environment** are tolerated as long as most of the scan still fits. To update the map itself, [extend it](maps.md#extend-a-map).
- **`max_submaps_to_keep` must be at least 2.** With more, local tracking is steadier over long distances, at a higher cost.

*Tested on Jazzy with simulated 2D data: automatic search, initial pose, the script above, and saving. The 3D version and the shipped localization launch files were not tested.*
