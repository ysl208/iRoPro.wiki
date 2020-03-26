iRoPro was implemented on the Baxter research robot but can be adapted to be used on any other ROS-based robots.
It is based on Rapid PbD, which worked on PR2 and Fetch robots but iRoPro has not been tested on them.

Depending on the robot itself (e.g. one- or two-armed, camera on head), the modifications will be similar to the Baxter, PR2 or Fetch setups.
As an example to set it up on UniversalRobot (UR), which is most similar to the Fetch robot:

### Create new equivalent files for UR:
The content of these will depend on the robot's ROS topics/services/action clients used for joint control and perception.
For object detection, the rostopics passed in `launch/fetch.launch` need to be changed to either the robot's depth camera or Kinect sensors.

```
launch/fetch_app.launch
launch/fetch.launch
launch/fetch_moveit.launch
src/fetch_action_node.cpp
include/rapid_pbd/fetch_actions.h
src/fetch_actions.cpp
```

### Modifications to consider UR as an option:
Change FetchRobot or BaxterRobot instances to UniversalRobot.
The short versions `fetch` are changed to `ur`
```
src/program_execution_node.cpp
src/editor.cpp
src/editor_node.cpp
src/surface_segmentation_node.cpp

include/rapid_pbd/action_names.h
src/robot_config.cpp
include/rapid_pbd/robot_config.h
```
### Add equivalent packages to
```
CMakeLists.txt
```

### Front end:
Modify the front-end files to take into account the new robot:
```
frontend/src/pbd-*.html
```

## Commands to run iRoPro (on the UR)
Run the following commands in a separate tab
```
roscore
```

(Optional) If running a UR simulation instead of a real robot:
```
roslaunch ur_gazebo ur5.launch
```



The rest is the same as for the existing robots

## iRoPro nodes (all in separate tabs)
First run the ROSbridge websocket
```
roslaunch rapid_pbd web_prereqs.launch
```
Launch the MoveIt launch files. For the Baxter robot you may want to disable the grippers to avoid errors:
```
roslaunch rapid_pbd ur_moveit.launch
```

Start program executor node. For using the robot simulation or mock point cloud data, set `sim:=true` and `kinect:=false`:
```
roslaunch rapid_pbd ur.launch sim:=false kinect:=true --screen
```

Start editor node:
```
roslaunch rapid_pbd editor.launch robot:=ur --screen
```

### PDDL planner
This allows iRoPro to send rostopics to a [PDDL planner](http://docs.ros.org/indigo/api/pddl_planner/)
```
roslaunch pddl_planner pddl_ff.launch
```

### Kinect xBox 
```
roslaunch freenect_launch freenect.launch
```

### Local web app - on http://localhost:8081
```
cd ~/catkin_ws/src/rapid_pbd/frontend
polymer serve
```

### Robot model for visualization (this might crash the browser)
```
cd ~/local/collada
caddy
```

## Optional packages
### Kinect2 instead of Kinect Xbox
```
roslaunch kinect2_bridge kinect2_bridge.launch publish_tf:=true
```

### Static server instead of local web app - on http://localhost:9080
```
cd ~/catkin_ws/src/rapid_pbd/frontend
polymer serve
```