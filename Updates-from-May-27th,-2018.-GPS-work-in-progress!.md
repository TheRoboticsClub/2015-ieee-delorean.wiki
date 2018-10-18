27, May 2018-------------------------------------------------------------------------------------------------------------------

It was mandatory to make the new created launch file launch at start of the system. In order to do that, the following had to be
done:

`rosrun robot_upstart install car_drivers/launch/car_drivers.launch`

`sudo systemctl daemon-reload && sudo systemctl start car`

this launches the car_drivers.launch at startup. There is a problem with the ttyUSB0 at start, wich produces a permission denied
error. To solve this, a file must be created:

`sudo nano /etc/udev/rules.d/40-permission.rules`

the file must contain the following line:

`KERNEL=="ttyUSB0", MODE="0666"`

That way the launch file and all its nodes should be launched without problem at start.

The launch file we created runs:

* Arduino node
* Car watchdog- node
* Rosbridge web node

This allows us to have the car ready to run at start, wheter it is controlled by the web browser interface or another
ros controller node like ps3 controller


28, May 2018----------------------------------------------------------------------------------------------------------

Today we made another gps odometry node. Finally, we were able to calculate heading and distance between 2 gps coordinate points
using python.
Now we have to implement this tool into a ROS python script. We have to save the current gps position and the old gps position from
an older point in time so we can calculate de bearing and distance.

We were able to make the ROS python scripts. It takes the difference between 2 points separated 1 second. It should
calculate de distance between the 2 points and the bearing in degrees. Testing is pending.


29, May 2018----------------------------------------------------------------------------------------------------------

Today we started gps_path_planer node. This node, as it is now, takes one coordinate point from command arguments and gets the distance between that coordinate and the actual car position. Also, if the distance is less that 5 meters, it prints
an alert on the output. 

Also, we made a launch file for the GPS drivers. It can be run with:

`roslaunch nmea_navsat_driver gps_driver.launch`

This launches:

* nmea_serial_driver
* topic_tools relay
* gps_distance_bearing


So, now we have this nodes about gps:

nmea_serial_driver <---this node it´s simply the gps serial driver. Gives fixes in /fix topic

topic_tools relay  <---this node redirects messages from /fix to /gps/fix

gps_distance_bearing  <---this node gives the distance and bearing between 2 points separated 1 second (it gives information about the car heading and the distance traveled on 1 second). Publishes on /gps/bearing and /gps/distance

gps_odometry_vel <--- same as before but the operations are done by looking into /vel topic data from the serial driver.
We are not very sure if this node will do well.

gps_path_planner <--- this node will take a coordinate point given by command line and calculate the distance and bearing between the car position and that point. In the next days, we will try to make the node do basic navigation (publish Twist messages based on bearing and distance calculated on this node)

In order to achieve this, we have to know the maximum steering angle of the car. One very simple approach to this is to take physical meassures of the vehicle:

![alt text](https://github.com/TheRoboticsClub/2015-ieee-delorean/blob/master/Project_Media/20180529_224544.jpg)
![alt text](https://github.com/TheRoboticsClub/2015-ieee-delorean/blob/master/Project_Media/20180529_224630.jpg)
![alt text](https://github.com/TheRoboticsClub/2015-ieee-delorean/blob/master/Project_Media/IMG_20180529_230145_177.jpg)

3, June 2018----------------------------------------------------------------------------------------------------------

After some more development, we managed to finish a simple first version of gps_path_planner. In short, the gps path planner takes from the console arguments the gps coordinates to go to. Then, the program starts running. By calculating the distance and bearing from the car´s current position and the goal gps point, the program sends Twist messages to the watchdog in order to make the car move. For now, the throttle speed (ESC) is contant at 0.547 (Twist linear.x). The steering is calculated from the bearing. As we mentioned earlier in May 29th, the car´s maximum steering angle to one side is 26.56 degrees, so if the bearing angle is, between 0 and 26.56 degrees the car will turn to the right (we made a function to map the 26.56 degrees to the Twist angular range that goes from 0.5 to 1.0 in the case of turning right). The same goes for turning left, but in this case the angle will be a negative number. Testing is pending, so we will attempt to make the car go to a gps coordinate with no obstacle avoidance.

The gps path planner was tested on real world scenario. The program didn´t work as expected. A gps goal was introduced and thus, the distance and bearing was calculated. The distance measure seemed to be fine, but the bearing was all over the place. We suspect the problem is our understanding of bearing. As we understand, bearing is the angle in degrees that the vector from point a to point b forms respective to the reference coordinate axis (North). We will research more on this subject. 

5, June 2018----------------------------------------------------------------------------------------------------------

For a correct steering angle and navigation, we discovered that it is MANDATORY to have a reference of which way the car is looking (orientation, compass if you will) so we made a new node named compass.py . It takes difference between fixes to get an orientation in degrees. This gives degrees from North. Testing is pending.

19, July 2018----------------------------------------------------------------------------------------------------------

We discovered that the vehicle speed is too low, this means that our compass information will be very poor accuracy. We will wait to the IMU for that to happen. We will update GPS code when we have good compass information.

18, October 2018-------------------------------------------------------------------------------------------------------

Firsts tests of GPS navigation were successful, GPS accuracy was good enough, so for now we will not investigate any further on the GPS subject.
