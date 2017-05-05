Hardware
Raspberry Pi 2 Model B+

32x32 RGB LED Matrix Panel - 6mm pitch
https://www.adafruit.com/products/1484

Adafruit RGB Matrix HAT + RTC for Raspberry Pi - Mini Kit
https://www.adafruit.com/product/2345
--> note: this HAT is only used for HUB75 type RGB matrices
needs 5V 4A power supply
What comes with the kit:
-
-2x20 Header pin
-2x8 Header pin
-2x8 data cable
-Power Terminal
-Power cable with 4 pin MOLEX connector

Setting up the Hardware
*Soldering required in HAT assembly*
The RGB Matrix HAT Kit comes with three header pins, this is what they're for and where they are going to be connected on the HAT:
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/HatHeaderConnections1.png)

1. Solder the 2x20 header pins to the HAT
This is how the Raspberry Pi will communicate with the HAT
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/leds_soldered.jpg)
These will be used to connect the HAT to the Raspberry Pi's I/O pins

2. Solder the 2x8 header pins to the HAT
This is the IDC connector, which controls the RGB values of the LED Matrix via the ribbon cable provided in the kit.
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/leds_idcplace.jpg)
This is where the 2x8 header pin will be placed on the HAT
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/leds_idctape.jpg)
Taping the header pin in place will make soldering easier
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/leds_idcsoldered.jpg)
This is what the bottom of the HAT should look like after soldering

3. Solder the Power Terminal to the HAT
This is how the HAT is powered
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/leds_terminalplace.jpg)
This is where the Power Terminal will be placed on the HAT
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/leds_terminaltape.jpg)
Taping the Terminal in place will make soldering easier
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/leds_terminalsoldered.jpg)
This is what the bottom of the HAT should look like after soldering

*No more soldering required after this point*

4. Plug the HAT into the Raspberry Pi
Just place the 2x20 header pin onto the Raspberry Pi's I/O pins
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/RPiAndHATFinalConnection.jpg)

5. Connect power cable to HAT power terminal
Now you need to connect the red & black power cable (provided in the kit) to the HAT's power terminal
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/power_terminal_screw.jpg)
There is a label on the HAT's board which indicates which side of the terminal is ground ("-", black) and VCC ("+", red)
*Pro-Strat: if you don't have a screw driver you can use a small angled wire to tighten the screws on the power terminal*
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/power_terminal_connection.jpg)
Tighten the power cable into place

6. Connect the data cable to the IDC
This connection allows the HAT to control the LED Matrix
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/leds_plugidc.jpg)
Once connected we can move onto the LED Matrix

7. Connecting to the LED Matrix
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/leds_matrixplug.jpg)
The power cable plugs into the back of the LED Matrix, match the red side of the wire to VCC and black to GND.
Connect the IDC cable to the **INPUT** side of the LED Matrix. The board will be labelled for each of these connections.

8. Powering the Pi and HAT
The Pi is powered by a 5V 2.5A micro-usb power supply (should come with the unit)
The Matrix is powered through the HAT which takes a 5V 4A power supply.
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/leds_plugpower.jpg) 
*Note: the LED Matrix draws **a lot** of current, so supplying a smaller current will result in a dimmer output from the LEDs on the matrix*

9. Peripherals needed
You will need a USB mouse and keyboard for using the Pi
An ethernet or USB Wifi-Adapter for installing libraries
HDMI Monitor/Projector and cable for displaying the Pi user interface

That does it for the hardware, now we move onto the software



Software

adafruit rpi-rgb-led-matrix library


