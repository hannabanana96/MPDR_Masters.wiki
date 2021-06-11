# Mobile Package Delivery Robot
This is the primary location for documentation on the current status of the Mobile Package Delivery Robot (2020-2021).

<p align="center">
  <img src="https://github.com/hannabanana96/MPDR_Masters/blob/master/docs/pics/robo_2_small.jpg">
</p>

# Project Presentation
[Advancing a Delivery Robot Research System with Undergraduate Teams - Design, Implementation, and Reflection](https://docs.google.com/presentation/d/e/2PACX-1vSla-nAKVrMs1F2mTzjd2_aEbm_C4HksCl_67knYylfuiTeSV2FjK4kgA6kHvkXawQb9DTF50_MUYGG/pub?start=false&loop=false&delayms=3000)

# Hanna's Known Working Code Location: 
Github: [MPDR_Masters](https://github.com/hannabanana96/MPDR_Masters)

Contains code for the following features:
* [Web App](https://github.com/hannabanana96/MPDR_Masters/tree/master/WebApp): Needs an Apache2 server to work with the php
* [mpdr](https://github.com/hannabanana96/MPDR_Masters/tree/master/mpdr): ROS package for
    * Navigation Stack
    * Manual Controls
    * Obstacle Avoidance
    * Wheel Encoders
    * Motor Controller Driver
    * Simple and Sequence Goals
    * IMU and Lidar Transforms
    * Bumpers
* [robot_gui_bridge](https://github.com/hannabanana96/MPDR_Masters/tree/master/robot_gui_bridge): Launches the websocket to accept ROS topics (/cmd_vel) from the Web App joystick
* [ros_bno08x](https://github.com/hannabanana96/MPDR_Masters/tree/master/ros_bno08x): The IMU sensor package
* [rplidar_ros](https://github.com/hannabanana96/MPDR_Masters/tree/master/rplidar_ros): The lidar sensor package
* [ublox_gps](https://github.com/hannabanana96/MPDR_Masters/tree/master/ublox_gps): The GPS sensor package

# ECE/CS Teams Github Repo (I don't know whether this code is working or not):
Github: [Mobile-Robot-Package-Delivery](https://github.com/spencer-bain/Mobile-Robot-Package-Delivery)

Contains code for the following features:
* [Edge Detection](https://github.com/spencer-bain/Mobile-Robot-Package-Delivery/tree/main/edge_detection) - never fully implemented, was abandoned. The idea was to include edge detection in to the navigation algorithm so that the robot would stay in the middle of the sidewalks
* [Face Detection/Blurring](https://github.com/spencer-bain/Mobile-Robot-Package-Delivery/tree/main/face_detection_bluring) - Kind of worked, but slowed down the Pi a considerable amount due to image processing. The current implementation posts video stream from the robot's onboard camera to Twitch, which is them embedded into the Web App. Doing this with Twitch requires a https server, which was NOT implemented. Consequently, this only works if the Web App is being viewed from localhost.
* [Global Planner](https://github.com/spencer-bain/Mobile-Robot-Package-Delivery/tree/main/global_planner) - Student indicates this "works", however I have not been able to replicate. This was intended to grab start and end locations for the robot's delivery from the Web App, and find a path of GPS coordinates to follow (way points) for the robot. Then the Global Planner is supposed to enter those into ROS for the ROS Navigation Stack to follow.