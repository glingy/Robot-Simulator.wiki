# Lesson 4: Multiple motors

Just as you have been working with one motor, you can initialize multiple motors. Simply add the lines for another motor in the exact same way, with a different name on the Robot Controller.

Ex:
```java
DcMotor mainMotor;
DcMotor secondaryMotor;

@Override
public void init() {
     mainMotor = hardwareMap.dcMotor.get("Main Motor");
     secondaryMotor = hardwareMap.dcMotor.get("Secondary Motor");
}
...
```

### Project:
Create two motors, one named "Main Motor", and one named "Other Motor". Make the Main Motor run forwards when the a button on gamepad 1 is pressed, and stop otherwise. Make the secondary motor run forwards when the b button on gamepad 1 is pressed, and also stop otherwise.