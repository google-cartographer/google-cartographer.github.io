# src/time_conversion.cpp

`time_conversion.cpp` implements the time conversion helpers declared in
`include/cartographer_ros/time_conversion.h`.

## FromRos

`FromRos(rclcpp::Time)`:

- Extracts the seconds and nanoseconds from the `rclcpp::Time`.
- Builds a `cartographer::common::Time` from the epoch-plus-duration using
  Cartographer's `common::FromUniversal`/`absl::FromUnixSeconds` style
  construction.

`FromRos(builtin_interfaces/Time)` does the same for a message stamp.

## ToRos

`ToRos(clock, cartographer::common::Time)`:

- Converts the Cartographer absolute time to a Unix-style seconds+nanoseconds
  representation.
- Constructs an `rclcpp::Time` on the given `rclcpp::Clock`.

## Usage

These functions are used everywhere a timestamp crosses the ROS/Cartographer
boundary: stamping sensor data in `sensor_bridge.cpp`, stamping transforms in
`tf_bridge.cpp`, and stamping published messages in `node.cpp`. The behavior
is verified by the unit tests in `time_conversion_test.cpp`.
