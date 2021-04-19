# Pre-requisites
If you're using the Baxter SDK, it is written in python 2.7, so you will either need to install ROS Indigo on Ubuntu 14.04 or create a virtual environment with the correct python version:
``` conda create -n iropro -c anaconda python=2.7```

## Building packages
Instead of using `catkin_make` you might want to install `python-catkin-tools` first in order to use `catkin build <package>`:
```
sudo apt-get install python-catkin-tools
```
To build all packages, run
```
catkin build
```

or more specifically build only 
```
catkin build iropro
```
### Error when building
If you encounter an error similar to the one below, it means that some packages are missing.

```
CMake Error at /opt/ros/hydro/share/catkin/cmake/catkinConfig.cmake:75 (find_package): Could not find a package configuration file provided by "<package>" with any of the following names:

<package>Config.cmake
<package>-config.cmake
```

Most likely, you can install it using
```
sudo apt-get install ros-<distribution>-<package>
```

## Backend dependencies

### MongoDB

Install `pymongo` version 3.4 using python3-pip:
```
$ sudo pip3 install pymongo==3.4
$ python -c 'import pymongo; print(pymongo.version)'
3.4.0
```

[This fork](https://github.com/jstnhuang/mongodb_store) of `mongodb_store` is necessary to avoid startup errors (see [strands-project/mongodb_store#196](https://github.com/strands-project/mongodb_store/issues/196)):
```
cd ~/catkin_ws/src
git clone https://github.com/jstnhuang/mongodb_store.git
```
Or just install the official version:
```
sudo apt-get install ros-<distribution>-mongodb-store
```

### Transform_graph
The Rapid PbD part uses a transform_graph for object perception:
```
cd ~/catkin_ws/src
git clone https://github.com/jstnhuang/surface_perception.git
git clone https://github.com/jstnhuang/transform_graph.git
```
Make sure the packages can be built successfully
```
cd ~/catkin_ws
catkin build surface_perception 
catkin build transform_graph
```
###  MoveIt for motion planning
Install [MoveIt](https://moveit.ros.org/install/) which is for motion planning:
```
sudo apt-get install ros-<distribution>-moveit ros-<distribution>-simple-grasping
```

###  PDDL planner
Install [PDDL planner](http://docs.ros.org/indigo/api/pddl_planner/html/) developed by Ryohei Ueda available for ROS indigo:
```
sudo apt-get install ros-indigo-pddl-planner ros-indigo-pddl-msgs
(optional) sudo apt-get install ros-indigo-pddl-planner-viewer
```
If you want to install it for other ROS distributions, you can install it from source by cloning
```
git clone https://github.com/jsk-ros-pkg/jsk_planning.git
catkin build pddl_planner
```

### ROSbridge websocket
```
sudo apt-get install ros-<distribution>-rosbridge-server ros-<distribution>-tf2-web-republisher
```

### rosdep

Get other dependencies through `rosdep`:
```
cd ~/catkin_ws
rosdep install --from-paths src --ignore-src --rosdistro=<distribution> -y
```
For ROS melodic, you might need these:
```
git clone https://github.com/RobotWebTools/web_video_server.git # previously ros_web_video
git clone https://github.com/jstnhuang/robot_markers.git
git clone https://github.com/jstnhuang/moveit_goal_builder.git
```
Make sure the packages can be built successfully
```
cd ~/catkin_ws
catkin build moveit_goal_builder robot_markers
```
Other ones that might be missing (for your distribution) e.g. for melodic
```
sudo apt-get install
ros-melodic-tf2-geometry-msgs 
ros-melodic-moveit-core 
ros-melodic-cmake-modules 
ros-melodic-eigen-conversions 
ros-melodic-pcl-conversions
```

### Remove robot-specific dependencies
Check the `package.xml` and `CMakeLists.txt` files for robot-specific dependencies and remove them e.g.

- PR2: `pr2_controllers_msgs`, `pr2_mechanism_msgs`, all `rapid_pbd_pr2_*` files and packages

# Installing iRoPro
Clone this repository and its messages:
```
cd ~/catkin_ws/src
git clone https://github.com/ysl208/iRoPro.git
git clone https://github.com/ysl208/rapid_pbd_msgs.git
```
Make sure the packages can be built successfully
```
cd ~/catkin_ws
catkin build iropro
```

# Frontend
## Build the frontend
**One-time setup**

First, [install Node.js](https://github.com/hcrlab/wiki/wiki/Resources%3A-Web-Development%3A-Installing-Node):
We recommend using [nvm](https://github.com/creationix/nvm) to install Node.js.
To do so, find the [install script](https://github.com/creationix/nvm#install-script) in their README and run it.

Example:
```bash
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.2/install.sh | bash
source ~/.bashrc
```

Next, install the latest version of Node:
```
nvm install node
```

You should now have Node installed, check by running:
```
node -v
```


Then, install Polymer and bower:
```
npm install -g bower polymer-cli
```

Go to the `frontend` folder and run `bower update`:
```
cd iropro/frontend
bower update
```

**Development and deployment**

When you are developing, just go to the frontend folder and run `polymer serve`:
```
cd frontend
polymer serve
```

Polymer will tell you the address of the app (usually localhost:8081).


## Collada file server
In order to see robot meshes in the web interface, you will need to run a Collada file server with cross-origin resource sharing on.

The following instructions were taken from [Serving URDFs](https://github.com/hcrlab/wiki/wiki/Resources%3A-Web-Development%3A-Serving-URDF)

To serve a URDF of a robot in a way that works with [ros3djs](http://wiki.ros.org/ros3djs/Tutorials/VisualizingAURDF), copy the `ROBOT_description` package:

```
mkdir ~/local/collada
cp -r /opt/ros/<distro>/share/pr2_description ~/local/collada
cp -r /opt/ros/<distro>/share/fetch_description ~/local/collada
```

For the Baxter robot, you will also need the end-effector descriptions:
```
cp -r ~/catkin_ws/src/iropro/config/baxter_description ~/local/collada
cp -r ~/catkin_ws/src/iropro/config/rethink_ee_description ~/local/collada
```
Or you could copy the official ones from baxter_common:
```
cp -r src/baxter_common/*_description/ ~/local/collada/
```

You need to serve it as static content, but you must explicitly allow cross-origin requests.
One way to do this is to use the [Caddy](https://caddyserver.com/) web server. [Install](https://caddyserver.com/docs/download#debian-ubuntu-raspbian) it:

```
echo "deb [trusted=yes] https://apt.fury.io/caddy/ /" \
    | sudo tee -a /etc/apt/sources.list.d/caddy-fury.list
sudo apt update
sudo apt install caddy
```

Add the following Caddyfile to ~/local/collada:

```
cd ~/local/collada
vim Caddyfile
```

**Caddyfile**
```
{
    admin off
    http_port 8080
    #tls off
}
localhost:8001
#cors
# Allow all cross origin requests
header {
    Access-Control-Allow-Origin *
    -Server
}
```

Now to serve the URDF, just [run Caddy](https://caddyserver.com/docs/command-line):
```
cd ~/local/collada
caddy run
```

# Optional setup
Make sure your robot either has a depth camera or use a Kinect xBox/Kinect2.
This needs to be installed and calibrated. 

### Mock point clouds
When running Rapid PbD in simulation, the system expects point clouds to be published to the `/mock_point_cloud` topic.
This allows you to try out different perception scenarios without having to change the Gazebo world.

You will need to write your own code to save point clouds in the `base_link` frame and publish them to `/mock_point_cloud`.
Or, you can use the [CSE 481C](https://github.com/cse481sp17/cse481c) class code:
```
cd ~/catkin_ws/src
git clone https://github.com/cse481sp17/cse481c.git
catkin build
rosrun perception save_cloud NAME.bag
rosrun applications publish_saved_cloud NAME.bag
```

### Baxter eyes
For having Baxter eyes that follow the joints, install the package [baxter_eyes](https://github.com/Anne-Gaisne/baxter_eyes)
```
git clone https://github.com/Anne-Gaisne/baxter_eyes.git
```


# Common issues
### Need to enable the -std=c++11 or -std=gnu++11 compiler options
When building `catkin build robot_markers` the following error occurs
```
/usr/include/c++/4.8/bits/c++0x_warning.h:32:2: error: #error "This file requires compiler and library support for the ISO C++ 2011 standard." This support is currently experimental, and must be enabled with the -std=c++11 or -std=gnu++11 compiler options.
```
Put this line :
```set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")```
after the first line of `CMakeLists.txt` located in `src/robot_markers` directory

### error: expected unqualified-id before ‘[’ tokenfor(const auto & [link, color] : colors)
When building `catkin build robot_markers` the following error occurs
TO DO

### python empy not found
When running `catkin build` I get the following error
```
CMake Error at /opt/ros/melodic/share/catkin/cmake/empy.cmake:29 (message):
  Unable to find either executable 'empy' or Python module 'em'...  try
  installing the package 'python-empy'
Call Stack (most recent call first):
  /opt/ros/melodic/share/catkin/cmake/all.cmake:163 (include)
  /opt/ros/melodic/share/catkin/cmake/catkinConfig.cmake:20 (include)
  CMakeLists.txt:56 (find_package)
```
This can be solved by telling it to use python3
```
catkin build -DPYTHON_EXECUTABLE=/usr/bin/python3 -DPYTHON_INCLUDE_DIR=/usr/include/python3.7m
```

### `roscd` doesn't work
```
Command 'roscd' not found, did you mean:
  command 'rosco' from deb python3-rosinstall (0.7.8-4)
Try: sudo apt install <deb name>
```
You need to install rosbash
```sudo apt-get install ros-<distro>-rosbash```

### MongoClient not found
```
CMake Error at mongodb_store/cmake/FindMongoClient.cmake:72 (message):
  MongoClient not found.
Call Stack (most recent call first):
  mongodb_store/CMakeLists.txt:9 (find_package)
```
mongodb_store depends on `mongodb` and `mongodb-dev`, make sure they are installed:
```
sudo apt-get install mongodb mongodb-dev
```