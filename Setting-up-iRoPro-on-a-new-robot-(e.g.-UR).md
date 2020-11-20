iRoPro was implemented on the Baxter research robot but can be adapted to be used on any other ROS-based robots.
It is based on Rapid PbD, which was set up on PR2, Fetch and Baxter robots but iRoPro only works for Baxter.

Depending on the robot itself (e.g. one- or two-armed, camera on head), the modifications will be similar to the Baxter, PR2 or Fetch setups.
As an example to set it up on [Universal Robot (UR)](https://github.com/ros-industrial/universal_robot), which is most similar to the Fetch robot. You may first want to build the robot interface of the [Universal Robot (UR)](https://github.com/ros-industrial/universal_robot). Make sure to set up [URCap](https://github.com/UniversalRobots/Universal_Robots_ROS_Driver/blob/master/ur_robot_driver/doc/install_urcap_cb3.md) for external control.

# Code changes

## Create new equivalent files for the robot
The content of these will depend on the robot's ROS topics/services/action clients used for joint control and perception.
For object detection, the rostopics passed in `launch/$ROBOT.launch` need to be changed to either the robot's depth camera or Kinect sensors.

Create equivalent $ROBOTRobot instances and classes e.g. UniversalRobot.
The short versions `$ROBOT` are changed to `ur5`.

#### Robot control commands
* src/program_execution_node.cpp
* include/rapid_pbd/action_names.h
* include/rapid_pbd/$ROBOT_actions.h
* src/$ROBOT_actions.cpp
* src/$ROBOT_action_node.cpp

* include/rapid_pbd/robot_config.h
* src/robot_config.cpp

#### src/program_execution_node.cpp
Create an option to call the correct Robotconfig (created in `robot_config.cpp`). Uses ActionClients.

#### Action clients: action_names.h, *_action_node.cpp, *_actions
These are define the action names that are used to control gripper/arm/head actions.
These action clients are sometimes loaded with the robot (for Fetch, PR2) or alternatively, you can create an action client yourself (e.g. baxter_actions: GripperAction).

#### robot_config
Defines the robot joint/gripper configuration names, this can often be taken from the robot kinematics.yaml

#### User interface / Editor
Add another if condition for the new robot:
* src/editor_node.cpp
* src/surface_segmentation_node.cpp

## Launch files
Create the respective launch files in the `/launch` folder
* $ROBOT_app.launch
* $ROBOT.launch: starts surface_segementation_node, pddl_solver_node, camera topics (if in sim), , remaps actuator topics if required
* $ROBOT_moveit.launch

## Front end:
Modify the front-end files `frontend/src/pbd-*.html` to take into account the new robot. Make a search for `fetch` or `pr2`.


#### `CMakeLists.txt`
Add the new libraries that you just created e.g.
```
add_library(rapid_pbd_$ROBOT_actions src/$ROBOT_actions.cpp)
add_dependencies(rapid_pbd_$ROBOT_actions ${${PROJECT_NAME}_EXPORTED_TARGETS} ${catkin_EXPORTED_TARGETS})
target_link_libraries(rapid_pbd_$ROBOT_actions ${catkin_LIBRARIES})
```

#### package.xml
Make sure you add any package dependencies to this file by adding them under `<build_depend>` and `<run_depend>`. You can also comment out some that are not required for this robot (e.g. `pr2_*`)

# Missing packages
You will need to make sure that you have the equivalent packages installed for this robot.
#### MoveIt


## Robot Description
Check the documentation on the [ur_description](http://wiki.ros.org/ur_description)
```
cp -r ~/catkin_ws/src/universal_robot/ur_description/ ~/local/collada
```