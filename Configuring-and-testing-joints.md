1.  Create a new folder with your clone name in 'gummi_interface/config', and copy content from the 'template' folder, e.g. 'gummi_interface/config/tarzan' for a clone named 'tarzan'.

**Warning:** Do not launch the arm for the first time without following the below configuration steps, as each arm will be assembled slightly differently (e.g. different tendon lengths).

2. Configure and test each **direct-drive** joint (upper-arm roll, forearm-roll, and hand typically):

    * Ensure the servo horns are mounted according to specifications (notch on servo horn lining up with notch on servo axle for MX servos)
    * Manually move each servo to its zero position (notch on axel/horn pointing upwards to top of servo).
    * Now mount the respective next links according to drawing [here](https://github.com/mstoelen/GummiArm/wiki/Building). These are the zero positions.
    * When following steps for configuring antagonist joints below, direct drive joints will startup at these positions.

3. Configure and test each **antagonist** joint:

    * For all MX-series servos used as actuators in antagonist joints (only), [configure for multi-turn](https://github.com/mstoelen/GummiArm/wiki/Configuring-MX-multi-turn).
    * Then you should [check the encoders are mounted correctly](https://github.com/mstoelen/GummiArm/wiki/Check-agonist-antagonist-encoder), with pulley-wheels unmounted.
    * Now mount the pulley-wheels (assuming tendons are already attached to the pulley-wheels) on the antagonist actuators and test them, following [steps here](https://github.com/mstoelen/GummiArm/wiki/Mount-agonist-antagonist-tendon-pulleys).
    * Finally, configure and test the closed-loop joint controller, by following [steps here](https://github.com/mstoelen/GummiArm/wiki/Testing-closed-loop-control-of-antagonist-joints).

4. Now you should be ready to get the arm [running](https://github.com/mstoelen/GummiArm/wiki/Running).