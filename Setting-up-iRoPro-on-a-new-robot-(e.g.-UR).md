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
You need to create an [action client](http://wiki.ros.org/actionlib) that sends a goal to the action server. Action servers are sometimes loaded with the robot (for Fetch, PR2) or need to be launched separately (e.g. for Baxter). If you need to convert the input to a specific goal format (e.g. `GripperCommandAction`), you can create an action client (e.g. `baxter_actions: GripperAction`). 
* Check if the robot needs to have a freedrive mode activated to allow kinesthetic manipulation (for the demonstration), then you might need to add Freeze/Unfreeze actions. For UR5 you can refer to the [API](https://s3-eu-west-1.amazonaws.com/ur-support-site/32554/scriptManual-3.5.4.pdf).

Make sure you are running all action servers: gripper action server, joint trajectory action server, etc. These are generally provided the the robot packages:
* For UniversalRobots there is [Robotiq](https://github.com/ros-industrial/robotiq/)
* For [Baxter robot](https://github.com/RethinkRobotics/baxter_interface)

#### action_names.h
Contains the name of the action server that are different to the default ones. This can be found in the `*_action_client.py` file, what is being passed to `SimpleActionServer`.

If you do not need to change the goal message type you can just redirect the topic name in the $robot.launch file. You will need to specify the correct ROS topic name which corresponds to the action server and map it accordingly. E.g.
```
action_names.h: kGripperActionName[] = "gripper_action";
ur.launch: <remap from="arm_joint_action" to="/arm_controller/follow_joint_trajectory" />
```

If you need to modify the goal format before sending it to the server, create a new class in $robot_actions.cpp. E.g. GripperAction().

#### Configurations
* Defines the robot joint/gripper configuration names, this can often be taken from the robot `kinematics.yaml`.
* Adjust the parameters for object detection in `surface_segmentation.yaml`.
* `planning_domain.yaml` contains fixed world positions and objects that the robot can detect

#### robot_config.cpp
Here we need to specify the robot link names that are needed for action commands to move joints or grippers.
* `planning_frame`: usually the same as the `base_link`
* `base_link`: usually the robot base
* `torso_link`: refers to the robot torso that can move up or down
* `ee_frame_for_group`: the high-level frame for the gripper, check the tf using `rosrun tf view_frames`
* `gripper_open/close_positions` can have different ranges e.g. [0,1] or [0,100]
* `default_gripper_poses` are hard-coded positions of a default pose that you want to consider the 'home' pose. The order needs to be the same as the joint names.

#### User interface / Editor
Add another if condition for the new robot:
* src/editor_node.cpp
* src/surface_segmentation_node.cpp

#### surface_segmentation_node.cpp
To make sure that the `cloud_msg.header.frame_id` is correct, test the [surface perception](https://github.com/jstnhuang/surface_perception) demo:
```
rosrun surface_perception demo FRAME_ID cloud_in:=<rostopic>
```
The above command should show the correct detected object markers (in the correct robot position).

## Launch files
Create the respective launch files in the `/launch` folder
* $ROBOT_app.launch
* $ROBOT.launch: starts surface_segementation_node, pddl_solver_node, camera topics (if in sim), , remaps actuator topics if required
* $ROBOT_moveit.launch

## Front end:
Modify the front-end files `frontend/src/pbd-*.html` to take into account the new robot. Make a search for `fetch` or `pr2`.


#### CMakeLists.txt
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