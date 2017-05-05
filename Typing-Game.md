**See Demo Video [0:26]**  

**Description:** The typing game utilizes all of the hardware resources of the project. The game itself written in pygame. It utilizes a dictionary from https://github.com/first20hours/google-10000-english condensed down to words six letters or less. This is due to the size limitations of the LED Matrix.

**Code:** **All code written by us.**
* keyboard_typing.py
* typing.py
* locationservices.py
* wordcontroller.py
* input_triggered_matrix.py

**Implementation:** The implementation is quite straight forward. The dictionary is read in and the new line character "\n" is stripped off.

     #Opens a text file for reading
     #Words from text file are 6-letter words filtered from 
     #https://github.com/first20hours/google-10000-english/blob/master/google-10000-english-no-swears.txt
     my_file = open('words.txt', "r")
     words = my_file.read().splitlines() # fixes \n character for testing
     my_file.close()
     start_time = time.time()

Then every second or so "getWord()" is called, and a word is randomly chosen from the list of words. The stipulations are that the word that is selected is not currently on the screen already. This prevents issues of having multiple copies of the same word messing up the rest of the game. 

    for event in pygame.event.get():
        if event.type == KEYDOWN:
            if event.key == K_BACKSPACE:
            .
            .
            .

Now on the issue of user input. Pygame tracks events that take place during the game. One of those events is a key press. Each key is actually just a number that represents a key. For that reason a comparison must be done in order to see which key is pressed. Since this typing game focuses on just letters, that's all we need to detect from the keyboard. From here the characters are sent to a method for processing. It is in this method, "addToWord" that the information is sent to the LED Matrix. The Python to LED matrix library that we built has a method that takes a string and prints it to the screen. 

     matrix.main(typed_word, score)

Once the word is typed the user can press the spacebar. This checks to see if the typed word matches any of the words currently on the screen. If it is correct the user is awarded 10 points for every letter in the correctly typed word. If the word was typed incorrectly, the user gets nothing, and the word does not disappear. Regardless of what happens the user input is reset to "". From here you can play the game indefinitely, as long as you don't lose all three of your lives.