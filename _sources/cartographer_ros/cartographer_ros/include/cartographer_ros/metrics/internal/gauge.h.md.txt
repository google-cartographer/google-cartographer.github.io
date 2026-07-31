# metrics/internal/gauge.h

`gauge.h` declares the `Gauge` class, the ROS wrapper for Cartographer's
`cartographer::metrics::Gauge`. The implementation is inline in the header.

## Purpose

A gauge is a metric that holds a single numerical value that can be set,
incremented, or decremented. This wrapper implements Cartographer's `Gauge`
interface and can serialize itself to a
`cartographer_ros_msgs::msg::Metric` message of type `TYPE_GAUGE`.

## API

- **Constructor**: `Gauge(labels)` — stores the label map and initializes the value to 0.
- **`Increment()` / `Increment(value)`** — adds 1 or the given value.
- **`Decrement()` / `Decrement(value)`** — subtracts 1 or the given value.
- **`Set(value)`** — overwrites the current value.
- **`Value()`** — returns the current value.
- **`ToRosMessage()`** — returns a `Metric` message of type `TYPE_GAUGE` with the labels and value.

## Thread Safety

The value is protected by an `absl::Mutex`. All mutating and reading
operations acquire the mutex, making the gauge safe to use from the SLAM
worker threads and the metrics reader concurrently.
