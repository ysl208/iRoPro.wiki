To set up iRoPro on a new robot, the following needs to be changed.
Depending if the robot has one or two arms, you can follow the format of either Fetch or Baxter/PR2 robots.
To set it up on UR (most similar to the fetch robot):

### Create new equivalent files for UR:
`launch/fetch_app.launch` 
`launch/fetch.launch` 
`launch/fetch_moveit.launch` 
`src/fetch_action_node.cpp`
`include/rapid_pbd/fetch_actions.h`
`src/fetch_actions.cpp`

### Modifications to consider UR as an option:
Change FetchRobot or BaxterRobot instances to UniversalRobot
The short versions fetch, baxter are changed to ur
`src/program_execution_node.cpp` 
`src/editor.cpp`
`src/editor_node.cpp`
`src/surface_segmentation_node.cpp`

`include/rapid_pbd/action_names.h`
`src/robot_config.cpp`
`include/rapid_pbd/robot_config.h`

`CMakeLists.txt`

**Front end:**
`frontend/src/pbd-*.html`
