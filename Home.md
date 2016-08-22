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

All leds should be connected to pins via resistor to limit current.
To calculate a resistor value Ohm law could be used. Let's say we have a led and it can handle 20 mA current. Then:

* by the Ohm law `V = I * R`
* that means `R = V / I`
* `3.5 / (20 / 1000) = 175 ohm`

It is not nessesary to use a resistor with the exact value. But the value should not be lower then calculated value because the lifetime of led will be reduced. And the value shold not be much higher because the led will be glowing dimmer.

Also mind the polarity. Ground pins of the WeMos controller should be connected to the leds minus (cathode), and pins D1, D6 and D7 to the leds plus (anode).

Most probably the way of connecting stepper motor driver board will be very straightforward. If not check the information about your driver in the internet. 

1. It should have 4 input pins - this inputs should be connected to the pins D2, D4, D3, D5 of WeMos D1. 
1. It should have 2 DC power supply inputs
1. It should have 4 output contacts to be connected to the stepper motor.

After everything wired together you need to install a software to WeMos D1 board. 

1. To do that Platformio should be installed to your computer. Install Platformio from the official cite. You will find the installation manual there. 
1. Download the source coude for Timelapse project from this repository and unpack it somewhere.
1. Enable WiFi spot on your mobile phone.
1. Open the file timelapse.ino in your favorite code editor and find these two lines of code:
`const char *SSID     = "phone_wifi_spot_name";`
`const char *PASSWORD = "wifi_password";`
Change the values to the name and password of your WiFi spot.
1. Connect WeMos D1 to your computer using USB cable.
1. Run command prompt and navigate to the folder with the source code. In the command line type: 
`platformio run --target upload` 
1. If everything went ok you should be able to see that the led which is connected to D6 starts gloing. That mean that the power is on and the software is working. 
1. Then the led connected to D1 shold start glowing. If so WeMos D1 is successfully connected to your phones spot. 
1. Now to control your devide from your phone you shold find out the IP address of your device. Open the WiFi spot settings on your phone and look for the IP address of the device that is connected to it.
1. Open a web browser on your phone and type in the IP address you just found into the URL string.
1. You should see the control page
![The control page screenshot](https://github.com/carbone-kid/Timelapse_Project/blob/gh-pages/Screenshot_2016-08-22-08-34-28_small.png)
1. Now you can controll the device from your phone.

