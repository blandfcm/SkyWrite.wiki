**See Demo Video [1:40]**

![Drawing_Game](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/drawing_game.png)

### **Description**
A fun, simple drawing game in which the user selects, moves, and edits shapes on the LED matrix. The game utilizes our LED matrix library in conjunction with a state machine to handle logic flow from user input. I made this game in order to showcase the functionality of our LED matrix library, as well as provide a platform on which developers can test their own code from within the library.

### **How It Works**
The three main components of this game is the LED matrix library, the game code, and a class used to display to the LED matrix. Since I have already described the matrix library, I will go straight into the game code's state machine and how it works.

## **State Machine**
The purpose of the state machine is to organize the phases (or states) of the game into digestible segments of code, and navigate amongst the states based on the user's input. Below is a flow diagram of the state machine, with the user input being indicated by purple text:

![](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/DrawingGame-StateMachine.jpg)
