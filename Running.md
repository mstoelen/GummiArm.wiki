#### 1. Pre-tension the tendons
* Manually rotate actuator pulleys until tendons are resonably tight
* Pay special attention to the elbow and shoulder joints

#### 2. Power up
* 12V typically used (see servo specs) 
* Recommend a 10A minimum supply

#### 3. Connect USB2Dynamixels and give permissions
* Before plugging in the USB2Dynamixels, check if there are already ttyUSB systems listed, e.g.:

    `ls /dev/ttyUSB*`

* Connect the USB2Dynamixel, run the command above again and check for their unique names, e.g.:

    `ls -la /dev/serial/by-id`

* Repeat above command after connecting each USB2Dynamixels. Make a note of the unique USB ports names added

* Set corresponding unique ports (`port_name`) in 

   `orchestration/packages/src/gummi_dynamixel/launch/manager.launch`

* Add the current user to the `dialout` group (allowing it to access the USB2Dynamixel adapter), e.g.:

    `sudo usermod -a -G dialout $USER`

* Log out, then back in again for changes to take effect

#### Before continuing, make sure you source the `setup.bash` file for your workspace (for each terminal window), e.g.:

`source orchestration/packages/devel/setup.bash`

#### 4. Startup Dynamixel manager and controllers
* Launch Dynamixel manager:

    `roslaunch gummi_dynamixel manager.launch`

* Launch Dynamixel controllers:

    `roslaunch gummi_dynamixel controllers.launch`

#### 5. Startup GummiArm interface node 
* The arm will go through a startup sequence, tensioning each tendon, then to resting pose. 

     `roslaunch gummi_interface gummi.launch clone:=tarzan`

* Note the 'clone' argument used. This will use the configuration files in the respective folder in the 'gummi_interface/config' folder.
* The arm should now be controllable with joint positions
* You can also write your own script to do something else with the arm!

#### 5. Startup HMI node 
* This node starts up a visual interface for controlling the joint angle (and co-contraction) of each joint, useful for testing the full arm and for recording specific joint poses.

`roslaunch gummi_interface hmi.launch clone:=tarzan`

#### 6. Startup GummiArm teleoperation node (optional, note: possibly out-of-date as of 14/11/17)
* Shut down the HMI node if already running.
* Make sure the 'teleop' parameter in the 'gummi.yaml' file for your clone is set to 1, then restart the interface node.
* The teleoperation node does the inverse kinematics for the arm:

     `roslaunch gummi_teleop teleop.launch`

* The arm should now be controllable with Cartesian velocities

#### 7. Startup SpaceNavigator joystick driver (optional)
* This launches the ROS driver for the 3DConnexion SpaceNavigator:  

    `roslaunch gummi_teleop spacenav.launch`

* You should now have control of the arm with the SpaceNavigator joystick. Like [this](https://youtu.be/QEHxqkwRZZE).