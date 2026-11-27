# Gazebo tutorial @ ROSCon FR 2024

This repo consists in two packages to learn about how to interface ROS 2 and Gazebo (the new one).

## Dependencies:

- `simple_launch`
- `slider_publisher`
- [`localization_msgs_tools`](https://github.com/oKermorgant/localization_msgs_tools) for the Turtlebot part

## Available packages

- `roscon_gazebo` to run a basic world with a turret robot
- `turtlebot_description` emulates a classical description package with meshes, in order to highlight the use of environment hooks to allow Gazebo resolve `package://` URI.

## Initial state

Most of the things will not work initially. Functional parts of the files (URDF / launch) are simply commented out in order to highlight the mechanics of ROS and Gazebo integration.

# Launch syntax

The original version of this tutorial uses ROS 2 Humble and `simple_launch`, to easily build ROS-GZ bridges.
Since ROS 2 Jazzy the same API is exposed in the XML launch syntax (`turret_launch.xml` to have an example)
