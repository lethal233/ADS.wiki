# Generate Test Trajectory Points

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
