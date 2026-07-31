# src/msg_conversion_test.cpp

`msg_conversion_test.cpp` contains unit tests for the conversion helpers in
`msg_conversion.h`.

## Test Coverage

The tests verify the conversion functions round-trip correctly:

- **Rigid transform conversions**: `ToRigid3d(ToGeometryMsgPose(r)) == r`
  for a set of sample poses, and `ToRigid2d` extracts the correct yaw.
- **Quaternion conversions**: `ToEigen(geometry_msgs::Quaternion)` produces
  the expected Eigen quaternion for sample values.
- **Laser scan conversion**: building a `PointCloudWithIntensities` from a
  `sensor_msgs::LaserScan` produces the expected cartesian points, skipping
  out-of-range and invalid ranges.
- **Point cloud conversion**: converting a `PointCloud2` to and from a
  Cartographer point cloud preserves the points.

Each test uses gtest fixtures and explicit expected values so a regression in
the conversion math is caught immediately.

## Build

The test is built by `CMakeLists.txt` and requires `gtest`/`gmock`.
