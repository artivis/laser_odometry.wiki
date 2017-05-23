# Create a plugin
---

The `laser_odometry` scheme package relies on [`pluginlib`](http://wiki.ros.org/pluginlib).  
The plugin is a simple wrapper between a scan-matcher and the `laser_odometry` scheme.

To create a plugin for your scan-matcher (say `my_scan_matcher`), first create a new ROS package `laser_odometry_my_scan_matcher` that depends both on `laser_odometry_core` and your `my_scan_matcher`.

In this package we then create the wrapper class `LaserOdometrMyScanMatcher`.

The wrapper has very little requirements, actually a single function is **required** to be implemented.  
However a couple others are available shall you need for instance to initialize your scan matcher on the first scan received or do some post-processing. The overridable functions are detailed below and somewhat summarized in [[the pseudo-code|Overall-execution-pseudo-code]]

The minimal wrapper should be something along the line : 

```cpp
#include <laser_odometry_core/laser_odometry_core.h>
namespace laser_odometry
{

class LaserOdometrMyScanMatcher : public LaserOdometryBase
{
  ...

protected:

  bool process_impl(const sensor_msgs::LaserScanConstPtr& laser_msg,
                    const tf::Transform& prediction) override;

  ...
}

} /* namespace laser_odometry */
```


Here is a complete detail of each and every overridable functions :

```cpp
#include <laser_odometry_core/laser_odometry_core.h>
namespace laser_odometry
{

class LaserOdometrMyScanMatcher : public LaserOdometryBase
{
public:

  OdomType odomType() const noexcept override
  {
    // return a laser_odometry::OdomType enum. 
    // Choice is among the following :
    // Unknown   - default
    // Odom2D    - the scan-matcher estimates a 2D odometry
    // Odom2DCov - the scan-matcher estimates a 2D odometry with covariance
    // Odom3D    - the scan-matcher estimates a 3D odometry
    // Odom3DCov - the scan-matcher estimates a 3D odometry with covariance
  }

protected:

  bool process_impl(const sensor_msgs::LaserScanConstPtr& laser_msg,
                    const tf::Transform& prediction) override;

  bool configureImpl() override;

  bool initialize(const sensor_msgs::LaserScanConstPtr& scan_msg) override;

  bool isKeyFrame(const tf::Transform& tf) override;
  void isKeyFrame() override;
  void isNotKeyFrame() override;
}

} /* namespace laser_odometry */
```


