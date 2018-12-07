# Integrating IOT platform with NAO Robot
This lab assignment focused on the implementation of the NAO robot. The main goals for this lab were to:
1. Create a dialog-flow system with the NAO Robot in Choregraph
2. Explore ways to integrate our AI Doorman project with the NAO robot. 

# [Source Code](https://github.com/saally61/CS490/tree/master/Lab%204)
# [Video](https://www.youtube.com/watch?v=A608gNGyjkA)

# Implementing NAO Robot with our project for AI Doorman 
The main idea behind this lab assignment is that want to integrate the NAO Robot to be the "Doorman" for our project. So not only will we have the security system setup (camera & motion detector) but we will also have the NAO Robot at the front door to greet the owners & guests. The robot will have some functionality to help identify the owner to let them in. The robot will also have functionality to notify the owner in various scenarios, such as a visitor or an intruder arriving. 

# Dialog-flow
* When the owner arrives, the owner will need to verbally confirm a password for the robot to be let in, the robot should walk the owner inside the house and welcome them. 
* If the password is incorrect the robot will send an intruder alert to the owner. 
* If a visitor arrives, the visitor will identify themselves as a visitor and the robot will notify the owner that they have a visitor. 
* If an intruder arrives, the robot will automatically send out an intruder alert to the owner. 
![](https://github.com/saally61/CS490/blob/master/Lab%204/47571229_505836149900929_992445948581904384_n.png)

### Challenges Faced
Some of the challenges faces were generally related to not being too familiar with Choreograph. At least the version that I had on my computer made the functions displayed on my flow hard to see (see image above). On top of that I am not sure why the virtual robot that I was connecting to changed to a different version of NAO robot (see image & video). This robot was still able to virtually do everything necessary, except for some reason it could do anything like sitting, or walking, the error associated with attempting to sit/walk was the the version I have does not support this (maybe because it doesn't really have legs). Overall it was just strange but I was still able to get around it and do the other parts of the assignment that I wanted to do. 

