# BAE305-SP25-Lab5
Elizabeth’s and Brynn's Lab 5 Report
# Laboratory Report for Lab 5 of BAE305 Spring 2024
# Lab 5 – The Brain: Microcontrollers
* By: Brynn Cooper and Elizabeth Frericks
* Date Submitted: March 5th, 2025

# Summary

The goal of this lab is to learn how to use microcontrollers to turn on and off an LED. We measured LED intensity using a timer, a comparing circuit, and a PWM. Finally, we created a repository in github to store the lab reports. The outcome of this lab is successfully creating code and circuit configurations to blink an LED, control an LED, and dim an LED. This report is stored in this repository as a wiki.

# Materials

1. 2 Resistors: 330 Ohm and 10 kOhm
2. RedBoard
3. Photoresistor
4. An LED
5. A 10k Ohm Potentiometer
6. A momentary button

# Methods

**Part 1 - Blinking LED**

1. First, we attached the redboard and breadboard onto the base from the sparkfun kit. 

2. Next, we connected the redboard to the computer and started the Arduino IDE. 

3. To set up the Arduino IDE program, we selected the Arduino UNO board and COM4 from the tools tab. 

4. We opened the blink program on Arduino IDE, which blinked the LED. The two major sections of this program were the setup function and a loop. The setup function ran when we reset or powered the circuit, and the loop contained the blinking instructions and ran over and over again until the program was reset or turned off. 

The code is shown below: 

```c++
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
```

5. Next, we connected a 330 Resistor and an LED in serious to pin 13 on our Redboard. We decreased the values in the loop section of our code from 1000 to 5. The image of our circuit is shown below.

