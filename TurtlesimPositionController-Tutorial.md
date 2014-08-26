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
	ros::init(argc, argv, "TurtlesimPositionController_pubsub"); // connect to roscore
	ros::NodeHandle n;                                     // node object
}
```
This will register another node with roscore with no publishers or subscribers embedded in it.  
### Info Gathering  
In order to gather the current location and desired location of the turtle we will make subscribers. We will need to find the topic names and topic types. The easiest way to do this is by ROS command line tools.  
#### Current Location  
Here we will utilize the ROS command line tools rostopic and rosmsg. First we will start the turtlesim node so we can see all of the topics and list them.  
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
Now we can see the topic "/turtle1/pose", this will give us the current pose or position of the turtle. In order to publish to that topic we must also know the topic msg type, we can use rostopic type to quickly find this with ROS and turtlesim running. We can also look at the message elements with rosmsg show  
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
This msg will also have the c++ header associated with it -  #include "turtlesim/Pose.h".  
#### Desired Location  
This will be a new topic created by ourselves. to simply follow conventions we will use the same beginning of the other topics "/turtle1/", this is sometimes referred to as the namespace.  
Chosen topic name: "/turtle1/PositionCommand"  
We will have to choose an appropriate msg type. We could use turtlesim/Pose again but as it has unneeded velocity information and to learn about other types we will look through the ROS wiki. Looking through the wiki pages with ros msgs...  
http://wiki.ros.org/std_msgs  
http://wiki.ros.org/geometry_msgs  
We can see the topic type Pose2D under geometry_msgs. This contains X, Y, and Theta information only. The goal of this controller is simply position and not orientation (Theta) but we can use this type for X and Y. A third or higher order controller could be used to have the turtle approach the point from the correct direction.    
This msg will also have the c++ header associated with it #include - "geometry_msgs/Pose2D.h".  
#### Move Command
We will also need to publish some command to move the turtle. From our earlier rostopic list we can see a topic named "/turtle1/command_velocity". We need to find the type again.  
```bash
$ rostopic type /turtle1/command_velocity
turtlesim/Velocity
$ rosmsg show turtlesim/Velocity
float32 linear
float32 angular
```
This msg will also have the c++ header associated with it - #include "turtlesim/Velocity.h".  
### Adding the Publishers and Subscribers  
We can now add the commands to make our node connect to the found ROS topics. 
```cpp
#include "ros/ros.h"
#include "geometry_msgs/Pose2D.h"                          // to get desired position command
#include "turtlesim/Pose.h"                                // to read current position
#include "turtlesim/Velocity.h"	                           // to send velocity command

// Function declarations
void ComPoseCallback(const geometry_msgs::Pose2D::ConstPtr& msg);
void CurPoseCallback(const turtlesim::Pose::ConstPtr& msg);

int main(int argc, char **argv)
{
	ros::init(argc, argv, "TurtlesimPositionController_pubsub"); // connect to roscore
	ros::NodeHandle n;                                     // node object
	
	// register sub to get desired position/pose commands
	ros::Subscriber ComPose_sub = n.subscribe("/turtle1/PositionCommand", 5, ComPoseCallback);
	// register sub to get current position/pose
	ros::Subscriber CurPose_sub = n.subscribe("/turtle1/pose", 5, CurPoseCallback);
	// register pub to send twist velocity (cmd_vel)
	ros::Publisher Twist_pub = n.advertise<turtlesim::Velocity>("/turtle1/command_velocity", 100);

	ros::spin();
}

// call back to send new desired Pose msgs
void ComPoseCallback(const geometry_msgs::Pose2D::ConstPtr& msg)			
{
	ROS_INFO("Received Command msg");
	return;
}

// call back to send new current Pose msgs
void CurPoseCallback(const turtlesim::Pose::ConstPtr& msg)			
{
	ROS_INFO("Received Pose msg");
	return;
}
```

