The general process of utilizing vision processing involves taking an image, performing some sort of analysis on the image, sending the analyzed data whether it's coordinates or rgb values to the robot, and having the robot perform some function based on that data.

The flowchart of a robot turning towards a green blob would look like:
![Flowchart of Vision Processing](https://i.imgur.com/zi3577Y.png)

The process can be summed up simply as 
1. Take a frame of a video
2. Analyze frame using some algorithm
3. Send values determined from algorithm to the RIO
4. Have the robot act on those values

For step one, a raspberry pi will be used as the device that takes the picture and analyzes it.  This is all done using opencv, a computer vision library.  Opencv is able capable of performing complex analysis on images in languages like c++, python, and java.  For our purposes, we won't be creating our algorithm using opencv.  Instead, we will use GRIP to create a pipeline (algorithm).  In order to send the values to the Robo Rio, network tables will be used to send and receive data.

***General Notes***

All code that is ran on the raspberry pi can be ran on the driver station.  All you need to do is transmit the image over network tables to the code.  WIP
