# src/sensor_bridge.cpp

`sensor_bridge.cpp` implements the `SensorBridge` class declared in
`include/cartographer_ros/sensor_bridge.h`.

## Construction

The constructor stores the trajectory id, the `TfBridge` pointer, the
`TrajectoryBuilderInterface`, and the `SensorBridgeOptions`.

## Laser Scan Handling

`HandleLaserScanMessage`:

1. Uses `ToPointCloudWithIntensities` (from `msg_conversion.h`) to turn the
   `sensor_msgs/LaserScan` into a `PointCloudWithIntensities`. The scan's
   range, angle, and time fields are interpolated across the scan.
2. Transforms the point cloud into the tracking frame using the `TfBridge`
   and the `point_cloud.tracking_frame`/`point_cloud.time`.
3. Hands the result to the trajectory builder's `AddRangeData`, splitting the
   point cloud into `num_subdivisions_per_laser_scan` subdivisions.

The multi-echo variant handles `MultiEchoLaserScan` messages the same way,
averaging the multiple echoes into a single range value.

## Point Cloud Handling

`HandlePointCloud2Message`:

1. Converts the ROS `PointCloud2` into a PCL `PclPointCloud2`.
2. Calls `ToTimedPointCloudOriginData` to produce a timed point cloud with an
   origin time (the laser's start time, taken from the point cloud header).
3. Transforms the cloud into the tracking frame via the `TfBridge`.
4. Feeds the result to the trajectory builder as `AddRangeData` with the
   original origin data.

## IMU Handling

`HandleImuMessage` converts the `sensor_msgs/Imu` into
`cartographer::sensor::ImuData` via `ToCartographer`, which:

- Reads angular velocity and linear acceleration from the message.
- Uses the `TfBridge` to rotate both vectors into the tracking frame.
- Adds the IMU gravity acceleration to the linear acceleration.

## Odometry Handling

`HandleOdometryMessage` converts the `nav_msgs/Odometry` into
`cartographer::sensor::OdometryData` via `ToCartographer`, which:

- Extracts the pose from the message.
- Transforms it into the tracking frame using the `TfBridge`.
- Produces the `OdometryData` (pose + time) for the pose graph.

## Landmark Handling

`HandleLandmarkMessage` converts the incoming landmark message into
`cartographer::sensor::LandmarkData`: it maps each landmark observation's
position (already in the tracking frame) into a `LandmarkObservation` with
the landmark id and tracking-frame pose, and groups them by time.

## Options

`SensorBridgeOptions` controls behavior:

- `use_odometry` — if false, odometry messages are dropped.
- `num_subdivisions_per_laser_scan` — the number of `LaserFan3D` subdivisions
  per scan message.
- `imu_gravity_time_constant` — the smoothing constant used when adding IMU
  gravity.

These options come from the Lua configuration through `TrajectoryOptions`.
