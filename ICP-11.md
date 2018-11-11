# Connect Arduino to Raspberry Wirelessly
This week’s ICP was to connect the Arduino to the Raspberry Pi Wirelessly. The goals of the ICP were
1. Connect Arduino to raspberry using wireless module
2. Should be two way communication
3. Send text from Arduino to raspberry which should be posted to twitter.
4. Send image from Arduino to raspberry and then to twitter. 

![](https://github.com/saally61/CS490/blob/master/Lesson%2011/IMG_20181110_172423.jpg)

## Connect Arduino to Raspberry using Wireless module.
Most of the class time was spent trying to connect the arduino to the wifi module. We have worked with the wifi module in our previous ICP lectures, and it is usually the most challenging part since we always struggle to get it to connect for some reason. 
Once successfully wired, we used the source code from ICP Lesson 2 ad built on it to connect to the Raspberry Pi. 

### Problem encountered.
We encountered a problem with the raspberry pi where it did not work at first due to our code not being able to find it. Whenever we ran the code it would just search and search and never find it and connect to it.
Previously, we had encountered problems wiring the wifi module, due to misinterpreting the circuit diagram. We experienced problems getting the wifi module to connect, so our first approach was to check that it was connected properly, based on the circuit diagram given from [Module 1 Lesson 2 (Heart pulse module)](https://github.com/saally61/CS490/blob/master/Lesson2/sourcecode.txt). 
![](https://github.com/saally61/CS490/blob/master/Lesson%2011/wifi%20diagram.PNG)
After verifying that it was correct we looked at the code. The code used was the given code from the Heart pulse module, and we edited out the part the dealt with the pulse monitor and only left in the parts dealing with the wifi module. We also attempted to pull in code from one of our Lab assignments where we also used the wifi module. In addition to that we suspected that it could be the wifi module itself that does not work so we borrowed another one and also connected that one, getting the same results.

Problem was solved Saturday by moving some of the cables back a bit as shown in the picture. Which allowed the wifi module to work.
![](https://github.com/saally61/CS490/blob/master/Lesson%2011/IMG_20181110_172436.jpg)

## Two way communication
Part of the requirement for this ICP was to ensure that there was two way communication between the Arduino and the Raspberry. 

Connected arduino wifi to phones hotspot and the raspberry pi which allowed them to communicate through wifi. At first we tried to connect them through a RESTful service using the code given with a GET method. but after hours of no success we decided to try a diffrent approach. We used the TCP in the node red which allowed us to send messages to the raspberry pi better. 

### Send text from Arduino to Raspberry.
The next step was to use the communication connection established above to send a text from arduino to raspberry pi. 

After the TCP connection was made the arduino sent a message every couple seconds saying "Hello from arduino".
![](https://github.com/saally61/CS490/blob/master/Lesson%2011/Console.PNG)

## Send text from Arduino to raspberry which should be posted to twitter.
Next, we used the same text "Hello from arduino"  to be sent to twitter as well. 
![](https://github.com/saally61/CS490/blob/master/Lesson%2011/twitter.PNG)



## Send image from Arduino to Raspberry 
The final step on this ICP was to send an image from Arduino to Raspberry Pi. We were not able to do this because we did not know how exactly to get an image from arduino to raspberry pi. We didn't have a camera for the arduino to capture an image so we were not sure how to implement this part of the assignment. 


# [Source Code](https://github.com/saally61/CS490/blob/master/Lesson%2011/Source%20Code)



