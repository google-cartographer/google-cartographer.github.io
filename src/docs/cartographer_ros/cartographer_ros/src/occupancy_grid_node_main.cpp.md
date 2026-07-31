# src/occupancy_grid_node_main.cpp

`occupancy_grid_node_main.cpp` is the entry point for the
`cartographer_occupancy_grid_node` executable, which publishes a 2D
occupancy grid of the map currently being built.

## Purpose

While `cartographer_node` publishes submaps and the pose graph,
`cartographer_occupancy_grid_node` computes a single occupancy-grid message
(`nav_msgs/OccupancyGrid`) from the current submap list and publishes it
periodically. This is useful for cost-map consumers (e.g. navigation stacks)
that need a flat 2D grid instead of the raw submap list.

## Behavior

The executable:

1. Parses the gflags: `-submap_list_topic` (the topic the node subscribes to
   for `SubmapList` messages, defaulting to the constant in `node_constants.h`),
   `-submap_query_service` (the service used to fetch submap textures),
   `-map_frame`, `-tracking_frame`, `-resolution`, and `-publish_period_sec`.
2. Creates a ROS 2 node.
3. Subscribes to the `SubmapList` topic and, for each new list, queries the
   submap-texture service for each submap.
4. Accumulates the submap textures into a probability grid.
5. Publishes the resulting `nav_msgs/OccupancyGrid` on the `map` topic at the
   configured period.

The resulting occupancy grid uses the same `occupancy_grid` options as the
online node so that the map frame, tracking frame, and resolution match the
rest of the stack.

## Launch Integration

The `offline_node.launch.py` launch file starts this node alongside the
offline node so that a finished offline map can be viewed as a cost map.
