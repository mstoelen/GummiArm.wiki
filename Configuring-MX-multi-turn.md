To use multi-turn mode (which is an MX servo only capability), follow the below steps. The servo will still be controllable by position (not the same as wheel-mode), but can have an extended range of movement beyond 360 degrees:

* Connect one servo with USB2Dynamixel and check servo ID and baud (should typically be 1000000), using for example Herborist from: http://poppy-project.github.io/pypot/tools.html

* Set servo in multi-turn mode by using scripts here (note - a forked version): https://github.com/mstoelen/dynamixel_motor.git

`./set_servo_config.py -p PORT --cw-angle-limit=4095 SERVO_ID`

`./set_servo_config.py -p PORT --ccw-angle-limit=4095 SERVO_ID`

* Then run same script to add multi-turn offset. This should correspond to that set in the corresponding configuration file in 'gummi_dynamixel/config'. For example 6143 used for 1080 degree range.

`./set_servo_config.py -p PORT --mt-offset=6143 SERVO_ID`