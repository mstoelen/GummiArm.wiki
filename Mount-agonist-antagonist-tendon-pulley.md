1. Launch the script for configuring joints. This will simply set all direct-drive joints to zero degrees, and all antagonist joints to zero equilibrium and zero co-contraction:

    'roslaunch gummi_interface configure.launch'

2. All actuation servos for antagonist joints are now powered, and all servos used as encoders should have torque off (no whining sound when moving arm).

3. Now manually move the joint to its extreme desired maximum and minimum, and pick out the approximate half-way pose. This will be defined as our approximate zero equilibrium point.

4. Now, mount each tendon wheel (with tendons attached) to the respective actuators (e.g. biceps and triceps for the elbow antagonist joint), taking into account the following:

    * The direction of each tendon, and tendon wheel. See overview here: TODO
    * Now, while holding joint in approximate zero equilibrium pose, place tendon-wheel on actuator horn
    * Turn wheel until tendon no longer has any slack, but without extending rubber part significantly
    * Mount wheel with 4 bolts to servo actuator horn

5. TODO
