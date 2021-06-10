# Notes
If you clone a package from github, make sure to clone it into the ~/catkin_ws/src directory. Then do the following:
* `cd ../`
* `catkin_make`
* `source devel/setup.bash`

The ROS Wiki pages are useful to see what parameters you can set in the ROS launch files that launch the packages. I highly recommend reading them before installing the packages.

Sometimes packages may require additional supporting packages. When you try to launch a package it might fail. You can try `sudo apt install ros-<ros_distro>-<name-of-package>` where the <ros_distro> is the distribution of the ROS you are running, and <name-of-package> is the name of the package you want to install with any "_" underscores changed to "-" dashes.

Ex: `sudo apt-get install ros-noetic-teleop-twist-keyboard`

A useful tool to check if a package is doing what it is supposed to be doing is to echo the topic it is publishing. This will print out the data that the package is pushing out. (`rostopic echo /<topic name`)

# Contents
* [Lidar](https://github.com/hannabanana96/MPDR_Masters/wiki/Sensors-Setups#lidar)
* [GPS](https://github.com/hannabanana96/MPDR_Masters/wiki/Sensors-Setups#gps)
* [IMU](https://github.com/hannabanana96/MPDR_Masters/wiki/Sensors-Setups#imu)
* [Motor Controller](https://github.com/hannabanana96/MPDR_Masters/wiki/Sensors-Setups#motor-controller)
* [Wheel Encoder](https://github.com/hannabanana96/MPDR_Masters/wiki/Sensors-Setups#wheel-encoder)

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
The IMU sensor for this project is the [BNO085](https://www.ceva-dsp.com/wp-content/uploads/2019/10/BNO080_085-Datasheet.pdf) on an [Adafruit breakout board](https://learn.adafruit.com/adafruit-9-dof-orientation-imu-fusion-breakout-bno085). This sensor has 9 degrees of freedom, including a triaxial accelerometer, a triaxial gyroscope, and a magnetometer. 

## Hardware Setup
This IMU sensor uses I2C for communication. Connect the IMU sensor to the Pi's ISC1 bus. I2C and the clock rate need to be set for the Pi.
* `cd /boot/firmware/usercfg.txt`
* Add `dtparam=i2c_arm=on` 
* Add `dtparam=i2c_arm_baudrate=400000`
* Reboot

To test if the IMU sensor is connected via I2C to the Pi:
* `sudo apt install -y i2c-tools`
* `sudo i2cdetect -y 1`
You should see a device and its address if there is a successful connection

## Software Setup
This sensors uses a pre-made ROS package.

* ROS Package: [ros_bno08x](https://github.com/GAVLab/ros_bno08x)
* `git clone https://github.com/GAVLab/ros_bno08x.git`

The I2C address and the clock rate in `src\talker.py` need to be updated to match the values in the Hardware Setup section.

To launch the IMU sensor: `roslaunch rox_bno08x bno08x.launch` \
This should create a rostopic that can be echo'ed to confirm the sensors is outputting data (`/bno08x/raw`)

# Motor Controller
This project reuses two motorized wheelchair brushed motors. The motors came with 24V electric brakes that have since been removed so that the wheel encoders could be used. The current motor controller was passed down as part of the previous version of the project - [30A 7V-35V SmartDrive DC Motor Driver (2 Channels)](https://github.com/hannabanana96/MPDR_Masters/blob/master/docs/datasheets/smartdriveduo-smart-dual-channel-30a-motor-driver-datasheet.pdf). Custom motor controller code was written to convert a desired linear and angular robot body velocities into a serial packet for the motor controller (identifying direction and motor speed for each of the motors). 

![Wheel with E-brake](https://github.com/hannabanana96/MPDR_Masters/blob/master/docs/pics/wheel_with_ebrake_smaller.jpg)

## Hardware Setup
The motor controller has two channels that are connected to the motors. The two channels are labeled MLA/MLB for the left motor, and MRA/MRB for the right motor. In the picture below, the yellow and gray wires are for the left motor, blue and purple wires are for the right motor.

![Motor Wiring](https://github.com/hannabanana96/MPDR_Masters/blob/master/docs/pics/motor_pinout.jpg)

Because UART0 is being used by the GPS sensors, another UART bus needs to be enabled. I chose UART2.
* `sudo vi /boot/firmware/usercfg.txt`
* Add `dtoverlay=uart2, <specify baudrate>`
* Reboot
*The baudrate is going to dependent on what you specify in your code and on the motor controller hardware via the dipswitches ([see motor controller datasheet](https://github.com/hannabanana96/MPDR_Masters/blob/master/docs/datasheets/smartdriveduo-smart-dual-channel-30a-motor-driver-datasheet.pdf))

To make sure the new UART port is open: `python3 -m serial.tools.list_ports`, you should see `tty/AMA1`

Connect GND and INT1 from the motor controller to GND and GPIO 27 (TXD2) on the Pi. 

## Software Setup
The custom motor controller code can be found in the [mpdr](https://github.com/hannabanana96/MPDR_Masters/tree/master/mpdr) package, in [mtr_ctrl.py](https://github.com/hannabanana96/MPDR_Masters/blob/master/mpdr/src/mtr_ctrl.py). This converts a ROS Twist command (linear and angular velocity message) to a direction and speed for each of the motors connected to the motor controller. This code opens a serial port on the designated port `/dev/ttyAMA1/` with a baudrate of `9600`. If a different serial port or baudrate is set up in the Hardware setup stage, the provided code will need to be updated accordingly as well. 

To move the robot (test the motor controller code):
Assuming the `mpdr` package and ROS are installed on the Pi, the motor controller code can be tested by the following:
* Start a `roscore`
* In a new terminal: `rosrun mpdr mtr_ctrl.py`
* `sudo apt install ros-noetic-teleop-twist-keyboard`
* `rosrun teleop_twist_keyboard teleop_twist_keyboard.py`
Now you can control the motors via screen keyboard. This method is recommended for manually controlling the robot when needing to move it from place to place. I also recommend testing the software before connecting the Pi to the motor controller by connecting the Pi's respective UART pins to a COM output screen to check that the messages being sent are as expected. 
> How I do this:
> * Connect the Pi's RX/TX to a UART to USB module (a CP2102 serial converter)
> * Plug the USB side of the module in a computer (probably will need to download a CP2102 driver by Silicon Labs)
> * Use Device Manager to see which COM port the module is associate with (under "Ports")
> * Open the specific COM port via [Termite](https://termite.software.informer.com/3.4/)
> * Run the mtr_ctrl.py code and teleop, and you should see print outs of the serial command packets that would be sent to the motor controller

![USB to UART](https://github.com/hannabanana96/MPDR_Masters/blob/master/docs/pics/uart_usb.JPG)

Read through mtr_ctrl.py for further information on how the serial messages are created.

## Suggested Improvement:
* Add a software timeout for safety. If `mtr_ctrl.py` (the motor controller driver) doesn't receive a command velocity within a certain amount of time, send a 0 velocity command to the motors. 

# Wheel Encoder
The robot determines where it is in relation to a coordinate frame by using it's wheel encoders. Current implementation uses a custom package with custom code, located in the [mpdr](https://github.com/hannabanana96/MPDR_Masters/tree/master/mpdr) package, in [encoder.py](https://github.com/hannabanana96/MPDR_Masters/blob/master/mpdr/src/encoders.py). This encoder is mounted on a nut instead of the actual wheel. **I recommend using an encoder that can be mounted to the wheel. This might require hot-gluing a hall effect sensor the inside of the wheels. But this would get better position data than sensing at the nut with is spinning faster than the wheel**

## Implementation Overview
This implementation uses "tick" values from the wheel encoder. Tick values relate to the position of the motor from the vantage point of the  nut. As the nut rotates (as the wheel rotates and the robot moves), the ticks values reported by the wheel encoder will either increase or decrease. The increase or decrease of tick value relates to the increase or decrease of position of the robot. Consequently, the rate at which the ticks values increase or decrease relates to the velocity of the wheel. The individual velocities of the wheel need to be put in terms of the robot as a linear and angular velocity. 

Below is how to take ticket values from the individual wheel encoders and translate them to position and velocity of the differential drive robot. This requires two samples of the wheel encoders, the previous and current sample.
```
dt = current_time - prev_sample_time

# Difference in tick values between samples
deltaLeftTicks = current_tick_L - prev_tick_L       
deltaRightTicks = current_tick_R - prev_tick_R 

# Calculate the velocity of each wheel
# DISTANCE_PER_TICK is the distance traveled by tick value (2*pi*wheelradius) / (# of ticks per rev of the wheel)
# (2*pi*wheelradius) is the circumfrance of the wheel
vel_wheel_L = (deltaLeftTicks * DISTANCE_PER_TICK) / dt
vel_wheel_R = (deltaRightTicks * DISTANCE_PER_TICK) / dt

# Determine the robot body's linear and angular velocities
# From the robot's point of view, it can only ever move forward (in the x direction),
#  so velocity in the y direction will always be 0
robot.vx = (vel_wheel_R + vel_wheel_L) / 2
robot.vy = 0;
robot.vth = -(vel_wheel_R - vel_wheel_L) / ROBOT_RADIUS

# Computing the robot's change in position and angle 
delta_x = (robot.vx * cos(robot.th) - robot.vy * sin(robot.th)) * dt
delta_y = (robot.vx * sin(robot.th) + robot.vy * cos(robot.th)) * dt
delta_th = robot.vth * dt

```
![Wheel Encoder](https://github.com/hannabanana96/MPDR_Masters/blob/master/docs/pics/wheel_encoder_motor_small.jpg)

## Hardware Setup
The current implementation uses an [AS5047P](https://ams.com/as5047p) 14-bit an axis magnetic rotary position sensor. The [development board](https://www.digikey.com/en/products/detail/ams/AS5047P-TS-EK-AB/5452344) was used for quick prototype (it includes a magnet and can be powered from 3V3 or 5V. An Arduino can be used to test the functionality of the sensors before integration with the robot:
* [Arduino Reference Page](https://www.arduino.cc/reference/en/libraries/as5047p/)
* [AS5047P Arduino Library Tutorial (Github)](https://github.com/jonas-merkle/AS5047P)

This wheel encoder has several different communication schemes. SPI was chosen because it could be quickly tested via the Arduino for debugging purpose. SPI is not natively activated on the Rasp Pi 4, which has up to 6 SPI busses. For our purposes, I chose SPI0. To activate SPI do the following:
* `sudo vi /boot/firmware/usercfg.txt`
* And add: `dtparam=spi=on`
* Close the file and in the command line: `pip3 install spidev`
* Then reboot.

This automatically adds two chip select lines (by default you can run two devices on this SPI line). Next, check that your user has permissions to access the the SPI buss: `ls -l /dev/spi*`
![image-center](https://hannabanana96.github.io/MPDR_Project/assets/images/spi_cmdline.JPG){: .align-center}

## Software Setup
Assuming the `mpdr` package and ROS are installed on the Pi the wheel encoder code can be launched by the following:
* Start a ROS core: `roscore`
* In another window: `rosrun mpdr encoder.py` \
*This runs just the wheel encoders code, nothing else

`encoder.py` will take the wheel encoder motor position information and convert it into the position, velocity, and orientation of the robot (known as Odometry). This package will broadcast this information as a transform from the "odom" parent frame to the "base_link" child frame. It will also output a rostopic with an Odometry message (containing position and velocity). Both of these items can be viewed in RVIZ. 

## Checking Odometry Messages/Broadcast
It is very important to make sure the odometry messages are being created correctly. [Odometry](http://docs.ros.org/en/noetic/api/nav_msgs/html/msg/Odometry.html) messages are made Pose and Twist messages. Read through [REP 103](https://www.ros.org/reps/rep-0103.html) to gain an understanding of which direction relation to positive and negative in changes in position and orientation. The pose.z should always be 0 because the robot cannot move in the z direction (that would be up towards the sky or down into the ground). For example when the robot moves forward, there should be +x position (pose) and +x velocity (Twist), y position and velocity would be the same. When the robot rotates about the Z axis, there should be a positive rotation in the Pose.rotation_about_the_z_axis part of the Odometry message.

## Sources of Error
The are many sources of error with this as wheel encoders can produce false reports when there is wheel slippage. The implementation senses the position of the wheel at the base of the motor on the nut instead of the actual wheel. This means that there are several revaluations of the nut per one revolution of the wheel (another potential source of error). The ratio of the nut to the wheel is seen in a DISTANCE_PER_TICK macro: \
`(2 * Pi * Wheel Radius) / (# of ticks per nut revolutions * # of nut revs per Wheel revolution)` \

The rate at which the wheel encoders are sampled are also a point of interest. Need to make sure they are being sampled at least the Nyquist rate.

## Suggested Improvements
* Use an encoder that is mounted on the wheel, not the at the end of the shaft, to reduce error and get better position data. Hall effect sensors might be the solution here.
* Implement a filter that creates a filtered output of the wheel encoder odometry. Look into the [robot_localization](http://docs.ros.org/en/melodic/api/robot_localization/html/index.html) package, specifically the [ekf_localization_node](http://docs.ros.org/en/melodic/api/robot_localization/html/state_estimation_nodes.html).