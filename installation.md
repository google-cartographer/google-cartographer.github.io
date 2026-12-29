---
title: Installation
nav_order: 2
---

# Installation
{: .no_toc }

1. TOC
{:toc}

## Distro support

`ros/rosdistro` lists these releases of `cartographer_ros`, `cartographer_ros_msgs` and `cartographer_rviz` for the distros that are not end-of-life:

| ROS 2 distro | Status | Ubuntu | `cartographer_ros` | `cartographer` (core) |
|:--|:--|:--|:--|:--|
| Humble | active | 22.04 (jammy) | 2.0.9002 | 2.0.9004 |
| Jazzy | active | 24.04 (noble) | 2.0.9003 | 2.0.9004 |
| Lyrical | active | 26.04 (resolute) | 2.0.9003 | 2.0.9004 |
| Rolling | rolling | 26.04 (resolute) | 2.0.9003 | 2.0.9004 |

Kilted (2.0.9003), Iron (2.0.9002) and older distros also have releases, but those distros are marked end-of-life.

*Source: `index-v4.yaml` and `<distro>/distribution.yaml` in [ros/rosdistro](https://github.com/ros/rosdistro), commit `47eb653` (2026-12-28).*

The commit documented here is four commits newer than 2.0.9003. Those commits only affect compatibility and build files: glog 0.7 support, `tf2/utils.hpp`, CMake clean-up and `urdf/model.hpp`. Flags, topics and options are the same in 2.0.9002 and 2.0.9003 as on this site.

**The binary packages are the easiest choice.** The current head of the branch needs a [fix](#fix-the-duplicate-flag-error) before it runs.

## Binary packages

```bash
sudo apt update
sudo apt install ros-$ROS_DISTRO-cartographer-ros ros-$ROS_DISTRO-cartographer-rviz
```

`cartographer_ros` declares only `launch` and `robot_state_publisher` as extra run-time dependencies. The demo launch files also start RViz and `ros2 bag`, so install those if you don't have a desktop installation:

```bash
sudo apt install ros-$ROS_DISTRO-rviz2 ros-$ROS_DISTRO-ros2bag ros-$ROS_DISTRO-rosbag2-storage-default-plugins
```

Check the result:

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
ros2 pkg executables cartographer_ros
```

This lists seven executables:

```text
cartographer_ros cartographer_assets_writer
cartographer_ros cartographer_node
cartographer_ros cartographer_occupancy_grid_node
cartographer_ros cartographer_offline_node
cartographer_ros cartographer_pbstream_map_publisher
cartographer_ros cartographer_pbstream_to_ros_map
cartographer_ros cartographer_rosbag_validate
```

## Build from source

Build from source only if you need to change the code, or need something newer than the binaries. Both repositories must be on their `ros2` branch.

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
mkdir -p ~/cartographer_ws/src && cd ~/cartographer_ws/src
git clone -b ros2 https://github.com/ros2/cartographer.git
git clone -b ros2 https://github.com/ros2/cartographer_ros.git
cd ..
rosdep update
rosdep install --from-paths src --ignore-src -y
```

Before building, apply the fix below. Then:

```bash
colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash
```

### Fix the duplicate flag error

{: .bug }
> Without this fix, `cartographer_node` and `cartographer_assets_writer` stop as soon as they start, with an error like:
>
> `ERROR: flag 'collect_metrics' was defined more than once (in files '…/offline_node.cpp' and '…/node_main.cpp').`

Commit `7246dc7` turned the `cartographer_ros` library into a shared library. `offline_node.cpp` is part of that library and defines command-line flags that `node_main.cpp` and `assets_writer_main.cpp` define too, so both sets are now always loaded.

The fix is to compile `offline_node.cpp` into the offline node only. Run this in the workspace directory:

```bash
sed -i -e '/^  src\/offline_node\.cpp$/d' \
  -e 's|^add_executable(cartographer_offline_node src/offline_node_main.cpp)|add_executable(cartographer_offline_node src/offline_node_main.cpp src/offline_node.cpp)\ntarget_compile_definitions(cartographer_offline_node PRIVATE $<TARGET_PROPERTY:cartographer_ros,COMPILE_DEFINITIONS>)\ntarget_link_libraries(cartographer_offline_node PRIVATE urdf::urdf)|' \
  src/cartographer_ros/cartographer_ros/CMakeLists.txt
```

Afterwards, `git diff` should show one line removed from `add_library`, and the `cartographer_offline_node` lines changed to:

```cmake
add_executable(cartographer_offline_node src/offline_node_main.cpp src/offline_node.cpp)
target_compile_definitions(cartographer_offline_node PRIVATE $<TARGET_PROPERTY:cartographer_ros,COMPILE_DEFINITIONS>)
target_link_libraries(cartographer_offline_node PRIVATE urdf::urdf)
```

This was built and tested on Jazzy. [Pull request #81](https://github.com/ros2/cartographer_ros/pull/81) solves the same problem in another way, by making the library static. It had not been merged when this was written, so check whether the branch has moved on.

### Notes on building

- **Release mode matters.** Scan matching is far slower without optimization.
- **To use the binary core library**, skip the first `git clone` and let `rosdep` install `ros-$ROS_DISTRO-cartographer`.
- **To skip the RViz plugin**, add `--packages-up-to cartographer_ros`.
- **If the compiler runs out of memory**, add `--parallel-workers 1` and set `MAKEFLAGS=-j2`.
- `ROS_DISTRO` must be set while building. `CMakeLists.txt` uses it to select between API variants for Humble and Iron, and for distros before Kilted.

*Source: `CMakeLists.txt` and `package.xml` of each package.*

{: .warning }
> Do not follow the build instructions inside the repository. Its `docs/`, `scripts/`, Dockerfiles, `cartographer_ros.rosinstall` and CI files still target ROS 1. See [Not ported from ROS 1](not-ported.md).

### Very new toolchains

The `ros2` branches use Abseil's old, unprefixed thread annotations (`GUARDED_BY`, `LOCKS_EXCLUDED`). Recent Abseil releases removed them, and the build then stops with errors such as `'mutex_' has not been declared`. Ubuntu's own Abseil packages may still provide them. If yours doesn't, replace each macro with its `ABSL_`-prefixed name.

## Core command-line tools

The core library installs four standalone tools. They are plain executables, not ROS nodes, so run them by name:

| Tool | Purpose |
|:--|:--|
| `cartographer_print_configuration` | Prints a Lua configuration with every `include` resolved. See [Checking a configuration](configuration.md#checking-a-configuration). |
| `cartographer_pbstream` | `info` summarizes a `.pbstream` file, and `migrate` converts one from an old format. See [Saving and converting maps](maps.md#inspect-a-pbstream). |
| `cartographer_autogenerate_ground_truth` | Extracts reference relations from an optimized `.pbstream`. See [Measuring local SLAM](tuning.md#measuring-local-slam). |
| `cartographer_compute_relations_metrics` | Compares another `.pbstream` with those relations. |

*Source: core library `CMakeLists.txt`.*
