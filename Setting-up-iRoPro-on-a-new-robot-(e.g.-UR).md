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