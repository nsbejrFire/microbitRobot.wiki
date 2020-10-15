# Programming Session 02

Welcome back!  In this session, we put together the Maqueen robot.  We learn how to flash Maqueen's red LEDs, use variables to keep track of information, and finally send commands to make Maqueen's wheels spin.

# Program Code
All the programming exercises can be found [here](https://github.com/nsbejrFire/microbitRobot/tree/main/session_02):
* First we reviewed the code from last week to blink an LED on the display as this week's [example 01](https://github.com/nsbejrFire/microbitRobot/blob/main/session_02/ex01_blink_display_led.py)
* We then modified this week's [example 01](https://github.com/nsbejrFire/microbitRobot/blob/main/session_02/ex01_blink_display_led.py) to instead blink Maqueen's left red LED in [example 02](https://github.com/nsbejrFire/microbitRobot/blob/main/session_02/ex02_blink_maqueen_led.py)
* We then modified the code even more to make both of Maqueen's front red LEDs turn on and off like the flashing lights of an emergency vehicle in [example 03](https://github.com/nsbejrFire/microbitRobot/blob/main/session_02/ex03_flashing_lights.py)
* We tried to make a program that would count on the display in [example 04](https://github.com/nsbejrFire/microbitRobot/blob/main/session_02/ex04_counting_hard_way.py), but it only counts as high as we type out individual instructions in the program code
* In [example 05](https://github.com/nsbejrFire/microbitRobot/blob/main/session_02/ex05_counting_with_variables.py), we wrote a program that counts as long as the Micro:Bit is powered up by using a variable (a chunk of the Micro:Bit's memory).
* We finally got Maqueen's wheels spinning in [example 06](https://github.com/nsbejrFire/microbitRobot/blob/main/session_02/ex06_motor_control_hard_way.py).

# Challenges for Next Week
* Write a program that makes your Maqueen robot dance
  * Try to make your robot: move forward, move backward, spin left, spin right
  * Can you turn on or flash the front red LEDs in your robot's dance program?
  * The Maqueen robot has a tiny speaker that allows its Micro:Bit to [play songs](https://microbit-micropython.readthedocs.io/en/v1.0.1/tutorials/music.html).  Can you make Maqueen play its own music and dance to it?
* Write a program to drive around a box on the ground
  * hint: You'll need to figure out how long the robot should drive forward, how long it should turn, then how long it should drive forward, etc...
