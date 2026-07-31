# src/metrics/internal/metrics_test.cpp

`metrics_test.cpp` contains unit tests for the metrics wrappers in
`metrics/internal/`.

## Test Coverage

The tests exercise:

- **Family factory registration**: creating counter, gauge, and histogram
  families through `FamilyFactory` and checking that `NewCounterFamily`,
  `NewGaugeFamily`, and `NewHistogramFamily` register the families and that
  `Add(labels)` returns valid metric instances.
- **Counter behavior**: incrementing a counter by value and by 1 and reading
  back the accumulated value.
- **Gauge behavior**: setting, incrementing, and decrementing a gauge and
  checking the value and its `Metric` message (`TYPE_GAUGE`).
- **Histogram behavior**: observing values into the configured buckets and
  verifying `CountsByBucket`, `Sum`, `CumulativeCount`, and the `Metric`
  message (`TYPE_HISTOGRAM`) with the correct boundaries.
- **ReadMetrics**: filling a `ReadMetrics::Response` from a populated factory
  and checking the metric families/messages are present and correct.

These tests guard the metrics subsystem used by the node when
`collect_metrics` is enabled.

## Build

The test is built by `CMakeLists.txt` and requires `gtest`/`gmock`.
