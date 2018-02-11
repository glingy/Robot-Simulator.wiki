# Lesson 06: Creating a 180˚ servo
Creating a servo is much like creating a DcMotor. Declare the servo instance and set it equal to a call to `hardwareMap`. 

```java
Servo mainServo;

@Override
public void init() {
     mainServo = hardwareMap.servo.get("Main Servo");
}
```

To control a servo, you assign it a position from 0 to 1. 0 is all the way at one of the hard stops, and 1 is as far as it goes in the other direction.

```java
mainServo.setPosition(0.5);
```

That will set the `mainServo` to move to halfway between the two hard stops.

Servos have no control over their speed, and this is the only way to control them.

### Project:
In this project, you will create a servo named "Very Random Servo", and set its position to 0.9 after init, but before the loop begins because servos moving during the init phase of teleop is illegal, then turn to 0.1 during the loop.
