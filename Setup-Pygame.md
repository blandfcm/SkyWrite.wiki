## Setup Pygame:

**Step 1:** If your Raspberry Pi does not have built in Wifi, connect an ethernet cable to it. Then open a terminal and type the following command to install pygame utilizing python 2:

    sudo apt-get install python-pygame

or the following command to install pygame utilizing python 3:
    
    sudo apt-get install python3-pygame

For this particular project, all the code is written in python 2. 

**Step 2:** After saying yes to anything that might be prompted by the download, it is time to check to make sure everything is working properly. Try running this:

    python -m pygame.examples.aliens

If everything is working a game should open up. The controls are arrow keys to move, and spacebar to shoot. Now you are ready to move on to the next installation step.