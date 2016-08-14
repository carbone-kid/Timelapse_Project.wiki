# Welcome to the Timelapse Project!

The Timelapse Project is the open source hardware and software project which is made to create dynamic time-lapse videos.

Using this instructions you should be able to make the device yourself. If after reading the instructions something remains unclear please ask, I will be happy to answer or correct this instructions.

To make the device you would need:

1. WeMos D1 or WeMos D1 mini controller
1. A stepper motor driver board
1. A stepper motor
1. A ballhead camera mount
1. A rigid box
1. Tools to make a hole in the box and mount the stepper motor inside the box
1. Wires
1. 2 leds of different colours
1. An infra red led
1. Resistors to limit current which is going through leds
1. If you buy the controller boards without pre soldered pins you would need soldering gun, solder and alcohol (or something else to clean the soldering parts). 

All this stuff could be bought from Chinese web stores and delivered to you by post service.

Basically all you need to do to create a hardware part of the device is to connect pins using wires. In the WeMos board you will find a number of pins. Most of the pins are programmable and have a positive polarity. These are pins which are using in the project:

- D7. - IR led for controlling the camera
- D1. - The led which indicates that the wifi communication was established between the device and the wifi point;
- D6. - The led which indicates that the power is on and the software is working;
- D2, D4, D3, D5. - Pins to controll the stepper motor. This pins should be connected to the stepper motor driver board.

Programmatically these pins can be in 2 states: 1 or 0. Physically that will mean +3.5 volts DC or 0 volts. So to make a led glow we can simply connect the negative led output to the ground pin of the controller board and the positive led output to one of the output pins and set that pin to the state 1 in the program. The led will glow but the high current can damage it. That is why the resistor should be used. It limits current which is going through the led. The stepper motor is controlling the same way but to control stepper motor we need 4 pins. Also we need a stepper driver bord. A stepper motor controller energizes motor coils in specific order with direct or reverse polarity, this is what makes a motor shaft move.