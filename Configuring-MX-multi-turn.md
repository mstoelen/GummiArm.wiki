To use multi-turn mode (which is an MX servo only capability), follow the below steps. The servo will still be controllable by position (not the same as wheel-mode), but can have an extended range of movement beyond 360 degrees:

* Connect one servo with USB2Dynamixel and check servo ID and baud (should typically be 1000000), using for example Herborist from: http://poppy-project.github.io/pypot/tools.html

* Set servo in multi-turn mode by using scripts here (note - a forked version): https://github.com/mstoelen/dynamixel_motor.git

`./set_servo_config.py -p PORT --cw-angle-limit=4095 SERVO_ID`

`./set_servo_config.py -p PORT --ccw-angle-limit=4095 SERVO_ID`

* Then run same script to add multi-turn offset. This should correspond to half the total of steps used, e.g. 12285 if using full range of 6 turns (4095*6=24570 steps). 

**Note:** It should always be 2048 steps less than the 'init' parameter set in the corresponding joint config file in 'gummi_dynamixel/config', to enable the servo to always startup at 180 degrees. This is important to make sure the tendon wheel spools in the right direction when powering the robot on (assuming tendon the configuration steps in the wiki has been followed).

`./set_servo_config.py -p PORT --mt-offset=12285 SERVO_ID`