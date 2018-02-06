# Lesson -1: Java Code Structure
Objects are the main focus of java. 
Objects have methods and parameters, for example there could be an object representing a car which has the properties of its year, wheel size, and vehicle size while it has methods such as drive and turn. To access these methods and parameters, use a period after the name of an instance of the object.
Ex:
`Car myCar = new Car(); // initialize a new car named myCar as a new instance of the car object.`
`myCar.height = 10; //set the height of myCar to 10.`
`myCar.drive(10); //drive ten miles`
Semicolons come at the end of each command, usually at the end of the line.

The double slashes `//` designate a comment to the end of the line that will be ignored by the compiler to make notes in the code. 

`code.run(something); // Everything else after here is ignored`

In that line above, this runs the method run of instance object code with the parameter something. Not all methods have parameters. Ex: `code.run();` will run the run method of code without any parameters.

`{}`: These curly braces enclose a section of code. Alone, they are unnecessary and simply designate sections of code, but they are a main part of method declarations and conditional statements.

```java
int someNumber = 0; // declare an integer named someNumber and set it equal to zero
while (someNumber < 5) { // run code in braces repeatedly while someNumber is less than five
    SomeCode.run(); // Run the run method of SomeCode
    someNumber++;   // Increase someNumber by 1
}
```

# Lesson 0: Telemetry

Telemetry is used to log information back to the Driver Station phone from the Robot Controller. In this simulator, it shows up in a white text box at the bottom of the window. There are two main functions to add data to the telemetry buffer which is transmitted when `telemetry.update()` is called.

Note: `telemetry` is a predefined property in the programs you will be writing.

* `telemetry.addLine(String string)`: Add a string to the telemetry buffer. Ex: `telemetry.addLine("Hello World!");` logs `Hello World!` to the Driver Station.

* `telemetry.addData(String caption, Object data)`: This adds the string value of the data object (It can be a boolean (true/false), Integer (number), a String, or any other object) with the caption specified. Ex: `telemetry.addData("Hello", 100);` logs `Hello: 100` to the Driver Station.

## Project:
Log `Yay FTC!` to the Driver Station.

Don't forget to also call `telemetry.update();` after setting the text in the buffer.