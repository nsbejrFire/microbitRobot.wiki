# Programming Session 04

This session focuses on conditional expressions.  Conditional expressions are expressions that evaluate to `True` or `False` and allow programs to make decisions.  Conditional expressions can be combined with `if`, `if`/`else`, or `if`/`elif`/`else` to control which parts of a program are executed.


# Program Code

All the programming exercises can be found [here](https://github.com/nsbejrFire/microbitRobot/tree/main/session_04):
* First we reviewed the motor control code
  * We looked at the motor control code using functions from [last week](https://github.com/nsbejrFire/microbitRobot/blob/main/session_04/ex01_motor_control_review.py)
  * Then we modified that code to include functions `spinLeft()` and `spinRight()` in [this example](https://github.com/nsbejrFire/microbitRobot/blob/main/session_04/ex02_motor_control_spin.py)
* We tried out combining conditional expressions with control flow 
  * [This example](https://github.com/nsbejrFire/microbitRobot/blob/main/session_04/ex03_button_if_else.py) uses `if`/`else` to check for button A presses
  * Then we use `if`/`elif`/`else` to check for pressing of button A or button B in [this example](https://github.com/nsbejrFire/microbitRobot/blob/main/session_04/ex04_button_if_elif_else.py)
  * [This example](https://github.com/nsbejrFire/microbitRobot/blob/main/session_04/ex05_button_if_elif_else_verbose.py) runs just the same as the previous example, but has some more explicit conditional expression checks
  * By using some even fancier conditional expression checks, [this example](https://github.com/nsbejrFire/microbitRobot/blob/main/session_04/ex06_button_if_elif_else_both.py) can check if both buttons are pressed at the same time
* We used the accelerometer to make some simple "games"
  * We wrote a simple dice program in [this example](https://github.com/nsbejrFire/microbitRobot/blob/main/session_04/ex07_dice_digital.py)
  * We replaced the digital numbers from the above example with graphical dice images in [this example](https://github.com/nsbejrFire/microbitRobot/blob/main/session_04/ex08_dice_graphical.py)
  * [This example](https://github.com/nsbejrFire/microbitRobot/blob/main/session_04/ex09_magic_8_ball.py) makes our Micro:Bit into a Magic 8 Ball
* Finally we learned how to use Infrared Reflectance Sensors to make our robot follow lines in [this example](https://github.com/nsbejrFire/microbitRobot/blob/main/session_04/ex10_line_following.py)

# Challenges for Next Week

* The line following program works, but the robot moves slowly.  Modify the code to see how fast you can make your robot follow the circular path.
  * hint: make your own modified version of `turnLeft()` and `turnRight()` to turn more gradually
* Make your robot follow the circular path **backwards**
  * hint: you'll need to redo the decision logic in the while loop

You can upload a video for your fastest robot line following run and/or your best robot backwards line following. Uploading video will make you eligible to win a special end of season prize!  
* Your username is: First_name.Last_name
* [FlipGrid link for Team 1](https://flipgrid.com/ec3f79ec)
* [FlipGrid link for Team 2](https://flipgrid.com/df0424f2)
* [FlipGrid link for Team 3](https://flipgrid.com/cb3d337a)
* [FlipGrid link for Team 4](https://flipgrid.com/22ae31b0)
* [FlipGrid link for Team 5](https://flipgrid.com/bfdf93eb)
 