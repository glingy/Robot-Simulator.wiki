# Lesson 03: Controlling a motor based on position

As you have most likely already noticed, there is a field called Current Position in the window for a motor. This shows the motor's current position which is also accessible from the `getCurrentPosition` method of a motor.

To reset the encoder, switch the motor's mode to STOP_AND_RESET_ENCODER, then switch it back to RUN_USING_ENCODER.
These are explained in more depth in [Lesson 05: Motor modes](Lesson-05%3A-Motor-modes).

```java
@Override
public void loop() {
     telemetry.addData("Current Position of the Main Motor", mainMotor.getCurrentPosition());
     telemetry.update();
}
```

### Project:
Turn the motor introduced in [Lesson 01: Creating and moving a motor](Lesson-01%3A-Creating-and-moving-a-motor) forwards until its encoder reaches 100. When the current position reaches 100, reverse the direction of the motor so that it turns until -100. Once it reaches -100, toggle back to forwards and so on, keeping the motor moving in-between the interval of [-100, 100].
     