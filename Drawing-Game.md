**See Demo Video [1:40]**

![Drawing_Game](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/drawing_game.png)

### **Description**
A fun, simple drawing game in which the user selects, moves, and edits shapes on the LED matrix. The game utilizes our LED matrix library in conjunction with a state machine to handle logic flow from user input. I made this game in order to showcase the functionality of our LED matrix library, as well as provide a platform on which developers can test their own code from within the library.

### **How It Works**
The three main components of this game is the LED matrix library, the game code, and a class used to display to the LED matrix. Since I have already described the matrix library, I will go straight into the game code and describe how it works.

## **Display Objects**
There are three main ```display_object``` in the game code: 
```canvas``` - base canvas object, imagine you are actually painting on a canvas: once you "draw" to the canvas then it's permanent. So you can only place things on it or clear the whole canvas.
```layer``` - exact copy of the canvas but with the currently edited shape overlayed onto it. Allows user to know what the canvas would look like with the shape placed on it.
```shape``` - holds information of the shape which will be edited and placed onto the canvas.

## **Game Code - LED Matrix Intermediary**
I wanted to separate the game code from the hardware communication code in order to highlight the base functionality of the game code. The reason for this was to create a more modular program so it would be easier to read and navigate without confusing LED matrix commands with game logic. This intermediary program is ```drawing_app_matrix.py``` which defines a ```drawing_app_matrix``` class that transfers the Pix generated from the game code and draws it to the LED matrix object. This functionality comes from its ```main``` method:
```
    def main(self, arg1, arg2):
        self.matrix.Clear()

        #   INPUT
        pix = arg1
        rainbow = arg2
        #   end INPUT
        
        #print_to_matrix_default(canvas_pix)
        if rainbow:
            for x in range(0,32):
               for y in range(0,32):
                    if pix[x][y] == 1:
                     self.matrix.SetPixel(x,y,randint(0,255), randint(0,255), randint(0,255))
        else:
            for x in range(0,32):
                for y in range(0,32):
                    if pix[x][y] == 1:
                        self.matrix.SetPixel(x,y,255,0,0)
```
Another method within this class is ```clear_matrix()``` which calls the matrix object's built-in ```Clear()``` method.

## **State Machine**
The purpose of the state machine is to organize the phases (or states) of the game into digestible segments of code, and navigate amongst the states based on the user's input. I used a state machine template from [this](http://python-3-patterns-idioms-test.readthedocs.io/en/latest/StateMachine.html) website to create the foundation for my state machine.
```
# StateMachine/StateMachine.py
# Takes a list of Inputs to move from State to
# State using a template method.

class StateMachine:
    def __init__(self, initialState):
        self.currentState = initialState
        self.currentState.run()
    # Template method:
    def runAll(self, inputs):
        for i in inputs:
            print(i)
            self.currentState = self.currentState.next(i)
            self.currentState.run()

    # run specific state
    def runThis(self, input):
        self.currentState = self.currentState.next(input)
        self.currentState.run()

    def do(self):
        while self.currentState.__str__() != 'end_program':
            self.currentState = self.currentState.next(input)
            self.currentState.run()
```
```
# StateMachine/State.py
# A State has an operation, and can be moved
# into the next State given an Input:

class State:
    def __init__(self,name):
        self.name = name
    def __str__(self):
        return self.name
    def run(self):
        assert 0, "run not implemented"
    def next(self, input):
        assert 0, "next not implemented"
```

Below is a flow diagram of the state machine, with the user input being indicated by purple text:

![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/DrawingGame-StateMachine.jpg)

## **States**

**Start** - 
Provides a buffer between running the program and the actual start of the game.

**Select** - 
Resets the ```shape``` variables and prompts the user in selecting a new shape.

**Create** - 
Initializes ```layer``` environment to include the newly selected shape onto ```canvas```.

**Edit** - 
Updates the ```layer``` with the current state of ```shape``` overlayed onto ```canvas```.

**Move Up** - 
Decrements ```shape``` y coordinate ```shape.y``` to move the shape up on the matrix

**Move Down** - 
Increments ```shape``` y coordinate ```shape.y``` to move the shape down on the matrix

**Move Left** - 
Decrements ```shape``` x coordinate ```shape.x``` to move the shape left on the matrix

**Move Up** - 
Increments ```shape``` x coordinate ```shape.x``` to move the shape right on the matrix

**Rotate** - 
Changes ```shape``` Pix ```shape.pix``` based on it's current orientation ```shape.orientation```

**Place** - 
Places ```shape``` onto ```canvas``` by overlaying ```shape.pix``` onto ```canvas.pix``` at (x, y) coordinates ```(shape.x, shape.y)```

**Delete** - 
"Deletes" ```shape``` by jumping to **Select** state without placing ```shape``` to ```canvas``` (i.e. Doesn't save ```shape```)

**Clear Canvas** - 
Clears ```canvas``` by calling ```canvas.clear()``` and ```matrix.clear_matrix()```

**End Program** - 
Quits program

