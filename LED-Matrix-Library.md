Main concepts:
Before getting into the functionality of the library, we need to go over a few basic concepts and terminology used throughout the code and it's explanation.

**Display Object**
```
display_object.py
```
This class is used to define an object being displayed on the LED matrix. Display objects are defined by the following declaration:
```
    def __init__(self, x, y, w, h):
        # (x,y) coordinates relative to the LED matrix
        self.x = x
        self.y = y
        # width and height of the pix matrix
        self.w = w
        self.h = h
        # 2D matrix that defines which pixels are on "1" or off "0"
        self.pix = numpy.zeros((w,h))
        # geometric length of the shape/object
        self.length = -1
        # orientation (vertical, diagonal, horizontal, etc.)
        self.orientation = 0
        # shape is filled "1" or just an outline "0"
        self.fill = -1
        # "Flat" color meaning either red [0]  green [1]  or blue [2]
        self.color_flat = 1
        # 32 x 32 x 3 color matrix
        self.color_rgb = numpy.zeros((self.h,self.w,3))
        # what kind of shape/thing this display object is
        self.id = -1
```
**Pix**

Pix is a term used to describe which LED's are on "1" or off "0" in the display object's area. The pix variable is a 2D matrix of 0's and 1's, an example of it's functionality is shown below:
```
1 0 1 0 1
1 0 1 0 1
1 1 1 0 1
1 0 1 0 1
1 0 1 0 1
```
Would be displayed as: 
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/pix_example.png)
**Clearing Pix**

The ```display_object``` class has a ```clear()``` method which simply sets the object's pix to 0, effectively "clearing" or turning off the LEDs.
```
    def clear(self):
        self.pix[:][:] = 0
```
**Resetting Display Object Information**

The ```display_object``` class also has a method which resets all the variables used to identify and distinguish the object's characteristics.
```
    def reset_info(self):
        self.length = -1
        self.orientation = 0
        self.fill = -1
        self.color = 0
        self.id = -1
```
This method was utilized in the Drawing Game for placing shapes since the next shape could have different characteristics from the last.

*This library uses a pre-existing library called ```numpy``` which is a very useful tool I utilized for initializing the Pix 2D matrices.*

The Library's main functionality stems from three main modules:
1.
```
locationservices.py
```
This module handles the placement of display objects on the LED matrix. The two main methods are:
```
overlayAt(x, y, overlay, underlay, stamp)
displayAt(x, y, disp)
```
```displayAt``` is used for placing only one display object's Pix on a blank LED matrix at the specified (x, y) coordinates. So it's usability is fairly limited beyond prototyping new designs and testing new library implementations.
**Code**
```

```
The most essential part of the library is the ```overlayAt``` function, which takes two display object's Pix and displays one of them (```overlay```) on top of the other (```underlay```) at the specified (x, y) coordinates relative to the ```underlay```. The ```stamp``` parameter specifies the type of overlay the function will perform:

![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/example_overlayAt.png)

```stamp = 1``` would produce:
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/stamp_example_stamped.png)

While ```stamp = 0``` would produce:
![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/stamp_example_not_stamped.png)
**Code**
```
#!/usr/bin/python

import numpy
from matrix_printer import *

def overlayAt(x, y, overlay, underlay, stamp):
    screen = numpy.zeros((len(underlay[0]), len(underlay)))
    dRow = len(overlay)
    dCol = len(overlay[0])
    # checks that (x, y) coordinates are in bounds of LED matrix
    if (x < 0 or x > 31 or y < 0 or y > 31):
        return screen
    # copies underlay -> screen so pix outside of overlay dimensions aren't lost
    for j in range(len(underlay[0])):
        for i in range(len(underlay)):
            screen[i][j] = underlay[i][j]
    if(stamp):
        for j in range(0, dCol):
            for i in range(0, dRow):
                # "on" pix determined by both overlay and underlay
                if overlay[i][j] == 1 or underlay[i+x][j+y] == 1:
                    screen[i+x][j+y] = 1
                else:
                    screen[i+x][j+y] = 0
        return screen
    else:
        for j in range(0, dCol):
            for i in range(0, dRow):
                # "on" pix determined only by overlay
                if overlay[i][j] == 1:
                    screen[i + x][j + y] = 1
                else:
                    screen[i + x][j + y] = 0
        return screen


def displayAt(x, y, disp):
    screen = numpy.zeros((32, 32))
    dRow = len(disp)
    dCol = len(disp[0])
    # checks that (x, y) coordinates are in bounds of LED matrix
    if (x < 0 or x > 31 or y < 0 or y > 31):
         return screen
    # displays disp on screen at (x, y) coordinates
    for j in range(0, dCol):
        for i in range(0, dRow):
            screen[i+x][j+y] = disp[i][j]
    return screen
```

2.
```
wordcontroller.py
```
This module handles the displaying of words, characters, numbers, and special characters to the LED matrix. The ASCII characters in this library are represented as 5x7 matrices of 0's and 1's on the LED matrix. I hardcoded the lowercase and uppercase alphabet, numbers 0-9, and various special characters 5x7 matrices into the separate .txt files below:
```
upper-letters.txt
lower_case.txt
numbers.txt
special_characters.txt
```
*I apologize for the uncoordinated naming scheme, I was very tired and forgot to change it*
```wordcontroller``` functionality can be separated into two fields:
**Asset Management aka "Getting the character Pix"** and **Pix Fetching Methods aka "Give me this thing's Pix"**

3.
```
shapes.py
```



**Other Stuffs**
lower_case.txt
uppercase
numbers
special characters

matrix_printer - prints out Pix matrix, useful for running/debugging/testing code without needing to use the LED matrix. To use it, you'll need to import it ```import matrix_printer``` and just replace any instance where you'd draw to the matrix (i.e. ```matrix.SetPixel(x,y,255,0,0)```) with ```print_to_matrix_default(display_object0.pix)``` and it will print out the 2D matrix of 0's and 1's to the command line/terminal.
**Code**
```
import numpy

def print_to_matrix_default(thing):
    dRow = len(thing)
    dCol = len(thing[0])
    for y in range(0, dCol):
        for x in range(0, dRow):
            print(int(thing[x][y])),
        print('\n')

```