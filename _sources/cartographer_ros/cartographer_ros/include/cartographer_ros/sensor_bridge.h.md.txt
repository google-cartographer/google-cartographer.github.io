# sensor_bridge.h

`sensor_bridge.h` declares the `SensorBridge` class, which converts ROS
sensor messages into Cartographer's internal sensor data. It is implemented
in `src/sensor_bridge.cpp`.

## Purpose

`SensorBridge` is the low-level adapter between ROS 2 message types and
Cartographer's `cartographer::sensor` classes. The `Node` and offline node
hand each received sensor message to the `SensorBridge` (via the
`MapBuilderBridge`), which converts it and feeds it to the appropriate
Cartographer trajectory builder.

## Key API

The header declares:

- **Constructor**: `SensorBridge(const int trajectory_id, const TfBridge* tf_bridge, cartographer::mapping::TrajectoryBuilderInterface* trajectory_builder, const SensorBridgeOptions&)`.
- **`HandleLaserScanMessage(const std::string&, const sensor_msgs::msg::LaserScan::ConstSharedPtr&)`** — converts a `LaserScan` into a `cartographer::sensor::PointCloudWithIntensities` and adds it to the trajectory.
- **`HandleMultiEchoLaserScanMessage(...)`** — same for `MultiEchoLaserScan`.
- **`HandlePointCloud2Message(...)`** — converts a `PointCloud2` (optionally transforming it with a `PclPointCloud2` / `pcl` point type) into a `PointCloudWithIntensities`.
- **`HandleImuMessage(...)`** — converts an `Imu` message into a Cartographer `ImuData`.
- **`HandleOdometryMessage(...)`** — converts a `nav_msgs::Odometry` message into a Cartographer `OdometryData`, using the TF bridge to express the pose in the tracking frame.
- **`HandleLandmarkMessage(...)`** — converts a `nav_msgs::Odometry`-like landmark message into `cartographer::sensor::LandmarkData`.

## Helper Types and Functions

The header also defines the `SensorBridgeOptions` struct (containing
`use_odometry`, `num_subdivisions_per_laser_scan`, and the IMU gravity
constant) and helper functions used by the conversions:

- **`ToPointCloudWithIntensities(const sensor_msgs::msg::LaserScan&, float range_max, float time_ratio, float angle_ratio)`** — builds a point cloud from a laser scan, interpolating intensity and time across the scan.
- **`ToCartographer(const sensor_msgs::msg::Imu&, const TfBridge&, const std::string& tracking_frame)`** — converts an IMU message, computing angular velocity and linear acceleration in the tracking frame.
- **`ToCartographer(const nav_msgs::msg::Odometry&, const TfBridge&, const std::string& tracking_frame)`** — converts an odometry message to `OdometryData`.
- **`ToPointCloudWithIntensities(const sensor_msgs::msg::PointCloud2&, const PclPointCloud2&)`** — converts a PCL point cloud.

## Relationship to Other Classes

`SensorBridge` uses `TfBridge` (see `tf_bridge.h`) for frame transforms and
`msg_conversion.h`/`time_conversion.h` for message conversions. Its sensor
handlers are invoked from `MapBuilderBridge::Handle*Message` and from the
online `Node` subscriptions. Full conversion details are in
`src/sensor_bridge.cpp`.

## Cross-References

- [TrajectoryBuilderInterface (cartographer)](../../../../cartographer/mapping/trajectory_builder_interface.md) — Core local SLAM interface this bridge feeds
- [RangeData (cartographer)](../../../../cartographer/sensor/range_data.md) — Core sensor data structure
- [PointCloud (cartographer)](../../../../cartographer/sensor/point_cloud.md) — Point cloud types
- [ImuData (cartographer)](../../../../cartographer/sensor/imu_data.md) — IMU data structure
- [Data (cartographer)](../../../../cartographer/sensor/data.md) — Base sensor data class
- [TfBridge](tf_bridge.h.md) — TF transform conversion
- [MsgConversion](msg_conversion.h.md) — Message conversion utilities
- [TimeConversion](time_conversion.h.md) — Time conversion utilities
