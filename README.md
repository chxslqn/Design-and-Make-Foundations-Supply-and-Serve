# Design-and-Make-Foundations-Supply-and-Serve
Code used for electronic component of food pantry automation system, paired with an Arduino chip.

This project was for a freshman engineering class. Our team decided to make an assembly line-esque model aimed to help alleviate strain on food pantries when there aren't enough volunteers.
My role was in the electronics component so the read me will only be focused on the electronics used.

- This device can be reproduced on a larger scale with more dispensers easily.
- Easy to assemble with basic pieces.

Tools used:
  - Arduino nano esp-32 microcontroller (MicroPython)
  - Breadboard
  - Break-beam sensors

When designing the structure of the code, I decided to start with making the "basic" code to test each component (linear actuator, stepper motor, and break-beam sensors) and testing each component with the code. Using those blocks of code, I compiled them together using Claude to make one full system. This was easier because I knew each piece already worked, and it was just a matter of compiling three simple systems into one complex system. 
