# How to use DC Motors

## How does a Motor Work
Traditional DC motors are the basis of movement for your robot. The are 2 wired electrical components that transform the electrical power given to them into rotational power. DC motors take advantage of the Lorentz force to produce a torque. By manipulating a magnetic field along a permanent magnet, we can continuously generate a Lorentz force that drives our motor. This is the complicated definition but all we have to do is provide voltage and ground to the two terminals given, respectively, to spin the motor. Depending on the voltage and current, the motor can spin faster or slower. Also applying ground and voltage to the terminals can be arranged however you like but switching the power to the pins will spin the motor in the opposite direction, clockwise or counter clockwise.

![DC Motor Diagram](https://github.com/sameerkhan7/Penn-State-Robotics-Club/blob/master/resources/DC-Motor.jpg)

## How to Interface with Motors
We provide power to these motors using motor drivers. The specific motor driver we use is the L298N, a two motor driver that also has the capabilities to output `5V` to power the Arduino. Below is a pin layout of the L298N.

**NOTE: Make sure to connect the 5V pin to the Arduino for code to work properly**

![L298N Module Pinout](https://github.com/sameerkhan7/Penn-State-Robotics-Club/blob/master/resources/L298N-Module-Pinout.jpg)

## Circuit Setup

![Motor Circuit Diagram](https://github.com/sameerkhan7/Penn-State-Robotics-Club/blob/master/resources/L298N%20Motor%20Battery%20Wiring.PNG)

Connections(Refer to L298N Layout for specific pin names):

`ENA` -> `Pin 10`

`IN1` -> `Pin 9`

`IN2` -> `Pin 8`

`IN3` -> `Pin 7`

`IN4` -> `Pin 6`

`ENB` -> `Pin 5`

`OUT1` and `OUT2` -> Motor 1 Terminals

`OUT1` and `OUT2` -> Motor 1 Terminals

`12V` and `GND` -> `+`(Red) and `-`(Black) terminals of the battery respectively

`5V` -> `Vin` of Arduino

**IMPORTANT NOTES**

**UNPLUG THE BATTERY WHEN MAKING CONNECTIONS TO THE MOTOR DRIVER**

**Make sure to connect the 5V pin to the Arduino for code to work properly**

## Code

First lets initialize the motors to their pins

```c
const int MOTOR1_FORWARD = 9; // IN 1
const int MOTOR1_BACKWARD = 8; // IN 2
const int MOTOR1_ENABLE = 10; // ENA
const int MOTOR2_FORWARD = 7; // IN 3
const int MOTOR2_BACKWARD = 6; // IN 4
const int MOTOR2_ENABLE = 5; // ENB
```

Add these lines to setup to enable both of your motors

```c
// Enable both of the motors
digitalWrite(MOTOR1_ENABLE, HIGH);
digitalWrite(MOTOR2_ENABLE, HIGH);
```

Lets create functions for basic movements we would want in our robot, `moveForward` and `stopMoving`. These will be created as functions outside of the setup and loop functions present in a new Arduino code file.

```c
void moveForward(){
  // Setting the forward pin to high and backward to low will make motors rotate forward.         
  digitalWrite(MOTOR1_FORWARD, HIGH);  
  digitalWrite(MOTOR1_BACKWARD, LOW);    

  // Do the same for the right motor
  digitalWrite(MOTOR2_FORWARD, HIGH);
  digitalWrite(MOTOR2_BACKWARD, LOW);
}

void stopMoving(){
  // Setting the forward pin to low and backward to low will make motors atop rotating.         
  digitalWrite(MOTOR1_FORWARD, LOW);  
  digitalWrite(MOTOR1_BACKWARD, LOW);    

  // Do the same for the right motor
  digitalWrite(MOTOR2_FORWARD, LOW);
  digitalWrite(MOTOR2_BACKWARD, LOW);
}
```
In `moveForward`, we set the `MOTOR1_FORWARD` and `MOTOR2_FORWARD` to `HIGH` which is on which powers both motors in their respective forward directions and we set `MOTOR1_BACKWARD` and `MOTOR2_BACKWARD` to `LOW` or off so that they do not have any power going in the backwards direction. in `stopMoving` we set all four parameters to `LOW` so that neither the forward or backward direction gets power so it does not move in any direction. We can easily code a `moveBackwards` function by turning on the backward pins and turning off the forward pins. NOTE: if the do not seem to be moving in thedirection you want them to ex. spinning, then you can switch the motor wires of your `OUT` terminals in the motor driver of the respective motor to fix this.

Lastly, we put these functions in the loop so they run

```c
void loop() {
  // Enable both of the motors
  moveForward();
  delay(3000); // in milliseconds
  stopMoving();
  delay(3000);
}
```
This loop code will move our robot/motors forward for 3 seconds and then stop for 3 seconds and loop this.


### Full Code


```c
const int MOTOR1_FORWARD = 9; // IN 1
const int MOTOR1_BACKWARD = 8; // IN 2
const int MOTOR1_ENABLE = 10; // ENA
const int MOTOR2_FORWARD = 7; // IN 3
const int MOTOR2_BACKWARD = 6; // IN 4
const int MOTOR2_ENABLE = 5; // ENB

void setup() {

  // Enable both of the motors
  digitalWrite(MOTOR1_ENABLE, HIGH);
  digitalWrite(MOTOR2_ENABLE, HIGH);
}

void moveForward(){
  // Setting the forward pin to high and backward to low will make motors rotate forward.         
  digitalWrite(MOTOR1_FORWARD, HIGH);  
  digitalWrite(MOTOR1_BACKWARD, LOW);    

  // Do the same for the right motor
  digitalWrite(MOTOR2_FORWARD, HIGH);
  digitalWrite(MOTOR2_BACKWARD, LOW);
}
void stopMoving(){
  // Setting the forward pin to low and backward to low will make motors atop rotating.         
  digitalWrite(MOTOR1_FORWARD, LOW);  
  digitalWrite(MOTOR1_BACKWARD, LOW);    

  // Do the same for the right motor
  digitalWrite(MOTOR2_FORWARD, LOW);
  digitalWrite(MOTOR2_BACKWARD, LOW);
}

void loop() {
  // Enable both of the motors
  moveForward();
  delay(3000);
  stopMoving();
  delay(3000);
}

```

## Pulse Width Modulation
In the previous example, we have no control over the speed. That is where pulse width modulation or PWM comes in.Instead of varying the voltage connected to our motors we can adjust the speed by turning them on and off really quickly.

![PWM Signal](https://github.com/sameerkhan7/Penn-State-Robotics-Club/blob/master/resources/PWM%20Signal.jfif)

When the signal is in the up position we provide power to the motor and when it's down we turn off the power. The higher the percentage of the duty cycle the longer the signal is in the on state. If the signal is on for longer then so is the motor! We can changed the "width" of the PWM signal to increase or decrease the motor speed. Read more [here](https://www.analogictips.com/pulse-width-modulation-pwm/).

## Applying PWM to our Code
Arduino gives us 256 different PWM values from 0 - 255 that we can use to create varying duty cycles. 0 means completely off and 255 means completely on. 128 would give us a duty cycle of around 50%.

First, **remove** the following lines from setup:

```c
digitalWrite(MOTOR1_ENABLE, HIGH);
digitalWrite(MOTOR2_ENABLE, HIGH);
```

Then add these lines right after we turn the motor on:

```c
// Set the duty cycle to ~78%.
// Aka turn our motor on for 78% of the time
// and off for 22% of the time.
analogWrite(MOTOR1_ENABLE, 200);
analogWrite(MOTOR2_ENABLE, 200);
```

And add these lines right after we turn the motor off:

```c
// Set the duty cycle to 0%.
// Technically this is uneccessary to cut motor power
// since we already set the forward and backward pins to LOW.
analogWrite(MOTOR1_ENABLE, 0);
analogWrite(MOTOR2_ENABLE, 0);
```
### Full Code

```c
// Initialize all motor driver pins
  const int MOTOR1_FORWARD = 9; // IN 1
  const int MOTOR1_BACKWARD = 8; // IN 2
  const int MOTOR1_ENABLE = 10; // ENA
  const int MOTOR2_FORWARD = 7; // IN 3
  const int MOTOR2_BACKWARD = 6; // IN 4
  const int MOTOR2_ENABLE = 5; // ENB

void setup() {
  
}

void moveForward(int pwm){
  analogWrite(MOTOR1_ENABLE, pwm);
  analogWrite(MOTOR2_ENABLE, pwm);
  
  // Setting the forward pin to high and backward to low will make motors rotate forward.         
  digitalWrite(MOTOR1_FORWARD, HIGH);  
  digitalWrite(MOTOR1_BACKWARD, LOW);    

  // Do the same for the right motor
  digitalWrite(MOTOR2_FORWARD, HIGH);
  digitalWrite(MOTOR2_BACKWARD, LOW);
}
void stopMoving(){

  analogWrite(MOTOR1_ENABLE, 0);
  analogWrite(MOTOR2_ENABLE, 0);
  //analogWrite(MOTOR1_ENABLE, 255);
  //analogWrite(MOTOR2_ENABLE, 255);
  
  // Setting the forward pin to low and backward to low will make motors atop rotating.         
  digitalWrite(MOTOR1_FORWARD, LOW);  
  digitalWrite(MOTOR1_BACKWARD, LOW);    

  // Do the same for the right motor
  digitalWrite(MOTOR2_FORWARD, LOW);
  digitalWrite(MOTOR2_BACKWARD, LOW);
}

void loop() {
  // Enable both of the motors
  moveForward(200);
  delay(3000);
  stopMoving();
  delay(3000);
}
```

With a value of `200` for `pwm` the motors should be running slower than full power, around 80% of their maximum speed. Try out other values to get a feel for it!

### Improving the Braking Distance

You might observe that the robot moves quite a bit when we turn the motors off. This is because the momentum of the robot keeps it moving even when the power is off. In order to apply some braking force we can leave the enable pins on.

Change the `analogWrite` lines when we turn the motors off to this:

```c
// Leave the enable pin HIGH to create a braking force
analogWrite(MOTOR1_ENABLE, 255);
analogWrite(MOTOR2_ENABLE, 255);
```

By leaving the `ENA` and `ENB` pins `HIGH` while the forward and backward pins are `LOW` we effectively apply a large load to the motors. The topic of how this works is complicated and so I've left the read for the curious. Basically think of this like regenerative braking on a Tesla.

Try to compare the braking distance between the old code and the new code! See if you can find a noticeable difference or not.