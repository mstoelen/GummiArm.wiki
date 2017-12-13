1. Launch the script for configuring joints. This will simply set all direct-drive joints to zero degrees, and all antagonist joints to zero equilibrium and zero co-contraction:

    `roslaunch gummi_interface configure.launch`

2. Now plot the output of the encoder in question using rqt_plot, for example for the elbow joint:

    `rqt_plot`

3. Look for the 'state' topic of the encoder in question, for example '/elbow_encoder_controller/state'. Plot the 'current_pos' value.

4. Now physically move the joint to the approximate zero joint angle, see diagram below. Make sure the encoder also reads close to 0 (radians) when in this position.

![Layout of the GummiArm.](https://github.com/mstoelen/GummiArm/blob/master/media/web/gummi_layout_160516.jpg)

5. Now check that the encoder reads positive and negative values correctly, according to the diagram above. Use the right-hand-rule on the joint axes displayed in the diagram (thick arrows). That is, point your right-hand thumb along the arrow (representing the axis), and your remaining fingers will curl in the positive joint angle direction.

6. If the encoder is mounted in reverse, you can either physically flip it, or change the sign of the 'signEncoder' parameter in the respective joint configuration file (e.g. 'elbow.yaml').