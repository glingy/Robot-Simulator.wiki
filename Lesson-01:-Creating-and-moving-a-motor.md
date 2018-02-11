# Lesson 01: Creating and moving a motor

Motors are instances of the DcMotor class. This class has several methods to allow you to move motors how you want. In this lesson, you will learn how to connect to a motor and move it.

To connect to any hardware device, you get it from the hardwareMap instance variable that is also predefined by the OpMode. Any hardware you use must be declared outside of any of the main functions, but within the main class.

Ex:
```java
@TeleOp(name="Lesson 1", group="Lessons")
public class L1 extends OpMode {

    //Declare hardware here. No need to initialize
    DcMotor exampleMotor;

    public L1() {
        super();
        LESSON = 1;
    }

    @Override
    public void init() {
        exampleMotor = hardwareMap.dcmotor.get("<Enter name as entered in the Robot Controller Here>");
             // In this simulator, that name is what will be shown on the GUI.
        exampleMotor.setPower(<Enter power value from -1 (full speed backwards) to 1 (full speed forwards)>);
             // Sets the power level of the motor. 
...
```

### Project:
Your project is to create a motor (the variable name used doesn't matter and won't be checked, but name it something intelligible as above `exampleMotor`), assuming the name entered on the Robot Controller is `Main Motor`, and set the power value to half power in the forward direction when the start button is clicked.