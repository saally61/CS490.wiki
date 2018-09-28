Today's In Class Project was over Node-RED Programming on Arduino. During the lecture we went over an introduction to JavaScript, Creating our own node in Node-RED and creating flows using Arduino Nodes. 

# [Source Code](https://github.com/saally61/CS490/tree/master/Lesson%206)


# Introduction to JavaScript
First we reviewed some of the basic principles in JavaScript, a dynamic and weakly typed scripting language to program behavior. We discussed different key words used in JavaScript, such as break, continue, debugger, do...while, for, function, if..else, return, switch, try...catch, and var. We also discussed operators and JavaScript Function and Object creation syntax. 

# Creating Node-RED Node 
Next we talked about how to create a node in Node-RED. We discussed the Node Principles, which is general principles that new nodes should have. Some of the principles include that node must be well defined with a purpose, they need to be simple to use, consistent, and they need to be able to catch errors. 
To create the node we needed to have a JavaScript file (what the node does), and HTML file (nodes properties), edit dialog, help text, and a package.jason file (puts all the files together as an npm module). 
We created a package.jason file and added code for the node-red section, as in the lecture slide. 
We also had another file, lowercase.html. This file has 3 main parts. The main node definition Red.Nodes.registerType('lower-case'..., there is also an edit template and a help template. 
We used these files to create a lower case converter node and installed it on node red to verify that it works. 
After verifying that the node installation works, we were able to edit the files to make a Celsius to Fahrenheit temperature converter. Using the formula T(°F) = T(°C) × 1.8 + 32, we edited the code, installed the new node, and tested the functionality in node-RED by testing different inputs: 
1. 0C = 32F
2. 10C = 50F
3. 32C = 89.6F

![](https://github.com/saally61/CS490/blob/master/Lesson%206/CtoF.PNG)

### Issues encountered Creating a Node 
We had some issues figuring out how to create a node in node-RED. First we tried to go straight into the assignment of the Celsius to Fahrenheit converter node, changing the given files before testing that the node could be created. 
We tried installing the node as shown in the lecture slides:
**cd C:\Users\my_name\.node_red
npm install C:\Users\my_name\Documents\GitHub\node-red-contrib-example-lower-case**, however we found that with all the changes we made we corrupted the files. So first we reverted the files to their original forms and tried only installing the lower-case node first without any changes. We were able to get that to work by adding Quotes around the directory name as shown: 
**npm install "C:\Users\my_name\Documents\GitHub\node-red-contrib-example-lower-case"**.
After installing the lower-case node we worked on slowly making changes until we were able to implement the Celsius to Fahrenheit converter node.

# Arduino Installation 
First we went to the Ardunio IDE following the instructions in the Lecture slides to install the default Firma sketch onto the Arduino. 
We also installed the Arduino node for our node-RED, using **npm install node-red-node-arduino**.


# Traffic Simulator on Arduino using Node-RED
First, we had to write up all the led's that were necessary for our ICP, the green, yellow, and red lights and connect those to the corresponding nodes in Node-RED. We had to verify that each of them worked for each individual light. 

### Using Node-RED Dashboard
Next, we tried to implement the LED lights with the node-RED dashboard, we created 3 buttons on the nodeRED dashboard so each one will turn on/off each of the lights, this was simply to verify that the lights worked with the dashboard. 
https://www.youtube.com/watch?v=6TcnCZ8gy9I

### Traffic Simulator
Last, we had to implement the traffic simulator aspect of the assignment, getting the lights to be green, yellow, and then red, like a traffic light. 
https://www.youtube.com/watch?v=JBxVeAML2m0
 
### Challenges 
One of the main challenge we face throughout this ICP was that we could not figure out how to get the lights to blink green, yellow, then red. We were able to turn on each light individually but when we put it into a loop it just appeared not to be looping, the green light would blink a few times and then the red light.

# Sources
https://www.rapidtables.com/convert/temperature/celsius-to-fahrenheit.html