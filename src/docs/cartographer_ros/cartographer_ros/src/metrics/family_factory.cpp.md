# src/metrics/family_factory.cpp

`family_factory.cpp` implements the `FamilyFactory` class declared in
`include/cartographer_ros/metrics/family_factory.h`.

## NewCounterFamily / NewGaugeFamily / NewHistogramFamily

Each factory method:

1. Constructs the appropriate family wrapper (`CounterFamily`, `GaugeFamily`,
   or `HistogramFamily`) with the given name, description, and (for
   histograms) bucket boundaries.
2. Stores the family in the corresponding `std::vector<std::unique_ptr<...>>`.
3. Returns a raw pointer to the family so Cartographer can register metrics
   in it.

This satisfies Cartographer's `FamilyFactory` interface, which expects a
`Family*` return value.

## ReadMetrics

`ReadMetrics(ReadMetrics::Response::SharedPtr)`:

1. Clears the response's `metric_families` array.
2. For each registered counter, gauge, and histogram family, calls the
   family's `ToRosMessage()` and appends the resulting
   `cartographer_ros_msgs::msg::MetricFamily` to the response.

This produces the response for the `ReadMetrics` service, giving tools a
snapshot of all live SLAM metrics.

## Usage

The `Node` (when `collect_metrics` is enabled) passes a `FamilyFactory`
instance to the Cartographer map builder, so metrics created during SLAM are
registered here and can be read back through the service.
