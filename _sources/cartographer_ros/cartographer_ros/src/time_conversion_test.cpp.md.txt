# src/time_conversion_test.cpp

`time_conversion_test.cpp` contains unit tests for the time conversion
helpers in `time_conversion.h`.

## Test Coverage

The tests verify that `FromRos` and `ToRos` round-trip timestamps correctly:

- **FromRos / ToRos round-trip**: converting an `rclcpp::Time` (or a
  `builtin_interfaces::Time`) to `cartographer::common::Time` and back with
  `ToRos` yields the original time (within the resolution of the
  seconds/nanoseconds split).
- **Known value checks**: a fixed timestamp converts to the expected
  Cartographer absolute time representation.

Because the Cartographer `common::Time` and `rclcpp::Time` use the same
epoch (Unix epoch), the tests confirm the nanosecond handling and the
conversion of the seconds/nanoseconds fields across both directions.

## Build

The test is built by `CMakeLists.txt` and requires `gtest`/`gmock`.
