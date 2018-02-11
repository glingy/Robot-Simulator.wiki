# Lesson 09: Controlling a CRServo
This is very straightforward as you have already learned how to do this. The commands are the same as for a normal DcMotor, except it is only in `RUN_WITHOUT_ENCODER` mode and all methods using encoders are not there.

### Project:
Create a DcMotor "motor", Servo "servo", and CRServo "crServo", make the DcMotor run to position until it reaches 1000 encoder ticks. Use it's `DcMotor.isBusy()` function to determine when it reaches its target position, then run the CRServo full speed backwards as the servo runs to 1. Have the servo initialize to 0 in the start function.