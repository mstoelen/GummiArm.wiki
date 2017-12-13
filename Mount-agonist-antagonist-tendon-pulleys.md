Initial conditions: Unscrew the pulleys so they look as shown in the figure below. 
**Note:** do not unscrew the centre bolt that holds the pulley together, instead, unscrew the four bolts that attach the pulley to the horn.                             
[[/images/Mount-agonist-antagonist-pulleys-00.jpg|ALT TEXT]]

**Warning:** If this is the first time you start the robot up, please unscrew all pulleys for all antagonist joints before launching the below script.

**Note:** The below steps assume you have the servo motors connected, powered and with controllers launched ok. See steps 1-4 here: https://github.com/mstoelen/GummiArm/wiki/Running

1. Launch the script for configuring joints. This will simply set all direct-drive joints to zero degrees, and all antagonist joints to zero equilibrium and zero co-contraction:

    `roslaunch gummi_interface configure.launch`

2. All actuation servos for antagonist joints should now be powered, and all servos used as encoders should have torque off (no whining sound when moving arm).

3. Now manually move the joint to its extreme desired maximum and minimum, and pick out the approximate half-way pose. This will be defined as our approximate zero equilibrium pose.

[[/images/Mount-agonist-antagonist-pulleys-01.jpg|ALT TEXT]]
[[/images/Mount-agonist-antagonist-pulleys-02.jpg|ALT TEXT]]
[[/images/Mount-agonist-antagonist-pulleys-03.jpg|ALT TEXT]]

4. Mount each pulley-wheel (with tendons attached) to the respective actuators (e.g. biceps and triceps for the elbow antagonist joint), taking into account the following:

    * The direction of turning of each tendon wheel, and what side tendon is fed into tendon-wheel. See [overview here](https://github.com/mstoelen/GummiArm/wiki/Tendon-pulley-wheels-direction)
    * While holding joint in the approximate zero equilibrium pose, place tendon-wheel on one actuator horn and turn wheel until tendon no longer has any slack, but is not stretched, as shown in the image below. 
Fix the position by screwing in 1 of the 4 bolts

    * Mount the pulley-wheel by screwing the 4 bolts to the actuator's horn. This step might be easier with the tendons off their track as shown in the image below. Repeat the process for the antagonist actuator

[[/images/Mount-agonist-antagonist-pulleys-04.jpg|ALT TEXT]]
[[/images/Mount-agonist-antagonist-pulleys-05.jpg|ALT TEXT]]

5. Repeat steps 1-4 for all antagonist joints.