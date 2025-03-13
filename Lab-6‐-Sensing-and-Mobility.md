# Lab 6- Sensing and Mobility
***

### By: Will Faulkner and Lauren Lanham
### March 12, 2025

***
## Summary
&nbsp;&nbsp;&nbsp;&nbsp; In this lab, we explored the use of an ultrasonic sensor (HC-SR04) and motor driver (TB6612FNG) to control the movement of a robot and avoid collisions. The ultrasonic sensor, operating on the principle of echolocation, measures the distance to objects by emitting sound pulses and calculating the time taken for the pulses to return. We used this sensor to implement a system that prevents the robot from colliding with obstacles. We began by learning how to interface the ultrasonic sensor with the Arduino and program it to read distance values. We tested the sensor’s resolution and observed that it could detect changes in distance down to a few millimeters, although precision at very small distances was challenging.

## Materials 
* RedBoard
* Ultrasonic Sensor
* Two brushless DC Motors from SparkFun Kit
* Moter Driver

## Assembly Procedures
&nbsp;&nbsp;&nbsp;&nbsp; The first part of this lab is connecting the ultrasonic sensor to the RedBoard. Wire the circuit as shown in Figure 1. Once you have built this circuit, move on to the test procedure for coding the sensor. After you have successfully tested the ultrasonic sensor and understand how it works, you need to create a new circuit. You will need two motors and a motor driver. Refer to Figure 2 when making this circuit. Omit the switch in your circuit, as this will not be used during this lab. Then, move on to the code to control the direction, distance, and speed the motors drive before stopping. After understanding how both the ultrasonic sensor and brushless DC motor work, we want to combine them into one circuit (Figure 3). You will also want to integrate the code for the ultrasonic sensor and motor control properly in Arduino IDE to control both simultaneously. 

<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab6/blob/main/USensorLab6.png" 
alt=" Ultrasonic sensor schematic"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab6/blob/main/USensor2.jpg?raw=true”
alt="Ultrasonic sensor assembled on a breadboard"> 
<figcaption> <h6> Figure 1. The schematic (top) provided by Arduino to create the Ultrasonic sensor circuit (bottom). </figcaption> 
</figure> 
</p> 

<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab6/blob/main/MotorSchematics.png?raw=true" 
alt=" Motor schematic"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab6/blob/main/Motorspeed2.jpg?raw=true”
alt="Image of circuit two created on a prototyping breadboard"> 
<figcaption> <h6> Figure 2. The schematic (top) provided by SparkFun to create a circuit to vary motor direction, distance, and speed (bottom). Here, we omitted the use of the switch seen in the schematic for this lab. </figcaption> 
</figure> 
</p> 

<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab6/blob/main/MotorwUSensor.jpg?raw=true" 
alt=" Image of circuit 3 created on a prototyping breadboard"> 
<figcaption> <h6> Figure 3. An image of the circuit we created in order to use an ultrasonic sensor to detect distance from object and stop if an object was too close to our device. </figcaption> 
</figure> 
</p> 

## Testing Equipment
* Computer that can run Arduino IDE
* A Ruler
* Test Object such as a small box

## Testing Procedures
&nbsp;&nbsp;&nbsp;&nbsp; To begin, you must start by creating the circuit in Figure 1. After you have created the circuit, you need to create code that will read the distance from the sensor and send the distance via serial communication. The original code can be found [here](https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1). With this code, ensure your trigPin and echoPin are both connected to the digital pins on the RedBoard that is specified in the code (Figure 4). If not, adjust the code to the correct pins. Using the ruler, place the block a specific distance away from the sensor. Test how accurate the sensor is by looking at the serial communication values. Move your block by a millimeter to see how precise the sensor is. Once you have finished with the first circuit, disassemble it.  Then, build the second circuit in Figure 2, again omitting the switch from this circuit. Now, create a program to control the movement of the motors. You can use the code [here](https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot) for guidance. You will have to alter this code to accept numerical speed inputs from a user (Figure 5). Try also to find the minimum speed of the motors. Verify that the motors will drive forward and backward and turn left and right. Once this is done, add the ultrasonic sensor back into the circuit Figure 3. Integrate your code from part one into the motor code. Rewrite your code to make the motors stop when the sensor measures a distance less than 10 cm. This requires adding some code to the setup function and adding an if statement to the loop function to constantly read distance from objects (Figure 6).

## Test Results
### Circuit 1: Learn to Listen
<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab6/blob/main/USensor.png?raw=true" 
alt=" Code used measure distance with an ultrasonic sensor"> 
<figcaption> <h6> Figure 4. The code sections we verified and altered for our first circuit to ensure our ultrasonic sensor could detect distance from an object </figcaption> 
</figure> 
</p> 

&nbsp;&nbsp;&nbsp;&nbsp; For this circuit, we verified that the code was reading the correct digital pins our trigPin and echoPin were outputting and inputting to were connected to on the Arduino board. This is highlighted in the figure above.

### Circuit 2: Move It!
<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab6/blob/main/Vehicle%20Speed.png?raw=true" 
alt=" Code used to move motors in a specific direction, distance, and speed"> 
<figcaption> <h6> Figure 5. The code sections we modified to make our motors move a specific direction, distance, and speed. </figcaption> 
</figure> 
</p> 

