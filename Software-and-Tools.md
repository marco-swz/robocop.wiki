
#  Gazebo 



[Gazebo](https://gazebosim.org/home), a versatile 3D simulator, is a cornerstone of modern robotics development. It's known for its compatibility with various physics engines like ODE and its use of OpenGL rendering to create lifelike virtual environments. Gazebo excels at simulating realistic environments and supports sensor modeling, including laser rangefinders and cameras.

This simulator provides a crucial platform for robotics research and prototyping by enabling developers to create, test, and refine robotic systems in a controlled virtual environment. It plays a pivotal role in assessing algorithm performance, fine-tuning control strategies, and experimenting with sensor simulations—all without the need for physical hardware.


## Used Sensors

To collect suitable data for our experiment, a robot with ROS was created, equipped with appropriate sensors like IMU, Lidar and a camera. 
*  **IMU (Inertial Measurement Unit) eventuell zu Implementation**:
An IMU is a sensor that typically consists of an accelerometer, gyroscope, and magnetometer. It is used to measure the orientation, motion, and position of an object in space. The accelerometer measures linear acceleration, the gyroscope measures angular velocity, and the magnetometer measures the magnetic field. IMUs are commonly used in motion tracking systems to provide precise motion sensing and control.

* **Lidar (Light Detection and Ranging)**:
Lidar is a sensor that uses laser light pulses to measure the distance to objects in the environment. It creates a 3D point cloud image of the surroundings, providing accurate spatial information. Lidar is widely used in autonomous vehicles, robotics, and mapping systems for obstacle detection, navigation, and environmental mapping. It enables high-resolution perception of the surrounding objects and terrain.

* **Camera**:
A camera captures visual information by capturing images or videos. It is a widely used sensor for computer vision tasks and perception in robotics. Cameras can be used for object recognition, image analysis, motion tracking, and much more. They provide rich visual data that can be processed to understand the environment, detect objects, and enable visual-based navigation. Cameras come in various types, including RGB cameras, depth cameras, and stereo cameras.

This robot is placed in Gazebo within a custom-designed room containing different surfaces and obstacles, and it moves in a straight line through the room. The data collected during this process is then used for position estimation. To simulate different surfaces, the floor of the room is made up of square tiles, each with different friction properties.

# .sdf files

[SDF](https://www.sdfgroup.com/en/), which stands for "Simulation Description Format," is a file format used primarily in robotics and physics-based simulations. SDF files are used to define the properties, configurations, and environments of objects, robots, and other elements within a simulation.

SDF files are typically used alongside simulation software like Gazebo, which reads and interprets the information within these files to create and run realistic simulations. The use of SDF files streamlines the process of defining and configuring complex simulations, making it easier for researchers and developers to work with virtual robotic environments and test their algorithms and control strategies before deploying them to physical robots.



# ROS

[ROS](https://www.ros.org/) stands for Robot Operating System. It is an open-source framework and middleware platform designed to simplify the development of robot software. Despite its name, ROS is not an actual operating system but rather an operating system abstraction layer that runs on top of a conventional operating system.

[ROS 2](https://github.com/ros2) is an evolution of the original ROS (Robot Operating System). It was developed to address some of the limitations and challenges faced by the original ROS and to make robot development more robust, scalable, and adaptable to a broader range of applications and hardware platforms.


# Docker Container

Gazebo is a Linux-based program, which means that a computer with the Linux operating system is required to start a simulation and generate data. To enable simulation on a Windows operating system, a Docker container is used.

A [Docker](https://www.docker.com/) container is an isolated and portable environment that contains an application and all its dependencies. Containers allow applications to run consistently and securely on different systems, regardless of the specific configurations and operating systems of the host machines. Docker containers leverage containerization technologies to isolate resources and processes, improving the efficiency, portability, and scalability of applications.

By using a Docker container it is possible to run Linux on a Windows machine using the already meantioned containerization technologies. First, a Dockerfile is written, which defines all the programs needed in this container. In this case, Linux with Gazebo, ROS, and other necessary programs to run the simulation. From this Dockerfile, a Docker image is created. This image is then used to start the Docker container and subsequently run Gazebo. This allows starting and running simulations with .sdf files if Docker Desktop is installed on the machine. It utilizes the headless version of Gazebo, saving computational resources, as no graphical interface of Gazebo itself is used.

# Isaac Sim

[Isaac Sim](https://docs.omniverse.nvidia.com/isaacsim/latest/overview.html), developed by NVIDIA, is a 3D simulator designed for robotics and artificial intelligence (AI) research and development. It provides a high-fidelity virtual environment for simulating robots, their sensors, and their interactions with the surrounding world. Isaac Sim is part of the larger NVIDIA Isaac platform, which aims to accelerate the development and deployment of AI-powered robots.

## Gazebo vs Isaac Sim

The project was started in Issac Sim but due to Isaac being significantly more demanding on the private machines and a few problems with the available Virtual Machine as well as better available supporting resources for Gazebo we decided to change the simulation software. Due to a problem and reset of the VM the majority of this early work was unfortunately destroyed.