## Build Systems vs. Build Tools

https://design.ros2.org/articles/build_tool.html#build-tool-vs-build-system

### Build Tools

- Operates on a set of packages
- Determines the dependency graph and invokes the specific build system for each package in topological order.
- Examples are `catkin_make`, `catkin_make_isolated`, `catkin_tools`, `ament_tools`, and `colcon`.

#### Colcon

- Colcon is a build tool which is capable of building ros workspaces with one command invocation from the user.
- Used for ROS 2, compatible with ROS 1
- Colcon can handle packages that use different build systems, such as CMake, Python setuptools, or ament_cmake (a CMake extension for ROS 2).

#### ament_cmake

https://github.com/ros2/ros2/issues/570#issuecomment-418828758

### Build Systems

- Operates on a single package
- Examples are `Make`, `CMake`, `Python setuptools`, or `Autotools`.