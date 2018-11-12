# Introduction
For this Lab assignment we had to create a Smart IOT Home Environment System, to create a visualization of the IOT Smart Home. 

# Objectives
1. Create Arduino-based project which is developed using MIT app inventor and connects the arduino to the application via a wifi module.
2. Create an app that can turn on the data transmission between the arduino and the android application 
3. Connect a DHT22 (Temperature and Humidity Sensor) to the arduino and dynamically visualize the data in the android application.
4. The user should be able to turn on the sensor and turn off the sensor on command. 
5. The app should notify the user when data transmission is on. 
6. The app will display a 2 hour graph to show the data from the Temperature/Humidity sensor 
7. The app should notify user when data transmission has been turned off. 

# Approaches & Workflow
* Connect all necessary sensors (temperature/humidity sensor) to Arduino 
* Connect wifi module to Arduino and make sure it is connecting. We have had several problems with the wifi module in the past so this was an important step from the beginning to ensure that it was working before moving forward. We used source code from previous ICP to get started initially and build on it from there. 
* Worked with arduino code: created simple code to connect wifi module to our hotspot and also read the temperature/humidity data in a loop.
* Start developing the Android application using MIT app inventor (Text box to show current data, button to turn on/off transmission, display graph)
![](https://github.com/saally61/CS490/blob/master/Lab%203/Screenshot_20181112-150843.jpg)

* Connect arduino to node red and send the data 
![](https://github.com/saally61/CS490/blob/master/Lab%203/node%20red.PNG)

* The data from node red was sent to the app. 


# Circuit Diagram
[Arduino Source Code](https://github.com/saally61/CS490/blob/master/Lab%203/Arduino%20Source%20Code)

[Node RED Source Code](https://github.com/saally61/CS490/blob/master/Lab%203/Node-Red%20Source%20code)

![](https://github.com/saally61/CS490/blob/master/Lab%203/image.png)

# Challenges 
One of the biggest challenges faced with this Lab assignment was getting Wifi module to work with our arduino. We had originally referenced the source code and circut diagram from ICP 2 (The heart beat monitor using the Wifi module), we used that to set up our system but for some reason the wifi module would just not connect to the arduino. We had started working on the lab assignment before the ICP on November 9. This ICP also required the use of the Wifi module with the arduino, so we ended up resolving the issue during our work on the ICP. We had originally thought that our sensor was not working because when we wiggled the cables the blue light would blink on and off. After replacing the wifi module we had the same issue, so we thought it was a faulty wire. After switching out the wires we had the same result. At last we realized that if we just pulled out the wires just a little bit and not push them in all the way when connecting the wifi module, this was how we were able to get the module to connect. 
![](https://github.com/saally61/CS490/blob/master/Lesson%2011/IMG_20181110_172436.jpg)

# Conclusion
This assignment overall was a great way to take and combine a lot of what we have learned so far in the course. This lab assignment allowed us to connect arudino, node red, and MIT app inventor all into 1 project. This assignment also allowed us to practice some basic trouble shooting for our wifi module issue. Since we had so many issues we got to go through it step by step and go over the code and the wiring diagram several times and also change out different parts (sensors, wires, etc.) until finding the root of the problem. By combining several different aspects that we have learned so far in class, and getting some experience trouble shooting the problems with our system we were able to get a deeper understanding of it by using it in our lab.