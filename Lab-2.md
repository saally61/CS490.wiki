# Lab 2 Report 
An End to End system for visualizing sensor data on NodeRED platform. 

## Introduction
For this lab assignment we were assigned to connect all possible sensors that we have discussed in lecture to our arduino and to NodeRED. We had to visualize all the data on to the dashboard and post data to some social media app (twitter or gmail). The hardware used for this project is the Temperature/Humidity sensor, pressure sensor, dust sensor, and the light sensor. 

## Objectives
1. Connect all sensors to the Arduino: 
* Temperature & humidity sensor
* Pressure sensor (barometer)
* Dust sensor
* Light sensor
2. Visualize the data on the NodeRED dashboard. 
3. Send data to social media app (twitter/gmail)

## Approaches/Methods
1. We originally wanted to attempt to do the assignment on the raspberry Pi, because we had a lot of issues with using sensor tag on our windows computers and we wanted to also get more experience with it. However because we were less experienced with the Raspberry Pi and we decided not to use sensor tag for this assignment, we found it was easier to do it with the arduino.
2. Wire up all the sensors to the Arduino
3. Connect Ardunio to NodeRED
4. Get sensor data to display on NodeRED Dashboard
5. Format data to display from sensor 
6. Send data to social media

## Workflow
Connect several sensors to the arduino to see what works. The sensors that worked best for us were the light sensor and the pulse sensor. 

## Circuit Diagram
### Light Sensor 
![](https://github.com/saally61/CS490/blob/master/Lab%202/light%20sensor.jpg)
### Pulse Sensor
![](https://github.com/saally61/CS490/blob/master/Lab%202/arduino-pulse-sensor.png)
### Video
LINK

## Evaluation & Discussion
Some of the issues we faced were that all the readings from the heart beat monitor were giving us just numbers that did not seem to be in beats per minute so we had to work on converting those numbers so they can be meaningful values. 




## Conclusion
This assignment overall was a great way to take and combine all of what we have learned so far in the course. The course started off with learning to connect several sensors to the arduino and how to work with it in general. We have also learned how to use node RED and do several things such as post a message on social media. For this assignment we got to combine both of these aspects and have the sensors connected to the arduino send data to node RED and from there send the message to social media, by combining several different aspects that we have learned so far in class, we were able to get a deeper understanding of it by using it in our lab.

