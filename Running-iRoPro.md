## Commands to run iRoPro (mainly for Baxter robot)
Where applicable, replace `$ROBOT` with the robot name (baxter or ur5)

Run the following commands in a separate tab
```
roscore
```

## Starting the robot
### (Optional) If no real robot is available, run Gazebo simulation:

#### For the Baxter robot:
```
roslaunch baxter_gazebo baxter_world.launch
```

Enable robot
```
rosrun baxter_tools enable_robot.py -e && rosrun baxter_tools tuck_arms -u
```

Disable robot
```
rosrun baxter_tools enable_robot.py -d && rosrun baxter_tools tuck_arms -t
```

Start gripper and joint action servers & gripper cuff buttons
```
rosrun baxter_interface gripper_action_server.py & 
rosrun baxter_interface joint_trajectory_action_server.py -l both & 
rosrun baxter_interface head_action_server.py & 
rosrun baxter_examples gripper_cuff_control.py
``` 

#### For the Universal robot UR5:
```
roslaunch ur_gazebo ur5.launch
```

Start gripper action server
```
roslaunch robotiq_2f_gripper_action_server robotiq_2f_gripper_action_server.launch
```

## iRoPro nodes (all in separate tabs)
First run the ROSbridge websocket
```
roslaunch rapid_pbd web_prereqs.launch
```
### Launch the MoveIt launch files. 
#### For the Baxter robot, you may want to disable the grippers to avoid errors:
```
roslaunch rapid_pbd baxter_moveit.launch right_electric_gripper:=false left_electric_gripper:=true
```

#### For UR5
```
roslaunch rapid_pbd ur_moveit.launch
```


### Start program executor node
For using the robot simulation or mock point cloud data, set `sim:=true` and `kinect:=false`:
#### For Baxter
```
roslaunch rapid_pbd baxter.launch sim:=false kinect:=true --screen
```
#### For UR5
```
roslaunch rapid_pbd ur.launch sim:=false realsense:=true --screen
```

### Start editor node
```
roslaunch rapid_pbd editor.launch robot:=$ROBOT --screen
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
### Baxter eyes
For Baxter eyes, install the package [baxter_eyes](https://github.com/Anne-Gaisne/baxter_eyes), then run
```
roslaunch baxter_eyes baxter_eyes.launch
```

### Kinect2 instead of Kinect Xbox
```
roslaunch kinect2_bridge kinect2_bridge.launch publish_tf:=true
```

### Static server instead of local web app - on http://localhost:9080
```
cd ~/catkin_ws/src/rapid_pbd/frontend
polymer serve
```