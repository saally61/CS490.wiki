# Introduction to NAO-Programming 
Today's ICP was focused on learning how to work with the NAO robot. Most of the class time was spent installing all of the necessary resources to work with the NAO-Programming.

## Python Programming 
First we talked about python programming. Since most class already had experience with python we did not go too deep into this. 


## NAO Programming 
We spent some time installing Choregraphe 2.1.4. on our computers. Next, we all made simple commands for the robot to ensure that we are able to connect to it's IP address and get it to work. Since we only had one robot for the class, we had to take turns connecting to it to test the commands we made. Later we figured out how to connect to the virtual robot on our computer, which was much more useful so we could focus more on our work and get to test it immediately. 
The first part of the assignment was to parse the json result in the given source code. We copied the given sourced code and tried to run it. 

### Challenges 
Most of the class time was spent trying to resolve issues with the error "No module named requests." To resolve this issue we tried to install the requests library with the command "pip install requests" at first this did not work because it said that pip was not a recognized command. After uninstalling, and reinstalling python 2.7 on our system we were able to get the pip command to work and install requests. However, after installing requests it still didn't work on Choregraphe. We later realized it was because we were trying to run this with the virtual robot instead of connecting to the real one. Choregraphe has its own lib folder to pull modules from, we had to add the requests module to the lib folder for Choregraphe  to be able to recognize it, this resolved issues with running the source code with the virtual robot. 
![](https://github.com/saally61/CS490/blob/master/Lesson%2012/46469968_337794667050812_835303029480620032_n.png)
![](https://github.com/saally61/CS490/blob/master/Lesson%2012/NAO.PNG)

## Final Update 
In the end after making those fixes we were able to get the requests module to work with the virtual robot. We didn't get a chance to connect to the real robot so we just tested it on the virtual robot. The virtual robot didn't have sound so we just looked at the log files to ensure that it was saying the announcement about the weather like it should be. 
![](https://github.com/saally61/CS490/blob/master/Lesson%2012/image.png)

# [Source Code ](https://github.com/saally61/CS490/blob/master/Lesson%2012/Source%20Code)
[YouTube Video](https://www.youtube.com/watch?v=C52HcteeN6M)