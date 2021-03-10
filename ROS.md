ROS Packages - links to repos
- Things that had to be changed in the packages to get them to work
- ROS Map of all the nodes + topics
 
These are tried and tested on [Ubuntu-Mate 20.04](https://ubuntu-mate.org/raspberry-pi/download/) (arm64), ROS Version: [Noetic](http://wiki.ros.org/noetic/Installation/Ubuntu), on a [Raspberry Pi 4](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/), 8GB RAM

# ROS Packages
## GPS - Hardware: 
ROS Package: <https://github.com/KumarRobotics/ublox> \
git clone https://github.com/KumarRobotics/ublox.git \
*Add what needs to change to get this to work

## Lidar - Rplidar S1
ROS Package: <https://github.com/Slamtec/rplidar_ros> \
git clone https://github.com/Slamtec/rplidar_ros.git \
roslaunch rplidar_ros rplidar_s1.launch 

## IMU - BNO085 on a dev board
ROS Package: <https://github.com/GAVLab/ros_bno08x> \
git clone https://github.com/GAVLab/ros_bno08x.git \
Things that need to be changed: 
- Change I2C addresses to reflect the actual address of the board/chip (0x4a for this project)
- Raspberry Pi's have a known clock stretching issue with the I2C clock. So you need to set the rate in the src python scripts as well as in the /boot/blah blah blah
- Had to set the clocks to 400k  \
To do test run: roslaunch ros_bno08x bno08x.launch
