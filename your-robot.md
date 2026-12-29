---
title: Your own robot
nav_order: 4
has_children: true
has_toc: false
---

# Your own robot
{: .no_toc }

This page explains what Cartographer needs from your robot. Two complete examples follow: [2D](robot-2d.md) for a robot with a laser scanner, and [3D](robot-3d.md) for one with a multi-beam lidar.

1. TOC
{:toc}

## 2D or 3D?

Choose **2D** for a robot that drives on flat floors, even if it has a 3D lidar. It is simpler, much cheaper to compute, and gives you a map for navigation directly. Choose **3D** if the robot tilts, climbs or flies, or if you need its full 3D position.

## Sensors

| Sensor | 2D | 3D |
|:--|:--|:--|
| Laser scanner or lidar | **required** | **required**, multi-beam or moving |
| IMU | optional, recommended | **required** |
| Wheel odometry | optional, recommended | optional |
| GPS, landmarks | optional | optional |

### Topics

These are the names Cartographer subscribes to. [Remap](#remapping) them to match your robot.

| Topic | Type | Subscribed when |
|:--|:--|:--|
| `scan` | `sensor_msgs/msg/LaserScan` | `num_laser_scans = 1` (`scan_1`, `scan_2`… if more) |
| `echoes` | `sensor_msgs/msg/MultiEchoLaserScan` | `num_multi_echo_laser_scans = 1` (`echoes_1`… if more) |
| `points2` | `sensor_msgs/msg/PointCloud2` | `num_point_clouds = 1` (`points2_1`… if more) |
| `imu` | `sensor_msgs/msg/Imu` | 3D always; 2D if `TRAJECTORY_BUILDER_2D.use_imu_data = true` |
| `odom` | `nav_msgs/msg/Odometry` | `use_odometry = true` |
| `fix` | `sensor_msgs/msg/NavSatFix` | `use_nav_sat = true` |
| `landmark` | `cartographer_ros_msgs/msg/LandmarkList` | `use_landmarks = true` |

{: .warning }
> Cartographer processes data in time order, so it waits until **every** enabled sensor has delivered something. If one of them is silent, nothing happens at all: no error, no map. Enable only what you really have. (Landmarks are an exception by default.)

All subscriptions use the sensor-data QoS profile (best effort, volatile), so they match any publisher.

### Laser scans

- `header.stamp` must be the time of the **first** beam.
- Set `time_increment` if the scanner takes noticeable time to sweep. If it is 0, keep `num_subdivisions_per_laser_scan = 1`. Otherwise all but the first piece of each scan is thrown away.
- `range_min` and `range_max` must be right. Readings outside them are ignored.
- Only the first echo of a multi-echo scan is used.

### Point clouds

Cartographer reads the fields `x`, `y`, `z`, and optionally `intensity` and `time`. All of them must be `FLOAT32`.

`time` is the time of each point in seconds, relative to `header.stamp`. The last point in the message must have the largest value. With `time`, Cartographer corrects the distortion caused by movement during the sweep.

Drivers differ here. Some name the field `t` or `timestamp`, or store integer nanoseconds. Cartographer then ignores it, treats all points as simultaneous, and the map becomes blurred. Check with:

```bash
ros2 topic echo --once --field fields /your_lidar/points
```

If your driver has no `FLOAT32` field called `time`, convert the cloud in a small node of your own, or configure the driver to publish smaller messages more often. Every message has its own time stamp, so small messages also reduce the distortion.

### IMU

- It must include gravity: about 9.81 m/s² upwards at rest, in m/s².
- Angular velocity is in rad/s.
- The orientation field is not used.
- `linear_acceleration_covariance[0]` and `angular_velocity_covariance[0]` must not be `-1`. That means "not measured", and the node aborts.
- `cartographer_rosbag_validate` recommends 200 Hz or more, and reports gaps longer than 0.05 s.

### Odometry

- The pose is used. The twist is not.
- `child_frame_id` must be a frame of your robot, connected to `tracking_frame` in TF.
- It must be continuous, without jumps.

### GPS

Set `use_nav_sat = true`. Three things are specific to this package:

- Set `POSE_GRAPH.optimization_problem.fixed_frame_pose_rotation_weight = 0.`. A GPS fix has no heading, but the node passes on a heading of zero, and with the default weight the optimizer pulls the robot towards it.
- `header.frame_id` is ignored. The antenna is assumed to be at `tracking_frame`.
- If fixes come irregularly, set `TRAJECTORY_BUILDER.collate_fixed_frame = false`, or SLAM will wait for each one.

GPS only affects global SLAM. The map frame is *not* aligned with north. *(From the code; not tested.)*

### Landmarks

Publish a [`LandmarkList`](messages.md#landmarklist) for each observation of a marker such as an AprilTag, with the marker's pose relative to the sensor. Good starting weights depend on your detector. For comparison, local SLAM poses are weighted with `1e5`. *(From the code; not tested.)*

## TF frames

### What you provide

1. Fixed transforms from the robot's base to every sensor, normally from a URDF through `robot_state_publisher`.
2. If you have odometry, the transform `odom → base_link` (or `base_footprint`), from your robot driver.

Every frame that appears in a sensor message's `header.frame_id` must be connected to `tracking_frame`. Frame names must not start with `/`.

### What Cartographer provides

Either `map → published_frame`, or `map → odom_frame → published_frame`. In TF a frame can have only one parent, so `published_frame` must be the **root** of the tree your robot already publishes.

| Your robot publishes | `published_frame` | `provide_odom_frame` | Resulting tree |
|:--|:--|:--|:--|
| `odom → base_link` | `"odom"` | `false` | map → *odom → base_link → sensors* |
| No odometry TF | `"base_link"` | `true` | map → odom → *base_link → sensors* |
| No odometry TF, and you don't want an `odom` frame | `"base_link"` | `false` | map → *base_link → sensors* |

The parts in italics come from your robot. If the base of your URDF is `base_footprint`, use that instead of `base_link`.

With `provide_odom_frame = true`, the `odom` frame is Cartographer's own smooth estimate. Nav2 can use it as an odometry frame.

### Choosing tracking_frame

- **With an IMU:** use the IMU's frame, or another frame at exactly the same position. The node aborts if they are more than 0.01 mm apart. Any rotation is fine.
- **Without an IMU:** use the base frame.

### Example URDF

Cartographer needs only the frames, not meshes or shapes. This one fits both examples if you replace the numbers with your own measurements:

```xml
<?xml version="1.0"?>
<robot name="my_robot">
  <link name="base_footprint"/>
  <link name="base_link"/>
  <link name="laser"/>
  <link name="imu_link"/>

  <joint name="base_joint" type="fixed">
    <parent link="base_footprint"/>
    <child link="base_link"/>
    <origin xyz="0 0 0.1" rpy="0 0 0"/>
  </joint>
  <joint name="laser_joint" type="fixed">
    <parent link="base_link"/>
    <child link="laser"/>
    <origin xyz="0.1007 0 0.1" rpy="0 0 0"/>
  </joint>
  <joint name="imu_joint" type="fixed">
    <parent link="base_link"/>
    <child link="imu_link"/>
    <origin xyz="0 0 0" rpy="0 0 0"/>
  </joint>
</robot>
```

Measure the angles carefully. One degree of error moves a wall 10 m away by 17 cm.

## Remapping

Remap **from the name Cartographer uses to the name on your robot**:

```bash
ros2 run cartographer_ros cartographer_node … --ros-args -r scan:=/front_laser/scan -r imu:=/imu/data
```

In a launch file, this is `remappings=[('scan', '/front_laser/scan'), ('imu', '/imu/data')]`.

{: .warning }
> The **offline node is the other way round**: there you rename the topics *in the bag* to the names Cartographer uses, as in `-r /front_laser/scan:=scan`. See [Remapping in the offline node](offline-node.md#remapping).

## Time

Every message must have a correct time stamp from the same clock, and TF must use that clock too. In simulation, or when playing a bag, set `use_sim_time` to `true` on every node and play the bag with `--clock`.

## Check your data first

Record a short bag, then check it before you tune anything:

```bash
ros2 bag record -o test_run /scan /imu /odom /tf /tf_static
ros2 run cartographer_ros cartographer_rosbag_validate -bag_filename test_run
```

It reports gaps, overlapping or repeated measurements, delayed time stamps and an IMU without gravity. See [Command-line tools](cli-tools.md#cartographer_rosbag_validate).

*Source: `src/node.cpp`, `src/sensor_bridge.cpp`, `src/msg_conversion.cpp`, `src/tf_bridge.cpp`, `src/node_options.cpp`, `src/trajectory_options.cpp`, and the core library's `mapping/internal/collated_trajectory_builder.cc`.*
