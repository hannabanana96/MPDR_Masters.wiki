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

**These files are where you can modify/edit the path following and obstacle avoidance parameters.**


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