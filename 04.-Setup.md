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
Need to do:
`sudo apt-get install ros-noetic-rosbridge-server`


# Running the Webpage
Launch a rosbridge websocket server at your Raspberry Pi's public IP address on a specific port.
`roslaunch rosbridge_server rosbridge_websocket.launch`
In the rosbridge_websocket.launch file, modify the IP address and the port, or pass them in as arguments. For my home network, my IP:PORT was 10.0.0.117:9090

After running the roslaunch command, the websocket should be up and running. In the command line print out, check that is states a websocket has started at ws://<IP>:<PORT>

Then the html file that you want to display needs to be serviced. This can be done with a simple http server initiated in a python file. Make sure the port specified in the http server python file is different than the one specified in the websocket startup. The html file you want to service needs to be in the same directory or below this python file.

simplehttpserver_test.py:
```
  1 #!/usr/bin/env python3 
  2 import http.server
  3 import socketserver
  4
  5 class MyRequestHandler(http.server.SimpleHTTPRequestHandler):
  6     def do_GET(self):
  7         if self.path == '/':
  8             self.path = '/gui.html' # html file you want to have show up
  9         return http.server.SimpleHTTPRequestHandler.do_GET(self)
 10
 11 Handler = MyRequestHandler
 12 server = socketserver.TCPServer(('10.0.0.117', 9087), Handler) # IP address of machine, and Port 
                                                                   # number different than webserver
 13 server.serve_forever()
```
Website that helped me figure this out: 
https://stackoverflow.com/questions/60967404/cant-establish-connection-to-web-server-using-rosbridge

Commands:
`roslaunch rosbridge_server rosbridge_websocket.launch`
(assuming IP has been updated to the machine's public IP already)
`python3 simplehttpserver_test.py`
Go to browser, go to the IP and Port number specified in python file
Open browser console to check websocket connection (in Windows - Shft + Ctrl + J)
Open terminal, `rostopic list` and you should see the topics that the html page is utilizing


# Motors
We originally decided to interface the Rasp Pi to the motor controller with PWM speed commands, however we discovered that when power was removed from the Rasp Pi, the PWM were left floating. This caused the motors/wheel to spin at 100% duty cycle and out of control. To combat this issue, I decided to utilize the motor controller's serial interface. Because we use UART0 for the GPS module, we need to activate another UART port, UART2. This is completed by adding the following to `/boot/firmware/usercfg.txt`, `dtoverlay=UART2,<specify baudrate>`. \
(Then reboot)

To make sure the new port is open: `python3 -m serial.tools.list_ports`
You should see an additional tty/AMA<number>
``
The image below indicates which pins are associated with UART2's RX and TX. 

![Raspberry Pi Layout](https://github.com/hannabanana96/MRPD_Masters/blob/main/raspPi4_fullpinout.JPG)


# Setup Camera for webpage
Add the following to /boot/firmware/usrcfg.txt:

Make sure the camera is connected to the "Camera" port not the "Display" port on the Raspberry pi.
Can use `vcgencmd get_camera` to make sure. Should return: `supported=1 detected=1`

# Twitch Account login stuff
Username: osu_mobile_delivery_robot
Password: this_robot_is_really_cool


# Setting up SPI for Wheel Encoders
Add `dtparam=spi=on` to /boot/firmware/usrcfg.txt
This automatically enables two chip select lines for SPI0 (check this).
Might need to assign a group to the spi. 
Create the following: `/etc/udev/rules.d/50-spi.rules`
Add one line: `KERNEL=="spidev*", GROUP="spi", MODE="0660"`
If the "spi" group does not exist, create it: `sudo groupadd i2c`
Make sure your user is in the "spi" group. Check this by: `groups: <user>`. You should see "spi" in the list. If not, add your user to the list: `sudo usermod -aG i2c *INSERT YOUR USERNAME*`
Reboot \
Add picture of what it should look like here

# Gmappping
need to install gmapping: `sudo apt-get install ros-noetic-gmapping`


# ROS MASTER STUF
Need to explicitly state the ROS_IP and ROS_MASTER_URI in the bashrc file. Also put together a quick connect for the the two pis - one launches the websocket, gui, and rviz; the other launches odom, ros_mov_wheel, and lidar. Both launch files are located in mpdr/launch. 

# ADDDDDDDD
[FTP server](https://pimylifeup.com/raspberry-pi-ftp/)