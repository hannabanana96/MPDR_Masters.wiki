# Setup Raspberry Pi 4 with Ubuntu Mate and ROS Noetic
As far as I found, Ubuntu Mate 20.04 LTS is the current "best" distribution for running ROS Noetic on a Raspberry Pi 4. \
*LTS: Long Term Support

Download [Ubuntu Mate 20.04](https://ubuntu-mate.org/raspberry-pi/download/) from their website on to your local computer. \
arm64 is for 64bit architecture and armhf is for 32bit architecture. \
For the Raspberry Pi 4, we chose to use the arm64 version.

Unzip the downloaded file and flash to an SD card with at least 8GB (I recommend a 32GB SD card) and using [balenaEtcher](https://www.balena.io/etcher/).
Insert the SD card into the Raspberry Pi, connect a monitor via the mini-HDMI cable and a USB keyboard/mouse. Turn on the Pi!

Go through Ubuntu's setup procedure. Once the setup procedure is complete, leave the Pi running for a few hours as it does system updates in the background via `apt`. These can be seen via `top`. 

Once the background updates are complete, run `sudo apt-get update` and `sudo apt-get upgrade`.

Other things I suggest installing before moving forward with ROS:
* `sudo apt install net-tools`: This gets you ifconfig networking tools so you can see the Pi's IP address
* Setup VIM or your favorite text editor
`sudo apt install vim`
* [Setup SSH capabilities](https://www.raspberrypi.org/documentation/remote-access/ssh/)

# Install [ROS Noetic](http://wiki.ros.org/noetic/Installation/Ubuntu) on the Raspberry Pi 4
Follow the instructions in the link. When selecting which installation to chose, I suggest the Desktop Install: `sudo apt install ros-noetic-desktop`

Proceed to [ROS Tutorials](http://wiki.ros.org/ROS/Tutorials) to setup a catkin_ws - the location of where all the ROS packages and source code. Complete the first tutorial: [Installing and Configuring Your ROS Environment](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)


# Arduino - Wheel Encoder, AS5047P Magnetic Rotary Encoder
Arduino lib: [AS5047P](https://www.arduino.cc/reference/en/libraries/as5047p/) \
************** IN PROGRESS **************

# Setup Webserver
Install Apache on the Raspberry Pi \
<https://www.raspberrypi.org/documentation/remote-access/web-server/apache.md> \
************** IN PROGRESS **************
