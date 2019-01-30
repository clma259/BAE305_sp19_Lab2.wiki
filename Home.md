# Lab 2 - Soldering and Reverse Engineering

# By: Whitney Phelps, Cameron Magolan, and Katie Ricciardi

# Summary
This lab was designed for us to get familiar with the technique of soldering, as well as assembling and connecting a robot, Arduino, and components. We started out by practicing soldering, a method used to permanently fix electric components together. Once we had a good understanding of how to perform this task, we applied it to the power supply stick and started to build our robot. By following the given instructions, we successfully assembled the motors and wheels, line follower, chassis, and batteries. Finally, we attached the Redboard, Arduino, and Breadboards to the top of the robot and connected all the wiring from the given chart. The robot was hooked up to code and successfully drove forward along a straight path.

# Materials
1. Wheel - 65mm (Rubber Tire, Pair)	
1. Shadow Chassis
1. Hobby Gearmotor - 140 RPM (Pair)
1. Breadboard - Mini Modular (Blue)	
1. Breadboard - Self-Adhesive (White)	
1. Breadboard Power Supply Stick - 5V/3.3V
1. Motor Driver - Dual TB6612FNG (with Headers)	
1. RedBot Sensor - Line Follower
1. RedBoard - Programmed with Arduino
1. Jumper Wire Pack 120pcs 40M/M 40M/F 40F/F	
1. Vastar Full Set 60W 110V Soldering Iron Kit

# Assembly Procedures
Before assembling the line follower robot, begin by practicing soldering on old circuitry making sure the iron is properly tinned. Once you can solder without shorting the practice circuit, you may solder ten pins onto the power supply stick like the image below. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab2/blob/master/IMG_5588.JPG" align="center" height="300"  ></a>


### Begin Assembly of Robot (Wheels):
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab2/blob/master/IMG_4554.jpg" align="right" height="300"  ></a>
1. Grab the two front motor mounts, two rear motor mounts from the shadow chassis kit, and the two motors. 
2. Insert the motors into the mounts being sure not to snag any wires. 
3. Attach the two motors to the bottom chassis like shown below. (Hint: the rounded part of the motor mounts must face inward.) 
4. Attach the wheels to each motor making sure the flat edges of the motor shaft align with the flat edges of the wheel. 

### Line Follower:
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab2/blob/master/IMG_55901.jpg" align="right" height="350"  ></a>

5. Obtain the line follower mount, line follower mount plate, two line follower boards and two sets of 3x3 wire jumper cables. 
6. Place the two line follower boards on the mount with the sensors facing away from the two long prongs. One line follower should be placed on each end with the middle location left empty. 
7. Secure the sensors by placing the mount plate on the line follower mount by sandwiching the sensors between the two. 
8. Attach the jumper cables so that black goes to GND, red goes to VCC, and white goes to OUT.
9. Clip the whole assembly to the bottom of the front chassis (The side with the largest hole closest to the edge - see image right). 


### Battery Pack
10. Obtain the battery pack clip, battery holder, and 4 - AA batteries. 
11. Place the four AA batteries in the battery holder following the diagram on the bottom of the holder for proper orientation. 
12. Place the battery holder near the middle back of the chassis located over the rectangular cut out. (The batteries should run parallel with the front and back of the chassis). 
13. Match the ridges in the battery clip to the batteries in the holder, and clip into the bottom chassis. 

### Top Chassis
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab2/blob/master/IMG_55912.jpg" align="right" height="350"  ></a>

14. Obtain four side struts and one nub caster. 
15. The nub caster clips into the bottom chassis (rounded part facing the ground) in front of the battery clip (closest to the edge of the chassis). 
16. Take the four side struts and clip them into the four "corners" (the shortest sides of the octagon) of the bottom chassis. 
17. While aligning the top chassis so that the smaller rectangle is on the side with the line sensors, thread the cables through the oval holes. (The left line sensor wires and left motor wires thread through the left oval and vise versa for the right side - see image to the right). 
18. Press down on the chassis to clip in all 8 contact points. 



### Wiring
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab2/blob/master/pins1.PNG" align="right" height="250"  ></a>

19. Remove the paper backing on the white breadboard and stick it on the back right corner of the top chassis.
20. Remove the paper backing on the smaller blue breadboard and stick it towards the middle front of the top chassis.
21. Place the TB6612 h-bridge on the mini breadboard.
22. Place the power supply stick that you soldered earlier on the white breadboard so that GND aligns with (-) and VCC aligns with (+). 
23. Place the arduino on the bottom left corner of the top chassis using tape.
24. Wire everything using the guide on the right. Example on how to read it: Arduino pin 5 gets directly wired to the TB6612 h-bridge PWMA pin.
25. Plug in the battery to the power supply. 
26. Verify with the instructor or TA that the components are wired correctly. 
27. The finished product resembles the pictures below.

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab2/blob/master/IMG_55931.jpg" align="center" height="400"  ></a>
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab2/blob/master/IMG_4559.jpg" align="center" height="400"  ></a>

# Test Equipment
* MacBook Computer 
* Micro USB
* Arduino Coded Program

# Test Procedures
The goal of the test is to use a program through the Arduino to run and rotate the wheels of the robot to go forward, backward, and turn to the right or left. To test the completed robot, connect the Arduino directly to the computer (in this instance, we used a MacBook computer) using a Micro USB cord. Then, using the coded program, we can direct the wheels in any direction or make one wheel turn faster than the other to make the robot turn. Using the Redbot Sensor, our robot could also follow an indicated track. To test this function, a black piece of masking tape was set on the ground as a guide for the robot to follow. 
 
# Test Results
Using the coded program, our robot ran accordingly. The wheels were able go forward or backward, and both wheels were able to run independently of each other at different speeds to turn. The Redbot Sensor also worked correctly, and our robot was able to follow the black masking tape on the ground. 

# Discussion
We had a few bumps in the road while building the robot and trying to wire it. We had attached one of the motors backward and if left that way, the tires would have not been symmetrical. Trying to unclip the motor from the base was a challenge resulting in one of the clips breaking off, but we still managed to place the motor and wheel back on correctly. Furthermore, the robot was still able to functioned correctly. When wiring the Arduino and other components, we struggled to read the guide showing where all the wires connected at first. Once we understood what each part was referring to, connecting all the wires went smoothly. 