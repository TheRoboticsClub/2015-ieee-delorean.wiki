Welcome to the 2015-ieee-delorean wiki!

Our goal is to make a low-price autonomous vehicle using ROS. We are using an RC car with 2 ESC-controlled brushless motors and 1 servo and sensors (GPS, IMU and LIDAR, though in this moment we are only using GPS and IMU sensors).

This project has seen a lot of different stages that other teams planned but never finished. When the project was given to us, we decided to start from scratch and replace the old hardware (Android IOIO board) and software (Java, Oracle) with something more flexible and powerful: Arduino Nano replaced the IOIO and ROS (Python, C++ and Javascript) replaced Oracle-Java. In fact, the first versions of the project didn´t even use ROS. A simple python script running inside the raspberry pi in conjuction with an Arduino Nano and a hc-o5 bluetooth module managed to move the car, while a MIT Inventor-made Android application managed to send controlling commands to the Arduino.

Now, the project has evolved a lot. Now we use ROS system to manage everything. It runs all the physical drivers (ESC, servo, GPS, etc) and all the car´s intelligence (planner, sensor data, teleoperators, etc).

The car be controlled in manual or autonomous mode. In the manual mode you can choose to teleoperate the car via PS3 controller, keyboard or web-based interface for touch devices.

Right now we are developing the autonomous mode. The manual mode is already finished.
