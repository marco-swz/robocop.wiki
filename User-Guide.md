
## Requirements

* [Gazebo Fortress Ignition](https://staging.gazebosim.org/docs/fortress/install)
* [ROS2 Humble Hawksbill](https://docs.ros.org/en/humble/Installation.html)
* Python 3.10

Setup tested for Ubuntu 22.04



## Modifying the simulation:
The repository allows to easily modify following aspects of the simulation.

### **World modification:**

1. .sdf files need to be placed in /gazebo_templates and a placeholder in "main_base.sdf"

2. necessary textures and meshes are to be placed in "/gazebo_generated" (with the correct path according to the .sdf)

3. adding the placeholder and path to the "generate_objects" function in "world_generation.py" under "/src/data_generation" as well as the "__main__" function

### **Robot modification:**

The robot in the simulation can be modified via the "robot_stacked_drive.sdf" file under "/gazebo_templates". The section containing the sensors is marked by two comments, namely "SENSORS START" and "SENSORS END". The robot control is located at the very bottom of the file

### **Fogemitter:**

ORIGIN: Where is the emitter placed

SPAWNFIELDSIZE: how big is the field that spawns smoke (surrounding the origin)

LIFETIME: how long does a particle last -> how much place will the smoke inhabit

MESHPATHF: path to fog.png  -> fog.png if in same folder

MESHPATHFC: path to fogcolors.png 


### **Further References and Models:**

To find alternatives models for the robot or other supporting elements [Gazebo Fuel](https://app.gazebosim.org/dashboard) is probably the best                               source available.


## Docker Setup - needed for Windows