&nbsp;&nbsp;&nbsp;&nbsp; For this circuit, we added an input for the user to input a vehicle speed. To adjust our motor speeds to the desired user speed, we modified the if statements in the loop to take the speed and turn the motors at the speed. If we needed a motor to spin in reverse to go backward or turn left or right, we added a negative in front of the MotorSpeed variable to make the motors turn in reverse at the desired speed.

### Circuit 3: Proceed with Caution
<figure> 
<p align="left"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab6/blob/main/SpeedwUsensor3.png" 
alt=" Code used to measure distance with an ultrasonic sensor in order drive or stop a motor"> 
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab6/blob/main/SpeedwUSensor4.png" 
alt=" Code used to measure distance with an ultrasonic sensor in order drive or stop a motor"> 
<figcaption> <h6> Figure 6. We modified The code sections to make our motors stop if an object was less than 10 centimeters away or drive a specific direction, distance, and speed if an object was far enough away. </figcaption> 
</figure> 
</p> 

&nbsp;&nbsp;&nbsp;&nbsp; For this last circuit, we added code into the setup function to initialize our ultrasonic sensor with our code. We then worked inside the loop function and added an if statement at the beginning of the loop to ensure our device was 10 centimeters away from any objects before moving.
## Discussions
### Circuit 1: Learn to Listen
&nbsp;&nbsp;&nbsp;&nbsp; This first circuit was used to introduce us to how ultrasonic sensors work. Using a provided code from Arduino, we verified our pin connection on the Arduino with the ones we wanted to read in our serial plotter to measure the distance the sensor was from an object (Figure 4). When using this circuit, we noted that the resolution of the sensing systems was in hundredths of centimeters. We then worked to see how precise our device could be with taking measurements. Using a ruler, we moved the device up 1 millimeter. We then read the distance that was output onto the serial plotter in Arduino IDE. We learned that it is difficult to move exactly 1 mm. The device output fluctuated approximately .10 centimeters while both the target and circuit remained stationary. If we convert this fluctuation to millimeters, that is 1 millimeter, which is what we were trying to move the device. In addition, the precision varies with different target surfaces. Our main tests were conducted using a cardboard box. We noticed that if we used the foam inside the SparkFun Inventors kit, the fluctuations of values became larger. We concluded that based upon how the ultrasonic sensor works, the harder the surface, the more precise you can get the measurement. While we didn’t use a super hard surface for this lab, we believe if we used a surface like the walls of the classroom or device, it would become more accurate. However, more tests and experiments would be needed to form stronger conclusions.
### Circuit 2: Move It!
&nbsp;&nbsp;&nbsp;&nbsp; For the second circuit, we assembled a circuit with two DC brushed motors that we would control. Using Arduino IDE and a code provided by SparkFun, we managed to control the direction, distance, and speed of the motors (Figure 5). Using the loop function in Arduino IDE we were able to process a user input direction, distance, and speed to make the motors drive forwards or backwards, turn left or turn right at a certain distance and speed. To make a motor spin backward, we inserted a negative in front of the MotorSpeed variable. A similar thing was done to make the motors turn right or left. For example, if we wanted to turn left, we had the left motor spin backward while the right motor turned forward. This is a similar process for how a zero-turn lawn mower works. Distance was controlled using code that we did not bother working with in this lab, therefore, the code was pulled from SparkFun. Lastly, the speed was altered to control how fast or slow the motors spun. By adding another user input for the serial port, we were able to convert the input to a value usable by the motors. When working with the speed, we found it was important to us to determine what the minimum and maximum speeds were for the motors to turn. For us, we learned our motors could spin at a maximum input of 255 and minimum input of 25.

### Circuit 3: Proceed with Caution
&nbsp;&nbsp;&nbsp;&nbsp; The last part of this lab combined our knowledge from Circuit 1 and Circuit 2. For this circuit, we wanted to use an ultrasonic sensor to measure the distance from our device to anything in front of the device and make the motors stop driving if an object was detected less than 10 cm away. This required combinations of codes from Circuit 1 and Circuit 2, along with some additional code language (Figure 6). To always measure the distance to an object in front of the device and stop if it is too close, we utilized the loop function in Arduino IDE. A loop function is constantly looping and going through a matrix of commands until it loops back at the end. Using an additional if statement, we were able to always measure the distance between the device and an object in front, with a slight delay. If the device got too close, the motors would shut down and stop.
## Conclusion
&nbsp;&nbsp;&nbsp;&nbsp; In this lab, we successfully integrated an ultrasonic sensor with an Arduino to measure distances and programmed a motor driver to control the movement of a robot. By using feedback from the ultrasonic sensor, we were able to create a collision-avoidance system that stops the robot when an object is detected within 10 cm. This exercise provided valuable experience in both sensor interfacing and motor control, demonstrating the practical applications of ultrasonic sensors in robotics. The lab helped us understand how to use the H-Bridge motor driver for controlling motor speed and direction and how to combine sensor data with actuator control to develop autonomous behaviors. Overall, the lab reinforced fundamental concepts in robotics, including sensor-based decision-making and motor control, which are essential for building more advanced autonomous systems.
## Refrences
[Getting Started with the HC-SR04 Ultrasonic sensor](https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1)

[SparkFun Circuit 5B: Remote-Controlled Robot](https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot)