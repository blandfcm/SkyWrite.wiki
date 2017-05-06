Software

LED Matrix Libraries:
Adafruit has a simple C++/Python library for controlling the LED Matrix. The library includes multiple example code, and in-depth explanations of how the library works. I will give a brief summary of the key functions I used after the installation steps.

Installation
Update already installed software libraries
```
sudo apt-get update
```
Install software used to compile the code
```
sudo apt-get install python-dev python-imaging
```
Download Matrix library from GitHub
```
wget https://github.com/adafruit/rpi-rgb-led-matrix/archive/master.zip
```
Uncompress library
```
unzip master.zip
```
Once unzipped, change directories into the library
```
cd rpi-rgb-led-matrix-master/
```
Then run the Makefile to compile the library
```
make
```

You can now run the library's demos which will display on the LED Matrix

Using the Python Library
For my project, we used the Python Library. So I will show the general logic and control mechanics of the library I utilized, as well as how to run it.
Imports
```
import time
from rgbmatrix import Adafruit_RGBmatrix
```
Initialize the LED Matrix with the number of rows (32) and matrix chain length (1)
```
matrix = Adafruit_RGBmatrix(32, 1)
```
Set individual LED pixel RGB values
```
matrix.SetPixel(x, y, r, g, b)
```
--> sets pixel at x-y coordinate (x, y) to RGB values (r, g, b)
Clear matrix
```
matrix.Clear()
```
--> Sets all LEDs to off

Running the code
```
sudo python matrix_code.py
```