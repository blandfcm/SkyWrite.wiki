Hardware
Raspberry Pi 2 Model B+

32x32 RGB LED Matrix Panel - 6mm pitch
https://www.adafruit.com/products/1484

Adafruit RGB Matrix HAT + RTC for Raspberry Pi - Mini Kit
https://www.adafruit.com/product/2345
--> note: this HAT is only used for HUB75 type RGB matrices
needs 5V 4A power supply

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



Powering the LED Matrix



Software

adafruit rpi-rgb-led-matrix library


