![Full setup](http://i161.photobucket.com/albums/t240/gammaf88/IMG_1465_zpsvrfkefdf.jpg)
This guide is intended to give a general overview of what the code is doing.

# Camera_Code
## main.c
    #define F_CPU 16000000UL
The frequency of the Arduino Uno's microprocessor.

    //#define useVga
    //#define useQvga
    #define use Qqvga
These determine which of the three qualities is being used. The two not being used MUST be commented out for the remaining one to work.

    enum states
    int stateSM, nState
Assigns integers to a list of the states for the state machine, and creates global state and next-state variables.  Personal code.

    static void captureImg()
The function that actually takes a picture, and needs run every time an image is taken. Works in a similar manner but with some changes depending on which quality is being used.

    int setup()
Code that only needs run once at the beginning of the program, not every time an image is captured.  The Color Space determines how the data is interpreted and stored.  Bayer RGB means the space is defined by assigning a value corresponding to the intensities of red, blue, and green light.  Each pixel is divided up into 2 green, 1 red, and 1 blue (due to human perception being more reliant on greener wavelengths of light).  YUV 422 means the space is defined by a luminance (think the overall brightness) and 2 chrominance values.  The chief advantage of this format is that the luminance contains a vast majority of the information, and is a black and white version of the image.  The chrominance values can therefore contain many errors without producing a noticeable effect on the image, making it much easier to compress. 422 refers to how it uses 4 bytes for 2 pixels.  This image provides a decent explanation of how each of these values are added up to produce the image, with varying error based on the number of bytes allotted.

![Explaining YUV](http://broadcastidea.com/wp-content/uploads/2016/01/Chroma-Sub-Sampling-Ratio_1.jpg)

I broke up the original code into setup() and captureImg() functions to work with the state machine I chose to use.

    int buttonHigh()
A function for checking if the button has been pressed.  Personal code.

    void tickSM()
Contains 2 swich/cases.  The first determines the action to be taken based on the current state.  This is done first, as the main() method sets the initial state before the first tick of the state machine.  The transitions are described in the second switch/case.  The states work as follows:  "initial" is the starting state, and runs setup() once before moving to waitRise.  "waitRise" moves to taking a picture if the button has been pressed, and transitions back to itself otherwise.  "takePic" captures the image based on the resolution being used, and moves to "savePic", a currently state that will be used to save the image to the MicroSD, but currently only moves to waitFall.  "waitFall" checks to see if the user has yet to stop pressing the button.  If the button is still being held down, it waits, otherwise it moves to waitRise so the user can take another picture.  This state prevents multiple pictures from being taken unintentionally with a single press of the button.  The last line moves the state machine to the next state.  Personal code.
    main()
Sets the first state and ticks the state machine continuously.

## ov7670.c
Sets the many register values within the OV7670 that are needed for normal operation, and to use some of its features, like auto white-correction.  It also contains several methods for initializing the camera and using it.

## Makefile
Contains code necessary to compile the program.  The ones you will need are as follows:

    make clean

Cleans up, removing all output files from previous compilations.

    make hex

Compiles the code into the hex file that will be uploaded to the Arduino.

    make writeflash

Uploads the code to the Arduino.

# Frame_Grabber
## main.c
Code run on a personal computer connected to the Arduino to get the captured image from the Arduino and display it as a JPEG in a separate window.

## build
Compiles the code and produces the output file "grab".

## vga/qvga/qqvga
Scripts for capturing the image, depending on which quality you are using.  It runs ./grab in the command line and gives it the necessary arguments (To explain what they mean, I will be using qqvga as an example)

    160 120
The horizontal and vertical dimensions of the image.  Should only be one of three possible sets of values depending on your resolution.

    yuv422
The color space of the image.  yuv422 works, and while rgb565, jpeg, and raw should be available options, the code written for them by ComputerNerd is buggy and should not be used.

    1000000
Baud rate for the communication.  This is the only value that works, and should not be changed.

    /dev/ttyACM0
The port the image is coming from.  Instructions for changing this as necessary are given in README.txt under the master branch.