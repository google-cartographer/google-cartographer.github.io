# msg_conversion.h

`msg_conversion.h` declares free functions that convert between ROS 2 message
types and Cartographer's internal types. It is implemented in
`src/msg_conversion.cpp`.

## Purpose

This header holds the pure conversion helpers used across the package. It is
the glue between `sensor_msgs`/`geometry_msgs` types and the
`cartographer::transform` and `cartographer::sensor` types. The conversions
here are exercised directly by the unit tests in `msg_conversion_test.cpp`.

## Key Functions

The header declares:

- **Rigid transforms**:
  - `geometry_msgs::msg::Pose ToGeometryMsgPose(const cartographer::transform::Rigid3d&)` — converts a `Rigid3d` to a `geometry_msgs::Pose`.
  - `cartographer::transform::Rigid3d ToRigid3d(const geometry_msgs::msg::Pose&)` — the inverse conversion.
  - `cartographer::transform::Rigid2d ToRigid2d(const geometry_msgs::msg::Pose&)` — converts to a 2D transform, dropping the Z component.
  - `Eigen::Quaterniond ToEigen(const geometry_msgs::msg::Quaternion&)` — converts a ROS quaternion to an Eigen quaternion.
  - `geometry_msgs::msg::Point ToGeometryMsgPoint(const Eigen::Vector3d&)` and `Eigen::Vector3d ToEigen(const geometry_msgs::msg::Point&)` — point conversions.
  - `geometry_msgs::msg::Transform ToGeometryMsgTransform(const cartographer::transform::Rigid3d&)` — converts to a `Transform` message.

- **Sensor data**:
  - `cartographer::sensor::PointCloudWithIntensities ToPointCloudWithIntensities(const sensor_msgs::msg::LaserScan&, float range_max, float time_ratio, float angle_ratio)` — builds a point cloud from a `LaserScan`.
  - `sensor_msgs::msg::PointCloud2 ToPointCloud2(const cartographer::sensor::PointCloud&)` — converts a Cartographer point cloud to a `PointCloud2` message.
  - `cartographer::sensor::TimedPointCloud ToTimedPointCloud(const sensor_msgs::msg::PointCloud2&, const PclPointCloud2&)` — converts a PCL point cloud to a timed point cloud.
  - `cartographer::sensor::TimedPointCloudOriginData ToTimedPointCloudOriginData(const sensor_msgs::msg::PointCloud2&, const PclPointCloud2&, const double origin_time)` — adds the origin time for Cartographer's multi-tripod handling.

- **Tracks/landmarks**: helpers to build `cartographer::sensor::LandmarkData` and to convert landmark observations into the ROS landmark list message type.

## Error Handling

The conversions validate message fields (e.g. that ranges in a `LaserScan`
are finite and within range) and log a warning and drop the measurement if
the data is invalid, rather than failing the whole node.

The behavior is covered by the tests in `src/msg_conversion_test.cpp`.
