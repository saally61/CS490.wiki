Today's In Class Project was over Node-RED Programming on Arduino. During the lecture we went over an introduction to JavaScript, Creating our own node in Node-RED and creating flows using Arduino Nodes. 

# Introduction to JavaScript
First we reviewed some of the basic principles in JavaScript, a dynamic and weakly typed scripting language to program behavior. We discussed different key words used in JavaScript, such as break, continue, debugger, do...while, for, function, if..else, return, switch, try...catch, and var. We also discussed operators and JavaScript Function and Object creation syntax. 

Creating Node-RED Node 
Next we talked about how to create a node in Node-RED. We discussed the Node Principles, which is general principles that new nodes should have. Some of the principles include that node must be well defined with a purpose, they need to be simple to use, consistent, and they need to be able to catch errors. 
To create the node we needed to have a JavaScript file (what the node does), and HTML file (nodes properties), edit dialog, help text, and a package.jason file (puts all the files together as an npm module). 
We created a package.jason file and added code for the node-red section, as in the lecture slide. 
We also had another file, lowercase.html. This file has 3 main parts. The main node definition Red.Nodes.registerType('lower-case'..., there is also an edit template and a help template. 
We used these files to create a lower case converter node and installed it on node red to verify that it works. 
After verifying that the node installation works, we were able to edit the files to make a Celsius to Fahrenheit temperature converter. Using the formula T(°F) = T(°C) × 1.8 + 32, we edited the code, installed the new node, and tested the functionality in node-RED by testing different inputs: 
1. 0C = 32F
2. 10C = 50F
3. 32C = 89.6F



https://www.rapidtables.com/convert/temperature/celsius-to-fahrenheit.html