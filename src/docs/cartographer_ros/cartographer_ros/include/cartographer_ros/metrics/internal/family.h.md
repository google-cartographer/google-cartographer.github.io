# metrics/internal/family.h

`family.h` declares the `CounterFamily`, `GaugeFamily`, and `HistogramFamily`
classes that wrap Cartographer's metric families for ROS. They are implemented
in `src/metrics/internal/family.cpp`.

## Purpose

Cartographer's `Family<MetricType>` template holds the metrics of one kind
under the same name and description. These wrapper classes specialize that
template for the ROS package, adding the ability to serialize a family to a
`cartographer_ros_msgs::msg::MetricFamily` message.

## Classes

- **`CounterFamily`** — wraps `::cartographer::metrics::Family<Counter>`.
  - `Add(labels)` — creates and registers a new `Counter` wrapper for the
    given label set.
  - `ToRosMessage()` — builds a `MetricFamily` message with the family name,
    description, and all its metric values.
- **`GaugeFamily`** — wraps `::cartographer::metrics::Family<Gauge>` with the
  same `Add`/`ToRosMessage` interface.
- **`HistogramFamily`** — wraps `::cartographer::metrics::Family<Histogram>`.
  It stores the `BucketBoundaries` at construction time and returns them in
  the `ToRosMessage` output along with the per-bucket counts.

Each family owns the metric wrappers it creates in a vector of
`std::unique_ptr`, so the family's lifetime owns the metrics.

## Usage

`FamilyFactory` (see `metrics/family_factory.h`) instantiates these families
and registers them with Cartographer. They are exercised by the test in
`src/metrics/internal/metrics_test.cpp`.
