## Generate Test Trajectory Points

`autoware/src/universe/autoware.universe/common/motion_utils/test/src/resample/test_resample.cpp`

```cpp
TrajectoryPoint generateTestTrajectoryPoint(
  const double x, const double y, const double z, const double theta = 0.0,
  const double vel_lon = 0.0, const double vel_lat = 0.0, const double heading_rate = 0.0,
  const double acc = 0.0)
{
  TrajectoryPoint p;
  p.pose = createPose(x, y, z, 0.0, 0.0, theta);
  p.longitudinal_velocity_mps = vel_lon;
  p.lateral_velocity_mps = vel_lat;
  p.heading_rate_rps = heading_rate;
  p.acceleration_mps2 = acc;
  return p;
}
```
## Generate PathWithLaneId

`autoware/src/universe/autoware.universe/common/motion_utils/test/src/resample/test_resample.cpp`

```cpp
PathWithLaneId generateTestPathWithLaneId(
  const size_t num_points, const double point_interval, const double vel_lon = 0.0,
  const double vel_lat = 0.0, const double heading_rate_rps = 0.0, const double init_theta = 0.0,
  const double delta_theta = 0.0)
{
  PathWithLaneId path;
  for (size_t i = 0; i < num_points; ++i) {
    const double theta = init_theta + i * delta_theta;
    const double x = i * point_interval * std::cos(theta);
    const double y = i * point_interval * std::sin(theta);

    PathPointWithLaneId p;
    p.point.pose = createPose(x, y, 0.0, 0.0, 0.0, theta);
    p.point.longitudinal_velocity_mps = vel_lon;
    p.point.lateral_velocity_mps = vel_lat;
    p.point.heading_rate_rps = heading_rate_rps;
    p.point.is_final = (i == num_points - 1);
    p.lane_ids = {static_cast<int64_t>(i)};
    path.points.push_back(p);
  }

  return path;
}
```

