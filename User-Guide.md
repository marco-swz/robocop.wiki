
## Requirements

* [Gazebo Fortress Ignition](https://staging.gazebosim.org/docs/fortress/install)
* [ROS2 Humble Hawksbill](https://docs.ros.org/en/humble/Installation.html)
* Python 3.10

Setup tested for Ubuntu 22.04

## How to use the simulation

* Clone the repository to your local machine
* Open a Terminal/CMD and `cd` into the directory
* On Linux execute the `.sh` files on Windows use the respective `.bat`
* To build the docker image, execute the `docker_build.sh` (`docker_build.bat` on Windows)
* `docker images ls` will show all images and their respective IDs
* To create a docker image, execute `docker_run.sh` (`docker_run.bat` on Windows)
* `docker ps` will show you the container ID
* In case a second terminal is needed inside the docker image, execute `docker exec -it [container] bash`
* To use gazebo to create data, run `python3 src/data_generation/main.py`

## Modifying the simulation

The project allows easy modification of various aspects of the simulation.

### World modification

1. `.sdf` files and templates need to be placed in `gazebo_templates/`

2. The main template file is called `main_base.sdf`

2. Necessary textures and meshes are to be placed in `gazebo_generated/` (with the correct path according to the `.sdf` files)

4. The main template file and other templates need to be specified in the python code in the file `src/data_generation/main.py`.
The `WordGen` replaces all placeholders in the templates with the provided strings or files.
The final `.sdf` file defining the whole simulation is placed in `gazebo_generated/`.

### Robot modification

The robot in the simulation can be modified via the file `gazebo_templates/robot_stacked_drive.sdf`. The section containing the sensors is marked by two comments, namely `SENSORS START` and `SENSORS END`. The robot control is located at the very bottom of the file.

### Fogemitter

The following parameters can be modified:

`ORIGIN`: Where is the emitter placed

`SPAWNFIELDSIZE`: How big is the field that spawns smoke (surrounding the origin)

`LIFETIME`: How long does a particle last -> how much place will the smoke inhabit

`MESHPATHF`: Path to `fog.png` -> `fog.png` if in same folder

`MESHPATHFC`: Path to `fogcolors.png` 

### Further References and Models

To find alternatives models for the robot or other supporting elements, [Gazebo Fuel](https://app.gazebosim.org/dashboard) is probably the best                               source available.

## Docker Setup - needed for Windows
