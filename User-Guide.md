
## Requirements:

* [Gazebo Fortress Ignition](https://staging.gazebosim.org/docs/fortress/install)
* [ROS2 Humble Hawksbill](https://docs.ros.org/en/humble/Installation.html)
* Python 3.10

Setup tested for Ubuntu 22.04


## How to use the simulation:
* Clone the repository to your local machine
* Open a Terminal/CMD and cd into the folder
* On linux you can execute the ".sh" files while on windows you need to copy the code from them
* To build the docker image execute the docker_build.sh
* "docker images ls" will show all images and their respective ids
* To create a docker image execute docker_run.sh (if you encounter an error on Windows replace ".:/ws" with "${PWD}/:/ws")
* "docker ps" will show you the container id
* To open a second Terminal in the running docker image execute "docker exec -it [container] bash"
* To use gazebo to create data run "src/data_generation/main.py"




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
