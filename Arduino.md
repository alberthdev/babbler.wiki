Introduction
============
On the hardware side, Babbler uses the [Arduino](http://www.arduino.cc/) (and its various derivatives) to interface with both the calculator and the WiFi module. The Arduino is yet another open-source hardware project!

We decided on the Arduino Nano - it has 15 pins going into the board, with plus spacing will take up 17-18 pins on a mini breadboard.

Why Arduino?
============
There's plenty of vocal advocates that say that an Arduino shouldn't be used in a final project! For some cases, this is true - why not just use a barebones AVR or PIC chip? There's some reasons...

Ease of Use
-----------
This project is primarily aimed for students so that they can have some fun with the software/hardware, and learn a lot about it! That said, most students probably won't know how to read a data sheet, or wire up a chip! (Imagine a professional's mistakes at wiring, and now imagine a kid's! So much magical smoke...)

In the end, the big goal of this project is to encourage hand-on learning with software and hardware, and the Arduino platform is a great platform to achieve this. 

Power
-----
Despite looks, this project does need some serious processing power. It need to be able to communicate at a high baud rate with the WiFi module, and it needs to process what is received!

[WIP]