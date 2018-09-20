# Lab 1 Report - Smart IOT Monitoring Station using Adafruit Visualization

[Source Code](https://github.com/saally61/CS490/tree/master/Lab%201)

This lab comprised of putting together 3 of our previous In class projects together and getting them to function together as a complete system. The systems are: LED Lights, switches, pulse beat monitoring, and the weather station.
 
## Steps taken:

First all sensors for the weather station were wired and assembled individually and confirmed to be working. The sensors include: light, dust, UV, temperature, barometer and pulse beat monitor.

Next we added the red and green LEDS and programmed them to blink red for danger and green for safety limit. We also had to do some research for each sensor to decide which values would be considered a dangerous reading for each type of sensor. 
* For the **barometer's temperature** reading, 37C was the maximum safe value, 0C was the min safe value.
* For the **barometer's altitude and pressure** readings, we said any reading over 500 would the user of dangerous conditions.
* For **light**, any value greater than 800 is dangerous. 
* For **temperature** we decided anything above 37C (or 100F) or below 0 would be considered dangerous.
* For **Humidity** a reading above 70% is dangerous.
* For **UV**, an UV index of 3-5 is considered moderate, a reading of 6,7 is high, 8-10 is very high, and 11+ is Extreme. We set our system to warn us when the UV index is higher than 11 (almanac.com).
* For **dust**, any value greater than 50 is dangerous. 
* For the **heart beat monitor**, any BPM reading of above 100 or below 60 would be considered dangerous (heart.org).

### Danger and safety limits were adjusted in our demo video for purposes of showing that the "Danger" warnings and LED functionality was working correctly. 

A button was added to turn the circuit on and off. 

All readings were being displayed to the LCD in an ordered fashion continuously. Displaying all relevant information pertaining the specific sensor and its readings, and displaying a danger warning if the reading was considered to be dangerous.

Once all systems were functioning accurately, visualization of data was necessary. Per the assignment, Adafruit Dashboard was recommended.

Since we were told to use adafruit we decided to just send the data to thinkspeak. Since we knew how to do that but in order to visualize it we decided to create a node.js server to take the data from thinkspeak and then send it to the adafruit dashboard. 

Here is an image of the dashboard:
![](https://github.com/saally61/CS490/blob/master/Lab%201/Capture.PNG)


[Youtube Video ](https://www.youtube.com/watch?v=psxepSuCpyU)

## Problems encountered.
1. Integrating so many things at once on our Aurdunio took some time to understand and coordinate where everything was and which pin everything was connected to. 
2. Some of the sensors seemed to not always give accurate readings, for example the Heart beat monitor many times gave readings in the 900BPM range even when it was not the case. 
3. It was difficult to test the part of the project where the red LED would turn on if there was a dangerous reading, since it was not always possible to reproduce the "dangerous" environment. We had to change the dangerous/safe values on the functions to be able to test that they work. 
4. It was difficult getting the working system to work on adafruit dashboard visualizations as we could not send the data to Adafruit. First we tried to do it on ThinkSpeak, which we learned in class, to make sure that we could visualize the data. Upon further research we found that to use Adafruit we had to have a different type of Ardunio board than the one we were provided. After consulting with the professor, we were told we could use any visualization tool we wanted except for ThinkSpeak. 
5. Finding another visualization tool (besides ThinkSpeak and Adafruit) and figuring out how to work with it took a lot longer than expected, since we had already invested so much time in getting our project to work with ThinkSpeak and Adafruit. 

## Team member Roles 
* Oscar: Worked on the ThinkSpeak/Adafruit visualization with the Wifi module, researched our wifi issues with adafruit, set up functions in the code to read in values from all sensors and display them on the LCD monitor.  
* Saally: Helped wire LED lights and LCD Monitor and adjusted functions to display each sensors readings, warnings for dangerous values and red/green lights for dangerous/safe values.
* Doreen: Helped write most of the sensors, the on/off switch, the wifi module, and assisted with the documentation of the project. 

## Sources: 
* https://www.almanac.com/content/uv-index-scale 
* http://www.heart.org/en/health-topics/high-blood-pressure/the-facts-about-high-blood-pressure/all-about-heart-rate-pulse 
* https://sciencing.com/high-low-reading-barometric-pressure-5814364.html
* https://www.sparkfun.com/tutorials/253
* http://arduinodev.woofex.net/2012/12/01/standalone-sharp-dust-sensor/
