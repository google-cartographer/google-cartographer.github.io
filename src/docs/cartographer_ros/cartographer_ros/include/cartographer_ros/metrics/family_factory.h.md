# metrics/family_factory.h

`family_factory.h` declares the `FamilyFactory` class, the ROS implementation
of Cartographer's metrics family factory. It is implemented in
`src/metrics/family_factory.cpp`.

## Purpose

Cartographer's `cartographer::metrics::FamilyFactory` is the registry through
which the SLAM library declares counters, gauges, and histograms. This class
implements that interface for the ROS package, so metrics created by
Cartographer are owned by ROS-aware wrappers that can be collected into
`cartographer_ros_msgs` messages.

## Key API

The header declares:

- **`NewCounterFamily(name, description)`** — returns a `Family<Counter>` for new counter metrics.
- **`NewGaugeFamily(name, description)`** — returns a `Family<Gauge>` for new gauge metrics.
- **`NewHistogramFamily(name, description, boundaries)`** — returns a `Family<Histogram>` with the given bucket boundaries.
- **`ReadMetrics(cartographer_ros_msgs::srv::ReadMetrics::Response::SharedPtr)`** — collects the current values of all registered metric families into a `ReadMetrics` service response message.

## Internal State

The factory owns vectors of `CounterFamily`, `GaugeFamily`, and
`HistogramFamily` wrappers (see `metrics/internal/family.h`). When
`ReadMetrics` is called, it iterates over these families and calls each one's
`ToRosMessage()` to build the service response.

## Usage

`FamilyFactory` is used by the `Node` when `collect_metrics` is enabled
(see `node_options.h`). It lets tools query the live SLAM metrics through the
`ReadMetrics` service.
