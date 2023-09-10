# Implementation

## Overview

The core of the program is the simulation executor.
It executes the world generator and runs the simulation and the data collector in parallel.
Each time a new simulation is executed, the world generator is invoked to create a new world for simulation.
The data collector is responsible for controlling the robot and collecting the sensor data.
Important signals between the executor and the data collector are shared using an event channel.

## World Generator

The world generator is responsible for creating a `.sdf`, which defines the robot and world as a whole.
This file will then be executed by the simulation executor.
In general, a world generator is defined as an iterator, which returns the path of the `.sdf` file as string.

For the project at hand, the world generator is implemented with the usage of templates in mind.
A template can contain one or more components for the simulation, written in the standard `.sdf` syntax and with the addition of specific keywords.
These keywords are then replaced by the generator, either with defined strings or the content of entire files.
This way, each time the next element of the world generator is requested, a new world is created with random variations.

## Data Collector

The data collector records the sensor data from the simulated robot.
Additionally, it may control the movement of the robot.
In the code, it is defined as an abstract class. 
During initialization of the executor, a concrete implementation of a data collector has to be provided.
This way, the specific implementation can be easily changed, while also guaranteeing a common interface for the executor.

### ROS Collector

The ROS collector is a concrete implementation of a data collector.
It uses a ROS2 node in combination with a ROS bridge to communicate with the simulated robot.

#### ROS2 Node

The ROS2 node consists of a publisher and multiple subscriptions. 
It is used to record all relevant simulation data and store it in a file.

The publisher periodically sends motor input to the robot, causing it to move along a predefined path.
At the same time, for each sensor, a subscription is listening to the data sent by the robot.
All data points are collected into a Python dictionary, containing as key the ROS2 topic and the data points as list.
After each simulation run, the dictionary is saved in the JSON format.

#### ROS Bridge

Since gazebo uses an internal ROS2 ecosystem, it cannot natively communicate with external ROS2 clients.
To do so, a ROS bridge is required.
The user can determine the mapping from gazebos internal ROS2 topic and message type to its external equivalent.

## Event Channel

TODO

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
