Please also search your problem under 'Issues'. Feel free to create a new issue to keep track of solutions.

## The executed poses do not match the demonstrated ones
This is because the calibration of the kinect to the robot is not very accurate. Try to recalibrate it.
Last time we used this command to publish the transformation, which you can adjust.

```
rosrun tf static_transform_publisher 0.189 0.03 0.775 -0.014 0.876 -0.014 base camera_link 100
```

## The interface doesn't display the detected objects
Click on the Refresh button, if it still doesn't show then open the side menu on the visualisation and uncheck & check 'Surface segmentation'

## The arms don't move anymore, even if I just try to tuck them
It's good to restart the robot by runing disable and untuck arms
```
rosrun baxter_tools enable_robot.py -d && rosrun baxter_tools tuck_arms -u
```
