---
title: 2D example
parent: Your own robot
nav_order: 1
---

# 2D example
{: .no_toc }

A wheeled robot with one laser scanner, an IMU and wheel odometry. It publishes `/scan`, `/imu` and `/odom`, and its driver publishes the TF transform `odom → base_footprint`.

1. TOC
{:toc}

## Create a package

```bash
cd ~/my_ws/src
ros2 pkg create my_robot_slam --build-type ament_cmake
cd my_robot_slam && mkdir config launch urdf && rm -r include src
```

Replace `CMakeLists.txt` with:

```cmake
cmake_minimum_required(VERSION 3.8)
project(my_robot_slam)
find_package(ament_cmake REQUIRED)
install(DIRECTORY config launch urdf DESTINATION share/${PROJECT_NAME})
ament_package()
```

Add these lines to `package.xml`, before `<export>`:

```xml
<exec_depend>cartographer_ros</exec_depend>
<exec_depend>cartographer_rviz</exec_depend>
<exec_depend>launch_ros</exec_depend>
<exec_depend>robot_state_publisher</exec_depend>
<exec_depend>rviz2</exec_depend>
```

Save the [example URDF](your-robot.md#example-urdf) as `urdf/my_robot.urdf`, with your own measurements.

## Configuration

Save this as `config/my_robot_2d.lua`:

```lua
include "map_builder.lua"
include "trajectory_builder.lua"

options = {
  map_builder = MAP_BUILDER,
  trajectory_builder = TRAJECTORY_BUILDER,

  -- Frames
  map_frame = "map",
  tracking_frame = "imu_link",       -- the IMU's frame; use "base_link" if you have no IMU
  published_frame = "odom",          -- the root of your robot's TF tree
  odom_frame = "odom",               -- only used if provide_odom_frame is true
  provide_odom_frame = false,        -- false: something else publishes odom -> base
  publish_frame_projected_to_2d = true,

  -- Sensors
  num_laser_scans = 1,               -- topic: scan
  num_multi_echo_laser_scans = 0,
  num_point_clouds = 0,
  num_subdivisions_per_laser_scan = 1,
  use_odometry = true,               -- topic: odom
  use_nav_sat = false,
  use_landmarks = false,

  -- Timing
  lookup_transform_timeout_sec = 0.2,
  submap_publish_period_sec = 0.3,
  pose_publish_period_sec = 5e-3,
  trajectory_publish_period_sec = 30e-3,

  -- Use every message
  rangefinder_sampling_ratio = 1.,
  odometry_sampling_ratio = 1.,
  fixed_frame_pose_sampling_ratio = 1.,
  imu_sampling_ratio = 1.,
  landmarks_sampling_ratio = 1.,
}

MAP_BUILDER.use_trajectory_builder_2d = true

TRAJECTORY_BUILDER_2D.use_imu_data = true          -- topic: imu
TRAJECTORY_BUILDER_2D.min_range = 0.2              -- just beyond the robot's own body
TRAJECTORY_BUILDER_2D.max_range = 12.              -- your lidar's reliable range
TRAJECTORY_BUILDER_2D.missing_data_ray_length = 5.
TRAJECTORY_BUILDER_2D.num_accumulated_range_data = 1

return options
```

Each option is explained in [Configuration](configuration.md). Change these first:

| If your robot has… | Change |
|:--|:--|
| No IMU | `tracking_frame = "base_link"` and `TRAJECTORY_BUILDER_2D.use_imu_data = false` |
| No odometry | `use_odometry = false`, `published_frame = "base_footprint"` and `provide_odom_frame = true` |
| Neither, or a slow or low-cost laser | Both of the above, and `TRAJECTORY_BUILDER_2D.use_online_correlative_scan_matching = true` |
| Two laser scanners | `num_laser_scans = 2` and `num_accumulated_range_data = 2`. Topics become `scan_1` and `scan_2`. |
| A 3D lidar | `num_laser_scans = 0`, `num_point_clouds = 1`, topic `points2`. Set [`min_z` and `max_z`](config-2d.md#general) to the slice of height to map. |

## Launch file

Save this as `launch/slam.launch.py`:

```python
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.conditions import IfCondition
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node
from launch_ros.parameter_descriptions import ParameterValue


def generate_launch_description():
    share = get_package_share_directory('my_robot_slam')
    with open(os.path.join(share, 'urdf', 'my_robot.urdf')) as f:
        robot_description = f.read()

    use_sim_time = ParameterValue(LaunchConfiguration('use_sim_time'), value_type=bool)

    return LaunchDescription([
        DeclareLaunchArgument('use_sim_time', default_value='false',
                              description='true in simulation or when playing a bag'),
        DeclareLaunchArgument('configuration_basename', default_value='my_robot_2d.lua'),
        DeclareLaunchArgument('resolution', default_value='0.05'),
        DeclareLaunchArgument('rviz', default_value='true'),

        # Publishes the fixed transforms from the URDF.
        # Remove it if your robot's bringup already runs one.
        Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            parameters=[{'robot_description': robot_description,
                         'use_sim_time': use_sim_time}],
        ),

        # SLAM. Cartographer's settings are command-line flags, not ROS parameters.
        Node(
            package='cartographer_ros',
            executable='cartographer_node',
            output='screen',
            arguments=[
                '-configuration_directory', os.path.join(share, 'config'),
                '-configuration_basename', LaunchConfiguration('configuration_basename'),
            ],
            parameters=[{'use_sim_time': use_sim_time}],
            remappings=[
                # (name Cartographer uses, name on your robot)
                ('scan', 'scan'),
                ('imu', 'imu'),
                ('odom', 'odom'),
            ],
        ),

        # Turns the submaps into a nav_msgs/OccupancyGrid on /map.
        Node(
            package='cartographer_ros',
            executable='cartographer_occupancy_grid_node',
            arguments=['-resolution', LaunchConfiguration('resolution'),
                       '-publish_period_sec', '1.0'],
            parameters=[{'use_sim_time': use_sim_time}],
        ),

        Node(
            package='rviz2',
            executable='rviz2',
            parameters=[{'use_sim_time': use_sim_time}],
            condition=IfCondition(LaunchConfiguration('rviz')),
        ),
    ])
```

{: .note }
> Many examples, including the shipped launch files, pass `{'resolution': 0.05}` to the occupancy grid node as a ROS parameter. That [has no effect](occupancy-grid-node.md#the-resolution-parameter-does-nothing). Use the `-resolution` flag, as above.

## Run it

```bash
cd ~/my_ws && colcon build --packages-select my_robot_slam && source install/setup.bash

ros2 launch my_robot_slam slam.launch.py                      # on the robot
ros2 launch my_robot_slam slam.launch.py use_sim_time:=true   # with a simulator or a bag
```

To test with a recording, play it in a second terminal with `ros2 bag play my_bag --clock`. Always start the bag from the beginning: `--start-offset` can skip the fixed transforms in `/tf_static`.

In RViz, set *Fixed Frame* to `map`, and add a *Map* display on `/map` and a [*SubmapsDisplay*](rviz.md).

## Check that it works

```bash
ros2 topic hz /submap_list                  # about 3.3 Hz
ros2 run tf2_ros tf2_echo map base_link     # changes as the robot moves
```

If nothing appears, see [No map and no error](troubleshooting.md#no-map-and-no-error). If the map looks wrong, see [Tuning](tuning.md). When it looks right, [save it](maps.md#save-the-state).

*The configuration, URDF and launch file on this page were tested on Jazzy with simulated data.*
