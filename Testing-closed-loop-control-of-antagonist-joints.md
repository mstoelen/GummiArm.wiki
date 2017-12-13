* First make sure you have started all servo controllers successfully, and run the configure script (this will start each joint at zero angle or equilibrium point):


    `roslaunch gummi_interface configure.launch`

* Now launch the following script to test the closed-loop controller for each antagonist joint. The script will ask you to enter a co-contraction level, then will servo to approx. 10 degrees from the min joint limit and then approx. 10 degrees from the max limit.

**Warning:** Stay close to the power supply when doing this the first time, so you can quickly shut it down in case of a faulty configuration.

**Warning:** When testing the shoulder_roll joint the arm will make a wide swing with the arm, up over the shoulder. Suggest supporting the arm during the movement, as the elbow and wrist might be in a low co-contraction configuration, and might wobble.


    `roslaunch gummi_interface test_antagonist.launch`

* The standard names for the antagonist joints are: *shoulder_yaw*, *shoulder_roll*, *shoulder_pitch*, *elbow*, and *wrist*.

* The script will keep moving the joint until you shut it down (ctrl-c). Try the joints at different co-contraction levels. If the movement is reasonable smooth (at least at high co-contraction levels), you are done. The PID parameters can be tuned in the configuration .yaml file for each joint.