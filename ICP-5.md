# In Class Project 5 -- Exploring Nodes & Message Protocols On NodeRED 
September 21 2018 

Today's ICP consisted of learning about different types of nodes that are available to us in Node-Red. We talked about basic Input Nodes, basic output nodes, basic function nodes, social nodes. We talked and practiced primarily with the switch node, range node, change node, and the Rbe (report by exception) Node.

## In class examples: 
### Switch node 
First we went over the switch node and how to use it, to practice using it we had the use case of a random number generator. So for each value that the random number generator outputted, I had a switch statement that would only execute the nodes that were connected to the corresponding case (less than 50, equal to, greater than 50). This was a useful tool to learn because it can be applied to our weather station Lab where we could have a switch node connected to the sensors and if the value was over a certain amount we could do something specific for that case. 
![](https://github.com/saally61/CS490/blob/master/Lesson%205/randomnumberUsingSwitch.PNG)
### Range Node
We also went over the range node which basically just scales down whatever is input into it to something in the range that was given. I went ahead and connected the range node to the random number generator from earlier so I could see better how it functioned with various different inputs. 
![](https://github.com/saally61/CS490/blob/master/Lesson%205/randomNumUsingRange.PNG)
### Change Node
The change node gave me the ability to change and message, or text, that is input into into another message. We talked about how this could be implemented in our future projects with the weather station because if a sensor gave you a default message we could use the change node to change the message into something meaningful, or just the part of the message that we intend to use. 
![](https://github.com/saally61/CS490/blob/master/Lesson%205/change.PNG)
### Rbe Node 
The Rbn(report by exception) node was tricky for me because It took me some time to fully grasp what it was doing. We were told to make an example use case for this node, so I attached it to my random number generator and I messed around with different conditions to better understand what it was doing, I was able to get it to only print of the new value if it was different from the previous input. This was an interesting use case because it could be applied to the weather station project because we might only want the sensors to print of new data only if the data is different than the last time data was outputted. 
![](https://github.com/saally61/CS490/blob/master/Lesson%205/numUsingRBE.PNG)
### HTTP Input & Output
The HTTP input and output gave me some more experience with sending data to an http page. It also let me see different ways of outputting data instead of just printing it on the same screen or on the debug window. Perhaps I will use this to output the weather station data on a website.
![](https://github.com/saally61/CS490/blob/master/Lesson%205/http.PNG)

## In class project Obstacles
After going over some examples we went over the in class project assignment, which was to take a sensor, connect it to NodeRED using Bluetooth and get data from it. Overall we were unable to complete this part of the ICP because the sensors were not connecting to my computer at all. After further research we found that it was because the sensors we had were not compatible with Windows computers. We also found that it could potentially work if we installed the windows build tools using the command npm install --global --production windows-build-tools. 
### Install Python
![](https://github.com/saally61/CS490/blob/master/Lesson%205/installpython.PNG)

After executing this command, there was an error that it could not install visual studio build tools. I was unable to resolve this but I also did find that installing these tools lead to a new problem with nodeRED, which is that I was unable to open it at all.  

### Node red Issues 
![](https://github.com/saally61/CS490/blob/master/Lesson%205/nodeREDIssues.PNG)
When trying to run nodeRED again I was given the error message that No compatible USB Bluetooth device found. So I was unable to open nodeRED at all at this point. 

### Note: 
I was not able to get example outputs for all the screen shots above because I was unable to run nodeRED at all. 
I will next try to uninstall all of NodeRED and the python file that I had tried installing to see if that will at least let me run nodeRED again. 

## Overall
Overall, despite all of the struggles we went through with trying to get the sensors to connect, this was one of the most educational ICP that we have had so far. I like that we got to do small activities throughout the lecture to sort of practice what we were learning and apply it on our own. 
