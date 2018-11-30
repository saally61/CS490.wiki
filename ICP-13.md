# ICP 13

# NAO Programming
Today’s ICP was an expansion of knowledge learned from the previous lecture and ICP. We spent some time at the beginning of class going through how to make sample conversations with NAO. We also looked at understanding speech recognition and how to perform them with NAO. In addition to this we learned how to add behaviors after speech recognition. 



# ROBOT Doorman
The ICP had two different sections and we chose to do the second part with the steps listed below. We decided to start building on our final project which is the AI doorman we had previously worked on for the Hackathon. 

In the speech recognition using Choregraphe, we started by listing some choices that were acceptable and that we would use to communicate with the robot. We then added switch cases to the choices we created that we added different postures to.


1. Simple scenario for NAO to listen to a question
This is the conversation we came up with.

We decided to make our simple scenario a security check at a door. 
Upon approaching the door, NAO would say “Hello”. We would then say “Knock Knock” as you would to try to get in. NAO would then ask “Who’s there?”. To  which we would answer “Owner”. NAO would then proceed to ask for the password which we would say back to NAO.


2. Respond to the question doing a physical action

Once we were done with the conversation above with NAO, at the end after providing the correct password, we added a posture at the end. This was the *physical action*



3. Try to make the scenario seem close to real world
This scenario best represents our understanding of what a robot doorman would do.
[Source Code](https://github.com/saally61/CS490/tree/master/ICP%2013)
[Youtube Link](https://www.youtube.com/watch?v=G9yPz-VOsp0&feature=youtu.be)
![](https://github.com/saally61/CS490/blob/master/ICP%2013/47381797_1777698165691649_8552647305138798592_n.png)
# Challenges/Progress
We started by creating scenarios and acceptable answers first to ensure this program worked. The main problem we had we to get the robot to not allow the owner in when the password was incorrect. For now, if you type the wrong password it will just not do anything. We were not able to get this functionality so the next steps for this project is to get the robot to accept different responses like incorrect passwords, "I don't know the password", and other situations like this.
