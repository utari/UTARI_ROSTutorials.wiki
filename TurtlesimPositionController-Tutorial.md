# TurtlesimPositionController Tutorial
This tutorial will present a couple of topics not illustrated in the ROS beginner tutorials. Unlike those tutorials it will have a usable accomplishment.

## Intent and Goal
The intent of the ROS node is to have a high level way of controlling the turtlesim turtle, and to present a process oriented learning experience. The goal is to make a position controller for the turtlesim turtle that given a X/Y coordinate will move the turtle there. 

## Process 
The node will utilize standard ROS methods of inter-node communication where it may subscribe to multiple topics for input and publish to multiple topics for output. Managing how to subscribe to multiple topics, take in their info, process data, and output to different topics will be of focus. 