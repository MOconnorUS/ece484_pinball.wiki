# Components
To build the circuit you will need the following:
* 1x Arduino
* 1x breadboard
* 2x Touch Sensors
* 1x Ultrasonic Sensor
* 1x Push Button
* 1x LCD 
* 1x potentiometer or I2C Serial LCD Module
* Aluminum Foil Tape/Conductive Tape

## Note: For this project I used an LCD with an I2C LCD Module not a potentiometer. You will need more pins to use an LCD with a potentiometer.

---
# Schematics
The following schematics showcase how to properly wire each component individually. To create the entire system you simply need to use a breadboard to integrate everything at once.

## Touch Sensor
The following schematic displays how to wire the touch sensors. For this project I utilized TTP223B Capacitive Touch Sensors. These sensors initially did not work with the pinball itself as it was unable to detect a capacitance change from the bare pinball touching the sensor. Due to this I was forced to wrap the sensor in a conductive tape which in this case was aluminum foil tape which allowed each hit to register with the sensor. 

![image](https://github.com/MOconnorUS/ece484_pinball/blob/main/assets/images/touchSchem.PNG)

## Ultrasonic Sensor
The following schematic displays how the ultrasonic sensor should be connected with the Arduino. The ultrasonic sensors used were standard arduino ultrasonic sensors. Initially, as will be shown in the demo video, there were 2 ultrasonic sensors. One would add points to the player's score while the other would end the game if the distance was interrupted. However, it turned out installing the ultrasonic sensor to end the game was not feasable and therefore it was removed from the system.

![image](https://github.com/MOconnorUS/ece484_pinball/blob/main/assets/images/ultrasonicSchem.PNG)

## LCD
The following schematic displays how to connect the LCD display with the I2C LCD Module and the Arduino itself. The I2C Module acted as a built in potentiometer regulating the brightness and clarity of the LCD. The LCD was used to display the scoring information of the player throughout the game as well as once the game ends showing final score. 

![image](https://github.com/MOconnorUS/ece484_pinball/blob/main/assets/images/lcdSchem.PNG)

## Push Button
The following schematic displays how to connect the push button to the arduino to control the LCD display.

![image](https://github.com/MOconnorUS/ece484_pinball/blob/main/assets/images/buttonSchem.PNG)

---
# Demo
Below are two different demonstrations showing off the scoring system. The first is a demonstration video of the scoring system alone. The second is a demonstration of the entire pinball machine showcasing the scoring functionality.

1. First [Demo](https://youtube.com/shorts/fmFc8Tlk6vU)

2. Second [Demo](https://drive.google.com/file/d/1cF1sdBLVhFXMagroLhXCq_8tM8q-35sa/view?usp=drive_link)