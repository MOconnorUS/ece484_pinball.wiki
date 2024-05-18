# Components
For the circuit you'll need the following compoents:
* 1 Arduino Uno
* 2 12V Solenoids
* 2 Buttons
* 2 IRF520 Mosfet Transistors
* 2 1N4007 Diodes
* 2 10k Ohm Resistors
* 2 1k Ohm Resistors
* Wires

Once you have all of the components you can follow the circuit diagram below to create the circuit. There are two main parts to it: solenoids and buttons. The solenoids are essentially a piston, if they are powered the piston fires and is pushed and then once the signal is gone the spring brings the piston back. These are the main component that moves the paddle in order to hit the ball. The buttons are simply there for player interaction, if the player pushes a button then the corresponding solenoid will fire moving the paddle. A side of caution, if you improperly set up the circuit you run the risk of having 12V enter your Arduino which could damage or fry the microcontroller!

The top circuit is the solenoid which uses a 1k Ohm resistor and the bottom is the button which uses a 10k Ohm resistor. You'll need both of these per solenoid flipper you are making.

![Screenshot 2024-05-17 193342](https://github.com/MOconnorUS/ece484_pinball/assets/94214499/b10a24be-82e9-440b-819f-1d34aa24ceb1)

![button](https://github.com/MOconnorUS/ece484_pinball/assets/94214499/8fc62f9a-69cb-4355-9e7b-46ea631b76d1)

# Flippers
The flippers are made from cardboard and tape, there are three main parts: the paddle (1), the rotation point (2), the solenoid connection point (3). These are outlined in the picture below for a visual. The general concept is the paddle is the part that hits the ball, needs to be a slight slant so the ball and roll and fall into the hole in the middle. The rotation point is where the flipper is attached to the board. And the solenoid connection point is where the solenoid pulls down in order to spin the flipper to hit/launch the ball.

![20240517_104243](https://github.com/MOconnorUS/ece484_pinball/assets/94214499/c18283bd-3f11-498c-81a8-4b40ce3d8327)

# Code
The code is comprised of two parts. The first is a commented out default set of if statements if you were to go for the bare bones button solenoid code. It allows the right button to activate the right solenoid, and the same goes for the left side. The other code is the is the same as the first except it allows for an extra gameplay element which is when you press the buttons 25 times total the controls will inverse. So when you press the right button it will cause the left solenoid to fire, and same for the left button and right solenoid.

The code will be available in the repository with cloning instructions at the bottom. 

# Setup
Once you have the circuit and flippers built and the code ready in your IDE. Simply upload the code to your Arduino (make sure to click on the "Tools" tab and have the correct COM port and Arduino board selected). Then connect the power supplies and fire the solenoids!

# Demo
The final demo unfortunately utilized the flipper that came with the PinBox 3000. These used a lever method with rubberbands that the player push into the Pinball machine to flick the paddles. There were no added systems in this demo due to the solenoids being burnt out before the demo was done. A picture of the circuit is shown(the one not used in the team demo). A video is linked of the circuit just to show it, but again there won't be any movement with the solenoids.

![20240517_101839 (1)](https://github.com/MOconnorUS/ece484_pinball/assets/94214499/bf817bc9-7def-4b3d-9c1e-a94f5b4c97fd)

https://youtube.com/shorts/7UGwvJfNXc8?feature=share