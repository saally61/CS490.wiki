# IOT Android Control 
This week's ICP was to use an Android app to Control ArduinoLED. Today we focused on learning to work with MIT App Inventor. 

# Creating the application Interface 
First we had to create an account and create the basic interface of the application. First we had a basic text box that will be filled with the text for 'connected' or 'not connected' when the application is running. We also created 3 buttons, one for Bluetooth connection, one to turn on the LED, and one to turn off the LED light. In addition to this we added images to our buttons to make the interface look better. 
![](https://github.com/saally61/CS490/blob/master/Lesson%2010/43745681_253223732002993_1466109394549735424_n.jpg)
![](https://github.com/saally61/CS490/blob/master/Lesson%2010/44913651_971348389732733_7136191877174263808_n.jpg) 

# Application code
Next we went to the Block Editor to edit the functionality of the application. We used the instruction from the lecture slides to get the general control flow of the application. 
Basically we had the Bluetooth button bring up a screen to allow us to connect to the Bluetooth on our arduino.
Also we had the 2 buttons to be clicked and send a message of 1 or 2 when they are clicked, this will be used to turn on the LED Light on the arduino.
![](https://github.com/saally61/CS490/blob/master/Lesson%2010/android.PNG)

# Challenges
One challenge faced was that we had a lot of down time when our bluetooth sensor was disconnected because there were other groups in the class that were trying to connect but it was difficult to tell which one they needed to connect to. After they got connected we were able to connect ours and then continue. 
Another challenge faced in this ICP was mostly related to having unclear instructions for when we needed to have a notification when the light is on or off. We were unclear what the notifications had to look like. We didn't have any resources for this, there were not screen shots or examples provided. Most of the ICP was spent trying to figure this out. In the end we just created a simple push notification but were not able to create a notification to come up in the task bar of the application. 

![](https://github.com/saally61/CS490/blob/master/Lesson%2010/44965546_1183150755166363_8684866589150937088_n%20(1).jpg)

![](https://github.com/saally61/CS490/blob/master/Lesson%2010/44834569_2324979317529950_7314949562790051840_n%20(1).jpg)


# Connecting Arduino to Android and Temperature sensor
The last part of the ICP was to get the android application to work connect and communicate with the arduino and a temperature sensor that was connected to it. The communication resulted in a notification sent in the application if the temperature read was larger than 80.  
![](https://github.com/saally61/CS490/blob/master/Lesson%2010/android.png)

[Souce Code ](https://github.com/saally61/CS490/blob/master/Lesson%2010/Source%20Code)