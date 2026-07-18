Raspberry Pi Pico W Alternating LED Controller with Speed Button

This project demonstrates a simple flip-flop LED system using a Raspberry Pi Pico W, two LEDs, and a push button. The LEDs are connected to GPIO 15 and GPIO 16 and alternate between ON and OFF states, creating a flashing effect where one LED lights while the other turns off.

A push button connected to GPIO 14 allows the user to change the flashing speed in real time. When the button is not pressed, the LEDs alternate at a normal speed of 500 ms. Pressing the button increases the speed, reducing the interval to 200 ms for a faster alternating effect.

The program uses the millis() function for non-blocking timing instead of delay(), allowing the Pico W to remain responsive while controlling the LEDs. This project is ideal for learning about digital outputs, button inputs, timing control, and state-based programming on the Raspberry Pi Pico W.

Features:

Alternating (flip-flop) LED operation
Push-button speed control
Non-blocking timing using millis()
Responsive and efficient program design
Great beginner project for learning GPIO control and event handling on the Pico W
