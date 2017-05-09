
# Acknowledgements
## ComputerNerd/Mr_Arduino
Before going into any detail on building and using it, I have to acknowledge ComputerNerd as the source for a vast majority of the code used for this project.  The code he used for the frame grabber may be found at https://github.com/ComputerNerd/simpleFrameGrabber.  I created the qvga and vga script files, the rest remains unmodified.  The camera code is located at https://github.com/ComputerNerd/ov7670-no-ram-arduino-uno.  I changed a significant portion of main.c to change the way the program ran, but the code for interfacing with the camera through the Arduino Uno was his creation.

Additional help may be found on the Arduino forums where many people have asked questions about the code and setup, and Mr_arduino (ComputerNerd) has done an excellent job of responding to a lot of concerns: https://forum.arduino.cc/index.php?topic=159557.0

## mybotic
His guide uses ComputerNerd's camera code, but contains an alternate frame grabber, which I did not end up using, but a detailed list of instructions is available if the frame grabber included in my repository does not work for you.  The pin connection diagram is extremely useful and is what I used the guide for: http://www.instructables.com/id/OV7670-Arduino-Camera-Sensor-Module-Framecapture-T/

# Using This Wiki
Check out the Components page to ensure you have all of the necessary parts.  Hardware describes how to set up all of the connections, and Software describes what the code is doing and how to run it.  Problems covers known issues and incomplete portions of the project.

All links accessed 9 May 2017.