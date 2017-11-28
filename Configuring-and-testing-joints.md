1.  Create a new folder with your clone name in 'gummi_interface/config', and copy content from previous clone, e.g. Tarzan.

**Warning:** Do not launch the arm for the first time without following the below configuration steps, as each arm will be assembled slightly differently (e.g. different tendon lengths).

2. Configure and test each **direct-drive** joint (upper-arm roll, forearm-roll, and hand typically):

    * TODO

3. Configure and test each **antagonist** joint:

    * For all MX-series servos used as actuators in antagonist joints (only), [configure for multi-turn](https://github.com/mstoelen/GummiArm/wiki/Configuring-MX-multi-turn).
    * Then you should [check the encoders are mounted correctly](https://github.com/mstoelen/GummiArm/wiki/Check-agonist-antagonist-encoder).
    * Now mount the pulley-wheels (assuming tendons are already attached to the pulley-wheels) on the antagonist actuators and test them, following [steps here](https://github.com/mstoelen/GummiArm/wiki/Mount-agonist-antagonist-tendon-pulleys).
    * Then test the movement direction of each actuator servo, following steps here: TODO
    * Finally, configure and test the closed-loop joint controller, by following steps here: TODO

4. Now you should be ready to get the arm [running](https://github.com/mstoelen/GummiArm/wiki/Running).