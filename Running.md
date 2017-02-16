####1. Pre-tension the tendons
* Manually rotate actuator pulleys until tendons are resonably tight
* Pay special attention to the elbow and shoulder joints

####2. Power up
* 12V typically used (see servo specs) 
* Recommend a 10A minimum supply

####3. Connect USB2Dynamixels and give permissions
* Check which USB ports are used, e.g.: 

    `ls /dev/ttyUSB*`

* Plug in USB2Dynamixels and repeat above command after each. Make a note of USB ports added
* Change permissions of these ports, e.g.

    `sudo chmod 777 /dev/ttyUSB0`

    `sudo chmod 777 /dev/ttyUSB1`

* Set corresponding ports in orchestration/packages/src/gummi_dynamixel/launch/manager.launch

####Before continuing, make sure you source the `setup.bash` file for your workspace (for each terminal window), e.g.:

`source orchestration/packages/devel/setup.bash`

####4. Startup Dynamixel manager and controllers
* Launch Dynamixel manager:

    `roslaunch gummi_dynamixel manager.launch`

* Launch Dynamixel controllers:

    `roslaunch gummi_dynamixel controllers.launch`

####5. Startup GummiArm interface node 
* The arm will go through a startup sequence, tensioning each tendon, then to resting pose:

     `roslaunch gummi_interface gummi.launch`

* The arm should now be controllable with joint velocities
* You can also write your own script to do something else with the arm!

####6. Startup GummiArm teleoperation node (optional)
* The teleoperation node does the inverse kinematics for the arm:

     `roslaunch gummi_teleop teleop.launch`

* The arm should now be controllable with Cartesian velocities

####7. Startup SpaceNavigator joystick driver (optional)
* This launches the ROS driver for the 3DConnexion SpaceNavigator:  

    `roslaunch gummi_teleop spacenav.launch`

* You should now have control of the arm with the SpaceNavigator joystick. Like [this](https://youtu.be/QEHxqkwRZZE).