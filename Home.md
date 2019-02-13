# Lab2-Robot Build
## By: Nicholas Henry
## Summary
The purpose of this lab was to first acquire a fine understanding of the tinning and soldering processes. Next, the goal of the lab was to build a fully functioning robotic motor vehicle by using the parts that were left for use in the BAE305 lab room.  

## Materials
The first materials that were used for the lab were tin and iron during the soldering. For the construction of the car, the materials included the chassis plate, four side struts, multiple circuit cables, two sensors, two line follower mounts, 3 line follower boards, connecting wires, an Arduino, and two bread boards. 

## Assembly Procedures
### Step 1
The lab began by conducting a tinning and soldering procedure. To do this, the soldering iron needed to first be turned on and heated. After this, the soldering iron was hot and began to melt the solder onto the circuit board. The goal of this part of the lab was to successfully solder three pieces of metal to three consecutive places on a circuit board. 


### Step 2
To begin the assembly process, the wheels and motors were assembled. First, both of the rear motor mounts needed to be attached to the motors. This was done by sliding each of the mounts over the motor wires and then twisting the mount counter clockwise until it snaps in place. The front mounts also needed to be added to the protruding eyelets on the front of the motors. The next step was to attach the motors to the motor chassis. Each motor had to be attached to each respective horizontal slot on the sides of the chassis. Furthermore, it was important to make sure that the wires are facing the center of the chassis, while the motor edges are securely mounted. Below is a picture of what the product should look like at this point in the building procedure:

![](https://github.com/nahe228/BAE305-Sp19-Lab2/blob/master/Redbot_Kit_Brian_Revisions-08.jpg)

### Step 3
The second part of the construction process to complete was the building of the line follower. First, the three line follower boards needed to be attached to the line follower mount in a way that make the sensors away from the clip. Next, the line follower place mount was added to the line follower mount. A three wire jumper cable was added to the mount once the mount was fully built, and the following orientations were followed during the process:
![](https://github.com/nahe228/BAE305-Sp19-Lab2/blob/master/Screen%20Shot%202019-02-13%20at%201.26.55%20PM.png)

To conclude this step, snap the follower mount onto the rectangular slot on the front of the chassis and ensure that the cables are going through the hole in the bottom plate. The following picture depicts what the car should look like at this point in the building process:
![](https://github.com/nahe228/BAE305-Sp19-Lab2/blob/master/Redbot_Kit_Brian_Revisions-07.jpg)

### Step 4
The next step in the assembly process included the finishing of the chassis. This began by snapping the nub caster into the back of the bottom chassis plate. Next, the four side struts were placed into the four corresponding slots on each corner of the chassis. After this, the cables that were already attached on the chassis needed to be routed. The following table lists the different orientations that the cables were to be routed:
![](https://github.com/nahe228/BAE305-Sp19-Lab2/blob/master/Screen%20Shot%202019-02-13%20at%201.41.10%20PM.png)

After the routing process was complete, the top chassis needed to be attached to the bottom chassis by carefully snapping each respective strut into the correct slot on the chassis. After the top chassis is in place, the following car should be assembled:
![](https://github.com/nahe228/BAE305-Sp19-Lab2/blob/master/Redbot_Kit-69.jpg)

### Step 5
The vehicle needs to powered, so this step includes adding a voltage sources for the car. The power for the car was supplied by four AA batteries. These batteries were placed into the battery holder and slid in between the two chassis plates. A battery clip was then placed on top of the battery holder to keep all of the batteries in place. The base of the vehicle should look like the following picture after the batteries are installed:
![](https://github.com/nahe228/BAE305-Sp19-Lab2/blob/master/Redbot_Kit-69.jpg)

### Step 6
The last part of the process included the full assembly of the circuit. First, the power supply stick was placed onto the breadboard, and following that, the TB6612 h-bridge was placed onto the mini breadboard. The paper was removed and placed on the breadboard. To finish the design, the follow connections were made to install the Arduino:
![](https://github.com/nahe228/BAE305-Sp19-Lab2/blob/master/Screen%20Shot%202019-02-13%20at%204.57.00%20PM.png)

Upon the conclusion of the assembly, the robot looked like the following picture:
![](https://github.com/nahe228/BAE305-Sp19-Lab2/blob/master/IMG_0401.JPG)

## Test Procedure
The test procedure first included the soldering process described in step 1 of the procedure assembly. In this, the strips of metal were soldered to the circuit board in three consecutive locations on the board. For the test procedure of the remote car, the Arduino was set up with the car, and the car was turned on. During the procedure, the movement of the car and the use of the lasers were to be analyzed by running the car. 

## Test Results
Upon the completion of building the robotic car, it was discovered that the driver wheel was running in the reverse direction. This was not due to inaccurate circuit assembly, but instead, the mechanism designed into the driver wheel was for the reverse direction. In order to fix this issue, the red and black motor-driver cords where switched in location. This resulted in the correct direct of vehicle displacement. Furthermore, the sensors were placed facing up instead of down, so these were not used to ensure linear motion for the vehicle. This was due to the fact that the car set used was old and the lasers were already installed. 

## Discussion
When building the robotic car, the process was not extensively difficult. This lab mainly focused on the ability to analyze and follow directions in a detailed manner. The laser orientation was inverted for the driver wheel upon testing the car, but once the wires were switched, the car ran well. If the car would not have already had the lasers partially installed, the testing and verification that the laser system worked would have been conducted and verified. 