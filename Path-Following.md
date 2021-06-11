Path following uses the ROS Navigation Stack. Details on how to perform robot navigation can be found on the [Navigation Stack Setup](https://github.com/hannabanana96/MPDR_Masters/wiki/Navigation-Stack-Setup) page and the [Goal Navigation Setup](https://github.com/hannabanana96/MPDR_Masters/wiki/Goal-Navigation-Setup) page.

# Autonomous Navigation (4 Goals - Larger Area)
Path the Robot took (this is looking at the odometry topic) \
![(RVIZ-4 Goals](https://github.com/hannabanana96/MPDR_Masters/blob/master/docs/pics/rviz_4goals.JPG)

[![Autonomous Navigation](http://img.youtube.com/vi/ieT5pbR8OM8/0.jpg)](http://www.youtube.com/watch?v=ieT5pbR8OM8 "Delivery Robot Project: Autonomous Navigation")

Notes: \
The path that the robot actually creates is straight to each goal. However as we can see in the picture, the robot's actual position is serpentine which is not perfect. 

# Autonomous Navigation (3 Goals - Small Area)
This was early in our testing, getting the robot to navigate to three goals. \
![3 Goal Nav](https://github.com/hannabanana96/MPDR_Masters/blob/master/docs/pics/3_goal_nav.jpg)

[![Autonomous Navigation](http://img.youtube.com/vi/3pDzELPcGio/0.jpg)](http://www.youtube.com/watch?v=3pDzELPcGio "Delivery Robot Project: Autonomous Navigation - Small Scale")

# Improvements/Suggestions/Notes
## Outdoors Operations
The robot needs to be able to operate outdoors, so this might include loading in an "empty" map to the ROS Navigation stack. We tried actively running slam_gmapping to create a real-time map while running robot_configuration.launch (launches sensors) and move_base.launch (launches navigation stack), but it was too computationally expensive for the raspberry Pi.

## Wheel Encoder Drift?
Overtime the wheel encoder incur a decent amount of drift. This indicates that the addition of another position sensor would be required to give more accurate position odometry information, or a filter needs to be implemented. Sensor fusion and the use of an extended kalman filter could greatly assist with this, and are included in the [ros_localization](http://docs.ros.org/en/melodic/api/robot_localization/html/index.html) ROS package. My attempts to fuse the [IMU sensor](https://github.com/hannabanana96/MPDR_Masters/wiki/05.3-IMU) and the [Wheel Encoder](https://github.com/hannabanana96/MPDR_Masters/wiki/05.5-Wheel-Encoders) was unsuccessful. A lot of the reading I conducted indicated that setting the covariance matrix for each of the sensor messages was important (the covariance matrices indicate to the kalman filter how noisy or how trustworthy the incoming message is).

## GPS Integration
The end goal of the system is to eventually navigate via GPS coordinates. Therefore the incorporation of a GPS sensor into the Odometry frame is necessary. The [ros_localization](http://docs.ros.org/en/melodic/api/robot_localization/html/index.html) ROS package has a [navsat_transform_node](http://docs.ros.org/en/melodic/api/robot_localization/html/integrating_gps.html) that could be used for just that. My suspicion is that another node/package would be needed to transform GPS waypoints into coordinates that the robot can follow (the navsat_transform_node only updates the robot's position, doesn't have anything to do with goals).

## Differential Drive Controller
I also recommend implementing a diff_drive_controller that acts as an in-between for the /cmd_vel command velocity topic to the motor controller. Right now, there is no PID loop controlling the motors, so there is no accuracy between the command velocity of the robot body and the actual velocity of the wheels. I think the diff_drive_controller would help with this such that when you tell the robot to move a 1m/s, both the wheel would move somewhat the same speed because of the PID loop. Right now, there is a serpentine pattern that occurs which I think is caused by the uneven distribution of power being sent to the motors. 

## Navigation Stack Param Files
Look more into the variables and parameters that can be set in the yaml param files for the Navigation stack. I didn't have much time to dive into this. 