Thinking about building one? Keep reading! The GummiArm is fully **open source**, and we encourage both **replications** and **improvements**.

![Layout of the GummiArm.](https://github.com/mstoelen/GummiArm/blob/master/media/web/gummi_layout_160516.jpg)  
  
The arm is actuated by Dynamixel servos from Robotis Inc (Irvine, CA, USA), see figure above (v2.2.0). There are 5 agonist-antagonist joints, each with 2 Dynamixel servos pulling on tendons that work against each other. For example the biceps and triceps actuating on the elbow joint. 2 joints are directly driven by servos, and 1 servo is included in the forearm to drive a hand. 

![Printable parts.](https://github.com/mstoelen/GummiArm/blob/master/media/web/gummi_parts_160516.jpg) 

**Important:** In each agonist-antagonist joint there is an AX-12A servo with all its gears taken out that act as the encoder. See tutorial for unmounting/mounting gears <a href="https://www.youtube.com/watch?v=W1sOavdmIus" title="here">here</a>. This cannot be done once the arm is fully built, as the encoders are embedded in the structure of the arm. 

The arm structure is made of PLA plastic, and is printable on hobby-grade 3D printers. See all parts for arm above (v2.2.0). The first prototype was printed on a BQ (Madrid, Spain) Prusa i3 Hephestos printer with 20% infill. The full set of parts is available in the repository as FreeCAD files (.FCStd). You can get FreeCAD here: http://www.freecadweb.org/

![The GummiArm in assembly](https://github.com/mstoelen/GummiArm/blob/master/media/web/gummi_in_assembly.jpg)

The tendons are made of a rubbery Filaflex 2.85 mm filament from Recreus (La Torreta, Spain), with a 1.5 mm nylon thread twinned around it. This enables the antagonist joints to increase their stiffness through co-contracting the opposing actuators pulling on the tendons. There are two 140 mm slewing bearings in the arm, obtained from Trossen Robotics (Downers Grove, IL, USA).

The Dynamixel servos are controlled using the USB2Dynamixel device, and the corresponding ROS package. See the [Installing](https://github.com/mstoelen/GummiArm/wiki/Installing) page for instructions, and the [Citing](https://github.com/mstoelen/GummiArm/wiki/Citing) page for providing attribution.

Ready to start? See detailed build instructions <a href="http://htmlpreview.github.com/?https://github.com/mstoelen/GummiArm/blob/master/media/instructions/homepage.html">here</a>.




