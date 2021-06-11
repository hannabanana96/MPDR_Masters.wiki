Once the ROS navigation is setup on the robot, you can send it goals to find through software. 

I followed the following two tutorials:
* [Single goal navigation (simple nav)](https://hotblackrobotics.github.io/en/blog/2018/01/29/action-client-py/)
* [Sequences of goals navigation](https://hotblackrobotics.github.io/en/blog/2018/01/29/seq-goals-py/)

# Simple Goal (One Goal)
* Run the navigation stack
    * `roslaunch mpdr robot_configuration.launch1
    * `roslaunch mpdr move_base.launch1
* Give the robot an initial pose on RVIZ
* Edit [`mpdr/src/simple_navigation_goals.py`](https://github.com/hannabanana96/MPDR_Masters/blob/master/mpdr/src/simple_navigation_goals.py) with the new goal (the goal.target.pose)
* `rosrun mpdr simple_navigation_goals.py`

Now the robot will try to navigate to the goal in the file.

# Sequence of Goals (Multiple Goals in a Series)
* Run the navigation stack
    * `roslaunch mpdr robot_configuration.launch
    * `roslaunch mpdr move_base.launch
* Make sure you the [`mpdr/src/series_navigation_goals.py`](https://github.com/hannabanana96/MPDR_Masters/blob/master/mpdr/src/series_navigation_goals.py) is located in `mpdr/src` per the tutorials
* Give the robot an initial pose on RVIZ
* Launch the [`mpdr/launch/movebase_seq.launch`](https://github.com/hannabanana96/MPDR_Masters/blob/master/mpdr/launch/movebase_seq.launch)
    * `roslaunch mpdr movebase_seq.launch`
    > * This launch file is where you modify the sequences of goals

Now the robot will try to navigate to the goals specified in the launch file.


