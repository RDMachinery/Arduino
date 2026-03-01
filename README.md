# Nextion Calculator

![Hardware image](calculator-hardware.jpg)


A useful calculator for the Arduino Uno. The calculator is similar in style to the
standard calculator that ships with Windows 10. Note: It does not include the
scientific and programmer functions that the Windows 10 calculator does, but these
functions may be implemented at a later date.
 
The calculator provides a set of 10 functions:
 
* Add, Subtract, Multiply, Divide
* Percentage calculation
* 1/x calculation
* Square root
* Square
* [C]ancel - clears the calculator's memory
* [CE] Clear Entry - Deletes the last entry made into the calculator
 
All calculations are carried out with double precision. Note that because of the Arduino
being as small as it is, the output of decimals is limited to *two* places.
 
This version of the calculator uses a Nextion NX4832T035 3.5" HMI TFT LCD Display
which should be connected to the TX/RX pins of the Arduino. Since all communication
to and from the LCD is done via UART you can upload this sketch to the Arduino and
use the Arduino IDE's serial monitor to interact with it.

## HACKING:
The calculator is built in a classic style with a scanner that gathers sequences of
characters into tokens and a top-down, recursive descent parser that processes the tokens.
Expression evaluation is done with a stack.

## BUGS
There are a few minor bugs. Check the BUGS.txt file for a list.
