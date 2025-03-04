# BAE305-SP25-Lab5
Elizabeth’s and Brynn's Lab 5 Report
# Laboratory Report for Lab 5 of BAE305 Spring 2024
# Lab 5 – The Brain: Microcontrollers
* By: Brynn Cooper and Elizabeth Frericks
* Date Submitted: March 5th, 2025

# Summary

The goal of this lab is to learn how to use microcontrollers to turn on and off an LED. We measured LED intensity using a timer, a comparing circuit, and a PWM.

# Materials

1. 2 Resistors: 330 Ohm and 10 kOhm
2. RedBoard
3. Photoresistor
4. An LED
5. A 10k Ohm Potentiometer
6. A momentary button

# Assembly Procedures

**Part 1 - Blinking LED**

1. First, we attached the redboard and breadboard onto the base from the sparkfun kit. 

2. Next, we connected the redboard to the computer and started the Arduino IDE. 

3. To set up the Arduino IDE program, we selected the Arduino UNO board and COM4 from the tools tab. 

4. We opened the blink program on Arduino IDE, which blinked the LED. The two major sections of this program were the setup function and a loop. The setup function ran when we reset or powered the circuit, and the loop contained the blinking instructions and ran over and over again until the program was reset or turned off. 

The code is shown below: 

void setup() {

  // initialize digital pin LED_BUILTIN as an output.

  pinMode(LED_BUILTIN, OUTPUT);

}

// the loop function runs over and over again forever

void loop() {

  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)

  delay(1000);                      // wait for a second

  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW

  delay(1000);                      // wait for a second

}

5. Next, we connected a 330 Resistor and an LED in serious to pin 13 on our Redboard. We decreased the values in the loop section of our code from 1000 to 5. 

**Part 2 - Controlling an LED with a potentiometer**

6. Next, we opened the sample program Analog Read Serial and ran it on the Arduino. The code is shown below:

void setup() {

  // initialize serial communication at 9600 bits per second:

  Serial.begin(9600);

}

// the loop routine runs over and over again forever:

void loop() {

  // read the input on analog pin 0:

  int sensorValue = analogRead(A0);

  // print out the value you read:

  Serial.println(sensorValue);

  delay(1);  // delay in between reads for stability

}

7. Next, we kept our previous circuit and connected the potentiometer to 5V and ground with the variable resistance pin connected to A0. We assured that this program was working properly by verifying that the Baud Rate on the serial monitor was 9600bps. We included the code to control the LED and set the blinking time to the value read on the potentiometer. The code we used is shown below: 

void setup() {

  // initialize serial communication at 9600 bits per second:

  Serial.begin(9600);

  pinMode(LED_BUILTIN, OUTPUT);

}


// the loop routine runs over and over again forever:

void loop() {

  // read the input on analog pin 0:

  int sensorValue = analogRead(A0);

  // print out the value you read:

  Serial.println(sensorValue);
 

  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level) 

 delay(sensorValue);                      // wait for a second

  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW  

delay(sensorValue);                      // wait for a second

}

**Part 3 - Controlling an LED with a photoresistor**

7. Next, we used the same program from the step above and replaced the potentiometer with a photoresistor in series with a 10k resistor. We connected the 5V pin to the photoresistor, ground to the resistor, and A0 to the node between them. The analog input was connected to the node between the photoresistor and the resistor. 

8. Next, we programmed an if else statement to turn on the LED only when the light sensed by the photoresistor was low. For example, when an object was directly in front of the photoresistor, the LED would turn on. The code we used is shown below: 

if(

logic statement){

//run if true

}

else{

//run if false

}


void setup() {

  // initialize serial communication at 9600 bits per second:

  Serial.begin(9600);


  pinMode(LED_BUILTIN, OUTPUT);

}


// the loop routine runs over and over again forever:

void loop() {

  // read the input on analog pin 0:

  int sensorValue = analogRead(A0);

  // print out the value you read:

  Serial.println(sensorValue);

 
 if(

sensorValue < 800){  

  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)

                    // wait for a second

//run if true

}

else{ digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
 
//run if false

}

}

**Part 4 - LED dimmer using PWM**

9. Next, we remade the circuit from part 2 with the potentiometer, but we changed the LED pin to ..., which is PWM capable. We read the voltage from the potentiometer and mapped the voltage from 0 to 1023 to 0 to 255 using the function shown below: 

void setup() {

  // initialize serial communication at 9600 bits per second:

  Serial.begin(9600);

  pinMode(LED_BUILTIN, OUTPUT);

}



// the loop routine runs over and over again forever:

void loop() {

  // read the input on analog pin 0:

  int sensorValue = analogRead(A0);

  // print out the value you read:

  Serial.println(sensorValue);
 

  int mappedValue = map(sensorValue, 0, 1023, 0, 255);

  analogWrite(6, mappedValue);

}

10. Finally, we connected the oscilloscope to the LED pin by connecting the positive wire of the oscilloscope to the LED and the negative wire to ground. 


# Test Equipment

1. Oscilloscope Tektronix TS2012
2. Computer running Arduino IDE

# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.
* To measure the equivalent resistance we placed the DMM in terminal X of R1 and terminal X on R3.
* To measure the capacitance of the capacitor we used the DMM in mode X.

# Test Results
The results obtained for step 1.1 of this lab are shown in the table below.

**Resistor Values Table**
|Expected Value (&Omega;)|Measured Value (&Omega;)|Within Tolerance|
|----------|----------|----------|
|100K|99.89K|Yes|
|21|45|No|
   
2. The results obtained for step 1.2 of this lab are shown in the table below.

**Capacitor Values Table**
|Expected Value (&mu;F)|Measured Value (&mu;F)|Within Tolerance|
|----------|----------|----------|
|1|1.05|Yes|
|0.0002|0.032|No|

3. The code we wrote had several bugs but with some help we made it work. The values displayed for the sensor measurement were XX.XX for a physical distance of XX.XX

# Discussion
Answer every the lab questions in this section. You should do it within a written paragraph like the next one.

We were able to measure all the resistors and found out that only R5's value was not whithin the tolerance as shown in table X

Did you make any design decisions that had an impact on the results? How did they impact the results? What do the results mean?

Think about the lab exercises and make any interesting observation or analysis in this section too. Show that you learned something in this lab.

# Conclusion
Summarize what your aim was, what you did and what were the most important results. If you have any ideas or feedback about the lab you can propose them here (no complaints).

In summary, we measured the resistance using the DMM we found out that most of the resistors fell within the tolerance.
We also used a sensor and an Arduino controller to read a physical value. The error was acceptable/ too large. I think the resistance and capacitance measurements were long and repetitive, a better use of this time would have been to use the mathematical options of the oscilloscope.
