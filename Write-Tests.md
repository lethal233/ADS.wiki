Here is a sample test code that I wrote for https://github.com/autowarefoundation/autoware.universe/pull/5329:


```cpp
// Copyright 2021 The Autoware Foundation
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.


#include "autonomous_emergency_braking/node.hpp"
#include "ament_index_cpp/get_package_share_directory.hpp"
#include "gtest/gtest.h"
#include "rclcpp/rclcpp.hpp"

#include "autoware_auto_control_msgs/msg/ackermann_lateral_command.hpp"
#include "autoware_auto_planning_msgs/msg/trajectory.hpp"
#include "autoware_auto_planning_msgs/msg/trajectory_point.hpp"
#include "autoware_auto_vehicle_msgs/msg/steering_report.hpp"
#include "geometry_msgs/msg/pose.hpp"
#include "tier4_debug_msgs/msg/float32_multi_array_stamped.hpp"

#ifdef ROS_DISTRO_GALACTIC
#include "tf2_geometry_msgs/tf2_geometry_msgs.h"
#else
#include "tf2_geometry_msgs/tf2_geometry_msgs.hpp"
#endif

#include <memory>
#include <string>
#include <vector>

namespace autoware::motion::control::autonomous_emergency_braking
{
    using autoware_auto_planning_msgs::msg::Trajectory;
    using sensor_msgs::msg::PointCloud2;
    using PointCloud = pcl::PointCloud<pcl::PointXYZ>;
    using tier4_autoware_utils::Point2d;
    using tier4_autoware_utils::Polygon2d;

    using Path = std::vector<geometry_msgs::msg::Pose>;
    using autoware_auto_planning_msgs::msg::TrajectoryPoint;

class AEBTest : public ::testing::Test
{
protected:

  Trajectory dummy_straight_trajectory;
  Trajectory dummy_right_turn_trajectory;
  Trajectory empty_trajectory;

  rclcpp::NodeOptions options;
  std::vector<rclcpp::Parameter> parameters;

  void initParam()
  {
    dummy_straight_trajectory.points.push_back(makePoint(0.0, 0.0, 1.0f));
    dummy_straight_trajectory.points.push_back(makePoint(1.0, 0.0, 1.0f));
    dummy_straight_trajectory.points.push_back(makePoint(2.0, 0.0, 1.0f));
    dummy_straight_trajectory.points.push_back(makePoint(3.0, 0.0, 1.0f));
    dummy_straight_trajectory.points.push_back(makePoint(4.0, 0.0, 1.0f));

    dummy_right_turn_trajectory.points.push_back(makePoint(-1.0, -1.0, 1.0f));
    dummy_right_turn_trajectory.points.push_back(makePoint(0.0, 0.0, 1.0f));
    dummy_right_turn_trajectory.points.push_back(makePoint(1.0, -1.0, 1.0f));
    dummy_right_turn_trajectory.points.push_back(makePoint(2.0, -2.0, 1.0f));

    empty_trajectory.points.clear();

    parameters.emplace_back(rclcpp::Parameter("wheel_radius", 0.39));
    parameters.emplace_back(rclcpp::Parameter("wheel_width", 0.42));
    parameters.emplace_back(rclcpp::Parameter("wheel_base", 2.74));
    parameters.emplace_back(rclcpp::Parameter("wheel_tread", 1.63));
    parameters.emplace_back(rclcpp::Parameter("front_overhang", 1.0));
    parameters.emplace_back(rclcpp::Parameter("rear_overhang", 1.03));
    parameters.emplace_back(rclcpp::Parameter("left_overhang", 0.1));
    parameters.emplace_back(rclcpp::Parameter("right_overhang", 0.1));
    parameters.emplace_back(rclcpp::Parameter("vehicle_height", 2.5));
    parameters.emplace_back(rclcpp::Parameter("max_steer_angle", 0.7));
    options.parameter_overrides(parameters);

    const auto share_dir = ament_index_cpp::get_package_share_directory("autonomous_emergency_braking");
    // std::cout << "share_dir: " << share_dir << std::endl;
    options.arguments(
    {"--ros-args", "--params-file", "/home/sora/Desktop/xxx/autoware/src/launcher/autoware_launch/autoware_launch/config/control/autonomous_emergency_braking/autonomous_emergency_braking.param.yaml"});
  }

TrajectoryPoint makePoint(const double x, const double y, const float vx)
{
    TrajectoryPoint p;
    p.pose.position.x = x;
    p.pose.position.y = y;
    p.longitudinal_velocity_mps = vx;
    return p;
}

  void SetUp() override
  {
    rclcpp::init(0, nullptr);
    initParam();
  }

  void TearDown() override { rclcpp::shutdown(); }
};

TEST_F(AEBTest, GenerateEgoPath_EmptyInput)
{
    auto aeb = std::make_unique<AEB>(options);
    std::vector<Polygon2d> predicted_polys;
    Path outputPath;
    aeb->generateEgoPath(empty_trajectory, outputPath, predicted_polys);
    EXPECT_EQ(outputPath.size(), 0);
    EXPECT_EQ(predicted_polys.size(), 0);
}

TEST_F(AEBTest, GenerateEgoPath_Valid_Input)
{
    auto aeb = std::make_unique<AEB>(options);
    std::vector<Polygon2d> predicted_polys;
    Path outputPath;
    aeb->generateEgoPath(dummy_straight_trajectory, outputPath, predicted_polys);
    EXPECT_NE(outputPath.size(), 0);
    EXPECT_NE(predicted_polys.size(), 0);
}
}

```

## Notes

### Add license declaration (or you will fail some tests)

```cpp
// Copyright 2021 The Autoware Foundation
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
```

### Load hard-coded params (if necessary)
```cpp
    parameters.emplace_back(rclcpp::Parameter("wheel_radius", 0.39));
    parameters.emplace_back(rclcpp::Parameter("wheel_width", 0.42));
    parameters.emplace_back(rclcpp::Parameter("wheel_base", 2.74));
    parameters.emplace_back(rclcpp::Parameter("wheel_tread", 1.63));
    parameters.emplace_back(rclcpp::Parameter("front_overhang", 1.0));
    parameters.emplace_back(rclcpp::Parameter("rear_overhang", 1.03));
    parameters.emplace_back(rclcpp::Parameter("left_overhang", 0.1));
    parameters.emplace_back(rclcpp::Parameter("right_overhang", 0.1));
    parameters.emplace_back(rclcpp::Parameter("vehicle_height", 2.5));
    parameters.emplace_back(rclcpp::Parameter("max_steer_angle", 0.7));
    options.parameter_overrides(parameters);
```
### Load params (if necessary)
```cpp
const auto share_dir = ament_index_cpp::get_package_share_directory("autonomous_emergency_braking");
    // std::cout << "share_dir: " << share_dir << std::endl;
    options.arguments(
    {"--ros-args", "--params-file", "/home/sora/Desktop/xxxx/autoware/src/launcher/autoware_launch/autoware_launch/config/control/autonomous_emergency_braking/autonomous_emergency_braking.param.yaml"});
  }
```