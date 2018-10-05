# INTERFACING RASPBERRY PI WITH NODE-RED
Initially started by going over the process of installing Raspbian on Pi and the several ways of interacting with the Raspberry Pi using Node-RED. We discussed the GPIO (General-Purpose I/O) Pins which are the physical interface between the Raspberry Pi and the outside world. The GPIO pins are used to connect the Raspberry Pi to electronic circuits which allow it to control and monitor the outside world as desired.

## How to control GPIO pins with Node RED
Next we discussed the 40 pins and what function they serve. The first activity was wiring up an LED. We used GPIO Pin 17 on the Raspberry Pi. It was key to ensure all relevant nodes were already downloaded from the Node-Red palette for easy set up.
* The rpi-gpio node was set up and configured to GPIO 17
* A 330R resistor was used for this set up.
* Inject node was configured to turn LED on by passing payload value of 1.
* Inject node was configured to turn LED off by passing a payload value of 0.
![](https://github.com/saally61/CS490/blob/master/Lesson%207/how%20to%20control...PNG)

General-Purpose I/O, physical interface between the Raspberry Pi
## Change the flow of an LED using A Button on Node-RED and Raspberry Pi
The next activity we discussed comprised of adding a button to the flow above to control the LED. A press on the button turned the LED on and releasing the button turned the LED of

![](https://github.com/saally61/CS490/blob/master/Lesson%207/change%20the%20flow.PNG)





 
## Traffic Simulation using Raspberry Pi
The first part of the in class exercise we needed to implement a traffic light simulation with the raspberry Pi. We had to use the diagram below to wire 3 LED lights, red, yellow, and green, to our breadboard and then to our Raspberry Pi. This activity was not too difficult since we did a similar assignment for our ICP 6, so we used the source code from that ICP as reference for this assignment. Essentially we had to use the same thing and just replace arduino nodes with raspberry Pi nodes in Node RED. 
[Video](https://www.youtube.com/watch?v=gmBkINDicNw&feature=share)

![](https://github.com/saally61/CS490/blob/master/Lesson%207/traffic%20simulation.PNG)



## Sensor Tag Visualization on Raspberry Pi
During ICP 5, we encountered several problems trying to set up sensor tag on node-RED using windows. Note, Sensor Tag is not supported on Windows. This made the activity impossible to complete. The solution to this problem was to  implement the visualization on Raspberry Pi.

## Challanges
Our main problem was trying to get the sensor tag sensor to connect to our raspberry pi through bluetooth and working with the bluetooth sensor tag nodes in Node RED. At one point we installed the wrong bluetooth sensor tag node that does not allow us to connect and we could not uninstall it to get the correct one to show up. 
The solution for these challenges are described [here](https://github.com/ocampossoto/CS490Iot/wiki/Lesson-6), since we had worked on this part of the assignment previously.

![Node RED Dashboard for Sensor Tag](https://github.com/ocampossoto/CS490Iot/blob/master/Lesson6/IMG_20180923_175734.jpg)
![](https://github.com/ocampossoto/CS490Iot/blob/master/Lesson6/IMG_20180923_175749.jpg)

