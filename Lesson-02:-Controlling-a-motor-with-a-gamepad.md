# Lesson 02: Controlling a motor with a gamepad

There are two more instance objects which represent the two gamepads: `gamepad1` and `gamepad2`.

These gamepads each have many buttons which you can access as properties. This simulator currently supports only `a, b, x, or y` buttons and possibly joysticks in the future.

Ex:
```java
if (gamepad1.a) { // if the a button of the gamepad1 is pressed, then
     motor.setPower(1); // set the power of the motor to full speed forwards
} else { // otherwise
     motor.setPower(0); // set the power of the motor to stop.
}
```

To use the gamepad with the simulator, look in the `SettingsManager` class in the `Teamcode` folder to change the keybindings. The defaults for gamepad1 are the letters they represent: `a: "a", b: "b", x: "x", y: "y"`.

### Project: 
Use the motor created in the [last lesson](Lesson-01%3A-Creating-and-moving-a-motor), and make it move forwards when the x button on the first gamepad is pressed, and backwards when the x button is not pressed.