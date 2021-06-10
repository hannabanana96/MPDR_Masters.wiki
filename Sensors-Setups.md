# Notes
If you clone a package from github, make sure to clone it into the ~/catkin_ws/src directory. Then do the following:
* `cd ../`
* `catkin_make`
* `source devel/setup.bash`

The ROS Wiki pages are useful to see what parameters you can set in the ROS launch files that launch the packages. I highly recommend reading them before installing the packages.

Sometimes packages may require additional supporting packages. When you try to launch a package it might fail. You can try `sudo apt install ros-<ros_distro>-<name-of-package>` where the <ros_distro> is the distribution of the ROS you are running, and <name-of-package> is the name of the package you want to install with any "_" underscores changed to "-" dashes.

Ex: `sudo apt-get install ros-noetic-teleop-twist-keyboard`


# Lidar
The lidar is used for localization, mapping, and nearby obstacle detection (obstacles that the robot needs to navigate around).

## Hardware and Software Setup
The lidar used in this project is the [Slamtec RPlidar S1](https://www.slamtec.com/en/Lidar/S1), chosen for its outdoor capabilities. The lidar is connected to the Pi via two USB ports (power and data). Pre-made ROS packages are used:
  * ROS package: [rplidar_ros](https://github.com/Slamtec/rplidar_ros)
  * `git clone https://github.com/Slamtec/rplidar_ros.git`
  * ROS Wiki: [rplidar](http://wiki.ros.org/rplidar)
  * To launch the S1 lidar package: `roslaunch rplidar_ros rplidar_s1.launch`
This will launch the lidar package, and start a topic with the lidar scans `/scan`.

To check that the ROS is receiving the lidar data, open RVIZ and pull up the lidar data
* Start a `roscore`
* In another window: `rviz rviz`
* In rviz, select `Add` then `Add by topic`, and select `/scan`. You should now see the lidar scans in the rviz window

** Talk about decay time, and how to make the squares bigger

# GPS
The GPS sensor is used for live tracking of the robot's location, and eventually would help with global positioning. 

## Hardware Setup
The GPS used for this project is the [NEO-M9N, SMA](https://www.u-blox.com/en/product/neo-m9n-module) via [Sparkfun breakout board](https://www.sparkfun.com/products/17285). This is accompanied by a [GNSS Multi-Band Magnetic Mount Antenna](https://www.sparkfun.com/products/15192). This GPS sensor has several different communication busses (UART & I2C). UART was chosen to match a pre-made ROS package. The GPS can be powered either by either 3V3 or 5V. 

To enable the UART pins on the Pi:
* `sudo vi /boot/firmware/usercfg.txt`
* Add/change `enable_uart=1`
* Reboot to activate

The primary UART for the Pi 4 is the mini UART (UART0) --> /dev/ttyS0 or /dev/serial0 (/dev/serial0 is a symbolic link to /dev/ttyS0). UART0 is associated with pins 8 & 10 (GPIO 14 & 15) on the Pi.

[Raspberry Pi UART page for more information](https://www.raspberrypi.org/documentation/configuration/uart.md)

Connect the GPS RX to Pi TX, GPS TX to Pi RX. 

*This UART is connected to the UART console. This needs to be disabled if the GPS needs to be connected to the Pi on startup, otherwise the Pi will not start! This was not implemented due to time constraints. A suggestion is to try have the GPS connect to a different serial port on the Pi that isn't connected to the UART console (I'm not sure if the console is connected to all of the UART busses or just UART0). The current fix to simply unplug the RX/TX pins from the Pi on boot, and re-plug when the Pi is done booting.

## Software Setup
This sensor can be used with a pre-made ROS package created to support u-blox GPS receivers. Only the serial configuration of the driver has been tested.
* ROS package: [ublox](https://github.com/KumarRobotics/ublox)
* `git clone https://github.com/KumarRobotics/ublox.git`

In the ublox ROS package, set the serial port to ttyS0. Easiest way to do this is to `cd` into the `ublox` package, then `grep -rn "tty*"` and modify accordingly.

Update `launch/ublox_device.launch` to point to the corresponding parameter file. I found that the `zed_f9p` parameter file worked for our purposes. 

![GPS Launch Parameters](https://hannabanana96.github.io/MPDR_Project/assets/images/gps_param.JPG)

To launch the GPS sensors:
`roslaunch ublox_gps ublox_device.launch`

This should create a rostopic `fix` that can be echo'ed to confirm that the GPS sensor is transmitting data.

# IMU

# Motor Controller

# Wheel Encoder