# Lesson 08: Creating a continuous rotation servo
A CRServo is a very simple DcMotor that is weak and has no encoder. You can set the power and the direction. That is it.

Declare it as normal:
```java
CRServo crServo;
```
```java
crServo = hardwareMap.crServo.get("<NAME>");
```

### Project:
Create a CRServo and name it "CRServo". Make it move however you want, but it needs to move in some way in the first run through the loop.