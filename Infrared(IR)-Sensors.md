# How to Use Infrared Sensors (IR)

Infrared sensors are devices that use infrared light to detect objects, light, heat and other things that can interact with IR light. The clear LED sends out a pulse of IR light and the black LED receives the light if it rebounds off of a valid target. This differs from ultrasonic sensors because they can sense IR light emitted from light and heat sources as well as differentiate colors based on the amount of IR light absorbed and not received from the target. This can be controlled through the sensitivity potentiometer on the sensor. Less sensitive IR sensors will pick up smaller amounts of light like light bulbs while increased sensitivity will ignore these types of light and only be triggered by larger amounts of IR light. It also has 3 pins, a GND and Power like most devices as well as an output signal pin to send data it reads to the Arduino.


<img src="https://github.com/sameerkhan7/Penn-State-Robotics-Club/blob/master/resources/IR%20sensor.jfif" width="400" height="300" >

<img src="https://github.com/sameerkhan7/Penn-State-Robotics-Club/blob/master/resources/IR%20sensor%20diagram.jpg" style="float: right; width: 30%; margin-right: 1%; margin-bottom: 0.5em;">

Above is the device pin layout as well as an illustration of how the device sends and receives signals.

## Coding IR Sensors

This circuit will use the outputs of an IR sensor to control an LED

### Circuit

<img src="https://github.com/sameerkhan7/Penn-State-Robotics-Club/blob/master/resources/IR%20sensor%20circuit.png" width="700" height="500" >

### Code

```c
int IRSensor = 2; // connect ir sensor to arduino pin 3
int LED = 13; // conect Led to arduino pin 13

void setup() 
{
  pinMode (IRSensor, INPUT); // sensor pin is an input. Sends values to the Arduino
  pinMode (LED, OUTPUT); // Led pin is an output. Arduno outputs values to LED
}

void loop()
{
  int statusSensor = digitalRead (IRSensor); // Creates a variable that will constantly hold the value of IR sensor ( 1 or 0)
  
  if (statusSensor == 1){// Sensor detects something
    digitalWrite(LED, LOW); // LED LOW
  }
  
  else{// Sensor does not detect anything (statusSensor == 0)
    digitalWrite(LED, HIGH); // LED High
  }
}
```