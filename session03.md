# Programming Session 03

This session focuses on user-defined functions.  We use these to make programming the NeoPixels easier, but it also helps simplify how we use motor commands.  We also talk about python lists and `for` loops.

# Program Code

# Challenges for Next Week
* Enhance your Maqueen robot dance program
  * Last week's challenge used the clunky i2c.write() instruction to command the robot's motors.  This week, try to use all the different motor command functions to make dance part of your program easier to read.  Try to use all of these functions: `forward()`, `backward()`, `turnLeft()`, `turnRight()`, and `stop()`
  * Can you use the RGB LEDs in your robot's dance program?
  * The Maqueen robot has a tiny speaker that allows its Micro:Bit to [play songs](https://microbit-micropython.readthedocs.io/en/v1.0.1/tutorials/music.html).  Can you make Maqueen play its own music and dance to it?
* Write a program to drive around a box on the ground
  * hint: use the `forward()`, `turnLeft()`, and `turnRight()` functions. You'll need to figure out how long the robot should drive forward, how long it should turn, then how long it should drive forward, etc...
  * Try to have your robot completely circle the box and stop in roughly the same spot that it started
* Write functions called `spinLeft()` and `spinRight()` that make the robot spin in place at a user specified speed.
  * note the `turnLeft()` and `turnRight()` functions make the robot gradually turn

