# More Powerful Stepper Motor Drivers

The standard motor drivers (the chips that that plug directly onto the shield) cannot provide sufficient power to the motors for sustaining the weight of the arm. After all, they are designed for low-torque tasks such as in 3D printers. Therefore, we now use a TB6560 stepper motor driver, depicted below, for powering each motor.

<img src="https://user-images.githubusercontent.com/58394283/236673338-04d3f39e-f6a7-4d00-ad37-23fb52b2c163.jpeg" width="300">

## Connections for the Stepper Motor Drivers
To connect the more powerful stepper motor drivers to the RAMPS shield, we use the following wiring scheme, minus the breadboard (credit to Jesse Weisberg):

<img src="https://user-images.githubusercontent.com/58394283/236673638-7b4dd2a4-2973-4fe2-928b-f12763a2b1d4.png" width="500">

The diagram was designed for a 5 DoF arm (with two paired motors for joint 2), but we have a 6 DoF arm. Therefore, we extend the above diagram with an extra motor using the extender detailed at the bottom of the [Hardware Build Log](https://github.com/OxRAMSociety/RobotArm/wiki/Hardware-build-log "Hardware Build Log").

**Note:** our wiring setup uses different colours to that in the above diagram. The mapping from the diagram to our own schema is:
* Orange -> Blue
* Green -> Red
* Blue -> Yellow
* Black -> Black (no change!)

### Connecting a Stepper Motor Driver to the RAMPS Shield

Connection on RAMPS side:

<img src="https://user-images.githubusercontent.com/58394283/236673805-176e836f-4ee5-45d9-9203-6b6b7e0e1084.jpg" width="400">

Connection on stepper motor driver side:

<img src="https://user-images.githubusercontent.com/58394283/236673816-80b4c385-ceaf-4479-86e2-a26e9d0505f7.jpg" width="400">

Note that, as per the wiring diagram, the three black wires connect up together before connecting to the RAMPS shield. This is done as follows:

<img src="https://user-images.githubusercontent.com/58394283/236673822-a2f31f77-5a9f-4ec5-80dc-2e1197ec0453.jpg" width="400">

### Connecting a Stepper Motor Driver to a Stepper Motor and Power Supply

The connections on the other side of the stepper motor are depicted below. From left to right: Blue, Red, Green, Black, GND, LIVE.

**IT IS VERY IMPORTANT TO GET THE GND AND LIVE WIRES THE RIGHT WAY ROUND, LEST THE ELECTRONICS BE DESTROYED!!**

<img src="https://user-images.githubusercontent.com/58394283/236673837-17895cde-ebd4-44af-8171-8391f9e90a8a.jpg" width="400">

## Connecting the Paired Motors

Joint 2 of the arm requires 2 stepper motors, which carry out the same joint command, but one must be in reverse!

First of all, both stepper motors drivers are connected to the RAMPS shield using a mini breadboard:

<img src="https://user-images.githubusercontent.com/58394283/236673839-57dc586c-3466-4fcc-ac9e-82f2f55ad732.jpg" width="400">

When connecting the stepper motor driver to the stepper motors, we want the commands for one motor to be reversed in direction. Consider the following diagram:

<img src="https://user-images.githubusercontent.com/58394283/236673936-5703af13-1ec6-46e5-8187-64a7a74546fb.png" width="500">

We see that reversing the polarity of **both** coil pairs leads to the motor rotating in the **same** direction, at a 180 degree phase lag. Meanwhile, reversing the polarity of **one** coil pair leads to the motor rotating in the **opposite** direction (which is what we want!). Thus, we must swap **one** pair of wires; we chose the green and black wires.

The connections on the other side of the reversed stepper motor driver are depicted below. From left to right: Blue, Red, Black, Green, GND, LIVE.

<img src="https://user-images.githubusercontent.com/58394283/236673887-67f6a1a1-4296-4503-92e7-f7bee8db8192.jpg" width="400">