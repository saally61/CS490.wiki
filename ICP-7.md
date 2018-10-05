# INTERFACING RASPBERRY PI WITH NODE-RED

Initially started by going over the process of installing Raspbian on Pi and the several ways of interacting with the Raspberry Pi using Node-RED. We discussed the GPIO (General-Purpose I/O) Pins which are the physical interface between the Raspberry Pi and the outside world. The GPIO pins are used to connect the Raspberry Pi to electronic circuits which allow it to control and monitor the outside world as desired.

### How to control GPIO pins with Node RED
Next we discussed the 40 pins and what function they serve. The first activity was wiring up an LED. We used GPIO Pin 17 on the Raspberry Pi. It was key to ensure all relevant nodes were already downloaded from the Node-Red palette for easy set up.
* The rpi-gpio node was set up and configured to GPIO 17
* The positive leg of the LED which is the longer one was inserted on the left side of the breadboard.
* A 330R resistor was used for this set up.
* Inject node was configured to turn LED on by passing payload value of 1.
* Inject node was configured to turn LED off by passing a payload value of 0.


***FLOW DIAGRAM HERE***


General-Purpose I/O, physical interface between the Raspberry Pi
### Change the flow of an LED using Node-RED and Raspberry Pi 


### Traffic Simulation using Raspberry Pi


### Connect DHT22 Temperature/Humidity sensor for visualization on Raspberry PI.

How to use Node RED inputs, outputs and a switch (equivalent to a selection statement)
Using Node RED to simulate a NOT gate acting upon input from a button. 
