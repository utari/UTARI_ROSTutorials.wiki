# TurtlesimPositionController Tutorial
This tutorial will present a couple of topics not illustrated in the ROS beginner tutorials. Unlike those tutorials it will have a usable accomplishment, although maybe more abstract.  

#### Table of Contents:
1.  [Intent and Goal](#IntentandGoal)
2.  [Familiarizing Yourself](#FamiliarizingYourself)
3.  [Process](#Process)
4.  [Coding the Node](#CodingtheNode)
5.  - [Fleshing Out](#FleshingOut)
6.  - [Info Gathering](#InfoGathering)
7.  - [Adding the Publishers and Subscribers](#AddingthePublishersandSubscribers)
8.  - [Data Processing](#DataProcessing)
9.  - [Testing Subscribers and Publishers](#TestingSubscribersandPublishers)
10. - 


<a name="IntentandGoal"/>
## Intent and Goal  
The intent of the ROS node is to have a high level way of controlling the turtlesim turtle, and to present a process oriented learning experience. The goal is to make a position controller for the turtlesim turtle that given a X/Y coordinate will move the turtle there using very simple control theory.  

<a name="FamiliarizingYourself"/>
## Familiarizing Yourself
First lets look at turtlesim and either familiarize, or refamiliarize yourself. This tutorial  
http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics  
goes over turtlesim fairly extensively and is one of the primary prerequisites of this tutorial. You can follow the terminal commands below for the most basic steps.
```bash
$ roscore
[new terminal]
$ rosrun turtlesim turtlesim_node 
[ INFO] [1408999709.995113495]: Starting turtlesim with node name /turtlesim
[ INFO] [1408999710.001207788]: Spawning turtle [turtle1] at x=[5.544445], y=[5.544445], theta=[0.000000]
[new terminal]
$ rosrun turtlesim turtle_teleop_key Reading from keyboard
---------------------------
Use arrow keys to move the turtle.
``` 
You can now teleop the turtle. 

<a name="Process"/>
## Process  
The node will utilize standard ROS methods of inter-node communication where it may subscribe to multiple topics for input and publish to multiple topics for output. Managing how to subscribe to multiple topics, take in their info, process data, and output to different topics will be of focus. 
The node will also utilize standard methods to process data. The current position and desired position of the turtle must be acquired, error calculated, and control signals sent to move the turtle in order to reduce error.  

<a name="CodingtheNode"/>
## Coding the Node

<a name="FleshingOut"/>
###Fleshing Out  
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

<a name="InfoGathering"/>
### Info Gathering  
In order to gather the current location and desired location of the turtle we will make subscribers. We will need to find the topic names and topic types. The easiest way to do this is by ROS command line tools.  

<a name="CurrentLocation"/>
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
From the type we know his msg will also have the c++ header associated with it -  #include "turtlesim/Pose.h".  

<a name="DesiredLocation"/>
#### Desired Location  
This will be a new topic created by ourselves. to simply follow conventions we will use the same beginning of the other topics "/turtle1/", this is sometimes referred to as the namespace.  
Chosen topic name: "/turtle1/PositionCommand"  
We will have to choose an appropriate msg type. We could use turtlesim/Pose again but as it has unneeded velocity information and to learn about other types we will look through the ROS wiki. Looking through the wiki pages with ros msgs...  
http://wiki.ros.org/std_msgs  
http://wiki.ros.org/geometry_msgs  
We can see the topic type Pose2D under geometry_msgs. This contains X, Y, and Theta information only. The goal of this controller is simply position and not orientation (Theta) but we can use this type for X and Y. A third or higher order controller could be used to have the turtle approach the point from the correct direction.    
This msg will also have the c++ header associated with it #include - "geometry_msgs/Pose2D.h".  

<a name="MoveCommand"/>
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

<a name="AddingthePublishersandSubscribers"/>
### Adding the Publishers and Subscribers  
We can now add the commands to make our node connect to the found ROS topics. These additions are the #includes for the headers, creating the ROS subscribers and publishers, and callbacks for the subscribers. ros::spin will be added for now to check for incoming messages. 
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

<a name="DataProcessing"/>
### Data Processing
There are many places you could place you processing code, in main, or in your callbacks. For simplicity we will use main as our processing area. Assuming we want the controller to run constantly we will place the code in a while loop, change ros::spin to ros::spinOnce, and use ros::Rate to control the loop frequency. 

<a name="GettingData"/>
### Getting Data
We now are receiving our input data but throwing it away with every callback. The simplest way to hold onto that data to be processed through main is a global variable holder. We will make variables of our message data types and copy them in the callback. 

```cpp
#include "ros/ros.h"
#include "geometry_msgs/Pose2D.h"										// to get desired position command
#include "turtlesim/Pose.h"												// to read current position
#include "turtlesim/Velocity.h"											// to send velocity command

// Function declarations
void ComPoseCallback(const geometry_msgs::Pose2D::ConstPtr& msg);
void CurPoseCallback(const turtlesim::Pose::ConstPtr& msg);

// Global variables
bool STOP = true;														// to hold stop flag, wait till first command given
turtlesim::Pose CurPose;												// to hold current pose
geometry_msgs::Pose2D DesPose;											// variable to hold desired pose

int main(int argc, char **argv)
{
	ros::init(argc, argv, "TurtlesimPositionController_pubsub");		// connect to roscore
	ros::NodeHandle n;													// node object
	
	// register sub to get desired position/pose commands
	ros::Subscriber ComPose_sub = n.subscribe("/turtle1/PositionCommand", 5, ComPoseCallback);
	// register sub to get current position/pose
	ros::Subscriber CurPose_sub = n.subscribe("/turtle1/pose", 5, CurPoseCallback);
	// register pub to send twist velocity (cmd_vel)
	ros::Publisher Twist_pub = n.advertise<turtlesim::Velocity>("/turtle1/command_velocity", 100);
	
	ros::Rate loop_rate(10);											// freq to run loops in (10 Hz)
	
	ROS_INFO("Ready to send position commands");						// let user know we are ready and good
	while (ros::ok() && n.ok() )										// while ros and the node are ok
	{
		ros::spinOnce();
		if (STOP == false)												// and no stop command
		{
			printf("Processing...\n");
		}
		else
		{
			printf("Waiting...\n");
		}
		loop_rate.sleep();												// sleep to maintain loop rate
	}
}


// call back to send new desired Pose msgs
void ComPoseCallback(const geometry_msgs::Pose2D::ConstPtr& msg)			
{
	STOP = false;														// start loop
	DesPose.x = msg->x;													// copy msg to varible to use elsewhere
	DesPose.y = msg->y;
	return;
}

// call back to send new current Pose msgs
void CurPoseCallback(const turtlesim::Pose::ConstPtr& msg)			
{
	CurPose.x = msg->x;
	CurPose.y = msg->y;
	CurPose.theta = msg->theta;											// copy msg to varible to use elsewhere
	return;
}
```

<a name="TestingSubscribersandPublishers"/>
### Testing Subscribers and Publishers 
Now we have enough code to make something happen even if it is not quite has useful as our end goal. Lets simply make the turtle spin when it receives a position command. By making a global varible for command velocity also we can increment it in the position command callback, and publish it in our while loop. 
```cpp
#include "ros/ros.h"
#include "geometry_msgs/Pose2D.h"										// to get desired position command
#include "turtlesim/Pose.h"												// to read current position
#include "turtlesim/Velocity.h"											// to send velocity command

// Function declarations
void ComPoseCallback(const geometry_msgs::Pose2D::ConstPtr& msg);
void CurPoseCallback(const turtlesim::Pose::ConstPtr& msg);

// Global variables
bool STOP = true;														// to hold stop flag, wait till first command given
turtlesim::Velocity CmdVel;
turtlesim::Pose CurPose;												// to hold current pose
geometry_msgs::Pose2D DesPose;											// variable to hold desired pose

int main(int argc, char **argv)
{
	ros::init(argc, argv, "TurtlesimPositionController_pubsub");		// connect to roscore
	ros::NodeHandle n;													// node object
	
	// register sub to get desired position/pose commands
	ros::Subscriber ComPose_sub = n.subscribe("/turtle1/PositionCommand", 5, ComPoseCallback);
	// register sub to get current position/pose
	ros::Subscriber CurPose_sub = n.subscribe("/turtle1/pose", 5, CurPoseCallback);
	// register pub to send twist velocity (cmd_vel)
	ros::Publisher Twist_pub = n.advertise<turtlesim::Velocity>("/turtle1/command_velocity", 100);
	
	ros::Rate loop_rate(10);											// freq to run loops in (10 Hz)
	
	ROS_INFO("Ready to send position commands");						// let user know we are ready and good
	while (ros::ok() && n.ok() )										// while ros and the node are ok
	{
		ros::spinOnce();
		if (STOP == false)												// and no stop command
		{
			printf("Processing...\n");
			Twist_pub.publish(CmdVel);
		}
		else
		{
			printf("Waiting...\n");
		}
		loop_rate.sleep();												// sleep to maintain loop rate
	}
}


// call back to send new desired Pose msgs
void ComPoseCallback(const geometry_msgs::Pose2D::ConstPtr& msg)			
{
	STOP = false;														// start loop
	DesPose.x = msg->x;													// copy msg to varible to use elsewhere
	DesPose.y = msg->y;
	CmdVel.angular += 1;
	return;
}

// call back to send new current Pose msgs
void CurPoseCallback(const turtlesim::Pose::ConstPtr& msg)			
{
	CurPose.x = msg->x;
	CurPose.y = msg->y;
	CurPose.theta = msg->theta;											// copy msg to varible to use elsewhere
	return;
}
```
Now lets run and watch our turtle spin. We will start turtlesim and our controller and publish a message to it once using the -1 option. Hint: after typing "rostopic pub /turtle1/PositionCommand geometry_msgs/Pose2D" you can double tap Tab to have it make an arguments outline for you as seen below. 

```bash
$ roscore
[new terminal]
$ rosrun turtlesim turtlesim_node 
[ INFO] [1408999709.995113495]: Starting turtlesim with node name /turtlesim
[ INFO] [1408999710.001207788]: Spawning turtle [turtle1] at x=[5.544445], y=[5.544445], theta=[0.000000]
[new terminal]
$ rosrun TurtlesimPositionController_pkg PositionController_pubsub 
[ INFO] [1409075218.372451273]: Ready to send position commands
Waiting...
Waiting...
[new terminal]
$ rostopic pub /turtle1/PositionCommand geometry_msgs/Pose2D "x: 0.0
y: 0.0
theta: 0.0" -1
```
The turtle should now start spinning at 1 radian a second. If you would like it to slow increase its speed over time you can run this.
```bash
$ rostopic pub /turtle1/PositionCommand geometry_msgs/Pose2D "x: 0.0
y: 1.0
theta: 0.0" -r 0.5
```
You should now see the turtle spin by 1 more radian a second every 2 seconds (0.5 Hz).

<a name="CalculatingError"/>
### Calculating Error
In order to have any controls system we must know error. 
