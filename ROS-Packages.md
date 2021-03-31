ROS Packages - links to repos
- Things that had to be changed in the packages to get them to work
- ROS Map of all the nodes + topics
 
These are tried and tested on [Ubuntu-Mate 20.04](https://ubuntu-mate.org/raspberry-pi/download/) (arm64), ROS Version: [Noetic](http://wiki.ros.org/noetic/Installation/Ubuntu), on a [Raspberry Pi 4](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/), 8GB RAM

# ROS Packages
## GPS - NEO-M9N: 
ROS Package: <https://github.com/KumarRobotics/ublox> \
git clone https://github.com/KumarRobotics/ublox.git \
Communication protocol with Rasp Pi: UART \
Power: 3.3V

On the Raspberry Pi, UART needs to be enabled:
> `/boot/firmware/config.txt` add/change `enable_uart=1` \
> `/boot/sysconfig.txt` add/change `enable_uart=1` \
Reboot to activate.

Also might need to set the baud rate for ttyS0 to 38400
> $ stty -F /dev/ttyS0 38400

Connect the UART pins from the GPS module to the UART GPIO pins on the Rasp Pi with 3.3V for power.
* TX on the GPS connects to RX on the Pi
* RX on the GPS connects to TX on the Pi

In the ublox ROS package, set the serial port to ttyS0. \
Update `launch/ublox_device.launch` to point to the corresponding parameter file. The `zed_f9p` parameter file worked for our purposes. 
![gps_param](https://user-images.githubusercontent.com/39104484/111707412-3c1fe480-8801-11eb-8ed9-606a3eef9c1a.JPG)


## Lidar - Rplidar S1
ROS Package: <https://github.com/Slamtec/rplidar_ros> \
git clone https://github.com/Slamtec/rplidar_ros.git \
roslaunch rplidar_ros rplidar_s1.launch 

## IMU - BNO085 on a dev board
ROS Package: <https://github.com/GAVLab/ros_bno08x> \
git clone https://github.com/GAVLab/ros_bno08x.git \
To start, follow the package install instructions. 

Things that need to be changed: 
- Change I2C addresses to reflect the actual address of the board/chip (0x4a for this project)
- Raspberry Pi's have a known clock stretching issue with the I2C clock. So you need to set the rate in the src python scripts as well as in the /boot/blah blah blah
- Had to set the clocks to 400k  \
To do test run: roslaunch ros_bno08x bno08x.launch
