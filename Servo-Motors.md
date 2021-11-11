# Using Servo Motors

This module will explain how to interface and control DC Motors with Arduino

## Servo Motors

Servo motors are similar to DC motors except they are built to turn more precisely. They com in 2 types we will see: 180 degree and continuous. As the name implies 180 degree servo motors only spin 180 degrees, or half, of the full rotation. Continuous servo motors do not have this restriction and can spin freely. Servos have 3 terminals instead of 2, they have the same `GND` and `V` terminals like the DC motor but also have a PWM signal pin to control them. PWM is covered in more detail in the DC Motor module. 

<img src="https://github.com/sameerkhan7/Penn-State-Robotics-Club/blob/master/resources/Servo%20Motor.jfif" width="400" height="280">

## Coding Servos

Before coding you will have to install a new library called **Servo**

* Go to `Sketch` > `Include Library` > `Manage Libraries..`
* Search for **Servo**, install one below

<img src="https://github.com/sameerkhan7/Penn-State-Robotics-Club/blob/master/resources/Servo%20library.png">

Now you are ready to control some servo motors with Arduino
### Circuit

<img src="https://github.com/sameerkhan7/Penn-State-Robotics-Club/blob/master/resources/Servo%20circuit.png" width="600" height="280">

### Code
```c
// Include the Servo library 
#include <Servo.h> 
// Declare the Servo pin 
int servoPin = 3; 
// Create a servo object 
Servo Servo1; 
void setup() {  
   Servo1.attach(servoPin); // We need to attach the servo to the used pin number 
}
void loop(){ 
   // Make servo go to 0 degrees 
   Servo1.write(0); 
   delay(2000); 
   // Make servo go to 90 degrees 
   Servo1.write(90); 
   delay(2000); 
   // Make servo go to 180 degrees 
   //Servo1.write(179); 
   //delay(2000);
}
```

