# ROS WaypointNav_pkg with PR2 Tutorial  
This tutorial will present using the UTARI WaypointNav_pkg with the PR2 along with simply using the PR2 simulator with some UTARI shortcuts and common methods. The WaypointNav_pkg is robot independent and can be used on any ROS robot that uses the ROS navigation stack. Most of the information in this tutorial is presented in a less instructive but more detailed form in the WaypointNav_pkg readme.md  

#### Table of Contents:
1.  [Intent and Goal](#IntentandGoal)  
2.  [Outline of Nodes](#OutlineofNodes)  
3.  [Outline of Launch Files](#OutlineofLaunchFiles)  
4.  [Startup with Gazebo and RVIZ](#StartupwithGazeboandRVIZ)  
5.  [Using WaypointNav_pkg with the PR2](#UsingWaypointNav_pkgwiththePR2)  

<a name="IntentandGoal"/>
## Intent and Goal  

<a name="OutlineofNodes"/>
## Outline of Nodes
WaypointNav_pkg has two main nodes and two startup configuration nodes. 
The core node of WaypointNav_pkg and the only one necessary for the primary functions on at most a single level environment is **WaypointMove_srv**. This node contains the population of waypoints during run time, receives waypoint commands, can set the robot pose, give status on its state along with other minior functions.  
A improved map server is contained in the package and is also required for any multi floor navigation.   
**MapChanger_srv** listens on the service /MapChanger_srv for a string of a map name, when received it will check the package maps folder for the map and load it if it exists. When a new map name is received it will stop hosting the old map and replace it with the new desired map if it exists. This allows a completely automated map switching process unlike the ROS map_server.  
**WaypointReader.py** will read the param /Waypoints_par from the ROS paramserver, and push the waypoint data to WaypointMove_srv. If the WaypointNav system already has waypoints populated they will be merged. New waypoints will be created along side old ones, and old ones will be updated. This node is mostly used to update the waypoints as the next more extensive node is more often used for startup configuration.  
**WaypointReaderDelayed.py** Same as above but it will wait until the param /Waypoints_par exists. if the param "/WaypointNav/LastKnownWaypoint" exists the node will publish the map name of that point to MapChanger, set the waypoint as the Last known waypoint, and the pose estimation of the waypoint to WaypointNav. If the param does not exist it will use "LL_Home".

<a name="OutlineofLaunchFiles"/>
## Outline of Launch Files


<a name="StartupwithGazeboandRVIZ"/>
## Startup with Gazebo and RVIZ 
WaypointNav_pkg contains most of the launch files you will need but does not launch Gazebo its self. The default launch file can be used but it might be desired to use the sky_ball_postdinner_pkg one instead. The difference is the default pr2_gazebo launch file will attempt to run the simulation as fast as possible while the sky ball launch file will attempt to keep simulation time the same as real time.  

```bash
    roslaunch skyball_post_dinner_pkg pr2_empty_world.launch  
    [or roslaunch pr2_gazebo pr2_empty_world.launch]  
    
    [new terminal]  
    
    roslaunch WaypointNav_pkg FullStartup.launch  
    
    [new terminal]  
    
    roslaunch WaypointNav_pkg rviz_fuete.launch  
    [or roslaunch WaypointNav_pkg rviz_groovy.launch]  
```

With these three commands you will have a simulated PR2 running both the ROS navigation stack and WaypointNav, and a robot visualizer.   

<a name="UsingWaypointNav_pkgwiththePR2"/>
## Using WaypointNav_pkg with the PR2
WaypointNav_pkg is meant to be usable on a completely automated system that does not need human command input necessarily. 
