
#  Gazebo 



Gazebo is a 3D simulator that utilizes different physics engines such as ODE and OpenGL rendering, often used in combination with ROS. It provides realistic rendering of environments and allows sensor modeling, including laser rangefinders and cameras. The combination of ROS and Gazebo enables realistic robotics simulation and simplifies the development and testing of robotic applications.

## .sdf files

Gazebo uses .sdf files for creating these worlds. These are XML-based files that define the world environment, robot properties, and plugins to load. They describe models, physical properties, sensors, and actuators for simulation.

## Sensors

To collect suitable data for our experiment, a robot with ROS was created, equipped with appropriate sensors like IMU, Lidar and a camera. 
*  **IMU (Inertial Measurement Unit) eventuell zu Implementation**:
An IMU is a sensor that typically consists of an accelerometer, gyroscope, and magnetometer. It is used to measure the orientation, motion, and position of an object in space. The accelerometer measures linear acceleration, the gyroscope measures angular velocity, and the magnetometer measures the magnetic field. IMUs are commonly used in motion tracking systems to provide precise motion sensing and control.

* **Lidar (Light Detection and Ranging)**:
Lidar is a sensor that uses laser light pulses to measure the distance to objects in the environment. It creates a 3D point cloud image of the surroundings, providing accurate spatial information. Lidar is widely used in autonomous vehicles, robotics, and mapping systems for obstacle detection, navigation, and environmental mapping. It enables high-resolution perception of the surrounding objects and terrain.

* **Camera**:
A camera captures visual information by capturing images or videos. It is a widely used sensor for computer vision tasks and perception in robotics. Cameras can be used for object recognition, image analysis, motion tracking, and much more. They provide rich visual data that can be processed to understand the environment, detect objects, and enable visual-based navigation. Cameras come in various types, including RGB cameras, depth cameras, and stereo cameras.

This robot is placed in Gazebo within a custom-designed room containing different surfaces and obstacles, and it moves in a straight line through the room. The data collected during this process is then used for position estimation. To simulate different surfaces, the floor of the room is made up of square tiles, each with different friction properties.




# ROS



## Docker Container

Gazebo is a Linux-based program, which means that a computer with the Linux operating system is required to start a simulation and generate data. To enable simulation on a Windows operating system, a Docker container is used.

A Docker container is an isolated and portable environment that contains an application and all its dependencies. Containers allow applications to run consistently and securely on different systems, regardless of the specific configurations and operating systems of the host machines. Docker containers leverage containerization technologies to isolate resources and processes, improving the efficiency, portability, and scalability of applications.

By using a Docker container it is possible to run Linux on a Windows machine using the already meantioned containerization technologies. First, a Dockerfile is written, which defines all the programs needed in this container. In this case, Linux with Gazebo, ROS, and other necessary programs to run the simulation. From this Dockerfile, a Docker image is created. This image is then used to start the Docker container and subsequently run Gazebo. This allows starting and running simulations with .sdf files if Docker Desktop is installed on the machine. It utilizes the headless version of Gazebo, saving computational resources, as no graphical interface of Gazebo itself is used.

## Isaac Sim

## Gazebo vs Isaac Sim

The project was started in [Isaac Sim](https://docs.omniverse.nvidia.com/isaacsim/latest/overview.html).

But due to Isaac being significantly more demanding on the private machines and a few problems with the available Virtual Machine as well as better available supporting resources for Gazebo we decided to change the simulation software. Due to a problem and reset of the VM the majority of this early work was unfortunately destroyed.