## Rasperry Pi Software Installation Instructions
[General Resources Page](https://github.com/LibertyRobotics/vision-local-proc/wiki/General-Resources)
First off, please don't waste any time until you have a 16gb+ micro sd card.  8gb is sometimes not enough to build opencv, and there is nothing worse than having that happen.
## Rasbpian Installation
[Helpful Guide](https://www.raspberrypi.org/documentation/installation/installing-images/)
This should hopefully be fairly straight forward.
## Python 3.x installation
This should be installed automatically.  
*Check Version on rpi*
## Opencv **3+** installation and building 
Thanks to modern technology, opencv 3+ can be installed by using `$ sudo apt-get install opencv-python`.  In the old days you had to manually build opencv3 which could take hours.  Repo code is tested w/ 3.4.
## Robot Network tables ##
`$ sudo apt-get install pynetworktables` This library contains wpi's network tables usable in python.
***
After all of this software is installed, you are ready to move on to designing vision.  If you manage to install all of this stuff, the rest is easy.