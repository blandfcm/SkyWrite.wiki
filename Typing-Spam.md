**See Demo Video [0:43]**

![Typing_Spam](https://github.com/blandfcm/SkyWrite/blob/master/Wiki_Images/typing_spam.png)

**Description:** The is also somewhat of a typing game, just in a different style. This game uses every single button on a keyboard, including the number pad if you have one. Whenever a user presses a key, that character is shot across the screen to the other side. If you just button mash your keyboard then your screen is spammed with characters, hence the name.

**Code:** **All code written by Connor** 
* keyboard.py
* spam.py

**Implementation:**
Keyboard is a sprite in pygame. It contains all of the necessary information about each individual character in the game. When a key is hit a new Keyboard Sprite is created. Every time the game is update the Keyboard Sprite's position is updated. If the position is updated to a point off of the screen, the sprite deletes itself, in order to be efficient with resources.

Spam is the main runner for this game. It can handle all the keyboard input from every key. If you press a key that isn't just one character, for instance, the spacebar. The game will instead print "[Space]" to the screen. Here is some example code that looks for what key is pressed down by looking through the event list that is generated in Pygame.

     if event.type == KEYDOWN:
            if   event.key == K_0:
                l = KeyboardSprite('0', 11)
            elif event.key == K_1:
                l = KeyboardSprite('1', 2)
            elif event.key == K_2:

Pygame has built-in interrupts that know what key is pressed, however, they are stored as integer values. This means that to know what the event was in the event list you must loop through all events and test to see if the key that was pressed has the same value as the enumerated type.