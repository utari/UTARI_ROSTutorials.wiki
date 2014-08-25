# TurtlesimPositionController Tutorial
This tutorial will present a couple of topics not illustrated in the ROS beginner tutorials. Unlike those tutorials it will have a usable accomplishment, although maybe more abstract.

## Intent and Goal
The intent of the ROS node is to have a high level way of controlling the turtlesim turtle, and to present a process oriented learning experience. The goal is to make a position controller for the turtlesim turtle that given a X/Y coordinate will move the turtle there using very simple control theory. 

## Process 
The node will utilize standard ROS methods of inter-node communication where it may subscribe to multiple topics for input and publish to multiple topics for output. Managing how to subscribe to multiple topics, take in their info, process data, and output to different topics will be of focus. 
The node will also utilize standard methods to process data. The current position and desired position of the turtle must be acquired, error calculated, and control signals sent to move the turtle in order to reduce error. 

## Coding the Node

### Fleshing Out
We will start with a bare bones ROS node and build up.
```cpp
#include "ros/ros.h"

int main(int argc, char **argv)
{
	ros::init(argc, argv, "LookatAroundModes_sub");                         // connect to roscore
	ros::NodeHandle n;                                                      // node object
}
```
This will register another node with roscore with no publishers or subscribers embedded in it.

### Info Gathering 
In order to gather the current location and desired location of the turtle we will make subscribers. We will need to find the topic names and topic types. The easiest way to do this is by ROS command line tools.
#### Current Location 
Here we will utilize the ROS command line tools rostopic and rosmsgs. First we will start the turtlesim node so we can see all of the topics and list them.
```bash
$ roscore
[new terminal]
$ rosrun turtlesim turtlesim_node 
[ INFO] [1408999709.995113495]: Starting turtlesim with node name /turtlesim
[ INFO] [1408999710.001207788]: Spawning turtle [turtle1] at x=[5.544445], y=[5.544445], theta=[0.000000]
[new terminal]
$ rostopic list
/rosout
/rosout_agg
/turtle1/color_sensor
/turtle1/command_velocity
/turtle1/pose
```
Now we can see the topic "/turtle1/pose", this will give us the current pose or position of the turtle. In order to publish to that topic we must also know the topic msg type, we can use rosmsg to quickly find this with ROS and turtlesim running. We can also look at the message elements with rosmsgs show
```bash
$ rostopic type /turtle1/pose 
turtlesim/Pose
$ rosmsg show turtlesim/Pose
float32 x
float32 y
float32 theta
float32 linear_velocity
float32 angular_velocity
```
#### Desired Location
This will be a new topic created by ourselves. to simply follow conventions we will use the same beginning of the other topics "/turtle1/", this is sometimes referred to as the namespace. 
Chosen topic name: "/turtle1/PositionCommand"
#### Move Command
We will also need to publish some command to move the turtle. From our earlier rostopic list we can see a topic named "/turtle1/command_velocity". We need to find the type again.
```bash
$ rostopic type /turtle1/command_velocity
turtlesim/Velocity
$ rosmsg show turtlesim/Velocity
float32 linear
float32 angular
```

