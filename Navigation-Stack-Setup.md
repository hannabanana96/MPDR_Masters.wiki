# Navigation Stack Overview
The [ROS Navigation stack](http://wiki.ros.org/navigation) is used for both path following and avoiding obstacles. This setup guide is based off of tutorials provided in the above linked ROS Wiki.
> I strongly recommend reading through the entire ROS Navigation stack guide linked above before attempting to implement anything.

There are two sensors needed for this [Lidar](https://github.com/hannabanana96/MPDR_Masters/wiki/05.1-Lidar), and [Wheel Encoder](https://github.com/hannabanana96/MPDR_Masters/wiki/05.5-Wheel-Encoders). Follow the instructions on their respective pages for hardware/software bring up.

# Setup
1. Following the [Configuring and Using the Navigation Stack tutorials](http://wiki.ros.org/navigation/Tutorials/), the first step is setting up the transform between the lidar and the base_link of the robot. If you are unfamiliar with transforms, the "Setting up the Lidar Transform" gives some explanation.
* [Setting up the Lidar Transform Tutorial](http://wiki.ros.org/navigation/Tutorials/RobotSetup/TF). 
* Our implementation of the lidar transform is found in our mpdr package, [`mpdr/src/lidar_tf_broadcaster.py`](https://github.com/hannabanana96/MPDR_Masters/blob/master/mpdr/src/lidar_tf_broadcaster.py). Our implementation of the lidar also includes a scan_filter that filters out the area on the back of the robot where the touchscreen sits (so that the lidar doesn't see an "object" in the robot body. See [Sensor Setup - Lidar](https://github.com/hannabanana96/MPDR_Masters/wiki/05.1-Lidar#using-onboard-the-robot-with-the-touchscreen) for more info on the scan filter.

2. The next tutorial is to ensure the wheel encoders are producing Odometry information via the [Publishing Odometry Information over ROS tutorial](http://wiki.ros.org/navigation/Tutorials/RobotSetup/Odom). Odometry is the use of data from motion sensors to estimate the change in position over time. In the mpdr package, the [`mpdr/src/encoders.py`](https://github.com/hannabanana96/MPDR_Masters/blob/master/mpdr/src/encoders.py) script handles the creation of the odometry broadcast and creation of an odometry message topic. See [Sensor Setup - Wheel Encoders](https://github.com/hannabanana96/MPDR_Masters/wiki/05.5-Wheel-Encoders) for more info on setting up the wheel encoders.

* Tuning/checking the odometry is very important! I recommend following the [Basic Navigation Tuning Guide](http://wiki.ros.org/navigation/Tutorials/Navigation%20Tuning%20Guide) to help tune the odometry. I also found this article ["Deploying on Mars: Rock Solid Odometry for Wheel Robots"](https://www.freedomrobotics.ai/blog/tuning-odometry-for-wheeled-robots) very useful as well.
> Some quick checks:
> * View the odometry topic on RVIZ, make sure when you move the robot to the left and right, the odometry arrows match the actual orientation/position of the robot
> * Run the lidar at the same time. In RVIZ set the lidar decay to several seconds (10-15 seconds). Also view the odometry topic. Move the robot around. If the odometry info is "good", the lidar data won't wiggle or move as the robot moves around. 

3. The next step is to follow the [Setup and Configuration of the Navigation Stack on a Robot](https://www.freedomrobotics.ai/blog/tuning-odometry-for-wheeled-robots) tutorial. This tutorial creates several files, these are current implementation's versions:
* [`robot_configuration.launch`](https://github.com/hannabanana96/MPDR_Masters/blob/master/mpdr/launch/robot_configuration.launch)
* [`costmap_common_params.yaml`](https://github.com/hannabanana96/MPDR_Masters/blob/master/mpdr/config/costmap_common_params.yaml)
* [`global_costmap_params.yaml`](https://github.com/hannabanana96/MPDR_Masters/blob/master/mpdr/config/global_costmap_params.yaml)
* [`local_costmap_params.yaml`](http://wiki.ros.org/navigation/Tutorials/RobotSetup)
* [`base_local_planner_params.yaml`](https://github.com/hannabanana96/MPDR_Masters/blob/master/mpdr/config/base_local_planner_params.yaml)
* [`move_base.launch`](https://github.com/hannabanana96/MPDR_Masters/blob/master/mpdr/launch/move_base.launch)
* The ROS navigation stack tutorial requires a map for move_base.launch (launches the ROS navigation stack). An empty map and be utilized by adding an all white pgm file. Alternatively, a map can be created of your surrounding area with the lidar and the [slam_gmapping](http://wiki.ros.org/navigation/Tutorials/RobotSetup) ROS package. Follow the previous slam_gmapping tutorial to create a map for the navigation stack. 
* In move_base.launch (launches the navigation stack), it uses AMCL as the localization algorithm. The robot is a differential drive robot, so make sure to change the AMCL launch from amcl_omni.launch to amcl_diff.launch.

## Run Navigation Stack
Now you should be able to run the navigation stack:
* `roslaunch mpdr robot_configuration.launch` --> launches the encoders, lidar, and any other sensor related files (tf's, scan filter, etc).
* `roslaunch mpdr move_base.launch` --> launches the navigation stack

With the two launch files running, you can pull up rviz (`rviz rviz`) and give the robot a navigation goal. Some topics that would be useful to add in your rviz window (Add, then Add by topic):
* /odometry (whatever you odometry topic is called)
* /amcl_pose -- shows where the robot thinks it is 
* /scan -- the lidar
* the local or global costmap
  
Before you give the robot a simple goal in rviz, you will need to give it an initial pose estimate (the initial pose and simple goal buttons in rviz next to each other near the top right of the rviz window). 

## Obstacle Avoidance
With the navigation stack running, the robot will automatically attempt to avoid obstacles within its path. This feature was not thoroughly investigated. We were able to successfully navigate around a single object directly in line of sight of the initial position of the robot.

## Path Following Improvements/Suggestions/Notes
* The robot needs to be able to operate outdoors, so this might include loading in an "empty" map. We tried actively running slam_gmapping to create a real-time map while running robot_configuration.launch (launches sensors) and move_base.launch (launches navigation stack), but it was too computationaly expensive for the raspberry pi.
* Overtime the wheel encoder incur a decent amount of drift, as seen in the [Wheel Encoders](https://hannabanana96.github.io/MPDR_Project/wheelEncoder/) setup page. This indicates that the addition of another position sensor would be required to give more accurate position odometry information. Sensor fusion and the use of an extended kalman filter could greatly assist with this, and are included in the [ros_localization](http://docs.ros.org/en/melodic/api/robot_localization/html/index.html) ROS package. My attemps to fuse the IMU sensor and the Wheel Encoder was unsuccesful. A lot of the reading I conducted indicated that setting the covariance matrix for each of the sensor messages was important (the covariance matrices indicate to the kalman filter how noisy or how trustworthy the incoming message is).
* The end goal of the system is to eventually navigate via GPS coordinates. Therefore the incorporation of a GPS sensor into the Odometry frame is necessary. The [ros_localization](http://docs.ros.org/en/melodic/api/robot_localization/html/index.html) ROS package has a [navsat_transform_node](http://docs.ros.org/en/melodic/api/robot_localization/html/integrating_gps.html) could be used for just that. My suscipion is that another node/package would be needed to transform GPS waypoints into coordinates that the robot can follow (the navsat_transform_node only updates the robot's position, doesn't have anything to do with goals).
* I also recommend implementing a diff_drive_controller that acts as an inbetween the /cmd_vel to the motor controllers. Right now, there is no PID loop controlling the motors, so there is no accuracy between the command velocity of the robot body and the actual velocity of the wheels. I think the diff_drive_controller would help with this such that when you tell the robot to move a 1m/s, both the wheel would move somewhat the same speed because of the PID loop. Right now, there is a serptine pattern that occurs which I think is caused by the uneven distribution of power being sent to the motors. 
