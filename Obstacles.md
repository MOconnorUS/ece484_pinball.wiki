# Components
To build the circuit you will need the following:
* Arduino Uno * 1
* breadboard
* 10k ohm resistor * 4
* button * 4
* SG90 Servo motor * 2
* hook-up wires
* 9V battery * 1
* rubber bands * 2
* gear and racks * 1 pair
* double-sided adhesive tape/ glue
* small hook * 6
  
# The Design
We are using servo motor to control moving obstacles. It contains stationary, linear motion, and rotational motion obstacles.

![image](https://github.com/LUUUUKER/ECE484_Pinball_Machine/assets/92650444/b1a2ec30-778b-4e01-af28-06885459b43e)

> ## Arduino Connection
![image](https://github.com/LUUUUKER/ECE484_Pinball_Machine/assets/92650444/935f0ce4-cbd8-41e9-a41d-325532c64d8f)

> ## Circuit Diagram
![image](https://github.com/LUUUUKER/ECE484_Pinball_Machine/assets/92650444/c5df436e-f727-4db8-b331-5ebbcee3d459)

> ## Mechanical structure
The most important mechanial structure for this project is the gear and rack set. It is a very efficient way to convert rotational motion into linear motion.
For our machine, we will attach a gear to a servo motor's shaft. There is a rectangular plate on the rack and it is holding an obstacle. When the servo motor spins, the gear will rotate and the rack will move back and forth.

![image](https://github.com/LUUUUKER/ECE484_Pinball_Machine/assets/92650444/abe452dc-010c-424b-8f35-fe49248c8892)

**The hook-rubber-bands structure:**
To make sure the gear can bite the rack fully. I used 2 hooks and 2 rubber bands to pull the servo motor down. This structure is optional if the better connection structure been used.

![image](https://github.com/LUUUUKER/ECE484_Pinball_Machine/assets/92650444/7b5e671e-98a9-408e-ae1b-9e2576728bf5)

# Code
The logic of the controlling is not complicated. Since there are 2 servo motors, it is necessary to create 2 servo objects using function `Myservo.attach(ServoPin)` of Servo library. The rotation obstacles can rotate from 0 degree to 180 degrees. The linear motion obstacle can move any distance from the center position. It depends on the size of the gear. The larger the gear, the longger the distance because the circumference of the gear is larger.

## The setup

![image](https://github.com/LUUUUKER/ECE484_Pinball_Machine/assets/92650444/958297da-764c-4056-ac55-95485d2f4e2b)

## rotation controlling

![image](https://github.com/LUUUUKER/ECE484_Pinball_Machine/assets/92650444/6cabb170-e2e5-4b92-940b-0c3d93d73c14)

There are 3 other same logic if-statements. So, 4 buttons control 2 servo motors to spin in both directions. 
If button is pressed, and the pose of the servo motor is between 0 - 180 degree. The angle will increase 2 degrees(can be modified).
If the button is out of the range, it will stay at 0 degree or 180 degree.

# Demo Videos
Up-side of the board: [video1](https://www.youtube.com/shorts/B_pMbELaD6g?feature=share)

Down-side of the board: [video2](https://www.youtube.com/watch?v=gnFavA0sfAg)