![image](https://github.com/user-attachments/assets/3fb80e0d-9fb8-43bb-ba32-740f8f8e88aa)

_Figure 1: Blinking an LED Circuit_

**Part 2 - Controlling an LED with a potentiometer**

6. Next, we opened the sample program Analog Read Serial and ran it on the Arduino. The code is shown below:

```c++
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
```

7. Next, we kept our previous circuit and connected the potentiometer to 5V and ground with the variable resistance pin connected to A0. We assured that this program was working properly by verifying that the Baud Rate on the serial monitor was 9600bps. We included the code to control the LED and set the blinking time to the value read on the potentiometer. The code with both of the combined original codes is below:
```c++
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
```

![image](https://github.com/user-attachments/assets/9cb92ef9-5077-4363-b761-1f4cecd8ad01)

_Figure 2: Control an LED with a Potentiometer Circuit_

**Part 3 - Controlling an LED with a photoresistor**

7. Next, we used the same program from the step above and replaced the potentiometer with a photoresistor in series with a 10k resistor. We connected the 5V pin to the photoresistor, ground to the resistor, and A0 to the node between them. The analog input was connected to the node between the photoresistor and the resistor. Below is a figure of our circuit.

![image](https://github.com/user-attachments/assets/c4664e8b-98a5-498b-a596-1428d5e1e0b3)

_Figure 3: Control an LED with a photoresistor Circuit_

8. Next, we pulled up the modified code from part two. The original code is below. Our objective was to program an if else statement to turn on the LED only when the light sensed by the photoresistor was low. For example, when an object was directly in front of the photoresistor, the LED would turn on.

```c++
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
```

**Part 4 - LED dimmer using PWM**

9. Next, we remade the circuit from part 2 with the potentiometer, but we changed the LED pin to pin 6, which is PWM capable. We also pulled up the original code used in part 2 to expand upon in our results. The original code is shown below:

```c++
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
```

10. Finally, we connected the oscilloscope to the LED pin by connecting the positive wire of the oscilloscope to the LED and the negative wire to ground. 


# Results

**Part 1: Blinking an LED**

1. The blink program that we downloaded to the Arduino successfully blinked the LED. We also changed the values for blinking in the loop section of the code to change the duration of the delay. The value 5 in the code below is what we changed from 1000 to 5 to decrease the blinking delay. 

// the loop function runs over and over again forever

```c++
void loop() {

  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)

  delay(5);                      // wait for a second

  digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW

  delay(5);                      // wait for a second

}
```

**Part 2: Controlling an LED with a Potentiometer**

1. To control an LED with a Potentiometer we had to combine the codes for the Analog Read Serial and the Blink LED code. However, we had to modify this code slightly to work. For example, instead of delay(1000) we changed it to delay(sensorValue) so the blinking of the light would be dependent on the potentiometer value. Furthermore, we got rid of one void loop and void setup equation as there can only be one of these equations per code. Finally, we deleted delay(1) as we don't need a delay between reads anymore. The modified code is shown below:


```c++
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
```
We found that this code made it so that when the potentiometer was turned, the blinking of the LED changed. When we increased the resistance of the potentiometer, the LED blinked more slowly and vice versa. The serial monitor also displayed values corresponding to the potentiometer value.

**Part 3: Controlling an LED with a Photoresistor**

1. To control an LED with a photoresistor we used the modified code from part 2 to create an if else statement. From the original code we had to change some things in order to do this. First, we added an if statement to where if sensorValue < 800, the LED would turn on with the original digitalWrite(LED,BULLTIN, HIGH) code. Furthermore, we added an else statement pertaining to turning the LED off with the original digitalWrite(LED,BULLTIN, LOW) code. Finally, we deleted the delay sensorValue codes. The modified code is below:

```c++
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
 
 if(sensorValue < 800){  

  digitalWrite(LED_BUILTIN, HIGH);  // turn the LED on (HIGH is the voltage level)

                    // wait for a second

//run if true

}

else{ digitalWrite(LED_BUILTIN, LOW);   // turn the LED off by making the voltage LOW
 
//run if false

}

}
```
With this modified code we found that when a hand or object was placed over the photoresistor, the LED would turn on. However, when the object or hand was removed, the LED would turn off instantly. The minimum analog value was 0 with a cloth covering all sides and the maximum was 1005 with a flashlight shining on it.   

**Part 4: LED dimmer using PWM**

1. To dim the LED using PWM we started with the original code used in part 2. To dim the LED we added the pinMode function and deleted the delay(1) from the modified code in Part 2. Furthermore, we added the mappedValue function to read the value on the oscilloscope. We also adjusted the analogWrite function to read the value on the o-scope and pin 6. Finally, we read the voltage from the potentiometer and mapped the voltage from 0 to 1023 to 0 to 255 using the function shown below: 

```c++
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
```
With this code, we found that as the potentiometer was adjusted, the brightness of the LED smoothly increased or decreased. On the o-scope, the PWM signal showed a wider pulse when the LED was brighter and a narrower pulse when it was dimmer. 


# Discussion

**Question 1: Your LED flashes with a delay from the uploaded code. Decrease this delay (after both write instructions) until the LED just stops blinking—that is until the light is still blinking but appears to stay constantly illuminated.**

Decrease the values in the loop section of code (went from 1000 to 5) 

**a.	What is the value of your delay now?**

Originally, the value of the delay was 1000. After we changed it, it was 5 and the LED stayed illuminated. 

**b.	What field may this “persistence of vision” play a greater role in?**

This "persistence of vision" may play a greater role in computer and phone screens. Computers and phones are being sent different values very quickly to display different things, but this persistence of vision helps the screens look continuous even though the values behind the screen are changing very quickly to display different things. 

**Question 2:** 

**a.	What is the difference between an analog and a digital signal?**

Analog signals are a continuous sine curve, while digital signals are either yes or no or 0 to 1. Digital signals are more accurate, while analog signals better represent real world phenomena. 

**b.	In your lab report, list a few examples of real-world examples that can be described by an analog signal. Likewise, what are the two states which can be conveyed by a digital signal?**

A few real world analog signals are sound waves, radio waves, voltage through telephones, and television. Often, the only two states which can be conveyed by digital signals are on and off. This is often seen in computers and smart phones/watches. 

**c.	What happens to the Serial Monitor Refresh rate as you move the potentiometer to control the LED blinking time?**

As we moved the potentiometer to control the LED, the output values for the serial monitor refresh rate increase and decrease depending on which way you turn the potentiometer. 

**Question 3: Does the LED turn on immediately after blocking the light? What about when you remove the object blocking the light, does the LED turn off immediately? Why?**

Yes, the LED does turn on immediately after blocking the light. When you remove the object, the LED does turn off immediately because the light change is immediately sensed by the photoresistor and it is below the threshold in the code. When it is covered, the voltage is higher, so it turns on. 

**Question 4: Connect the oscilloscope to the LED pin and observe and record what happens to the signal and the LED brightness when you turn the knob of the potentiometer.**

The LED brightness gets brighter as the graph gets wider on the oscilloscope, which happens as you turn the potentiometer to increase the voltage. 


# Conclusion

In conclusion, we learned how to use arduino uno to program different circuits. First, we learned how to blink an LED with a delay of our choosing using the arduino code. Next, we learned how to control an LED with a potentiometer which brightened and dimmed the LED. Next, we learned how to control an LED with a photoresistor by controlling when the LED was on depending on the brightness sensed by the photoresistor. Finally, we dimmed an LED using pulse width modulation. 
