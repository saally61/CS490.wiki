# Lab 2 Report 
An End to End system for visualizing sensor data on NodeRED platform. 

## Introduction
For this lab assignment we were assigned to connect multiple sensors that we have discussed in lecture to our arduino and to NodeRED. We had to visualize all the data on to the dashboard and post data to some social media app (twitter or gmail). The hardware used for this project is the Temperature/Humidity sensor, pressure sensor, dust sensor, and the light sensor. 

## Objectives
1. Connect multiple sensors to the Arduino, find what works best:
* Temperature & humidity sensor
* Pressure sensor (barometer)
* Dust sensor
* Light sensor
2. Visualize the data on the NodeRED dashboard. 
3. Send data to social media app (twitter/gmail)

## Approaches/Methods
1. Decide if we should work with the Raspberry Pi or the Arduino. We originally wanted to attempt to do the assignment on the raspberry Pi, because we had a lot of issues with using sensor tag on our windows computers and we wanted to also get more experience with it. However because we were less experienced with the Raspberry Pi and we decided not to use sensor tag for this assignment, we found it was easier to do it with the arduino.
2. Decide what sensors to use by connecting them individually one by one to see which would work best. 
3. Connect Ardunio to NodeRED
4. Get sensor data and format it to display on NodeRED Dashboard
5. Get sensor data and format it to display on social media first trying to do what we already knew, twitter and email, and then working on new platforms such as the voice announcement.

## Workflow
First we had to decide what sensors to use. To do this we wired up each of the sensors to the Arduino individually, testing as we go to make sure that each sensor works individually before integrating them all at once. This was how we were able to decide which sensors to use. We decided to use the light sensor and the pulse sensor. When we tried to use other sensors they only gave values of 1 or 0, which indicated if they were plugged into power or not and we did not know what to do with these values. We picked the sensors that used analog and gave values other than 1 or 0 because it gave us more data to work with. 

After connecting all sensors and getting data from all of them we took the data and formatted it to display on the NodeRED Dashboard. We also took the data in node RED and set a topic to the data, extracted the relevant data, joined the data, reformatted the data by adding beginning and ending strings that would be displayed and spoken on social media, and then sent the formatted data to various places such as social media (email and twitter), web page notifications, and voice announcement.




### Challenges 
* When working with the Dust, UV, DHT22 (temperature and humidity) sensors we found that they only gave true values (1), so we didn't know what to do with that type of data.
* Some of the issues we faced were that all the readings from the heart beat monitor were giving us just numbers that did not seem to be in beats per minute so we had to work on converting those numbers so they can be meaningful values. The reason we had this issue was because we were not given the templates for the code for this so we had to research it on our own to get it to display.
* Since we didn’t have the source code for the Pulse Sensor we had to do the calculation ourselves in Node-Red. To do this we imported the counter node and used that to count for 10 seconds. Once the 10 seconds were up a function would take that number and multiply it by 6 so that we get an estimate on the BPM of the heart rate every 10 seconds and reset the counter. 

## Node RED Flow
### [Souce Code ](https://github.com/saally61/CS490/blob/master/Lab%202/Source.txt)
![](https://github.com/saally61/CS490/blob/master/Lab%202/Flow.png)

## Node RED Dashboard 
![](https://github.com/saally61/CS490/blob/master/Lab%202/dashboard.PNG)

## Circuit Diagram 
### Pulse Sensor
![](https://github.com/saally61/CS490/blob/master/Lab%202/arduino-pulse-sensor.png)
### Light Sensor
![](https://github.com/saally61/CS490/blob/master/Lab%202/43498513_411219342746784_6932062947862642688_n.jpg)
### Pulse and Light sensor 
![](https://github.com/saally61/CS490/blob/master/Lab%202/43364710_330803427727384_443733064422522880_n.jpg)
### Video
LINK



## Conclusion
This assignment overall was a great way to take and combine all of what we have learned so far in the course. The course started off with learning to connect several sensors to the arduino and how to work with it in general. We have also learned how to use node RED and do several things such as post a message on social media. For this assignment we got to combine both of these aspects and have the sensors connected to the arduino send data to node RED and from there send the message to social media, we also got to take it a bit further and use the voice feature on node RED to have the readings from the sensors announced verbally. By combining several different aspects that we have learned so far in class, we were able to get a deeper understanding of it by using it in our lab.

