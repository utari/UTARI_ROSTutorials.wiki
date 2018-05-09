# UTARI Turtlebot Startup and Teleop

#### Table of Contents:
1.  [Intent and Goal](#IntentandGoal)  
2.  [Familiarizing Yourself](#FamiliarizingYourself)  
3.  [Connecting to the Turtlebot](#ConnectingtotheTurtlebot)  
4.  [Testing Connection](#TestingConnection)  
5.  [Starting Turtlebot Teleop](#StartingTurtlebotTeleop)  

<a name="IntentandGoal"/>  
## Intent and Goal    

<a name="FamiliarizingYourself"/>  
## Familiarizing Yourself   
Be sure to refer to the turtlebot tutorials for most tasks. We will cover some topics from these in a accelerated fasion while focusing on any changes or common problems with the UTARI turtlebot. When reading the turtlebot tutorials be sure to press the fuerte tab to make sure you are reading instructions for the turtlebot 1.  
http://wiki.ros.org/turtlebot/Tutorials  
You will also need to be familar with the ros joy node and how to connect teleop controllers.  
http://wiki.ros.org/joy  
http://wiki.ros.org/joy/Tutorials/ConfiguringALinuxJoystick  

<a name="ConnectingtotheTurtlebot"/>  
## Connecting to the Turtlebot  
To connect to the UTARI turtlebot we will use a ros multiple machine setup and ssh. You can read more about running ros across multiple machines at this page.   
http://wiki.ros.org/ROS/Tutorials/MultipleMachines  
If you are unfamilar with the UTARI turtlebot you should remove the turtlebot laptop, open it, and start it up just as you would any other laptop. After logging in, connect to your prefered network and we will collect the ip address and hostname. We can find that information by running the following commands in the linux terminal  

A very simple way to get the ip address is the following command.  
```bash
	$ hostname -I
```
or  
```bash
	$ ip route get 8.8.8.8 | awk '{print $NF; exit}'
```  
If that does not work, ifconfig can be used as such.  

```bash
	$ ifconfig
```  
The ip address will be found under wlan0 in the output of ifconfig if connected to wifi
```bash
	wlan0	Link encap:Ethernet  HWaddr xx:xx:xx:xx:xx:xx  
		inet addr:xxx.xxx.xxx.xxx  Bcast:xxx.xxx.xxx.xxx  Mask:xxx.xxx.xxx.xxx
```
Where inet addr:xxx.xxx.xxx.xxx is the ip address.  

the hostname will be the only output of the command hostname.  
```bash
	$ hostname
```  

You can now close the turtlebot laptop and place it on the laptop shelf inside the robot.  
On a separate control computer we must now connect to the laptop. Ping the ip address and hostname to check the connection. Depending on the network you are using you may or may not be able to communicated via hostname.  
```bash
	$ ping [recorded turtlebot ip address]
	$ ping [recorded turtlebot hostname] 
```  
You should see output containing this information if the connection is available. It is also possible that you are on a network that blocks pings between devices such as client isolation in which you will get blank output.    
```bash
	icmp_req=2 ttl=252 time=3.13 ms
```  
Now record the hostname of the control computer. We will need to run the follow command into each terminal we wish to share a ros connection with the turtlebot. If the control computer could successfully ping the hostname of the turtlebot laptop we will use the hostname, otherwise we can use the ip address.  
```bash
        $ export ROBOT=turtlebot
        $ export ROS_MASTER_URI=http://[recorded turtlebot ip address or hostname]:11311
        $ export ROS_HOSTNAME=[recorded hostname of control computer]
```  
or we can put this information into the .bashrc of the control computer in a if statement.    
```bash
	ROSV="FuerteTurtlebot"
	#ROSV="DoNotConnect"
	if [ $ROSV = FuerteTurtlebot ];
	then
		echo "---Sourcing ROS Fuerte for Turtlebot---"
		source ~/[your ros_workspace]/setup.bash
		export ROBOT=turtlebot
		export ROS_MASTER_URI=http://[recorded turtlebot ip address or hostname]:11311
		export ROS_HOSTNAME=[recorded hostname of control computer]
	fi
```  
Many ros machines at UTARI may already have a if/elif statement like this and you will need to add a new elif block like this.  
```bash
	ROSV="FuerteLocal"
	#ROSV="GroovyLocal"
	#ROSV="FuerteTurtlebot"
	#ROSV="DoNotConnect"

	if [ $ROSV = FuerteLocal ];
	then
		echo "---Sourcing ROS Fuerte---"
		source ~/fuerte_workspace/setup.bash
		export ROS_MASTER_URI=http://localhost:11311
		export ROBOT=sim

	elif [ $ROSV = GroovyLocal ]
	then
		echo "---Sourcing ROS Groovy---"
		source ~/groovy_rosbuild_workspace/setup.bash
		export ROS_MASTER_URI=http://localhost:11311
		export ROBOT=sim

	elif [ $ROSV = FuerteTurtlebot ];
	then
		echo "---Sourcing ROS Fuerte for Turtlebot---"
		source ~/[your ros_workspace]/setup.bash
		export ROBOT=turtlebot
		export ROS_MASTER_URI=http://[recorded turtlebot ip address or hostname]:11311
		export ROS_HOSTNAME=[recorded hostname of control computer]
	fi
```  

If we wish the control computer to connect to the turtlebot roscore then make sure ROSV="FuerteTurtlebot" is uncommented and ROSV="DoNotConnect" is commented. If we do not want to connect to the turtlebot roscore then leave ROSV="FuerteTurtlebot" commented and ROSV="DoNotConnect" uncommented.  

<a name="TestingConnection"/>  
## Testing Connection
Now we can remote into the turtlebot laptop and check the connection. we will start by starting roscore on the turtlebot laptop.   
```bash
	$ ssh -X [turtlebot username]@[recorded turtlebot ip address or hostname]
	
	$ roscore
```  
In a new  terminal check if we can see any rostopics from the turtlebot.  
```bash
	$ rostopic list
	/rosout
	/rosout_agg
```  
If we have gotten the above output than ros communication from the turtlebot laptop to the control computer is working. We should now test communication from the control computer to the turtlebot laptop. We can do this by publishing a messages on the control computer and check if they are recieved on the turtlebot laptop. On one terminal the control computer we will run the following.  
```bash
	$ rostopic pub /TestTopic std_msgs/Bool "data: true" -r 1  
```  
Now in another terminal we will remote into the turtlebot laptop and check these messages.  
```bash 
	$ ssh -X [turtlebot username]@[recorded turtlebot ip address or hostname]
	
	$ rostopic echo /TestTopic 
	data: True
	---
	data: True
	---
	data: True
	---
```  
If you receive the above output than two way communication is working.  

<a name="StartingTurtlebotTeleop"/>  
## Starting Turtlebot Teleop
We will need to use two ros launch files. The first will start roscore and all of the basic operations of the robot. The second will connect the joystick.   
It is also important when you place the laptop into the turtlebot that the usb ports are configured properly. Make sure that the irobot create base usb cable is the first cable plugged into the turtlebot. If not then our first command will fail. If the commands fail you might need to unplug and replug in all of the usb cables.  
The first command will have to be run while remoted into the turtlebot. The tutorials mention a service that can be used to start this, it is currently not working on the UTARI turtlebot.    
```bash
	$ ssh -X [turtlebot username]@[recorded turtlebot ip address or hostname]
	
	$ roslaunch turtlebot_bringup minimal.launch
```  
For keyboard teleop it does not matter if the terminal is remoted into the turtlebot or not if two way communication is working.  
```bash
	$ roslaunch turtlebot_teleop keyboard_teleop.launch
```  
If we want to use joystick teleop the second command must be run on the computer the joystick is set to connect to.  
```bash
	$ roslaunch turtlebot_teleop joystick_teleop.launch
```  







