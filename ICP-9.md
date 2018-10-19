# Fingerprint based voting System
This week's ICP was to create a voting system that uses fingerprint based bio metric. This is an important use case since voter fraud is a big issue so voter security using Finger print based voting can be a potential solution. 

# Required Components 
1. Arduino Uno
2. Finger Print Sensor Module
3. Push Buttons 
4. LEDs -2
5. 1K Resistor -3
6. 2.2K resistor 
7. Power
8. Connecting wires
9. Buzzer 
10. 16x2 LCD
11. Bread Board

# What we did 
For this ICP the main module used was the Finger Print scanner. The first portion of class was to learn about how finger print sensors work by first capturing fingerprint  image, processing the image and extracting the features, and last, storing data for comparison, the images are compared with stored templates. 
Next, we started to connect the finger print sensor to our arduino and get it to enroll a finger print. 
After getting the fingerprint sensor to work, we started connecting the rest of the fingerprint system to the bread board and the arduino. We had to connect 2 LED lights and several buttons. 

### Control flow
![](https://github.com/saally61/CS490/blob/master/Lesson%209/Voting-Machine.png)
The way the voting system will work is by getting the finger print data from the finger print module. But also getting input from the keys (buttons) and other voting keys. The out put will be in the form of the LED's and buzzers and the LCD screen to display messages. 

### Challenges faced
We had trouble getting our sensor to work from the start. First we were not sure if it was an issue with the wiring or with the code. We consulted with the professor and he told us the wiring that he used when he did the assignment so we verified that we had the correct wiring. After doing that we looked at the code to see what was the issue. The professor looked at it and wasn't sure so he sent us the libraries that he was using, and after downloading those libraries the finger print sensor finally worked.

# INSERT VIDEO

# References 
[https://circuitdigest.com/microcontroller-projects/fingerprint-based-biometric-voting-machine-arduino](https://circuitdigest.com/microcontroller-projects/fingerprint-based-biometric-voting-machine-arduino)


# ICP Part 2
The second part of the assignment was to connect the arduino and the raspberry Pi together and have them communicate with each other. We were able to get the arduino to send the message "Hello from arduino" and have that message displayed on the monitor connected to the raspberry Pi. 
# INSERT SCREEN SHOT