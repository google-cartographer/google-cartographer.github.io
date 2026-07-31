# time_conversion.h

`time_conversion.h` declares the helpers that convert between ROS 2 time
(`rclcpp::Time`) and Cartographer's `cartographer::common::Time`. It is
implemented in `src/time_conversion.cpp` and tested by
`time_conversion_test.cpp`.

## Purpose

Cartographer uses its own `common::Time` type, a wrapper around the
`absl::Time` absolute time. ROS 2 uses `rclcpp::Time` with a `builtin_interfaces::msg::Time`
stamp. This header provides the conversion functions used wherever a sensor
message or transform needs a Cartographer timestamp.

## Key Functions

The header declares:

- `cartographer::common::Time FromRos(const ::rclcpp::Time&)` — converts a `rclcpp::Time` to a `cartographer::common::Time`.
- `cartographer::common::Time FromRos(const ::builtin_interfaces::msg::Time&)` — converts a message `Time` stamp to a `cartographer::common::Time`.
- `::rclcpp::Time ToRos(const ::rclcpp::Clock&, const cartographer::common::Time&)` — converts a `cartographer::common::Time` back to a `rclcpp::Time` on a given clock.

## Usage

`FromRos` is used in the sensor handlers (`sensor_bridge.cpp`) and in the
bag replay code (`playable_bag.cpp`) to stamp measurements, and `ToRos` is
used when publishing ROS messages that carry Cartographer-derived timestamps,
such as the tracked pose and submap list messages.

## Cross-References

- [Time (cartographer)](../../../../cartographer/common/time.md) — Core UTS time type
- [SensorBridge](sensor_bridge.h.md) — Uses FromRos for sensor message timestamps
- [PlayableBag](playable_bag.h.md) — Uses FromRos for bag replay timing
