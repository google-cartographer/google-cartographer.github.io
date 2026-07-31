# src/configuration_files_test.cpp

`configuration_files_test.cpp` contains unit tests that verify every Lua
configuration file shipped with the package loads correctly.

## Purpose

Cartographer configurations are Lua files that get parsed into protobuf
options. A typo or a missing required option fails at load time, so this test
guards against regressions in the `configuration_files/` directory.

## Test Coverage

The test iterates over the configuration files and for each one:

1. Loads the Lua file with Cartographer's `FileResolver`/`LuaParameterDictionary`.
2. Parses it into `TrajectoryBuilderOptions` (2D or 3D) and
   `MapBuilderOptions` using the same `CreateTrajectoryBuilderOptions` /
   `CreateMapBuilderOptions` helpers used at runtime.
3. Verifies that the loaded options are valid (e.g. that the trajectory
   builder type matches the config).

The specific configurations exercised include the backpack 2D/3D, the
localization configurations, the server configuration, the demo robot
configs (PR2, Revo LDS, Taurob Tracker, Mir-100), and the transform
configuration.

## Build

The test is built by `CMakeLists.txt` and requires `gtest`/`gmock`; it is
enabled only when those libraries are available.
