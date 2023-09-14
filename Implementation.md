# Implementation

## Overview

The core of the program is the simulation executor.
It invokes the world generator and runs the simulation and the data collector in parallel.
Each time a new simulation is executed, the world generator is used to create a new world for simulation.
The data collector is responsible for controlling the robot and collecting the sensor data.
Important signals between the executor and the data collector are shared using the event channel.

## World Generator

The world generator is responsible for creating a `.sdf`, which defines the robot and world as a whole.
This file is then executed by the simulation executor.
In a general sense, a world generator is defined as an iterator, which returns the path of the `.sdf` file as string.

The specific world generator for this project is implemented with the usage of templates in mind.
A template can contain one or more components for the simulation, written in the standard `.sdf` syntax and with the addition of special keywords.
These keywords are then replaced by the generator, either with specific strings, or the content of entire files.
Using this approach, the position of objects, as well as disturbances, are generated with random variations each time a new world is created.

One instance of such a created world is shown below. 
![Generated World Sceen - Robot](https://github.com/xRetry/robocop/blob/main/gazebo_generated/screencapture/Robot_sceene_2.png)


The created world consists of a ground-plane, upon which various objects are placed. The 'saloon' at the beginning of the drive way for the robot is always kept in the same place, the location, size and colors of the cylinders are randomly altered between the different realizations. Same applies for the smoke emitters, with its location randomly set. The robot itself is a simple 4 wheel robot, which was supplemented with sensors, providing data.

A short video sequence showing the moving robot and smoke being generated can be viewed [here](https://github.com/xRetry/robocop/blob/main/gazebo_generated/screencapture/moving_robot.webm).

Previous attempts for world  generation involved a more ambitious approach, which was to cover the ground-plane with tiles, each of them having distinctly different friction coefficients, which would affect the path of the robot. However this attempt had to be aborted, as the physics of the simulation could not be sufficiently controlled, providing completely unreal results as shown in the [video](https://github.com/xRetry/robocop/blob/main/gazebo_generated/screencapture/unwanted%20Physics.webm).
## Data Collector

The data collector records the sensor data from the simulated robot.
Additionally, it may control the movement of the robot.
In the code, it is defined as an abstract class, which is used as the baseline for custom implementations.
The data collector instance is passed to the executor during its initialization.
This way, the specific implementation can be easily changed, while also guaranteeing a common interface for the executor.

### ROS Collector

The ROS collector is a concrete implementation of a data collector.
It uses a ROS2 node in combination with a ROS bridge to communicate with the simulated robot.

#### ROS2 Node

The ROS2 node consists of a publisher and multiple subscriptions. 
It is used to record all relevant simulation data and store it in a file.

The publisher periodically sends motor input to the robot, causing it to move along a predefined path.
At the same time, for each sensor, a subscription is listening to the data sent by the robot.
All data points are collected into a Python dictionary, containing the ROS2 topic as key and the data points as list.
After each simulation run, the dictionary is saved to the disk as a JSON file.

#### ROS Bridge

Since Gazebo uses an internal ROS2 ecosystem, it cannot natively communicate with external ROS2 clients.
To do so, the ROS bridge is required.
The user can define the mapping from Gazebos internal ROS2 topic and message type to its external equivalent.
These settings are used to start the ROS bridge in a parallel thread, which converts the messages back and forth.

## Event Channel

Certain events need to be shared across threads, to communicate the state between the simulation and the data collector.
Before the simulation is started, the data collector needs to be properly initialized and ready to record the data.
Later, the data collector needs to know when the simulation is done, to save the data to the file.
During this time, the simulation has to wait before starting its next execution.

These events are communicated using the `Event` object from Pythons threading module.
An event channel is a wrapper class around those events, to expose a clearer interface to the developer.

## Simulation Executor

The simulation executor acts as the overall control unit.
It orchestrates the interaction between the previously described components and hides the complexity to do so.
Since the data collector and the simulation have to run in parallel, they are executed in separate threads.
Furthermore, an event channel is set up to enable communication between both threads.
