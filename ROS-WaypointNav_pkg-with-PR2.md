# ROS WaypointNav_pkg with PR2 Tutorial  
This tutorial will present using the UTARI WaypointNav_pkg with the PR2 along with simply using the PR2 simulator with some UTARI shortcuts and common methods. The WaypointNav_pkg is robot independent and can be used on any ROS robot that uses the ROS navigation stack. Most of the information in this tutorial is presented in a less instructive but more detailed form in the WaypointNav_pkg readme.md  

#### Table of Contents:
1.  [Intent and Goal](#IntentandGoal)  
2.  [Outline of Nodes](#OutlineofNodes)  
3.  [Outline of Launch Files](#OutlineofLaunchFiles)  
4.  [Startup with Gazebo and RVIZ](#StartupwithGazeboandRVIZ)  
5.  [Using WaypointNav_pkg with the PR2](#UsingWaypointNav_pkgwiththePR2)  

## 1: Intent and Goal <a name="IntentandGoal"></a>  
  
## 2: Outline of Nodes <a name="OutlineofNodes"></a>

WaypointNav_pkg has two main nodes and two startup configuration nodes. 
The core node of WaypointNav_pkg and the only one necessary for the primary functions on at most a single level  environment is   
**WaypointMove_srv**. This node contains the population of waypoints during run time, receives waypoint  commands, can set the robot pose, give status on its state along with other minior functions.   
A improved map server is contained in the package and is also required for any multi floor navigation.   
**MapChanger_srv** listens on the service /MapChanger_srv for a string of a map name, when received it will check the  package maps folder for the map and load it if it exists. When a new map name is received it will stop hosting the old map and replace it with the new desired map if it exists. This allows a completely automated map switching process unlike the ROS map_server.  
**WaypointReader.py** will read the param /Waypoints_par from the ROS paramserver, and push the waypoint data to WaypointMove_srv. If the WaypointNav system already has waypoints populated they will be merged. New waypoints will be created along side old ones, and old ones will be updated. This node is mostly used to update the waypoints as the next more extensive node is more often used for startup configuration.   
**WaypointReaderDelayed.py** Same as above but it will wait until the param /Waypoints_par exists. if the param "/WaypointNav/LastKnownWaypoint" exists the node will publish the map name of that point to MapChanger, set the waypoint as the Last known waypoint, and the pose estimation of the waypoint to WaypointNav. If the param does not exist it will use "LL_Home".   

## 3: Outline of Launch Files <a name="OutlineofLaunchFiles"></a>  
 
WaypointNav_pkg contains a large amount of launch files that can be put into three categories: Commonly used general start up; uncommonly used nonstandard start up; and only used by other launch files for configuration. This tutorial will only cover the first two type. The third type exists to configure the PR2 slightly differently than default to improve its performance around people such as lowering the acceleration.   
### General Startup   
**FullStartup.launch** is the most commonly used launch file in the package. This will launch the ROS navigation stack in a custom configuration (only slightly different than default) and the WaypointNav system. This includes the node WaypointReaderDelayed.py, which will start the robot in the last known position or the LL_Home position.   
**rviz_fuerte.launch / rviz_groovy.launch** This will launch the robot visualizer with the last saved configuration so that all of your displays ready.   
### Uncommon Configuration   
**WaypointNavFullStartup.launch** This will launch the WaypointNav system with WaypointReaderDelayed.py but not the ROS navigation stack for the event it is already running, or you wish to use the default configuration.   
**pr2_2dNav_WaypointNav.launch** This launches the WaypointNav system and the ROS navigation stack without any waypoint reader node. This will not load the UTARI waypoints into the system or give the robot a initial pose or last known waypoint to start from.    
**WaypointNav.launch** This launches the WaypointNav system without any waypoint reader node or the ROS navigation stack. This will not load the UTARI waypoints into the system or give the robot a initial pose or last known waypoint to start from.   
**pr2_2dnav.launch** This will launch the ROS navigation stack in a custom configuration for WaypointNav_pkg.  

## 4: Startup with Gazebo and RVIZ <a name="StartupwithGazeboandRVIZ"></a>  

WaypointNav_pkg contains most of the launch files you will need but does not launch Gazebo its self. The default launch file can be used but it might be desired to use the sky_ball_postdinner_pkg one instead. The difference is the default pr2_gazebo launch file will attempt to run the simulation as fast as possible while the sky ball launch file will attempt to keep simulation time the same as real time.   

```bash
    $ roslaunch skyball_post_dinner_pkg pr2_empty_world.launch  
    [or roslaunch pr2_gazebo pr2_empty_world.launch]  
    
    [new terminal]  
    
    $ roslaunch WaypointNav_pkg FullStartup.launch  
    
    [new terminal]  
    
    $ roslaunch WaypointNav_pkg rviz_fuete.launch  
    [or roslaunch WaypointNav_pkg rviz_groovy.launch]  
```  

With these three commands you will have a simulated PR2 running both the ROS navigation stack and WaypointNav, and a robot visualizer. While using the real robot simply skip launching Gazebo for "robot start", and wait for the calibration to finish before continuing.    

## 5: Using WaypointNav_pkg with the PR2 <a name="UsingWaypointNav_pkgwiththePR2"></a>
 
WaypointNav_pkg is meant to be usable on a completely automated decision making system that does not need human command input necessarily. That does not mean WaypointNav_pkg is completely human independent as it will ask for human assistance in situations such as a closed door, or entering or exiting a elevator.  
WaypointNav_pkg has a wide variety of input and output. The most common forms will be given here.  
**Giving a simple desired position with terminal via service**  
```bash
    $ rosservice call /WaypointNav_srv [desired location name] -- [X, Y, and Theta offset]
    $ rosservice call /WaypointNav_srv LL_Home -- 0.0 -1.0 3.14
```   
When the command is complete the service will return whether the navigation was successful. You can also check the status topic shown below.  
**Giving a simple desired position with terminal via topic**  
```bash
    $ rostopic pub /WaypointNav/Waypoint_sub [msg type] [desired location name] -- [X, Y, and Theta offset]
    $ rostopic pub /WaypointNav/Waypoint_sub WaypointNav_pkg/PoseMsg LL_Home -- 0.0 -1.0 3.14 
```  
You will have to check the status topic shown below to know when the navigation is complete and whether is was successful.  
**Canceling a prior given command**  
```bash
     rostopic pub /WaypointNav/Cancel_sub std_msgs/Bool "data: true" -1
```  
Where "data: true" denotes that you do in fact want to cancel the command and "-1" indicates that you wish to only publish once.    
You can receive state feedback on the **/WaypointNav/Status** topic that will publish the follow information periodically.    
```bash 
    $ rostopic type /WaypointNav/Status
    WaypointNav_pkg/StatusMsg  

    $ rosmsg show -r WaypointNav_pkg/StatusMsg
    # used as a feedback msg
    # whether the waypoint system is currently in stop mode
    bool Stopped
    # whether the waypoint system is currently in working mode
    bool Working
    # the name of the current "last known waypoint"
    string PointName
    # the natural name of the current "last known waypoint"
    # this is a more human readable name
    string NaturalName
```   
Where "rostopic type" is used to get the msg type of the topic, and "rosmsg show -r" is used to show the raw msg file including comments and descriptions.    
All of these are design to work in cpp or python code for commanding WaypointNav. WaypointNav_pkg has many more commands it accepts that can be found in the package root readme.md   