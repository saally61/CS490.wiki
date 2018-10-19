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
* We had trouble getting our sensor to work from the start. First we were not sure if it was an issue with the wiring or with the code. We consulted with the professor and he told us the wiring that he used when he did the assignment so we verified that we had the correct wiring. After doing that we looked at the code to see what was the issue. The professor looked at it and wasn't sure so he sent us the libraries that he was using, and after downloading those libraries the finger print sensor finally worked.
* Another issue we faced was that we did not realize that we have a newer version of the finger print sensor while the source code we were given was for the older version. Because of this we were unable to complete this part of the ICP. We will continue to look into this problem to edit the code. 


# References 
[https://circuitdigest.com/microcontroller-projects/fingerprint-based-biometric-voting-machine-arduino](https://circuitdigest.com/microcontroller-projects/fingerprint-based-biometric-voting-machine-arduino)


# ICP Part 2
The second part of the assignment was to connect the arduino and the raspberry Pi together and have them communicate with each other. We were able to get the arduino to send the message "Hello from arduino" and have that message displayed on the monitor connected to the raspberry Pi. First we had to take the source code that was given and create the pi file on the raspberry pi. Next we connected all of the necessary components, the LED light and the arduino to the Raspberry. Last we ran the source code given and got the arduino to send a message to the raspberry pi and make the LED blink. 
### Challenges faced
Initially the code given did not work for the LED light. To fix this issue we had to find the comparison for the serial string to include /r and /n at the end of the message, this resolved the problem. 

**[Video](https://l.facebook.com/l.php?u=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DPZbp5LsV_WE%26feature%3Dshare&h=AT12VUnqxlXXSL1IR0PLfSp41bfYeJjBxRz4JOSTY0_tqQ54DGep3xwHlvpDWoNeRCqGmp-mMAWk33ucI-TIsJUU1Db4WJIiwwrRpvBKem7J72DNOUk_qcHJJw3-vAhMqgVccw)**