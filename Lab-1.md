Lab 1 Report - Smart IOT Monitoring Station using Adafruit Visualization

This lab comprised of putting together 3 of our previous In class projects together and getting them to function together as a complete system. The systems are: LED Lights, switches, pulse beat monitoring, and the weather station.
 
Steps taken:
1.	First all sensors for the weather station were wired and assembled individually and confirmed to be working. The sensors include: light, dust, UV, temperature, barometer and pulse beat monitor.
2.	Next we added the red and green LEDS and programmed them to blink red for danger and green for safety limit.
We also had to do some research for each sensor to decide which values would be considered a dangerous reading for each type of sensor. 
For UV, an UV index of 3-5 is considered moderate, a reading of 6,7 is high, 8-10 is very high, and 11+ is Extreme. We set our system to warn us when the UV index is higher than 11. 
For temperature we decided anything above 37C (or 100F) would be considered dangerous.
For Humidity a reading above 70% is dangerous. 
For barometer a
For barometer a
For barometer a
For light



3.	Buttons were added to turn the circuit on and off
4.	All readings were being displayed to the LCD in an ordered fashion continuously. Displaying all relevant information pertaining the specific sensor and its readings.
5.	Once all systems were functioning accurately, visualization of data was necessary. Per the assignment, Adafruit Dashboard was recommended




Problems encountered.
1.	We could only have two sensors for the system as it was not possible to wire them accordingly.
2.	It was difficult getting the working system to work on adafruit dashboard visualizations as we could not send the data to Adafruit

