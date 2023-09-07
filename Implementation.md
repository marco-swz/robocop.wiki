# Implementation

## Overview

TODO

## ROS2 Node

The ROS2 node consists of a publisher and multiple subscriptions. 
It is used to record all relevant simulation data and store it in a file.

The publisher periodically sends motor input to the robot, causing it to move along a predefined path.
At the same time, for each sensor, a subscription is listening to the data sent by the robot.
All data points are collected into a Python dictionary, containing as key the ROS2 topic and the data points as list.
After each simulation run, the dictionary is saved in the JSON format.

## ROS Bridge

Since gazebo uses an internal ROS2 ecosystem, it cannot natively communicate with external ROS2 clients.
To do so, a ROS bridge is required.
The user can determine the mapping from gazebos internal ROS2 topic and message type to its external equivalent.

## Word Generation

The world generation is responsible for creating a single `.sdf` file from all provided templates.
A template contains the components used in the simulation, written in the standard `.sdf` syntax with the addition of specific keywords.
These keywords are then replaced by the world generation script, either with defined strings or the content of entire files.
This way, each time the world generation is executed, a new world is generated for simulation, containing random variations.
The degree of randomness can be set as part of the script.

TODO: Explain generator

## Simulation Executor

The simulation executor acts as overall control unit.
It orchestrates the interaction between the previously described components and hides the complexity to do so.

Since the ROS2 node, the ROS2 bridge and the simulation have to run in parallel, they are executed in separate threads.
Furthermore, the threads have to communicate between each other, to signal readiness during varying stages of execution.
Before the simulation is started, the ROS2 node needs to be properly initialized and ready to record the data.
Later, the ROS2 node needs to know when the simulation is done to save the data to the file.
During this time, the simulation has to wait again for the ROS2 node before starting its next execution.
This communication between threads is achieved using shared Events from Pythons `threading` module.

TODO: Better explain steps
