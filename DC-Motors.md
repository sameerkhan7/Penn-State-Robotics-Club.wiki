# Introduction to Basics of Creating a Circuit

## How to Power Your Circuit
Voltage and current are your sources of power for making electric components function. Proper voltage and current control are essential to power your robot properly and to make your motors, sensors, LEDs, and other components operate. We do not go to in depth into how voltage and current come to be but if you would like more information, you can find some [here](https://www.allaboutcircuits.com/textbook/direct-current/chpt-1/voltage-current/).

The voltages you will be working with will come primarily from the external battery for the robot and the output voltages from the Arduino board. The external battery will usually reside in the 7-12V range while the Arduino Uno has an output for 3.3V and 5V as well as an input for 5V if you are powering it externally. Also the logic values output by the Arduino will come in the form of voltage readings between 0V(Off) to 5V(On) for digital and values in between 0-5V if using analog pins. We will be mostly using the 3.3V and 5V outputs for our smaller electronics like LEDs and the external battery power for our more powerful components like our larger DC Motors. Ground and VCC(a positive voltage) are necessary for almost all components and they will allow you to complete a circuit and give the current a place to run to and from. More details will be provided below.

## Components and Tools You Need to Know
Here we will list the most commonly used electrical components and tools we use when making our robots.
### Breadboard-
This is the easiest way to arrange the components and manage the connections you use on your robot.
![Breadboard Diagram](https://github.com/sameerkhan7/Penn-State-Robotics-Club/blob/master/resources/Breadboard%20Diagram.jpg)

In the image above you can see that the buses on the top and bottom row are all electrically connected in rows while the inner buses are connected in columns with the exceptions of some breaks. This means that any kind of signal or voltage sent into one bus of a connected row or column will be received and accessible by all the other buses in the same row or column. This is especially important when needing to organize LEDs, sensors and specific voltages that need to be distributed. The top and bottom rows are usually reserved for ground and VCC, the two main voltages need to power a component.
 
* Ground will usually be denoted as a `-` or `GND` and is given the color black
* Voltage will usually be denoted as a `+`, `V`, `VCC` and many others and is given the color red

Breadboard Example:

![Breadboard Example](https://github.com/sameerkhan7/Penn-State-Robotics-Club/blob/master/resources/basic-LED-circuit.jpg)

In this example you can see the battery sending its red voltage wire to the `+` buses and the black ground wire going to the `-` buses. You can also see the LED and resistor connected in some connected buses and carrying current between them. **Rule of thumb**- you usually do not want to put two pins of a component in the same bus as that will short them, this is especially true for LEDs and two pin items.

### LED-
These are one of the most basic circuit components. They produce light when sufficient power is given to its pins.

![LED Diagram](https://github.com/sameerkhan7/Penn-State-Robotics-Club/blob/master/resources/LED_Polarity_Diagram.png)

To wire up an LED, the longer `+` pin will be connected to your voltage source and the smaller `-` pin. Another component commonly used with LEDs are resistors. Since small LEDs are sensitive devices, the amount of voltage and current should not exceed its specified limits. Resistors have the ability to limit the current in the circuit and make them ideal for regulating LEDs. You will have to connect them in series to achieve this. This circuit can be seen in the breadboard example. A resistor of 220 ohms or more is usually enough for our uses.

This concludes the very basics. In further modules you will investigate more crucial electrical devices.

## Practice - LED Train

Build the circuit and test out the code to get a better understanding of the concepts mentioned above.

### Code:

```c
int RED_LED_PIN = 13;
int ORANGE_LED_PIN = 12;
int YELLOW_LED_PIN = 11;
int GREEN_LED_PIN = 10;
int WHITE_LED_PIN = 9;

void flickerFunction(int pin, int delayValue)// creates function called flickerFunction
{
  if(digitalRead(pin) == 1)// if value of pin(LED_PIN) is on
  {
    digitalWrite(pin, LOW); // Turn off LED
  	delay(delayValue); // Wait for (delayValue) millisecond(s)
  }
  else // if value of pin is off
  {
    digitalWrite(pin, HIGH); // Turn on LED
  	delay(delayValue); // Wait for (delayValue) millisecond(s)
  }
}

void setup()
{
  pinMode(RED_LED_PIN, OUTPUT);// Initalizes RED_LED_PIN to output values
  pinMode(ORANGE_LED_PIN, OUTPUT);// Initalizes ORANGE_LED_PIN to output values
  pinMode(YELLOW_LED_PIN, OUTPUT);// Initalizes YELLOW_LED_PIN to output values
  pinMode(GREEN_LED_PIN, OUTPUT);// Initalizes GREEN_LED_PIN to output values
  pinMode(WHITE_LED_PIN, OUTPUT);// Initalizes WHITE_LED_PIN to output values
  Serial.begin(9600);// Initilaizes the serial with baud rate 9600
}

void loop()
{
  for (int i = 0; i <= 15; i++)// for loop
  {
    flickerFunction(RED_LED_PIN, i*10);// calls the flickerFunction we made for red LED
    flickerFunction(ORANGE_LED_PIN, i*10);// calls the flickerFunction we made for orange LED
    flickerFunction(YELLOW_LED_PIN, i*10);// calls the flickerFunction we made for yellow LED
    flickerFunction(GREEN_LED_PIN, i*10);// calls the flickerFunction we made for green LED
    flickerFunction(WHITE_LED_PIN, i*10);// calls the flickerFunction we made for white LED
    Serial.println(digitalRead(RED_LED_PIN));// How to output data to screen
  }
  Serial.println("Finished for loop");// Can also print strings
  delay(1000); // Wait for 1000 millisecond(s)
}

```

### Circuit:
![LED Train Circuit](https://github.com/sameerkhan7/Penn-State-Robotics-Club/blob/master/resources/LED%20Train%20Circuit.png)



