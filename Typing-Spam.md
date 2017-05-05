**See Demo Video [0:43]**

**Description:** The is also somewhat of a typing game, just in a different style. This game uses every single button on a keyboard, including the number pad if you have one. Whenever a user presses a key, that character is shot across the screen to the other side. If you just button mash your keyboard then your screen is spammed with characters, hence the name.

**Code:** **All code written by Connor** 
* keyboard.py
* spam.py

**Implementation:**
Keyboard is a sprite in pygame. It contains all of the necessary information about each individual character in the game. When a key is hit a new Keyboard Sprite is created. Every time the game is update the Keyboard Sprite's position is updated. If the position is updated to a point off of the screen, the sprite deletes itself, in order to be efficient with resources.

Spam is the main runner for this game. It can handle all the keyboard input from every key. If you press a key that isn't just one character, for instance, the spacebar. The game will instead print "[Space]" to the screen. 
