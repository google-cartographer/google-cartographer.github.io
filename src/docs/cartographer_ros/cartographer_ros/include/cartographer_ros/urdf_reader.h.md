# urdf_reader.h

`urdf_reader.h` declares the `ReadUrdf` helper that loads a robot model from a
URDF file. It is implemented in `src/urdf_reader.cpp`.

## Purpose

The node needs to know the fixed transforms between the robot's frames
(e.g. between the IMU frame, the laser frame, and the base frame) to express
all sensor data in the tracking frame. These are provided by the URDF robot
model. `ReadUrdf` loads the URDF from disk and returns the kinematic
transform tree.

## Key API

The header declares:

- **`ReadUrdf(const std::string& urdf_filename)`** — reads the URDF file and returns the resulting `urdf::ModelInterfaceSharedPtr`. The returned model exposes the joint/transform tree needed to build the TF bridge.

## Behavior

If the file cannot be opened or parsed, the function logs an error and returns
a null model. Callers (the `Node` and `OfflineNode`) use the model to seed the
`tf2_ros::Buffer` with the fixed transforms between the robot's frames, so the
`TfBridge` can look up those transforms without requiring a running
`robot_state_publisher`.

The URDF files used by the launch configurations are documented under
`urdf/`.
