# AI DoorMan
AI Doorman is an artificial system which uses motion and camera sensors to provide an intelligent doorman guarding your home.

General concept for this system is as follows:
1. Person at door
2. Motion sensor turns on light after detection
3. Camera captures footage and face recognition
4. Notification with camera image and timestamp 
5. User can view Live video

![](https://github.com/saally61/CS490/blob/master/Final%20Project/Capture.PNG)

## Hardware
* Using a Raspberry Pi 3
* Motion sensors HC-SR501
* Raspberry Pi Camera
* Relay for Arduino

## Software
* Python 
* Azure Cloud Service - Face API 
### Why The Azure Face API?
* Cloud Based Facial Recognition 
* Performance improvements on the Raspberry Pi
* Gives more than just face detection:
* Detect up to 64 faces 
* Detect: age, gender, headPose, smile, facialHair, glasses, emotion, hair, makeup, occlusion, accessories, blur, exposure and noise.





## How It works 
Motion and Face detection:
1. The motion sensor detects motion within it’s view.
2. Relay is activated which is wired to the light switch.
3. Camera is then activated 
4. Takes pictures and uses Azure Face API to detect a face. 
5. If a face is detected it will send the picture via email.

![](https://github.com/saally61/CS490/blob/master/Final%20Project/CaptureEmail.PNG)



## Live Video:
1. Once the mysql DB is updated from the web page 
2. The program creates a server that displays the camera images on a web page.

The Web Page
![](https://raw.githubusercontent.com/saally61/CS490/master/Final%20Project/image.png)

Web Page live video
![](https://raw.githubusercontent.com/saally61/CS490/master/Final%20Project/live%20video.PNG)

# Sources
* Python Simple Mail Transfer Protocol (SMTP)- https://docs.python.org/3/library/smtplib.html
* Raspberry Pi GPIO pin input/output usage- https://www.raspberrypi.org/documentation/usage/gpio/ 
* Raspberry Pi GPIO and Python- https://www.raspberrypi.org/documentation/usage/gpio/python/README.md 
* Raspberry Pi Camera Documentation  https://picamera.readthedocs.io/en/release-1.13/ 
* HC-SR501 Motion Sensor Spec sheet -  https://www.mpja.com/download/31227sc.pdf 
* Azure Face Detection: https://westus.dev.cognitive.microsoft.com/docs/services/563879b61984550e40cbbe8d/operations/563879b61984550f30395236 