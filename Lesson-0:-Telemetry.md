# Lesson 0: Telemetry

Telemetry is used to log information back to the Driver Station phone from the Robot Controller. In this simulator, it shows up in a white text box at the bottom of the window. There are two main functions to add data to the telemetry buffer which is transmitted when `telemetry.update()` is called.

Note: `telemetry` is a predefined property in the programs you will be writing.

* `telemetry.addLine(String string)`: Add a string to the telemetry buffer. Ex: `telemetry.addLine("Hello World!");` logs `Hello World!` to the Driver Station.

* `telemetry.addData(String caption, Object data)`: This adds the string value of the data object (It can be a boolean (true/false), Integer (number), a String, or any other object) with the caption specified. Ex: `telemetry.addData("Hello", 100);` logs `Hello: 100` to the Driver Station.

## Project:
Log `Yay FTC!` to the Driver Station.


Don't forget to also call `telemetry.update();` after setting the text in the buffer.