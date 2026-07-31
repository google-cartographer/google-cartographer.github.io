# src/map_builder_bridge.cpp

`map_builder_bridge.cpp` implements the `MapBuilderBridge` class declared in
`include/cartographer_ros/map_builder_bridge.h`.

## Construction

The constructor stores the `NodeOptions`, the `MapBuilderInterface`, the TF
buffer, and the metrics flag. It creates the `SensorBridge` helper instances
lazily per trajectory.

## Trajectory Management

- **`AddTrajectory`** — calls the map builder's `AddTrajectoryBuilder` with
  the expected sensor ids from `TrajectoryOptions` (tracking frame, map frame,
  odometry frame, and the sensor-id set). It stores the created
  `TrajectoryBuilderInterface` and the trajectory id.
- **`FinishTrajectory`** — forwards to the map builder.
- **`RunFinalOptimization`** — forwards to the map builder.
- **`SerializeState` / `LoadState`** — serialize/load the pose graph to/from
  a `.pbstream` stream, handling frozen trajectories.

## Sensor Handling

Each `Handle*Message` method:

1. Looks up the `SensorBridge` for the trajectory.
2. Converts the incoming ROS message via the bridge (which uses `TfBridge`
   to transform into the tracking frame).
3. Feeds the resulting Cartographer sensor data to the trajectory builder.

The methods are:

- `HandleLaserScanMessage` — wraps `SensorBridge::HandleLaserScanMessage`.
- `HandlePointCloud2Message` — converts the `PointCloud2` to a PCL point
  cloud first, then passes it through.
- `HandleImuMessage` / `HandleOdometryMessage` — feed `ImuData`/`OdometryData`.
- `HandleLandmarkMessage` — feeds `LandmarkData`.

All handlers log a warning and drop the message if the conversion fails or
the trajectory id is unknown.

## Data Retrieval for Publishing

- `GetSubmapList` — builds a `SubmapList` message by iterating the map
  builder's `SubmapId`s and calling `CreateSubmapList` (see `submap.h`).
- `GetSubmap` — returns a submap texture for a given id.
- `GetTrajectoryNodePoses` / `GetLandmarkPoses` / `GetConstraints` — read the
  pose-graph state and return the visualization messages (`TrajectoryNodeList`,
  `LandmarkList`, `ConstraintList`).

## Sensor-Id Mapping

The bridge converts topic strings to Cartographer `SensorId` entries:
- `laser_scan` → `SensorId(SensorType::RANGE, "scan")`
- `point_cloud` → `SensorId(SensorType::POINT_CLOUD2, ...)`
- `imu` → `SensorId(SensorType::IMU, ...)`
- `odometry` → `SensorId(SensorType::ODOMETRY, ...)`
- `landmarks` → `SensorId(SensorType::LANDMARK, ...)`

The `SensorId` → trajectory-builder mapping is stored so that message
handlers can route data to the correct trajectory.

## Cross-References

- [MapBuilderInterface (cartographer)](../../../cartographer/mapping/map_builder_interface.md) — Core interface this bridge wraps
- [MapBuilder (cartographer)](../../../cartographer/mapping/map_builder.md) — Library implementation of the interface
- [SensorBridge](../include/cartographer_ros/sensor_bridge.h.md) — Sensor message conversion
- [TfBridge](../include/cartographer_ros/tf_bridge.h.md) — TF transform conversion
