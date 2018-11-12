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
* Getting Wifi module to work, resolved during ICP
# Conclusion
