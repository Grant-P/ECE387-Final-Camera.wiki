# Known Issues
## Image discoloration and distortion
### Description

![Image](http://i161.photobucket.com/albums/t240/gammaf88/Screenshot_20170509_160954_zps83wavvc8.png)

The image is almost entirely or entirely green and/or pink, often with a line of noise down the middle of the display.
### Possible Solutions
This is likely due to a hardware problem like a bad connection or defective camera, as the project does occasionally (unreliably) produce full-color photos during certain times.  The camera I purchased was an inexpensive, low-quality version, and I was limited in my choice of connectors.  Soldering the pins instead of using the male-female-male-female-male connection that I used would limit the possibilities for problematic connections.
## Broken color space/resolution code
### Description
The image displayed will be completely unrecognizable, will show tiled, distorted versions of the image, or will not display at all.
### Possible Solutions
None known.  ComputerNerd is aware of the issues, but has not updated in several months or years.  My own C experience is limited, and my knowledge of image data transfer even more so, so I can offer no solutions.
# For the Future
## Correcting Errors
Based on what I have found online, I am far from the first person to use these components, nor the first to use this code and have problems with it.  As I gain more coding experience, perhaps I can correct the code, or perhaps someone more experience will take an interest in making it work.
## Interfacing the MicroSD
I have used the MicroSD Adaptor in a previous project.  Using a C++ library provided with the Arduino IDE and my own knowledge, I can easily get it connected and working with the Arduino.  Although both the camera and the MicroSD rely on digital pin 11, I can use transistors and another pin to act as a chip select for the camera and the CS pin on the adaptor to switch between them as it moves between the takePic (using the camera) and savePic (using the SD) states.  What I don't know is how to retrieve the data that is currently being sent through the USB connection to my personal computer, and redirect it to the MicroSD.