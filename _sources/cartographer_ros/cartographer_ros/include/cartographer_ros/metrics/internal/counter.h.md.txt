# metrics/internal/counter.h

`counter.h` declares the `Counter` class, the ROS wrapper for
Cartographer's `cartographer::metrics::Counter`. The implementation is
inline in the header.

## Purpose

A counter is a monotonically non-decreasing metric. This wrapper implements
Cartographer's `Counter` interface using the package's `Gauge` wrapper
internally, so a counter can be converted to a
`cartographer_ros_msgs::msg::Metric` message with type `TYPE_COUNTER`.

## API

- **Constructor**: `Counter(labels)` — initializes the internal gauge with the metric's label set.
- **`Increment()` / `Increment(value)`** — increments the counter by 1 or by the given value.
- **`Value()`** — returns the current counter value.
- **`ToRosMessage()`** — returns a `Metric` message of type `TYPE_COUNTER` carrying the current value and labels.

## Implementation

All operations delegate to the underlying `Gauge` (see
`metrics/internal/gauge.h`), which provides the thread-safe value storage.
