# Using Rosbuild and Catkin Together  
The ROS wiki now has instructions for this here   
http://wiki.ros.org/catkin/Tutorials/using_rosbuild_with_catkin  
Because of this the below tutorial will not likely be finished.    

#### Table of Contents:
1.  [Intent and Goal](#IntentandGoal)  
2.  [Starting Point](#Starting Point)  
3.  [Outline of Launch Files](#OutlineofLaunchFiles)  
4.  [Startup with Gazebo and RVIZ](#StartupwithGazeboandRVIZ)  
5.  [Using WaypointNav_pkg with the PR2](#UsingWaypointNav_pkgwiththePR2)  

<a name="IntentandGoal"/>    
## Intent and Goal    
  
The  
<a name="StartingPoint"/>  
## Starting Point  
  
We are going to start with the first ros tutorial Installing and Configuring Your ROS Environment. Building off and expanding on the instructions.   
http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment  
First make sure you do not have any ros workspace source in your terminal. This includes in your ~/.bashrc file. The command roscd should have this output.  
```bash
    $ roscd
    roscd: command not found
```
Now we will manually source the installation workspace as done in the above ros tutorial.
```bash
    $ source /opt/ros/<distro>/setup.bash
```
 This will allow us to continue creating a new catkin workspace. 
```bash
    $ mkdir -p ~/catkin_ws/src
    $ cd ~/catkin_ws/src
    $ catkin_init_workspace
    $ cd ~/catkin_ws/
    $ catkin_make
    $ source devel/setup.bash
```


