Obstacle Avoidance uses the ROS Navigation stack, similar to Path Following. Obstacle avoidance occurs when the robot sees an object in its path. To test this implementation, run the navigation stack on the robot and give a goal that is just beyond an object. More information on how to run the navigation stack can be on the [Navigation Stack Setup](https://github.com/hannabanana96/MPDR_Masters/wiki/Navigation-Stack-Setup) page and the [Goal Navigation Setup](https://github.com/hannabanana96/MPDR_Masters/wiki/Navigation-Stack-Setup) page.

### Map of Kelley (not a complete map)
![Kelley Map](https://github.com/hannabanana96/MPDR_Masters/blob/master/docs/pics/kelly_map_small.png)

### Adding Lidar Scans & Robot Position
![Kelley Laser Map](https://github.com/hannabanana96/MPDR_Masters/blob/master/docs/pics/kelly_laser_small.png)

### Costmap Created by the ROS Navigation Stack
![Kelley Costmap](https://github.com/hannabanana96/MPDR_Masters/blob/master/docs/pics/kelly_laser_local_costmap_small.png)

### Adding a Goal and a Path is Created
![Kelley Goal](https://github.com/hannabanana96/MPDR_Masters/blob/master/docs/pics/kelly_laser_local_goal_path_small.png)
 
### Same as above but with the Costmap Added
![Kelley All](https://github.com/hannabanana96/MPDR_Masters/blob/master/docs/pics/kelly_laser_local_costmap_goal_path_small.png)

### Demo Video
[![Obstacle Avoidance](http://img.youtube.com/vi/PTIseMlOFto/0.jpg)](http://www.youtube.com/watch?v=PTIseMlOFto "Delivery Robot Project: Obstacle Avoidance")

# Improvements
Look more into the variables and parameters that can be set in the yaml param files for the Navigation stack. I didn't have much time to dive into this.