# src/msg_conversion.cpp

`msg_conversion.cpp` implements the free conversion functions declared in
`include/cartographer_ros/msg_conversion.h`.

## Rigid Transform Conversions

- `ToGeometryMsgPose(Rigid3d)` — extracts the translation and rotation and
  fills a `geometry_msgs/Pose`.
- `ToRigid3d(geometry_msgs/Pose)` — converts a pose message back to a
  `Rigid3d` (validating the quaternion with `Eigen::Quaterniond::FromTwoVectors`
  style normalization).
- `ToRigid2d(geometry_msgs/Pose)` — converts to a `Rigid2d`, taking the yaw
  from the quaternion.
- `ToEigen(geometry_msgs/Quaternion)` — converts a ROS quaternion to an
  Eigen quaternion, normalizing it.
- `ToEigen(geometry_msgs/Point)` / `ToGeometryMsgPoint(Eigen::Vector3d)` —
  point conversions.
- `ToGeometryMsgTransform(Rigid3d)` — converts to a `geometry_msgs/Transform`.

## Point Cloud Conversions

- `ToPointCloudWithIntensities(LaserScan, range_max, time_ratio, angle_ratio)`:
  - Iterates over the scan's ranges, skipping invalid (inf/NaN/out-of-range)
    points.
  - Computes the cartesian point from range and angle, filling the intensity
    (reflectivity) and time from the scan's `intensities`/`time_increment`.
  - Returns a `cartographer::sensor::PointCloudWithIntensities` whose
    `point_cloud` carries `TimedPointCloudOriginData`.
- `ToPointCloud2(PointCloud)` — converts a Cartographer point cloud (with
  optional intensities) into a `sensor_msgs/PointCloud2` with the standard
  `x/y/z` fields plus `intensity` when present.
- `ToTimedPointCloud(PointCloud2, PclPointCloud2)` — converts a PCL point
  cloud into a `cartographer::sensor::TimedPointCloud`, using the PCL
  point's `time` field (or the origin time) to stamp each point.
- `ToTimedPointCloudOriginData(...)` — adds the origin time (the start of the
  laser sweep) so Cartographer can correct for motion within the sweep.

## Validation

Conversions validate inputs: a `LaserScan` with no valid ranges, or a
`PointCloud2` whose fields are missing, produces a log warning and an empty
result, which the caller treats as "no measurement".
